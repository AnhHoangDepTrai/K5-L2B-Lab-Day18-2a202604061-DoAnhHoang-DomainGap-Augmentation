# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 202604061
Link fork GitHub: https://github.com/AnhHoangDepTrai/K5-L2B-Lab-Day18-2a202604061-DoAnhHoang-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, CPU

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Tập `test_real` có 111 box car và 33 box person; tập `real_train` có 165 box car và 13 box person. Lệnh `labels` cho biết ở tập test giữ nguyên 143 box, chỉnh 0, thêm 1, xóa 0; ở tập train giữ nguyên 173, chỉnh 2, thêm 3, xóa 2. Trong quá trình rà, tôi chủ yếu gặp nhãn thừa cho người đứng sát xe và vật quá nhỏ; ví dụ `r045.jpg` có cảnh giao thông có vật nhỏ khó xác định, còn `r028.jpg` có nhiều xe/person chồng nhau nên cần xem sát phần nhìn thấy để quyết định box.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.8

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 57.8 | 61.9 | 53.7 | 84.1 |
| synth_only | 37.0 | 46.0 | 28.1 | 99.8 |

Sau khi chạy baseline, synth-only đạt AP50 thật 37.0 và AP50 synthetic 99.8; real-only đạt 57.8 và 84.1. Vì 99.8 trừ 37.0 bằng 62.8 điểm, đây là domain gap của synth-only theo cột AP50 synthetic trừ AP50 thật. Trong `synth_only_misses.jpg`, ảnh `r028.jpg` có nhiều vật nhỏ và che khuất như xe ở xa cùng person gần xe; mô hình synthetic bỏ sót 15 box ở ảnh này. Ảnh mô phỏng có bố cục và ánh sáng mô phỏng thường hơn, trong khi ảnh thật có điều kiện lá cành, bóng nắng, độ che khuất và vật ở rìa khung khác nhau.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Lượt thu1 kiểm giả thuyết thêm synthetic có thể cải thiện dữ liệu thật; với 30 ảnh thật và 200 ảnh synthetic, AP50 thật đạt 60.8, cao hơn real-only 3.0 điểm. Tôi giữ cùng cấu hình nhưng giảm xuống 100 ảnh ở thu2 để so riêng số lượng; thu2 đạt 60.0, gần thu1 nên lượng synthetic không cho thấy giảm mạnh trong hai mức này. So với thu2, thu3 chỉ thêm `augment.fliplr: 0.5` và đạt 64.5, tăng 4.5 điểm; đây là tác động riêng của lật ngang đơn giản. Lượt thu4 giữ nguyên 100 synthetic và lật ngang, đồng thời thêm `mosaic: 0.5`; thu4 đạt 67.9, là kết quả cao nhất. Tôi kiểm `thu4_batch.jpg` để xác nhận box và vật thể vẫn nằm trong ảnh sau mosaic/fliplr; `thu4_misses.jpg` và các lát train cho thấy còn bỏ sót một số xe/person nhỏ hoặc bị che, đồng thời không xuất hiện box sai hệ thống rõ ràng.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

Kết quả compare đầy đủ:

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 57.8 | 61.9 | 53.7 | 52.1 | 76.5 | 84.1 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 37.0 | 46.0 | 28.1 | 29.2 | 89.4 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 60.8 | 67.1 | 54.6 | 52.8 | 80.9 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 60.0 | 65.5 | 54.4 | 56.2 | 73.6 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 64.5 | 69.1 | 60.0 | 56.9 | 80.4 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 67.9 | 66.7 | 69.1 | 55.6 | 80.8 | 99.7 |

Cấu hình đã chọn là `thu4`: 30 ảnh thật lặp một lần, 100 synthetic theo seed 0, `fliplr: 0.5`, `mosaic: 0.5`, 400 iterations, imgsz 480 và freeze 10. Thu4 vượt real-only 10.1 điểm AP50 (67.9 so với 57.8), đồng thời tăng AP50 person 15.4 điểm và giảm nhẹ AP50 car 4.8 điểm. Giới hạn quan trọng là cấu hình được chọn và so sánh trên cùng 24 ảnh test_real dùng cho rà nhãn, nên chưa phải đánh giá độc lập hoàn toàn; chênh lệch có thể bị ảnh hưởng bởi mẫu huấn luyện, seed và quy trình huấn luyện CPU.
