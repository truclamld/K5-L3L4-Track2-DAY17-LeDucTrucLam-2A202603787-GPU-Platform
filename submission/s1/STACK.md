## Chuỗi Stack GPU

Kết quả lấy từ file `results/env.json`

```
NVIDIA Tesla T4 · Turing · 15360 MiB VRAM · compute capability 7.5 (sm_75)
  → NVIDIA driver 580.82.07
    → CUDA 13.0 · cuDNN 9.28.0
      → PyTorch 2.14.1+cu130
```

## Trả lời câu hỏi

- Một wheel PyTorch build cho CUDA mới hơn mức driver hỗ trợ sẽ báo lỗi gì, và lỗi đó nằm ở tầng nào?

Khi chạy PyTorch build cho mức CUDA mới hơn ở driver cũ, máy sẽ báo là driver hiện tại không được hỗ trợ bởi phiên bản PyTorch đang được cài và liệt kê các phiên bản tương thích. Lỗi nằm ở tầng CUDA và cuDNN.


- Một image chỉ build cho sm_90 chạy trên GPU của bạn sẽ ra sao?

Image có thể khởi động và thấy GPU, nhưng khi gọi kernel chỉ có mã máy sm_90 dành cho Hopper, CUDA có thể báo "no kernel image is available for execution on the device". T4 dùng kiến trúc sm_75, nên cần mã máy tương thích với sm_75 hoặc PTX mà driver có thể biên dịch cho T4. Lỗi nằm ở tầng tương thích giữa mã kernel đã build và kiến trúc GPU