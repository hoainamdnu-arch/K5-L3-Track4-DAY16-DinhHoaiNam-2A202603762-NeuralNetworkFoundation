# Báo cáo Day 16 · Buổi 1 Track 4

**Mã số:** 2A202603762   **Seed (in từ set_student):** 826486877

## 0. Kết quả
Accuracy val của bản nộp **91,65%** (final, 40 epoch; macro-F1 90,23%) · Số lần chạy trong `runs.csv`: **45** · Sai số dự đoán tuyệt đối trung bình: **3,81 điểm phần trăm**. Dòng 25–45 chạy lại cấu hình đã biết kết quả; dòng 4, 9, 18 (final 10 epoch: đoán 91,2, ra 91,21) và 24 (final 40 epoch: đoán 91,65, ra 91,65) cũng vậy, nên sai số 3,59 của 24 dòng đầu không phản ánh hoàn toàn khả năng đoán trước thực nghiệm. Lệch nhất: B (đoán 55, ra 88,40) vì tôi đánh giá thấp tác động của chuẩn hoá lên tốc độ hội tụ.

## 1. Vì sao bản khởi điểm (thí nghiệm A) học kém?
- **Loss bước 0:** 3,77 ≈ ln 43 = 3,76, loại trừ lỗi lớn về số lớp đầu ra, hàm loss, logit khởi tạo (không chứng minh nhãn đúng hay lr phù hợp).
- **Overfit 16 ảnh, 200 bước:** loss 3,79 → 1,95; có chuẩn hoá 3,96 → 0,015, nên vòng huấn luyện có khả năng học.
- **Đầu vào (trung bình cột; std cột):** HOG 0,019–0,318; 0,047–0,205. Màu 0,267–0,390; 0,186–0,275.
- **A → B:** train/val 51,1/44,6 → 97,7/88,4%; val loss 2,191 → 0,440.

Việc chuẩn hóa giúp val accuracy tăng từ 44,60% lên 88,40% khi giữ nguyên các tham số khác. Kết quả cho thấy đầu vào chưa chuẩn hóa là một nguyên nhân quan trọng khiến A học kém với cấu hình hiện tại. Tuy nhiên, chưa thử điều chỉnh learning rate khi không chuẩn hóa nên chưa thể khẳng định đây là nguyên nhân duy nhất.

## 2. Bảng thí nghiệm (mỗi lần chỉ đổi một thứ)
“Vì sao”: số đo ⇒ giả thuyết, chưa kiểm chứng trực tiếp.

| Mã | Tham chiếu | Thay đổi | Đoán val (%) | Val (%) | Hiện tượng | Vì sao |
|---|---|---|---:|---:|---|---|
| A | Khởi điểm | | 65 | 44,60 | underfit | Loss còn giảm ⇒ đầu vào chưa chuẩn hoá, tối ưu chậm |
| B | A | chuẩn hoá | 55 | 88,40 | ổn | Val loss 2,191 → 0,440 ⇒ tối ưu nhanh hơn |
| C | B | momentum 0,9 | 89,5 | 90,65 | ổn | Val loss 0,440 → 0,297 ⇒ tích luỹ gradient, hội tụ nhanh |
| D | C | lr 1e-4 | 65 | 52,35 | underfit | Train 59,3% ⇒ cập nhật quá chậm trong 10 epoch |
| D | C | lr 1e-3 | 85 | 88,27 | ổn | Val loss 0,441 còn giảm ⇒ hội tụ chậm hơn C |
| D | C | lr 0,1 | 80 | 83,41 | thiếu ổn định (labkit: overfit) | Val loss 0,61 → 10,52. Learning rate lớn kết hợp momentum có thể khiến bước cập nhật vượt vùng tối ưu; train loss tăng từ epoch 3 và val accuracy dao động cho thấy quá trình tối ưu thiếu ổn định. |
| D | C | lr 0,5 | 5,4 | 2,33* | phân kỳ, gradient nổ | Gradient tới 3,3·10¹⁸ ⇒ bước cập nhật quá lớn |
| E | C | Adam | 88 | 88,79 | overfit | Val loss 2,14 → 8,94 ⇒ lr 0,01 có thể chưa hợp Adam |
| F | C | batch 1024 | 89 | 88,91 | ổn | −1,74 điểm ⇒ ít bước cập nhật mỗi epoch |
| F-lr | F | lr 0,05 | 91 | 90,62 | ổn | 88,91 → 90,62. Tăng learning rate giúp bù gần hết mức giảm accuracy do tăng batch size trong thí nghiệm này. |
| G | C | (512, 256) | 92 | 91,21 | ổn | +0,56 điểm ⇒ mạng lớn có khả năng biểu diễn tốt hơn |
| H | G | 40 epoch | 90 | 91,65 | ổn | Val loss 0,306 → 0,344 ⇒ nguy cơ quá khớp |
| M1 | C | 6×256 ReLU | 80 | 80,83 | overfit | Val loss 0,940 → 1,129 ⇒ có thể khó tối ưu; chưa chứng minh gradient biến mất |
| M2 | M1 | sigmoid | 5 | 5,43 | không học, gradient biến mất | Gradient đầu/cuối 5,4·10⁻⁵–7,2·10⁻⁵‡ ⇒ đạo hàm sigmoid ≤ 0,25 nhân qua nhiều lớp |
| M3 | M2† | 1×256 sigmoid | 91 | 91,50 | ổn | Tỉ số gradient 1,34 ⇒ ít lớp, ít suy giảm |
| I | C | dropout 0,2 | 91,5 | 91,42 | ổn | Val loss 0,297 → 0,281 ⇒ giảm nguy cơ quá khớp |
| J | C | weight decay 1e-4 | 91 | 90,67 | ổn | +0,02 điểm ⇒ chưa đủ khẳng định hiệu quả |
| K | C | cosine | 91,5 | 90,62 | ổn | −0,03 điểm ⇒ lr giảm dần, chưa cải thiện rõ |
| L | C | input_noise 0,05 | 91,5 | 90,59 | ổn | −0,06 điểm ⇒ chưa thấy lợi ích chống nhiễu |
| X | I | weight decay 1e-4 | 92 | 91,40 | ổn | −0,02 điểm ⇒ thêm điều chuẩn chưa hơn chỉ dropout |
| final | H | không đổi | 91,65 | 91,65 | ổn | Cùng cấu hình, seed ⇒ giống H |

