# Các optimization đã thực hiện

## infer-b64

- Nút thắt: Benchmark xử lý 2000 ảnh qua 125 batch, mỗi batch chạy qua 1 vòng inference để lấy dữ liệu, chuyển tensor và đồng bộ CUDA.
- Thay đổi: Chỉ số `INFER_BATCH` được tăng từ 16 lên **64**. Mục đích nhằm kiểm tra việc gom nhiều ảnh hơn vào mỗi batch có giúp giảm thời gian xử lý hay không.
- Số trước/sau: Throughput inference giảm từ 1.845,27 xuống 1.414,78 ảnh/s (0,77× baseline). p95 tăng từ 3,97 lên 19,52 ms/batch và cold start tăng từ 0,188 lên 0,230 s. Prediction agreement đạt 100% ở cả hai lượt.
- Vì sao không giúp ích: Trên cùng 2000 ảnh, tổng thời gian đo trong infer_step giảm từ khoảng 436 xuống 236 ms, nhưng thời gian ngoài đoạn đo đó tăng từ khoảng 648 lên 1178 ms. Phần tăng này lớn hơn phần tiết kiệm, nên toàn lượt inference chậm hơn. 

