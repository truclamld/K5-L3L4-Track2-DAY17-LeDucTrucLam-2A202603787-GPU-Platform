# Các optimization đã thực hiện

## infer-b64

- Nút thắt: Baseline xử lý 1.562 ảnh/s với batch 16 và p95 12,55 ms/batch. Benchmark chuyển dữ liệu và đồng bộ CUDA ở mỗi batch.
- Thay đổi: Chỉ số `INFER_BATCH` được tăng từ 16 lên **64**. Mục đích nhằm kiểm tra việc gom nhiều ảnh hơn vào mỗi batch có giúp giảm thời gian xử lý hay không.
- Số trước/sau: Throughput tăng từ 1.562 lên 2.533 ảnh/s (1,62×). p50 gần như giữ nguyên (5,37 → 5,43 ms/batch), p95 giảm từ 12,55 xuống 6,20 ms/batch, và agreement giữ ở 100%. Cold start hiển thị 0,4 → 0,3 s theo log đã làm tròn.
- Vì sao có ích: Mỗi batch chứa gấp bốn lần số ảnh trong khi p50 chỉ tăng 0,06 ms. Kết quả cho thấy batch 64 xử lý nhiều ảnh hơn mỗi giây trong lượt đo này. Benchmark chưa tách riêng các khâu để xác định phần đóng góp của việc giảm số lần đồng bộ.

