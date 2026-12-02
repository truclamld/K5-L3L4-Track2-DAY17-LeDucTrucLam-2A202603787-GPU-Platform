# Báo cáo cá nhân · Lab 17

> Đổi tên file theo `MSSV_HoTen.md`, điền thông tin thật và thay các đoạn hướng dẫn bên dưới bằng phần trình bày của bạn. Không dùng AI viết báo cáo thay mình. Các link có sẵn trỏ đến nơi bạn sẽ tạo bằng chứng; kiểm tra lại trước khi nộp.

## 1. Thông tin học viên

- Họ và tên: Lê Đức Trúc Lâm
- MSSV: 2A202603787
- Lớp: L3L4 - Track 2
- Email: 26ai.lamldt@vinuni.edu.vn
- Link repo bài nộp: https://github.com/truclamld/K5-L3L4-Track2-DAY17-LeDucTrucLam-2A202603787-GPU-Platform
- Ngày học Day17 theo lịch lớp: 01/02/2026
- Môi trường S1 và laptop S2: Google Colab T4 GPU (S1), Macbook Pro M4 Pro (S2)
- Nguồn S1: số đo trực tiếp trên GPU Tesla T4 của Google Colab - máy tính hiện tại không tương thích CUDA.

## 2. Tóm tắt cách làm

Trình bày ngắn đường đi từ profile GPU đến cách chạy song song, policy scale và thiết kế ứng dụng. Nêu checkpoint đã hoàn thành, checkpoint chưa hoàn thành và giới hạn bằng chứng của mình.

## 3. Kết quả và bằng chứng

### S1 — GPU

_Dẫn đến [STACK.md](../../submission/s1/STACK.md), [OPTIMISE.md](../../submission/s1/OPTIMISE.md) và [s1.json](../../results/s1.json). Ghi tag baseline, các tag tối ưu, tag được export và đường dẫn raw benchmark/profile tương ứng. Giải thích thay đổi không giúp ích trong OPTIMISE bằng số của chính mình._

- Môi trường: Google Colab T4 GPU
- [Baseline benchmark](../../results/s1/bench_baseline.json): 738,01 ảnh/s train và 1.562,42 ảnh/s inference ở batch 16, với p95 12,55 ms/batch. Profile train ghi 1,43 ms/step chờ dữ liệu và 22,22 ms/step cho chuyển dữ liệu + tính toán.
- [infer-b64](../../results/s1/bench_infer-b64.json): Tăng lên 64 inference batch. Throughput tăng từ 1.562 lên 2.533 ảnh/s (1,62×). p50 gần như giữ nguyên (5,37 → 5,43 ms/batch), p95 giảm từ 12,55 xuống 6,20 ms/batch. (Trích từ [OPTIMISE.md](../../submission/s1/OPTIMISE.md))
- [train-amp](../../results/s1/bench_train-amp.json): Sử dụng F16 AMP để giảm thời gian train. Dẫu vậy, thời gian epoch lại nhích nhẹ chứ không giảm, tốc độ inference giảm còn 1.902 ảnh/s. Do vậy, tag này không giúp ích trong việc tối ưu hoá GPU.
- [infer-amp](../../results/s1/bench_infer-amp.json) (tag được chọn): Sử dụng FP16 autocast trong quy trình inference để giảm thời gian forward với cùng 1 inference batch. Kết quả cho thấy Throughput tăng từ 2.533 lên 2.556 ảnh/s, p50 giảm từ 5,43 xuống 3,80 ms, p95 giảm từ 6,20 xuống 5,86 ms. Agreement đạt 99,95%. Đây là kết quả tốt nhất trong số các tag cấu hình.
- [infer-amp-worker2](../../results/s1/bench_infer-amp-worker2.json): Tăng số nhân vGPU lên 2 nhằm rút ngắn lượt inference. Kết quả dù Inference tăng từ 2.556 lên 2.662 ảnh/s, nhưng p95 tăng từ 5,86 lên 16,69 ms/batch, cold start tăng từ 0,307 lên 0,410 s, và train giảm từ 810 xuống 792 ảnh/s. Tổng thời gian bị giảm, nên số GPU được trả về giá trị đầu trong `infer-amp`.

### S2 — Cụm worker

