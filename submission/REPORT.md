# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Trương Thị Thu Hà · MSSV: 2A202603780 · Máy đo (CPU, số lõi, OS, Python): MacBook Air M2, 8 lõi, 8 GB RAM; `results/before/` chạy trên macOS 26.2, Python 3.12.16; các lượt còn lại chạy trong Linux VM (aarch64) của Claude desktop trên cùng máy, Python 3.12.16

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT: Vì chúng là hai thứ khác nhau: TTFT là lúc chữ đầu hiện ra (người dùng cảm nhận "nhanh hay chậm" ở đây), còn TPOT là tốc độ gõ các chữ tiếp theo. Nếu gộp lại, một câu trả lời dài sẽ bị tính là "chậm" dù chữ đầu đã hiện rất nhanh

**A2.** p95 TTFT tự tính và so với `results/baseline.json`: Em tự tính p95 TTFT từ baseline.requests.jsonl được 166,1 ms, khớp đúng với baseline.json. Cách nội suy ra 166,6 ms lệch nhẹ

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút): "Budget = 1 − 0,99 = 1%. 1% của 43 200 phút = 432 phút. Ở 300 req/phút, 1% của tổng request = 129 600 request lỗi."

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | 0.7681 / 157.5 / 1.0 | 0.0 / — / 1.0 | 0.8519 / 279.6 / 1.0 |
| + `is_retryable` (504, 502), `max_attempts`=3 (`results/b1-1-retry-504-502/`) | 0.7681 / 155.3 / 1.0 | 0.0 / — / 1.0 | 0.8519 / 216.4 / 1.0 |
| + thêm 503 vào `is_retryable` (`results/b1-2-them-503/`) | 0.9855 / 157.7 / 1.275 | 0.0 / — / 3.0 | 0.8519 / 204.5 / 1.0 |
| + `backoff_delay` full jitter, base 25 ms, trần 200 ms (`results/b1-3-backoff/`) | 1.0 / 215.8 / 1.29 | 0.0 / — / 3.0 | 0.8519 / 215.7 / 1.0 |
| (thử B3) + retry 429, chờ `retry-after` (`results/b1-4-b3-retry-429/`) | 1.0 / 213.1 / 1.29 | 0.0 / — / 3.0 | 0.9259 / 2127.6 / 1.321 |
| + `CircuitBreaker` 5 lỗi / 2 s (`results/b1-5-breaker/`) | 1.0 / 213.8 / 1.29 | 0.0 / — / 0.304 | 0.8519 / 209.6 / 1.0 |
| + `fallback_model`=fallback-small = bản cuối (`results/chaos.json`) | 1.0 / 212.4 / 1.29 | 1.0 / 184.1 / 1.261 | 0.8519 / 201.1 / 1.074 |

