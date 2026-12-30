# Tiêu chí của hai phép thử thêm về đồ thị luật

**Ngày viết:** 30/12/2026, trước khi chạy hai phép này.

Đây là phần **thử thêm sau khi đã xem kết quả vòng 1 và vòng 2**. `CD2_TIEU_CHI_VONG_2.md` và kết luận của nó giữ nguyên.
Luật và lớp đồ thị không đổi so với vòng 2.

## Câu hỏi

1. Đồ thị luật có làm điểm tăng rõ so với bản bỏ đồ thị không?
2. Nếu có, phần tăng đó có nhờ **nội dung luật** không, hay chỉ nhờ mô hình có thêm tham số?

## Ba bản được so

| Bản | Là gì |
|---|---|
| `do_thi_luat` | Mô hình có đồ thị luật, như vòng 2 |
| `khong_do_thi` | Cùng mô hình, bỏ đồ thị |
| `ngau_nhien` | Đồ thị cùng số cạnh, loại cạnh và hình dạng, nhưng gắn vào các từ ngẫu nhiên trong câu; cùng số tham số với `do_thi_luat` |

## Hai phép đo

| | Cách 1: ít dữ liệu | Cách 2: seed mới |
|---|---|---|
| Dữ liệu huấn luyện | 10 %, 25 %, 50 % số bình luận của train | cả tập train |
| Seed | 42, 1337, 2024, 7, 123 | 1, 2, 3, 4, 5 |
| Số lần chạy | 45 (`NHOM = "it_du_lieu"`, tên `il_*`) | 15 (`NHOM = "seed_moi"`, tên `dt3_*`) |
| Chấm bằng | `python scripts/cham_thu_them.py --phan it_du_lieu` | `python scripts/cham_thu_them.py --phan seed_moi` |

Cả hai chỉ chấm macro-F1 trên **dev** (3.316 mẫu). Không dùng tập test và tập chẩn đoán.

Năm seed mới là dãy 1 đến 5, chốt trước khi chạy, không chọn theo điểm.

Riêng cách 1:

- Phần dữ liệu rút theo bình luận. Cùng seed thì ba bản học đúng một phần; phần nhỏ nằm trong phần lớn.
- Chỉ dùng từ khoá khía cạnh viết tay, vì `data/aspect_keywords.json` khai thác từ cả tập train.
- Tối đa 20 epoch thay vì 8, dừng sớm như cũ, áp dụng cho cả ba bản.

Mã đem đo là `data/cache/kaggle_cd2/cd2.zip` đóng gói ngày 30/12, SHA-256:
`ba5a1fb71f6da50532dc9bc06668b0366e0c917af3164fda419056217bbe5418`

Mỗi cách chạy trong một phiên. Hết giờ giữa chừng thì chạy nốt bằng đúng gói này và ghi rõ là hai phiên.

## Thế nào là "hơn" (học viên chốt ngày 30/12, không sửa sau khi xem số)

Đồ thị luật **hơn** một bản khác ở một mức dữ liệu khi đạt **cả hai**:

1. cao hơn ở ít nhất **4 trong 5 seed** (bằng nhau không tính là cao hơn);
2. trung bình 5 seed cao hơn ít nhất **0,5 điểm** macro-F1.

Điều 2 là yêu cầu "có cải thiện nhưng không quá sát". Mức 0,5 lớn hơn độ lệch 0,33 điểm giữa hai phiên của cùng một bản đã
đo ở vòng 2.

## Cách kết luận

Cách 1 cần đạt ở ít nhất **2 trong 3** mức dữ liệu. Cách 2 chỉ có một mức.

| Kết quả | Kết luận được viết |
|---|---|
| Hơn cả hai bản, ở cùng các mức đó | Đồ thị luật có ích, và nhờ nội dung luật |
| Chỉ hơn bản bỏ đồ thị | Đồ thị có ích, chưa chứng minh được là nhờ luật |
| Không hơn bản bỏ đồ thị | Không đạt: chưa thấy lợi ích |

- Cách 1 đạt thì chỉ nói cho trường hợp **ít dữ liệu**. Cách 2 đạt thì nói cho trường hợp **đủ dữ liệu**.
- Hai cách đều không đạt thì báo cáo như vậy. Có giữ đồ thị hay không là việc học viên và GVHD quyết.

## Ghi kèm khi báo cáo

- Báo cáo đủ mọi phép đã đo: vòng 1 (kém ở cả 5 seed), vòng 2 (hơn 4/5 seed, trung bình 0,12 điểm) và hai phép này, dù
  kết quả ra sao.
- Theo mô phỏng, nếu đồ thị vô ích thì cách 1 đạt nhờ may khoảng 3 % (tính như ba mức độc lập nhau; thực tế có thể cao hơn).
- Ngưỡng này khắt khe: nếu lợi ích thật chỉ 0,3 điểm thì phần lớn các lần sẽ ra "không đạt". Không đạt **không** có nghĩa
  là lợi ích bằng 0.
- Luật đã được sửa theo lỗi thấy ở dev, nên điểm dev có thể hơi lạc quan cho bản đồ thị luật.
- Độ tin cậy của cạnh phủ định được ước lượng từ văn bản (không dùng nhãn) của cả tập train, kể cả ở cách 1.
- Khoảng tin cậy 95 % và điểm khi gộp dự đoán của 5 seed được in kèm để tham khảo, không tham gia quyết định.
- Đây là kết quả trên dev. Kết luận cuối phải chấm trên test, một lần, với tiêu chí viết riêng trước đó.
