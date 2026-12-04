# Đồ án Tiền xử lý dữ liệu

**Sinh viên:** Nguyễn Lê Thanh An — **MSSV:** 24127269

Cuốn book này trình bày EDA và pipeline tiền xử lý cho hai loại dữ liệu:

| Phần | Loại dữ liệu | Tập dữ liệu | Bài toán |
|---|---|---|---|
| (a) | Bảng | Adult Census Income (32.561 dòng, 14 thuộc tính) | Dự đoán thu nhập > 50K/năm |
| (b) | Văn bản | IMDB 50K Movie Reviews | Phân loại cảm xúc review (tích cực / tiêu cực) |

## Cấu trúc

1. **EDA dữ liệu bảng**: kiểm định phân phối, tương quan, giá trị thiếu và Little's MCAR test.
2. **Tiền xử lý dữ liệu bảng**: điền khuyết, ngoại lai, chuẩn hóa, mã hóa, chọn đặc trưng.
3. **Tiền xử lý văn bản**: Text EDA, chuẩn hóa, tokenization, stop words, stemming, vector hóa.
4. **Báo cáo**: so sánh các kỹ thuật và thảo luận kết quả.

## Nguồn dữ liệu

- Adult: <https://huggingface.co/datasets/scikit-learn/adult-census-income>
- IMDB: <https://huggingface.co/datasets/stanfordnlp/imdb>

Dữ liệu được tải tự động bằng code trong notebook và không được lưu trong repository.