\* Phân kỳ trong epoch 1; 2,33% do labkit gán (1/43). ‡ Tính từ gradient trung bình theo epoch trong `runs.csv`, không phải output `diagnose`. † M3 chưa ghi tham chiếu khi đoán; khác M2 ở `hidden`, khác C ở `hidden` và `activation`. M1–M3 cùng mã `M`; dòng M2 ghi nhầm lý do của M1. Trùng cấu hình: D lr 0,01 = C (đoán 91, ra 90,65); H 10 epoch = G (đoán 91,5, ra 91,21).

### 2b. Ba hình đã chọn để trình chiếu
1. **A, underfit:** train 51,1%, val 44,6%, loss còn giảm; đầu vào chưa chuẩn hoá là một nguyên nhân quan trọng; chuẩn hoá để sửa (B: 88,40%).
2. **D lr 0,5, phân kỳ:** loss tăng theo cấp số nhân rồi NaN sau khoảng 170 bước; lr lớn kết hợp momentum gây mất ổn định; đổi lr về 0,01.
3. **M2, gradient biến mất:** val 5,43%, gradient lớp đầu rất nhỏ so với lớp cuối‡; đạo hàm sigmoid nhỏ nhân qua 6 lớp; đổi sang ReLU (M1: 80,83%).

Giới hạn: hình so sánh vẽ từ `runs.csv`; D lr 0,5 không có đường theo epoch (hình theo bước ở ô D lr 0,5); M2 không có hình gradient theo bước.

## 3. Cấu hình cuối
MLP (512, 256), ReLU, SGD lr 0,01, momentum 0,9, batch 128, 40 epoch, chuẩn hoá theo train; không dropout, weight decay, scheduler, nhiễu.

- **Bằng chứng:** chuẩn hoá +43,80 điểm (B−A); momentum +2,25 (C−B); lr 0,01 đạt 90,65 so với 88,27 (1e-3) và 83,41 (0,1); (512, 256) +0,56 (G−C); 40 epoch +0,44 (H−G).
- **Batch 128:** giữ vì là cấu hình tham chiếu ổn định. F-lr (batch 1024, lr 0,05) đạt 90,62%, chỉ thấp hơn C 0,03 điểm, chưa đủ kết luận 128 tốt hơn 1024 khi lr được chỉnh phù hợp.
- **Chọn H:** val cao nhất đã thử, nhưng mức tăng so với G nhỏ và val loss tăng (0,306 ở epoch 7, cuối 0,344), nên chưa khẳng định tổng quát hoá tốt hơn trên dữ liệu mới.
- **3 tốt nhất:** H/final 91,65; M3 91,50; I 91,42. **3 tệ nhất:** D lr 0,5 2,33*; M2 5,43; A 44,60.
- **Lớp yếu nhất:** 37 (Go straight or left), precision 1,00, recall 0,33, F1 0,50; 20 ảnh nhầm sang Ahead only, có thể do hai biển giống nhau; chưa đủ bằng chứng quy cho ít dữ liệu hay ảnh xấu.

## 4. Điều tôi KHÔNG chắc
- **Nhiễu seed:** X chạy 3 seed cho 91,01–92,14% (chênh 1,14 điểm; chưa đo cho H). H−G 0,44, G−C 0,56, I−C 0,77 đều nhỏ hơn, thứ hạng có thể đổi; cần nhiều seed cho từng cấu hình.
- **Giới hạn val:** 3 870 ảnh chỉ gồm 129 khối 30 ảnh tương quan cao; lớp 37 chỉ một khối, chưa chắc đại diện biển khác; chọn cấu hình nhiều lần trên val có thể làm kết quả lạc quan.
- **Chưa thử:** dropout/weight decay trên (512, 256) 40 epoch; nhiều seed cho H; tanh; label smoothing; AdamW, RMSprop; Xavier, BatchNorm, skip connection.

## 5. Nếu có thêm 30 phút, tôi sẽ thử gì và dự đoán kết quả
Giảm lr của Adam 0,01 → 0,001, giữ nguyên tham số khác, so với E. **Dự đoán val (chưa chạy): 91%**, vì lr nhỏ hơn có thể giúp Adam cập nhật ổn định và tổng quát hoá tốt hơn; đây là giả thuyết cần kiểm chứng.
