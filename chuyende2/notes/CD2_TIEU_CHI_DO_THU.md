# CĐ2: TIÊU CHÍ CỦA PHÉP ĐO THỬ ĐỒ THỊ LUẬT

**Ngày viết:** 29/12/2026, trước khi chạy. Không sửa mục 3 sau khi đã có kết quả.

## 2. Đo cái gì

Bốn bản, mỗi bản 5 seed (42, 1337, 2024, 7, 123), tổng cộng 20 lần chạy. Muốn đổi bản nào hay seed nào thì học viên đổi trước bước 3.

| Tên | Là gì |
|---|---|
| `dt_phobert` | PhoBERT, mốc so sánh |
| `dt_do_thi_luat` | NS-MGAT chỉ giữ đồ thị luật. **Bản cần đo** |
| `dt_khong_do_thi` | Cùng mô hình, bỏ hết đồ thị |
| `dt_luat_kc` | PhoBERT nhận luật theo khía cạnh ở đầu vào, không có đồ thị |

**Chỉ chấm trên tập dev (3.316 mẫu), không dùng tập test và tập chẩn đoán.** Kết quả này dùng để chọn thiết kế; nếu chọn thiết kế bằng tập test rồi lại báo cáo trên chính tập test thì kết quả cuối không còn giá trị.

## 3. Cách quyết định (chốt trước khi chạy, không sửa sau khi xem số)

Phép quyết định: macro-F1 của `dt_do_thi_luat` trừ `dt_khong_do_thi`, tính riêng từng seed.

| Kết quả | Kết luận | Việc tiếp theo |
|---|---|---|
| Dương ở cả 5 seed | Đồ thị luật có dấu hiệu có ích | Giữ làm trọng tâm, thêm phép thử nối cạnh ngẫu nhiên |
| Lúc dương lúc âm | Chưa kết luận được | Đặt trọng tâm luận văn vào phần đánh giá; NS-MGAT là phương pháp được kiểm chứng |
| Âm ở cả 5 seed | Đồ thị luật làm kết quả kém đi | Bỏ đồ thị luật. Nếu `dt_luat_kc` hơn `dt_phobert` ở cả 5 seed thì chuyển sang bản đó |

Đọc kèm:

- **Đồ thị luật hơn bản bỏ đồ thị nhưng vẫn kém PhoBERT:** luật có ích, còn cách đọc ra hoặc hai đầu ra làm giảm kết quả. Khi đó phải sửa hai phần này trước khi chạy chính.
- **Không trừ thẳng `dt_do_thi_luat` cho `dt_luat_kc`.** Hai bản khác nhau cả ở cách đọc ra và số đầu ra, mà riêng việc đổi cách đọc ra ở CĐ1 đã làm giảm 0,63 điểm. Phải so mức tăng của mỗi bản so với đối chứng của chính nó; script chấm đã làm vậy.
- **Phép quyết định đo toàn bộ phần luật**, gồm đồ thị luật và điểm thưởng cho mệnh đề của khía cạnh, vì bản bỏ đồ thị mất cả hai.
- **Nếu thật ra không có khác biệt**, vẫn có khoảng 3 % khả năng cả 5 seed cùng dương do may rủi. Ngược lại, 5 seed dễ bỏ sót mức tăng nhỏ. Đây là phép đo để chọn hướng, không phải kết quả để báo cáo.
