# Tiêu chí của phép đo mức tối đa

**Ngày viết:** 31/12/2026, trước khi chạy. Học viên đã duyệt số bản, seed, ngưỡng và cách tự dừng sớm cùng ngày. Sau khi commit thì không sửa.

Phép đo này được nghĩ ra **sau khi đã xem** bốn lần đo trước và đã xem các mẫu đoán sai trên dev. Kết luận của bốn lần đo đó giữ nguyên.

## Đo để làm gì

Hiện nay chương trình tìm "chỗ nói về khía cạnh" bằng từ khoá. Trên 6.000 mẫu train, chỉ khoảng 38 % số từ được nối nằm đúng trong đoạn do
người đánh dấu.

Trước khi bỏ công làm phần tìm đoạn tốt hơn, cần biết: nếu tìm đoạn **đúng như người** thì điểm tăng được bao nhiêu. Nếu tìm đúng như người mà
điểm vẫn không tăng thì không cần làm phần đó.

Hai câu hỏi:

1. Biết đúng đoạn nói về khía cạnh có giúp mô hình không?
2. Khi đã nối đúng đoạn, các cạnh luật (phủ định, chuyển ý, mức độ) có giúp thêm không?

## Bốn bản được so

| Bản | Đồ thị | Có biết đoạn thật không | Dùng để |
|---|---|---|---|
| `mt_goc` | Không có | Không | Làm mốc |
| `mt_doan_chu` | Không có | Có: chữ của đoạn được viết thêm vào sau tên khía cạnh ở đầu vào PhoBERT | Trả lời câu 1 |
| `mt_doan_noi` | Chỉ đánh dấu các từ trong đoạn thật, không có cạnh luật | Có | Làm mốc cho câu 2 |
| `mt_doan_luat` | Như `mt_doan_noi`, thêm các cạnh luật | Có | Trả lời câu 2 |

`mt_doan_noi` và `mt_doan_luat` có cùng số tham số, chỉ khác nhau ở các cạnh luật. Luật và lớp đồ thị giữ như vòng 2.

## Dữ liệu

- Đoạn thật lấy từ UIT-ViSD4SA, là tập gán nhãn đoạn trên cùng các bình luận của UIT-ViSFD. **Chỉ dùng vị trí đoạn. Nhãn cảm xúc của đoạn bị bỏ.**
- Cả bốn bản chỉ học và chấm trên các mẫu có đoạn phủ ít nhất một từ: train 20.458 trong 23.872 mẫu, dev 2.871 trong 3.316 mẫu
  (852 tiêu cực, 222 trung tính, 1.797 tích cực). Tạo bằng `scripts/tao_doan_that.py`.
- Phải bỏ các mẫu không có đoạn vì chúng làm lộ nhãn: ở train, 35 % mẫu không có đoạn là trung tính, còn ở mẫu có đoạn chỉ 9 %. Nếu giữ lại, mô
  hình chỉ cần thấy "không có đoạn" là đoán được trung tính.
- 123 mẫu train và 13 mẫu dev có đoạn nhưng vị trí từ không khớp giữa hai tập cũng bị bỏ ở cả bốn bản.
- Độ dài tối đa của đầu vào là 192 ở cả bốn bản, thay vì 128. Với 128, thêm chữ của đoạn sẽ làm 3,2 % mẫu dev bị cắt bớt bình luận, so với 1,0 % khi
  không thêm.
- Không dùng tập test và tập chẩn đoán. Đoạn thật của các bình luận nằm trong tập test bị loại ngay khi đọc file.
- Bình luận được đánh dấu nhiều lần trong UIT-ViSD4SA (19 bình luận) thì gộp các đoạn lại.

## Cách chạy

| | |
|---|---|
| Seed | 42, 1337, 2024, 7, 123 |
| Số epoch | tối đa 6 thay vì 8, dừng sớm như cũ. Trên 25 lần chạy cũ, dừng ở epoch 6 thì điểm dev thấp hơn trung bình 0,12 |
| Số lần chạy | 4 bản × 5 seed = tối đa 20 lần, một phiên Kaggle T4 x2 (`NHOM = "muc_toi_da"`) |
| Để chạy nhanh hơn | mỗi mẫu chỉ tách từ cho PhoBERT một lần; mỗi batch gom các câu dài gần bằng nhau. Áp dụng giống nhau cho cả bốn bản |
| Chấm bằng | macro-F1 trên 2.871 mẫu dev có đoạn, `python scripts/cham_muc_toi_da.py` |
| Gói đem chạy | `data/cache/kaggle_cd2/cd2.zip`, đóng gói ngày 31/12, SHA-256: `e5db30a1860ddc95feebb584c412ce838acce90addf6e636040a5de8c15dd598` |