Dẫn đến [dự đoán ban đầu](../../submission/s2/predictions.yaml), [FINDINGS.md](../../submission/s2/FINDINGS.md) và [s2.json](../../results/s2.json). Ghi commit lưu dự đoán trước matrix; chỉ ra bằng chứng spawn, matrix, scaling, shard và so sánh hai policy.

### S3 — Thiết kế scale

Dẫn đến [design.yaml](../../submission/s3/design.yaml), file `DESIGN.*` thực tế và từng manifest trong `submission/s3/manifests/`. Ghi ứng dụng được chọn và vị trí trả lời tám câu hỏi. Nếu làm bonus, dẫn đến các lệnh, số đo và giải thích tương ứng.

## 4. Quyết định kỹ thuật

Chọn các quyết định có tác động đến kết quả; dẫn số liệu và commit để giải thích vì sao chọn. Nêu một con số bạn có thể bảo vệ trong vấn đáp: nó được đo hoặc tính ở đâu, dùng đơn vị gì và thay đổi thế nào khi điều kiện đầu vào đổi.

## 5. Khó khăn và cách xử lý

_Ghi lỗi thực tế, dấu hiệu quan sát, cách xử lý và kết quả kiểm tra lại. Nếu dùng fixture, mô tả giới hạn và những phần chưa được đo trên GPU thật._

Do tính chất của Google Colab không cho phép thời gian chờ trên runtime lâu nên mình đã nhiều lần bị disconnect và phải làm lại từ đầu. Mỗi lần như vậy mình phải chạy lại benchmark baseline và kết quả thường khác lần đầu tiên. Do vậy, mình luôn lấy các số đo baseline mới nhất làm chuẩn trước khi chỉnh sửa trên pipeline và so sánh với số đo baseline mới nhất đó.

## 6. Tự đánh giá

_Đối chiếu CP1–CP5 và rubric. Dẫn kết quả tự kiểm, nêu các mục chưa đạt; phân biệt điểm script ước tính với điểm TA chưa chấm. Ghi công cụ AI đã dùng, mục đích và phần bạn tự kiểm chứng nếu có._

Hiện do thời gian không cho phép nên mình chỉ làm được phần CP1 và CP2 (thiết lập và đo GPU). Đây là kết quả tự kiểm bằng công cụ có sẵn trong repo:

```bash
python run.py grade 
GPU speed-up targets are provisional: not calibrated for official grading yet.
See RUBRIC.md. This self-check is a practice estimate, not a calibrated GPU score.

Public self-check · scripted points only (estimate)
  ✓  3/3  s1.baseline valid on a GPU
  ✓  6/6  s1.≥3 optimised runs, predictions unchanged
  ◐  5/8  s1.infer speed-up 1.70× (floor 3.0× for Tesla T4)
  ◐  2/4  s1.train speed-up 1.12×, loss not worse
  ✓  2/2  s1.timings internally consistent
  ✓  2/2  s1.results/s1.json exported from a real run
  ✗  0/9  s2.predictions + matrix
  ✗  0/3  s2.demo_spawn runs under spawn
  ✗  0/4  s2.shard: every parcel exactly once
  ✗  0/3  s2.shard: imbalance 2.22× (≤ 1.25)
  ✗  0/8  s2.queue policy implemented
  ✗  0/3  s2.w1 scaling curve measured
  ✗  0/12 s3.consistency checks 0/1

  ████████···················· 20/67 scripted   + 33 judged by TA (RUBRIC.md) + up to 10 bonus
```

Mình đã dùng OpenAI Codex hỗ trợ cho việc viết code và tổng hợp số liệu. Mình có tra soát lại các số đo benchmark trong các file JSON kết quả và ghi vào báo cáo trong `OPTIMISE.md`. Ngoài ra, mình cũng đã nhờ AI gợi ý 10 hướng chỉnh sửa pipeline để cải thiện tốc độ trên GPU, và mình chỉ chọn 4 trong số các hướng chỉnh sửa mà bản thân mình cho là hợp lý và dễ thực hiện nhất.

## 7. Tài liệu tham khảo

Liệt kê nguồn code, dữ liệu và tài liệu ngoài repo đã sử dụng, kèm link và phần được tham khảo. Nếu không dùng nguồn ngoài, ghi rõ.

Không sử dụng nguồn ngoài.