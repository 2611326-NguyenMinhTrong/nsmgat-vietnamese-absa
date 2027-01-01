# Tiêu chí của phép đo đặt graph giữa PhoBERT, cho nhóm vừa khen vừa chê

**Ngày viết:** 01/01/2027, trước khi chạy. Sau khi commit thì không sửa.

Phép đo này được nghĩ ra **sau khi đã xem** sáu lần đo trước trên dev. Kết luận của sáu lần đo đó giữ nguyên.

## Đo để làm gì

Nhóm **vừa khen vừa chê** là các mẫu mà người viết khen một điểm và chê một điểm của cùng một aspect, ví dụ "vân tay nhạy, bắt wifi kém". Trên dev, đây là nhóm PhoBERT yếu nhất: 52 mẫu, đúng 63,3 %, trong khi
câu đơn giản đúng 94,5 %.

Câu hỏi: nối các vế nói về cùng một aspect bằng graph, và đặt graph **ở giữa** PhoBERT, có giúp nhóm này không?

## Đã kiểm trước khi chạy (trên train, không huấn luyện PhoBERT)

| Điều cần có | Kết quả |
|---|---|
| Luật nối được cả vế khen lẫn vế chê | 243/410 mẫu (59 %) |
| Từ điển VietSentiWordNet biết một đoạn là khen hay chê | 34 % số đoạn |
| Từ điển SenticNet biết một đoạn là khen hay chê | 23 % số đoạn |
| Biết sẵn từng đoạn là khen hay chê thì đoán đúng nhãn | khoảng 55 % (hai mô hình đơn giản, 10 phần) |

Hai dòng giữa là lý do không đặt graph trước PhoBERT: lúc đó graph chưa biết vế nào khen, vế nào chê. Dòng cuối cho thấy nhãn của nhóm này không theo quy luật rõ, nên không kỳ vọng tăng nhiều.

## Hai bản được so

| Bản | Mô hình |
|---|---|
| `kc_goc` | PhoBERT không có graph. Dùng làm mốc |
| `kc_giua` | Lớp 1 đến 8 của PhoBERT đọc câu, graph nối các vế, rồi lớp 9 đến 12 đọc tiếp |

Graph của `kc_giua` gồm:

1. Cạnh nối các từ trong cùng một vế nói về aspect đang xét.
2. Cạnh nối các từ ở hai vế khác nhau cùng nói về aspect đó.
3. Các cạnh luật như cũ (negation, contrast, từ chỉ mức độ, đánh dấu từ thuộc aspect).
4. Không thấy từ khoá của aspect thì không có cạnh nào (khoảng 24 % số mẫu). PhoBERT đọc mẫu đó như khi không có graph.

Phần graph nhân với `graph_scale` bắt đầu từ 0, nên lúc đầu PhoBERT ở hai bản cho ra kết quả giống nhau. Cả hai bản không dùng `relevance_bonus`. Con số 8 lớp chọn trước, không dò.

## Cách chạy

| | |
|---|---|
| Dữ liệu | Chỉ tập train (23.872 mẫu), chia 5 phần theo bình luận, bình luận trùng chữ ở cùng phần. Mỗi phần được đoán bởi mô hình chưa học phần đó. Không dùng dev, test và tập chẩn đoán |
| Nhóm được chấm | 410 mẫu vừa khen vừa chê, xác định bằng nhãn từng đoạn của UIT-ViSD4SA. Mô hình không được thấy nhãn này, và danh sách không nằm trong gói đem chạy |
| Seed | 42, 1337, 2024 |
| Số lần chạy | 2 bản × 5 phần × 3 seed = 30 lần, trên Kaggle T4 x2 (`NHOM = "khen_che"`) |
| Huấn luyện | Cố định 5 epoch, lấy epoch cuối. Không dừng sớm, không chọn epoch theo điểm. Độ dài 192, các tham số khác như lần đo trước |
| Chấm bằng | `python scripts/cham_khen_che.py` |
| Gói đem chạy | `data/cache/kaggle_cd2/cd2.zip`, đóng gói ngày 01/01/2027, SHA-256: `a2f713981b7fe41de4ae5e4af3af313451cbda93bcf4deb871aa904726e2c636` |

Hết giờ giữa chừng thì chạy nốt bằng đúng gói này, và ghi rõ là hai phiên. Thiếu lần chạy nào thì không chấm.

## Thế nào là "đạt" (không sửa sau khi xem số)

`kc_giua` đạt khi có **đủ ba điều** so với `kc_goc`:

1. tỉ lệ đúng trên 410 mẫu, trung bình 3 seed, cao hơn ít nhất **3 điểm %**. Không làm tròn lên;
2. khoảng tin cậy 95 % của chênh lệch đó (bootstrap theo bình luận) nằm hoàn toàn trên 0;
3. macro-F1 trên cả 23.872 mẫu không thấp hơn quá **0,3 điểm**.

Vì sao là 3 điểm %: trên dev, hai seed của cùng một bản khác nhau đúng sai ở 16 % số mẫu nhóm này. Ước từ con số đó, hai bản giống hệt nhau trên 410 mẫu vẫn có thể lệch khoảng 2,3 điểm % khi lấy trung bình 3 seed.

## Làm gì sau khi có kết quả (chốt trước)

| Kết quả | Việc làm tiếp |
|---|---|
| Đạt | Chạy thêm bản đối chứng nối cạnh ngẫu nhiên, cùng số cạnh. Hơn cả bản đó thì mới được viết là nhờ graph. Sau đó chấm test một lần, với tiêu chí viết riêng |
| Không đạt | Dừng thử graph ở CĐ2. Báo cáo PhoBERT yếu ở nhóm này và graph chưa sửa được |

- Đạt thì chỉ được viết là có ích **cho nhóm vừa khen vừa chê**, không được viết là tăng điểm chung.
- Nhóm này chiếm khoảng 2 % số mẫu. Đúng 80 % thay vì 63 % thì macro-F1 chung trên dev cũng chỉ tăng khoảng 0,46 điểm.

## Ghi kèm khi báo cáo

- Đủ sáu lần đo trước trên dev và lần này.
- Tiêu chí `CD2_TIEU_CHI_DAU_VAO.md` ghi "Không thử thêm cách định hướng khác trên dev". Lần này không dùng dev, và việc thử tiếp do học viên quyết ngày 01/01/2027.
- Từ khoá aspect và confidence của cạnh negation đã được lấy từ cả tập train, không dùng nhãn cảm xúc. Vì vậy bản có graph có thể được lợi nhẹ khi chấm chéo trên train.
- Cách nối vế và nhóm được chấm đều đã được xem trên chính 410 mẫu này (bảng kiểm ở trên), nhưng không sửa luật hay từ khoá theo đó.
- Độ lớn của phần graph thêm vào so với vectơ từ, và tỉ lệ mẫu hai bản đoán khác nhau. Hai số này cho biết graph có thật sự được dùng không.
- Cả hai bản dùng cách ghép mảnh chữ về từ đã sửa (`dem_manh`). Ở các lần đo trước, biểu tượng cảm xúc làm lệch vị trí từ ở khoảng 2,3 % số mẫu, nên không so trực tiếp điểm lần này với điểm các lần trước.
- "Không đạt" không có nghĩa là lợi ích bằng 0.
