# Tiêu chí của phép đo đặt sự định hướng ở đầu vào PhoBERT

**Ngày viết:** 31/12/2026, trước khi chạy. Sau khi commit thì không sửa.

Phép đo này được nghĩ ra **sau khi đã xem** năm lần đo trước. Kết luận của năm lần đo đó giữ nguyên.

## Đo để làm gì

Luật không tự đưa ra cảm xúc, mà định hướng thông tin nào được chuyển tới khía cạnh đang hỏi. Ở các lần đo trước, sự định hướng này nằm trong lớp đồ
thị **sau** PhoBERT, và chưa lần nào cho thấy lợi ích rõ. Phép đo mức tối đa cho thấy đưa đoạn thật vào **trước** PhoBERT, dưới dạng chữ, thì điểm tăng 1,03,
nhưng đó là đoạn do người đánh dấu.

Câu hỏi lần này: đặt sự định hướng ở đầu vào, bằng cách **làm được khi dùng thật**, thì có hơn PhoBERT không thêm gì không?

## Ba bản được so

| Bản | Phần viết thêm vào sau tên khía cạnh ở đầu vào PhoBERT |
|---|---|
| `dv_goc` | Không thêm gì. Dùng làm mốc |
| `dv_luat` | Các từ do **luật** chọn: vế câu có từ khoá của khía cạnh, cộng các từ phủ định, chuyển ý, mức độ có cạnh luật nối vào vế đó |
| `dv_tim` | Các từ do **máy tự tìm**: một mô hình PhoBERT riêng học tìm đoạn nói về khía cạnh |

Cả ba bản không có lớp đồ thị phía sau PhoBERT, và có cùng số tham số. Mẫu nào không chọn được từ nào thì đầu vào giống hệt `dv_goc`.

Ví dụ, khi hỏi về pin: bình luận "Máy đẹp, pin trâu, sạc hơi lâu", phần thêm vào là "pin : pin trâu sạc hơi lâu".

## Cách máy học tìm đoạn (`scripts/tim_doan.py`)

- Học bằng vị trí đoạn của UIT-ViSD4SA trên các bình luận train. Không dùng nhãn cảm xúc của đoạn.
- Đoạn của các bình luận nằm trong tập test bị loại ngay khi đọc file.
- Bình luận train được chia năm phần. Mỗi phần được tìm đoạn bởi một mô hình chưa từng học phần đó. Nếu không làm vậy, đoạn ở train sẽ đúng hơn hẳn ở dev.
- Đoạn của dev do mô hình học trên cả tập train tìm. Đoạn thật của dev chỉ dùng để báo cáo độ đúng, không dùng để chọn gì.
- Cấu hình chốt trước: 5 epoch, ngưỡng 0,5, seed 42. Năm seed của mô hình cảm xúc dùng chung một bộ đoạn.

## Cách chạy

| | |
|---|---|
| Dữ liệu | cả tập train (23.872 mẫu), chấm macro-F1 trên cả tập **dev** (3.316 mẫu). Không dùng tập test và tập chẩn đoán |
| Seed | 42, 1337, 2024, 7, 123 |
| Số lần chạy | 6 lần dạy máy tìm đoạn, rồi 3 bản × 5 seed = tối đa 15 lần. Một phiên Kaggle T4 x2 (`NHOM = "dau_vao"`) |
| Huấn luyện | như phép đo mức tối đa: tối đa 6 epoch, dừng sớm như cũ, độ dài 192, batch gom câu dài gần bằng nhau |
| Chấm bằng | `python scripts/cham_dau_vao.py` |
| Gói đem chạy | `data/cache/kaggle_cd2/cd2.zip`, đóng gói ngày 31/12, SHA-256: `3105e64597b3598f1dfa7986955c97eb18e120f2801f54009294e87ffc67d614` |

Hết giờ giữa chừng thì chạy nốt bằng đúng gói này và đúng các đoạn đã tìm ở phiên trước, và ghi rõ là hai phiên.

**Tự dừng sớm.** Khi một phép so sánh đã có 2 seed không hơn thì chắc chắn không đạt, nên chương trình bỏ các lần chạy còn lại của bản đó. `dv_goc` chỉ bị bỏ khi cả
hai phép so sánh đều đã chắc chắn không đạt. Khi báo cáo phải ghi dừng sau mấy seed.

## Thế nào là "đạt" (không sửa sau khi xem số)

Có hai phép so sánh: `dv_luat` trừ `dv_goc`, và `dv_tim` trừ `dv_goc`. Mỗi phép đạt khi có **cả hai**:

1. cao hơn ở ít nhất **4 trong 5 seed** (bằng nhau không tính là cao hơn);
2. trung bình 5 seed cao hơn ít nhất **0,5 điểm** macro-F1. Không làm tròn lên.

Đây là ngưỡng của hai phép thử thêm ngày 30/12.

## Làm gì sau khi có kết quả (chốt trước)

| Kết quả | Việc làm tiếp |
|---|---|
| Có bản đạt | Dùng bản đạt có trung bình cao hơn. Trước khi viết là "nhờ đúng đoạn", phải chạy thêm đối chứng thêm các từ ngẫu nhiên cùng số lượng. Sau đó chấm test một lần, với tiêu chí viết riêng |
| Không bản nào đạt | Giữ PhoBERT không thêm gì, báo cáo kết quả âm. Không thử thêm cách định hướng khác trên dev |

- Bản nào thấp hơn `dv_goc` thì không được viết là có ích, dù hơn một bản khác.
- `dv_luat` đạt thì được viết là luật có ích **khi đặt ở đầu vào**, không được viết là lớp đồ thị có ích.

## Ghi kèm khi báo cáo

- Báo cáo đủ sáu lần đo trên dev: vòng 1, vòng 2, ít dữ liệu, seed mới, mức tối đa và lần này.
- Độ đúng của các từ được chọn so với đoạn thật trên dev. Với luật đã đo trước khi chạy: precision 0,50, recall 0,69, và 25 % mẫu không chọn được từ nào.
- Theo mô phỏng, với mỗi phép so sánh: lợi ích thật bằng 0 thì đạt nhờ may từ 1 đến 7 %; lợi ích thật 0,5 điểm thì đạt dưới 50 %; 1,0 điểm thì từ 87 đến 99 %. Có hai
  phép so sánh nên khả năng ít nhất một phép đạt nhờ may cao hơn, tối đa khoảng 13 %.
- "Không đạt" không có nghĩa là lợi ích bằng 0.
- Dev đã được xem nhiều lần nên điểm dev có thể hơi lạc quan. Kết luận cuối phải lấy trên test.
- In kèm để tham khảo, không dùng để xét đạt: `dv_tim` trừ `dv_luat`, khoảng tin cậy 95 %, và F1 của nhãn trung tính ở từng bản.
