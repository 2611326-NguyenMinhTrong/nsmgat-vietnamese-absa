# Tiêu chí đo lại đồ thị luật (vòng 2)

**Ngày viết:** 30/12/2026, trước khi đo bản đã sửa.

## Đo cái gì

Đồ thị luật đã sửa (`dt2_do_thi_luat`) so với bản không dùng đồ thị (`dt2_khong_do_thi`), macro-F1 trên **dev** (3.316
mẫu), 5 seed 42, 1337, 2024, 7, 123, tính riêng từng seed. Chạy lại cả hai bản trong cùng một phiên (`NHOM = "do_thu_2"`,
10 lần), cấu hình giống lần 1. Không dùng tập test và tập chẩn đoán. Chấm bằng `python scripts/cham_do_thu.py --vong 2`.

Mã đem đo là `data/cache/kaggle_cd2/cd2.zip` đóng gói ngày 30/12, SHA-256:
`eb7bb564ec93ab931dc86e3af84841f9b25d4d766919be1255f98bcdee236caa`

Bản sửa gồm, làm ngày 30/12 trước khi có số vòng 2:

1. Luật: phạm vi phủ định, câu hỏi, "điểm trừ", "song", chọn từ được bổ nghĩa; fit lại độ tin cậy cạnh phủ định.
2. Lớp đồ thị: tin gửi qua cạnh có thêm véc-tơ của loại cạnh; phần đồ thị nhân một hệ số học được, khởi tạo 0.

Sau mục này không sửa thêm luật hay lớp đồ thị rồi mới đo, trừ lỗi làm chương trình không chạy được.

## Cách quyết định (học viên chọn ngày 30/12, không sửa sau khi xem số)

| Kết quả | Kết luận |
|---|---|
| Đồ thị luật cao hơn ở **4 hoặc 5** trong 5 seed | Đạt: giữ đồ thị luật |
| Cao hơn ở 3 seed trở xuống (bằng nhau không tính là cao hơn) | Không đạt: làm thêm hướng 2 (đưa luật vào lúc huấn luyện) |

## Ghi kèm khi báo cáo

- Lần đo đầu (30/12: đồ thị luật kém ở cả 5 seed) vẫn được báo cáo.
- Chỉ sửa **một vòng**. Xem điểm vòng 2 rồi thì không sửa tiếp đồ thị luật để đo lại.
- Luật được sửa dựa trên lỗi thấy ở tập dev, nên điểm dev của vòng 2 có thể hơi lạc quan cho bản sửa. Kết luận cuối
  phải lấy trên test.
- Nếu thật ra không có khác biệt, khả năng được từ 4 seed trở lên chỉ do may rủi là khoảng 19 % (cả 5 seed: 3 %).
- Đồ thị luật đạt nhưng vẫn kém PhoBERT thì ghi rõ như vậy, không viết là "tốt hơn PhoBERT".
- PhoBERT không chạy lại ở vòng 2. Số so với PhoBERT lấy PhoBERT của lần 1, khác phiên, chỉ để tham khảo, không
  tham gia quyết định.