**B2.** Status được retry và lý do: retry 503, 504, 502, không retry 429, 400, 401. Lý do: 503/504/502 là lỗi tạm thời phía server (bận, quá giờ, chưa ra token) → gọi lại có thể thành công. Còn 400/401 là lỗi của chính request (sai request, sai key) → gọi lại 100 lần vẫn sai, chỉ làm tăng amplification và tốn token.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: Số để dẫn: nếu retry 429 + chờ retry-after (results/b1-4-b3-retry-429/) thì success lên 0,93 nhưng p95 TTFT vọt lên 2126 ms (vỡ SLO 800 ms). Không retry (results/chaos.json) thì success 0,85 nhưng p95 chỉ 201 ms (giữ được SLO). Em chọn giữ TTFT.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`: Capacity: 6 slot, mỗi request ~0,42 s → ~14 req/s (Little, câu D2). shop bình thường gửi 5 req/s, noisy 30. Chọn rate 10 vì: cao hơn 5 (shop không bị chặn oan) nhưng thấp hơn capacity (chặn bớt noisy). Bạn đã thử rate 8 trước (results/c1-rate-8/) nhưng baseline shop 8 req/s bị chặn nhầm → success 0,89 trượt SLO; nâng lên 10 thì baseline đạt 0,99.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau: Số: shop TRƯỚC good 0,11, p95 9944 ms (xếp hàng sau noisy); SAU good 0,97, p95 359 ms. noisy TRƯỚC good 0,046 → SAU 0,34 (nhiều 429/503). Cơ chế: request xếp hàng 9 giây vẫn tính "thành công" nhưng đã vô dụng (trễ SLO) và còn chiếm slot của người khác; trả 503 ngay giúp phần còn lại kịp SLO → goodput cao hơn.

**C3.** Token bucket khi có nhiều replica và bản production: 3 replica, mỗi cái một túi vé riêng trong RAM → tenant thực tế được gấp 3 rate. Bản production cần: túi vé chung trên Redis, cập nhật bằng script Lua (đọc–tính–ghi trong một bước, hai replica không chen nhau), và giới hạn theo token (TPM) chứ không chỉ theo số request (một request 10 000 token nặng hơn 100 request nhỏ).

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: Đầu gối (bậc đầu tiên good_rate tụt dưới SLO) cả hai đều ở 16 req/s. Khác nhau ở sau đầu gối: bản gốc max_goodput_rps chỉ 11,83 (goodput sụp), bản của bạn giữ 16,17 (đi ngang). Nhờ token bucket + load shedding nên vượt đầu gối goodput không sụp.

**D2.** Kiểm Little's law: 6 slot, thời gian phục vụ đo được W = 0,42 s → tối đa ≈ 6 / 0,42 = 14,3 req/s (chỉ main-large). max_goodput_rps đo được là 16,17, cao hơn 14,3 vì có thêm fallback-small (12 slot) gánh một phần, cộng dao động đo.

**D3.** Số replica cho 60 req/s và giả định: Mỗi replica provider chạy an toàn ~70–80% đầu gối (16) ≈ 12–13 req/s. 60 ÷ 12 ≈ 5 replica provider (+ vài gateway). Giả định: tải chia đều, các replica độc lập, có load balancer.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: Công thức: % = burn × (cửa sổ dài ÷ 43 200 phút). Ba luật của bạn:

page-fast: 14,4 × 60/43 200 = 2% budget/giờ → cháy nhanh, phải page ngay.
page-slow: 6 × 360/43 200 = 5% trong 6 giờ → vừa, kéo dài, vẫn page.
ticket-chronic: 1 × 4320/43 200 = 10% trong 3 ngày → âm ỉ, chỉ tạo ticket (không đánh thức người trực lúc nửa đêm cho việc chậm).

**E2.** Runbook cảnh báo page nhanh: Triệu chứng: page-fast bắn = đang cháy ~2% budget/giờ, tỉ lệ lỗi cao đột ngột.
Xem gì: lọc log results/*.requests.jsonl theo reason (provider_503, breaker_open, shed, tenant_rate_limit), theo tenant, model, fallback, attempts, ttft_ms; span xem gen_ai.response.model, http.response.status_code, app.tenant. Câu hỏi chính: lỗi dồn vào một tenant hay một model?
Giảm thiểu theo thứ tự (ít rủi ro trước): bật/ép fallback → siết túi vé tenant ồn → hạ max_inflight để shed sớm hơn.
Escalate: sau X phút không đỡ hoặc budget còn dưới Y% thì gọi ai.
Đóng: khi cửa sổ ngắn về dưới ngưỡng, theo dõi thêm một lúc rồi đóng. 

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): fast_burn (≤ 1 trang). Số thật: bắt đầu phút 7800 (ngày 5, ~10h), kéo 60 phút, lỗi 25%, tiêu 4,7% budget, page sau 34 phút. Viết theo mục: tóm tắt · tác động (4,7% budget ≈ 20 phút error budget) · timeline (bắt đầu → page sau 34 phút → kết thúc) · nguyên nhân gốc giả định (ghi rõ là giả định, ví dụ một đợt lỗi 503 dồn dập từ provider) · điều làm tốt (cảnh báo đã bắt được, fallback hoạt động) · điều cần cải thiện (page trễ 34 phút — cửa sổ 60 phút hơi chậm) · action item có người chịu trách nhiệm + hạn. Không câu nào đổ lỗi cho cá nhân.

## Ghi chú dùng AI

Dùng Claude để giải thích khái niệm (SLO, burn rate, circuit breaker, Little...) và hướng dẫn chạy lệnh. Vì bị đau tay, Claude đã gõ hộ code policy.py và alerts.json theo các lựa chọn do em quyết (mã status retry, số lần thử, ngưỡng circuit breaker, tham số token bucket, các ngưỡng cảnh báo burn-rate) và chạy hộ các lệnh đo (make baseline/chaos/fairness/ramp/burn). Phần lập luận trong báo cáo do em viết dựa trên giải thích của Claude; mọi số liệu em đối chiếu với thư mục results/.