Hết giờ giữa chừng thì chạy nốt bằng đúng gói này và ghi rõ là hai phiên.

**Tự dừng sớm.** Mỗi phép so sánh cần hơn ở ít nhất 4/5 seed. Khi đã có 2 seed không hơn thì chắc chắn không đạt, nên chương trình bỏ các lần chạy còn lại
của phép so sánh đó. `mt_goc` chỉ bị bỏ khi cả hai phép so sánh đều đã chắc chắn không đạt. Cách này không làm đổi kết luận đạt hay không đạt. Khi báo cáo
phải ghi phép so sánh đó dừng sau mấy seed; trung bình lúc dừng sớm thường thấp hơn trung bình thật, nên không dùng để nói về độ lớn của tác động.

## Thế nào là "có giúp" (học viên chốt ngày 31/12, không sửa sau khi xem số)

| Câu hỏi | So sánh | Đạt khi có **cả hai** |
|---|---|---|
| 1. Biết đúng đoạn | `mt_doan_chu` trừ `mt_goc` | cao hơn ở ít nhất 4/5 seed **và** trung bình ít nhất **1,0** điểm |
| 2. Cạnh luật | `mt_doan_luat` trừ `mt_doan_noi` | cao hơn ở ít nhất 4/5 seed **và** trung bình ít nhất **0,5** điểm |

Bằng nhau không tính là cao hơn. Không làm tròn lên.

- Câu 1 đòi 1,0 điểm vì đây là mức tối đa, dùng đoạn do người đánh dấu. Khi làm thật, máy phải tự tìm đoạn và sẽ tìm sai một phần, nên phần tăng còn
  lại sẽ nhỏ hơn. Mức này với tới được: nếu sửa hết các lỗi lẫn sang khía cạnh khác (chỉ tính mẫu hai tập cùng nhãn) thì điểm tăng 4,2; sửa một
  phần tư thì tăng 1,0.
- Câu 2 dùng lại mức 0,5 của hai phép thử thêm.

## Làm gì sau khi có kết quả (chốt trước)

| Câu 1 | Câu 2 | Việc làm tiếp |
|---|---|---|
| Đạt | Đạt | Làm phần tự tìm đoạn, giữ đồ thị luật |
| Đạt | Không đạt | Làm phần tự tìm đoạn và đưa đoạn vào PhoBERT dưới dạng chữ; bỏ đồ thị luật |
| Không đạt | Đạt | Chỉ giữ đồ thị luật nếu `mt_doan_luat` cũng hơn `mt_goc` ở ít nhất 4/5 seed và ít nhất 1,0 điểm; nếu không thì bỏ |
| Không đạt | Không đạt | Bỏ cả hai, báo cáo kết quả âm và phần phân tích nguyên nhân |

Đây là lần đo cuối cùng về đồ thị luật trên dev (học viên chốt). Không sửa luật hay ngưỡng rồi đo lại lần nữa.

## Ghi kèm khi báo cáo

- Điểm của ba bản có đoạn thật **không phải là điểm của mô hình**, vì lúc dùng thật không có người đánh dấu đoạn. Chỉ được gọi là "mức tối đa".
- Không so các điểm này với điểm của những lần đo trước, vì tập mẫu chấm khác nhau.
- Mức tối đa có thể lạc quan. Hai tập dùng chung bình luận, và người đánh dấu đoạn đã biết cảm xúc của đoạn. Riêng số đoạn và độ dài đoạn cũng lộ
  nhãn một ít: chỉ dùng hai thông tin này và độ dài bình luận, một mô hình đơn giản đạt macro-F1 41, so với 32 khi chỉ dùng độ dài bình luận.
- Theo mô phỏng (5 seed, độ lệch giữa các seed từ 0,47 đến 0,8 điểm), với câu 1: nếu lợi ích thật bằng 0 thì khả năng đạt nhờ may dưới 1 %; lợi ích thật 1,0 điểm thì đạt khoảng 50 %; 1,5 điểm thì trên
  90 %. Với câu 2: lợi ích thật bằng 0 thì đạt nhờ may từ 1 đến 7 %; 0,5 điểm thì đạt dưới 50 %; 1,0 điểm thì từ 87 đến 99 %.
- Vì vậy "không đạt" không có nghĩa là lợi ích bằng 0, mà là chưa đủ lớn để làm tiếp.
- Báo cáo đủ năm lần đo: vòng 1, vòng 2, ít dữ liệu, seed mới và lần này.
- In kèm để tham khảo, không dùng để xét đạt: `mt_doan_noi` trừ `mt_goc`, `mt_doan_luat` trừ `mt_goc`, khoảng tin cậy 95 %, và F1 của nhãn trung tính ở từng bản.
