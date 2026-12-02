# Các optimization đã thực hiện

## Bảng tóm tắt

| Chỉ số                |    Baseline | `infer-b64` |    `train-amp` | `infer-amp`        | `infer-amp-worker2` |
|-----------------------|------------:|------------:|---------------:|--------------------|---------------------|
| Train throughput      |   738 ảnh/s |   826 ảnh/s |   767,68 ảnh/s | **809,59 ảnh/s**   | 792,22 ảnh/s        |
| Train epoch           |      13,5 s |      12,1 s |        13,03 s | **12.4s**          | 12.6s               |
| Inference throughput  | 1.562 ảnh/s | 2.533 ảnh/s | 1.902,43 ảnh/s | **2.556,14 ảnh/s** | 2.662,00 ảnh/s      |
| Inference p95 / batch |    12,55 ms |     6,20 ms |        7,95 ms | **5,86 ms**        | 16,69 ms            |
| Prediction agreement  |        100% |        100% |           100% | **99,95%**         | 99,90%              |


## infer-b64

- **Nút thắt:** Baseline xử lý 1.562 ảnh/s với batch 16 và p95 12,55 ms/batch. Benchmark chuyển dữ liệu và đồng bộ CUDA ở mỗi batch.
- **Thay đổi:** Chỉ số `INFER_BATCH` được tăng từ 16 lên **64**. Mục đích nhằm kiểm tra việc gom nhiều ảnh hơn vào mỗi batch có giúp giảm thời gian xử lý hay không.
- **Số trước/sau:** Throughput tăng từ 1.562 lên 2.533 ảnh/s (1,62×). p50 gần như giữ nguyên (5,37 → 5,43 ms/batch), p95 giảm từ 12,55 xuống 6,20 ms/batch, và agreement giữ ở 100%. Cold start hiển thị 0,4 → 0,3 s theo log đã làm tròn.
- **Vì sao có ích:** Mỗi batch chứa gấp bốn lần số ảnh trong khi p50 chỉ tăng 0,06 ms. Kết quả cho thấy batch 64 xử lý nhiều ảnh hơn mỗi giây trong lượt đo này.

## train-amp

- **Nút thắt:** Profile baseline ghi 22,2 ms/step cho move + compute và 1,4 ms/step cho chờ dữ liệu. Convolution backward chiếm phần đáng kể trong bảng CUDA.
- **Thay đổi:** Thêm FP16 autocast và GradScaler vào train_one_epoch() nhằm giảm thời gian train dữ liệu, giữ batch train 16 và batch inference 64 như tag infer-b64.
- **Số trước/sau:** Train giảm từ 826 xuống 768 ảnh/s, epoch tăng từ 12,1 lên 13,0 s. Inference giảm từ 2.533 xuống 1.902 ảnh/s, p95 tăng từ 6,20 lên 7,95 ms/batch, và agreement giữ ở 100%.
- **Vì sao không có ích:** Trong lần đo này, AMP không rút ngắn được epoch. Chi phí chuyển kiểu và kiểm tra gradient của GradScaler có thể bù mất phần thời gian tính toán tiết kiệm được, nhưng benchmark chưa đo riêng các chi phí đó. Vì thay đổi nằm trong vòng train, mình ghi nhận mức giảm inference như chênh lệch giữa hai lượt đo.

## infer-amp

- **Nút thắt:** Ở infer-b64, forward mất 5,43 ms/batch ở p50 và 6,20 ms/batch ở p95.
- **Thay đổi:** Bật FP16 autocast trong infer_step() trên CUDA, giữ batch inference 64 (`infer-b64`) và vòng train FP32 (rollback từ cấu hình `train-amp`). Kiểm tra thời gian forward có giảm xuống hay không.
- **Số trước/sau:** Throughput tăng từ 2.533 lên 2.556 ảnh/s, p50 giảm từ 5,43 xuống 3,80 ms, p95 giảm từ 6,20 xuống 5,86 ms. Agreement đạt 99,95%.
- **Vì sao có ích:** Cải thiện thấy rõ nhất ở p50 của forward. Throughput toàn lượt chỉ nhích nhẹ vì phép đo này còn tính cả lấy batch, chuyển dữ liệu và thu dự đoán.

## infer-amp-worker2

- **Nút thắt:** Throughput inference tính cả thời gian lấy batch, nên chuẩn bị dữ liệu song song trên Colab 2 vCPU để rút ngắn toàn lượt inference.
- **Thay đổi:** Tăng `NUM_WORKERS` từ 0 lên 2 cho cả hai loader, giữ cấu hình trong `infer-amp`
- **Số trước/sau:** Inference tăng từ 2.556 lên 2.662 ảnh/s, nhưng p95 tăng từ 5,86 lên 16,69 ms/batch, cold start tăng từ 0,307 lên 0,410 s, và train giảm từ 810 xuống 792 ảnh/s.
- **Vì sao không có ích:** Trên cùng 2.000 ảnh, thời gian toàn lượt giảm từ 782 xuống 751 ms, trong khi tổng thời gian đo quanh infer_step() tăng từ 143 lên 318 ms. Phần thời gian còn lại giảm đủ để throughput tăng nhẹ, nhưng benchmark chưa xác định được khâu nào gây p95 cao hơn. `infer-amp` với `NUM_WORKERS = 0` được chọn vì giữ được p95 và cold start thấp hơn.

