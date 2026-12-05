# Báo cáo: phân tích so sánh và thảo luận

Chương này tổng hợp kết quả của ba chương trước, so sánh các kỹ thuật với nhau và nêu các hạn chế. Số liệu lấy từ output của các notebook. Nếu chạy lại với phiên bản thư viện khác, vài chữ số cuối có thể thay đổi.

## 1. Phần (a): Dữ liệu bảng (Adult)

### 1.1 Kết quả EDA

- Cả 6 cột số đều không chuẩn (D'Agostino-Pearson cho $p < 10^{-33}$ ở mọi cột). `capital.gain` và `capital.loss` có hơn 90% giá trị bằng 0, `fnlwgt` lệch vừa.
- Không có cặp cột số nào có $|r| > 0.9$ (Spearman lớn nhất là 0,33). Trường hợp đa cộng tuyến duy nhất là `education` và `education.num`, hai cột này là ánh xạ 1-1. Heatmap không phát hiện được vì một cột là chữ, phải kiểm tra ánh xạ trực tiếp mới thấy.
- Có 3 cột bị thiếu: `workclass` (5,64%), `occupation` (5,66%) và `native.country` (1,79%). Little's MCAR test bác bỏ MCAR ở cả ba cột. Việc thiếu có liên quan đến giờ làm, tình trạng hôn nhân và cả nhãn (nhóm thiếu có 10,4% người >50K, nhóm đủ có 24,9%), nên được xếp vào MAR, có thể có thêm thành phần MNAR.

Dựa vào đó, Chương 2 bỏ cột `education`, thêm cột `workclass_missing` và không xóa dòng thiếu. Nhãn lệch 76/24 nên F1 được dùng làm thước đo chính.

### 1.2 Điền khuyết

| Chiến lược | NRMSE trung bình (cột số) |
|---|---|
| Mean | 1,015 |
| Median | 1,032 |
| k-NN (k=10) | 1,040 |
| Mode | 1,071 |
| k-NN (k=5) | 1,091 |
| MICE (m=5) | 1,097 |
| k-NN (k=3) | 1,155 |

Mean cho kết quả tốt nhất, ngược với kỳ vọng ban đầu là k-NN và MICE sẽ tốt hơn. Nguyên nhân là các cột số của Adult gần như không tương quan với nhau, nên các phương pháp dựa vào quan hệ giữa các cột không có gì để khai thác. Với cột phân loại (nơi thiếu thật), k-NN (k=10) điền đúng `occupation` 27,5%, còn Mode chỉ đúng 13,0%. Ở `workclass` và `native.country`, hai cách gần như ngang nhau. Dù điền theo cách nào, F1 của mô hình vẫn là 0,6459, vì thông tin quan trọng nhất đã nằm trong cột đánh dấu thiếu.

Hạn chế của phần này là ô bị xóa nhân tạo theo MCAR, trong khi dữ liệu thiếu thật là MAR.

### 1.3 Ngoại lai

| Phương pháp | Tỉ lệ đánh dấu | Số cột bị đổi phân phối (KS) |
|---|---|---|
| IQR | 42,6% | 6/6 |
| Z-score | 13,6% | 2/6 |
| Isolation Forest (c = 0,01 / 0,05 / 0,1) | 1% / 5% / 10% | 0 / 0 / 2 |
| LOF (k = 10 / 20 / 50) | 4,8% / 4,4% / 4,6% | 0 |
| DBSCAN | 2,4% | 0 |

IQR và Z-score không hợp với dữ liệu này. Ở các cột zero-inflated, $IQR = 0$ nên mọi người có lãi vốn đều bị coi là ngoại lai. Các phương pháp nhiều biến đánh dấu ít điểm hơn và không làm đổi phân phối. Tuy vậy, Jaccard giữa các phương pháp thấp, tức mỗi phương pháp bắt một kiểu bất thường khác nhau. Loại ngoại lai không làm F1 tăng (0,6455–0,6460, không loại là 0,6459). Thêm vào đó, cả 128 người có `capital.gain = 99999` đều có thu nhập >50K. Vì vậy ngoại lai được giữ lại.

### 1.4 Chuẩn hóa

| Phương pháp (trên dữ liệu gốc) | F1 (CV) | Phương sai lớn nhất / nhỏ nhất |
|---|---|---|
| Z-score | 0,6596 | 1,0 |
| Robust | 0,6594 | $1{,}07 \times 10^8$ |
| Min-Max | 0,6547 | 6,7 |
| Quantile (uniform) | 0,6486 | 1,96 |
| Quantile (normal) | 0,6446 | 4,0 |
| Mốc: `log1p` + Robust | 0,6459 | |

Levene's test bác bỏ giả thuyết đồng nhất phương sai với mọi phương pháp, vì cỡ mẫu rất lớn. Do đó tỉ số phương sai là thước đo hữu ích hơn để so sánh.

Kết quả đáng chú ý nhất ở phần này là `log1p` (cách EDA gợi ý) lại làm F1 thấp hơn Z-score trên dữ liệu gốc khoảng 0,014. Các giá trị lớn của `capital.gain` mang tín hiệu rất mạnh về nhãn, và `log1p` nén mất phần lớn tín hiệu đó. Quantile cũng thua vì chỉ giữ thứ hạng. Phân phối đẹp hơn không có nghĩa là mô hình tốt hơn, nên các gợi ý từ EDA cần được kiểm tra lại bằng mô hình.

### 1.5 Mã hóa biến phân loại

| Phương pháp | Số cột | VIF lớn nhất | F1 (CV) |
|---|---|---|---|
| One-Hot (đủ cột) | 82 | ∞ | 0,660 |
| One-Hot (drop first) | 75 | 74,6 | 0,660 |
| Binary (native.country) + One-Hot | 42 | 37,9 | 0,657 |
| Target (CV 5-fold) | 7 | 17,4 | 0,645 |
| Frequency | 7 | 2,2 | 0,606 |
| Ordinal | 7 | 1,7 | 0,556 |

- One-Hot cho F1 cao nhất nhưng VIF cũng lớn nhất. Giữ đủ cột thì rơi vào bẫy biến giả, còn bỏ cột đầu thì cột `United-States` lại có VIF cao.
- Target encoding gọn và dùng cross-fitting để chống leakage. Tuy vậy, nó làm xuất hiện đa cộng tuyến mới giữa `relationship` và `marital.status` (VIF ≈ 17).
- Ordinal và Frequency có VIF thấp nhưng F1 kém hẳn, vì thứ tự giả hay tần suất xuất hiện không liên quan gì đến thu nhập. VIF thấp chưa chắc là mã hóa tốt.

Cấu hình được chọn là One-Hot cho các cột ít giá trị và Target encoding cho `native.country`.

### 1.6 Lựa chọn đặc trưng

Các phương pháp lọc thống kê, dựa trên mô hình và RFECV đều xếp cùng một nhóm lên đầu: tình trạng hôn nhân/quan hệ, `capital.gain`, `education.num` và `age`. Điểm khác biệt lớn nhất nằm ở `fnlwgt`: ANOVA xếp 49/50, còn Random Forest xếp 2/50. Lý do là importance tính theo impurity thường ưu tiên các cột liên tục có nhiều giá trị.

Với Logistic Regression có L2, chọn đặc trưng gần như không làm F1 tăng. RFECV chọn 35/50 đặc trưng với F1 CV 0,6586, còn dùng cả 50 đặc trưng được 0,6579. Trên tập test, F1 là 0,6650 với 35 đặc trưng và 0,6641 với 50 đặc trưng, AUC 0,904. PCA cần 23 thành phần để giải thích 95% phương sai. Cả PCA và t-SNE đều cho thấy hai lớp chồng lấn nhiều.

### 1.7 Mất cân bằng lớp (nâng cao)

| Kỹ thuật | Precision | Recall | F1 (>50K) | F1-macro | AUC |
|---|---|---|---|---|---|
| Không tái cân bằng | 0,731 | 0,608 | 0,664 | 0,785 | 0,904 |
| SMOTE | 0,567 | 0,834 | 0,675 | 0,769 | 0,904 |
| ADASYN | 0,531 | 0,879 | 0,662 | 0,752 | 0,903 |
| Random Under-sampling | 0,570 | 0,840 | 0,679 | 0,772 | 0,905 |

Tái cân bằng chủ yếu làm dịch ngưỡng quyết định: Recall tăng, Precision giảm, còn AUC gần như không đổi. Với tỉ lệ 3:1, đây không phải bước bắt buộc. Dùng hay không tùy vào việc muốn ưu tiên Recall hay Precision.

## 2. Phần (b): Dữ liệu văn bản (IMDB)

### 2.1 Text EDA

- Hai lớp có độ dài như nhau: median đều là 174 từ, Mann-Whitney cho $p = 0.65$, rank-biserial $|r| < 0.004$.
- Có 40/50 từ phổ biến nhất trùng nhau giữa hai lớp, nên chỉ một phần nhỏ từ vựng thực sự mang cảm xúc.
- Kho từ tuân theo định luật Zipf rất sát ($R^2 = 0.996$, độ dốc −1,21). 38% số từ chỉ xuất hiện đúng một lần. Đây là nguồn chính của OOV và là lý do các bước sau dùng `min_df=2`.
- TTR phụ thuộc mạnh vào độ dài ($\rho = -0.82$ giữa độ dài review và TTR), nên khi so sánh hai lớp phải dùng MSTTR.

### 2.2 Chuẩn hóa văn bản

Pipeline 6 bước giảm từ vựng từ 280.617 xuống 80.298 (−71%). Hai bước có tác động lớn nhất là bỏ ký tự đặc biệt và số (−66%) và chuyển chữ thường (−10%). Bước bỏ URL, mention và hashtag gần như không có tác dụng trên IMDB, nhưng vẫn được giữ để pipeline dùng được cho dữ liệu mạng xã hội.

Bước 5 có thêm hai điều kiện riêng. Thứ nhất, điểm dạng "x/10" được giữ thành token `ratingX`, vì 6% số review có dạng này. Thứ hai, dấu nháy trong các từ như "don't" được giữ lại để không mất phủ định.

### 2.3 Tokenization

| Chiến lược | Từ vựng | OOV (test) | Độ dài TB |
|---|---|---|---|
| Word-level (NLTK) | 63.716 | 1,62% | 259,7 |
| Word-level, chỉ giữ từ xuất hiện ≥ 2 lần | 33.981 | 2,24% | 259,7 |
| Sentence-level | 120.203 | 97,42% | 11,9 |
| Character-level | 131 | 0% | 1.263 |
| BPE (vocab 10.000) | 10.000 | 0% | 292,3 |

BPE cân bằng tốt nhất giữa kích thước từ vựng, OOV và độ dài chuỗi. Sentence-level có OOV gần 100% nên không dùng được làm đơn vị từ vựng.

### 2.4 Stop words, stemming, lemmatization

| Thí nghiệm | Biến thể | Kết quả |
|---|---|---|
| Stop words (Naive Bayes F1) | Giữ nguyên / Bỏ toàn bộ / Bỏ nhưng giữ phủ định | 0,8294 / 0,8485 / 0,8467 |
| Dạng gốc (Logistic Regression F1) | Không / Porter / Snowball / WordNet | 0,8754 / 0,8707 / 0,8722 / 0,8727 |
| Collision rate | Porter / Snowball / WordNet | 45,9% / 57,3% / 34,1% |

Bỏ stop words giúp Naive Bayes. Tuy nhiên, phân tích MI cho thấy "no" và các từ phủ định mang nhiều thông tin hơn các stop words khác. Khi kết hợp với bigram, việc bỏ stop words lại có hại (mục 3.6). Nếu giữ stop words, thêm bigram làm F1 tăng 0,004. Nếu đã bỏ stop words, thêm bigram làm F1 giảm 0,004.

Stemming và lemmatization đều làm F1 giảm nhẹ. Với 10.000 review, mô hình đã đủ dữ liệu để học riêng từng dạng từ, nên việc gộp chỉ làm mất thông tin, nhất là những trường hợp gộp sai như "universe"/"university" hay "awful" thành "aw".

### 2.5 Vector hóa

| Biểu diễn | Số chiều | Độ thưa | Silhouette (nhãn thật) | F1 (CV) |
|---|---|---|---|---|
| BoW | 31.193 | 99,69% | 0,0061 | 0,8621 |
| TF-IDF (n=1) | 31.193 | 99,69% | 0,0025 | 0,8749 |
| TF-IDF (n=1..2) | 142.758 | 99,90% | 0,0013 | 0,8715 |
| TF-IDF (n=1..3) | 163.486 | 99,91% | 0,0012 | 0,8720 |
| Word2Vec (trung bình) | 100 | 0% | 0,0479 | 0,8018 |
| Sentence Transformer* | 384 | 0% | 0,0168 | 0,8029 |

\*Đo trên mẫu 3.000 review bằng Linear SVM. Trên cùng mẫu này, TF-IDF (n=1..2) đạt 0,8615. Các dòng còn lại dùng Logistic Regression trên 10.000 review.

Silhouette gần 0 ở mọi biểu diễn, và thứ tự theo silhouette gần như ngược với thứ tự theo F1. Phần lớn các chiều trong không gian đặc trưng mô tả chủ đề phim, còn cảm xúc chỉ là một hướng nhỏ mà mô hình có giám sát tìm ra được. Sentence Transformer gom cụm tốt hơn TF-IDF (silhouette của K-Means là 0,054 so với 0,003) nhưng phân loại kém hơn. Lý do là mô hình chỉ đọc 256 token đầu và không được huấn luyện cho bài toán cảm xúc.

## 3. Kết luận và hạn chế

Một số điểm chung rút ra từ cả hai phần:

1. Gợi ý từ EDA hay từ lý thuyết cần được kiểm tra lại bằng mô hình. Trong đồ án này, `log1p` cho phân phối đẹp hơn nhưng làm F1 giảm. k-NN và MICE thua Mean khi các cột không tương quan. Bỏ stop words có lợi với unigram nhưng có hại với bigram.
2. Mỗi thước đo chỉ phản ánh một khía cạnh. Với cỡ mẫu lớn, kiểm định gần như luôn có ý nghĩa. VIF thấp chưa chắc là mã hóa tốt. Silhouette thấp chưa chắc là biểu diễn tệ cho phân loại. Vì vậy phần lớn các bước được đánh giá bằng cả một thước đo thống kê lẫn hiệu năng mô hình.
3. Lựa chọn ở mỗi bước theo một quy tắc đặt trước: chỉ đổi khi F1 tốt hơn mốc hơn 1 độ lệch chuẩn. Quy tắc này tránh việc chọn một phương án chỉ vì nó hơn một chút do ngẫu nhiên.

Hạn chế:

- Hầu hết các so sánh chỉ dùng Logistic Regression. Với mô hình cây, kết luận về chuẩn hóa và mã hóa có thể khác.
- Điền khuyết được đánh giá bằng cách xóa nhân tạo theo MCAR, không giống cơ chế thiếu thật (MAR).
- Một số thí nghiệm chạy trên mẫu con (5.000–10.000 dòng hoặc review), và nhiều chênh lệch F1 chỉ cỡ 1–2 độ lệch chuẩn. Muốn kết luận chắc hơn cần lặp lại CV nhiều lần (repeated CV) hoặc kiểm định thống kê giữa các cấu hình.
- Thứ hạng đặc trưng được tính trên toàn bộ tập train trước khi chạy CV, nên F1 CV ở phần chọn đặc trưng hơi lạc quan.
- Little's MCAR test được chạy trên các cột phân loại đã mã hóa thành số, nên kết quả chỉ mang tính tham khảo.
- Sentence Transformer chỉ đọc 256 token đầu. Có thể cải thiện bằng cách chia review thành nhiều đoạn rồi lấy trung bình embedding.
