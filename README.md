# Đồ án Tiền xử lý dữ liệu

- **Sinh viên:** Nguyễn Lê Thanh An
- **MSSV:** 24127269
- **Book đã xuất bản:** https://thanhan0404.github.io/24127269/

## Mô tả tập dữ liệu

| Phần | Tập dữ liệu | Quy mô | Nhãn | Nguồn |
|---|---|---|---|---|
| (a) Bảng | Adult Census Income | 32.561 dòng, 14 thuộc tính (số + phân loại), thiếu khoảng 5,6% ở `workclass` và `occupation` | `income`: `<=50K` / `>50K` | [Hugging Face](https://huggingface.co/datasets/scikit-learn/adult-census-income) |
| (b) Văn bản | IMDB Movie Reviews | 50.000 review tiếng Anh | `0` tiêu cực / `1` tích cực | [Hugging Face](https://huggingface.co/datasets/stanfordnlp/imdb) |

Dữ liệu **không** nằm trong repository. Code trong notebook tự tải về thư mục `data/raw/` ở lần chạy đầu tiên.

## Cài đặt môi trường (Windows)

```powershell
# 1. Tạo môi trường ảo (Python 3.11)
py -3.11 -m venv .venv
.venv\Scripts\activate

# 2. Cài thư viện
pip install -r requirements.txt
```

## Chạy notebook và build book

```powershell
# Chạy toàn bộ notebook (lưu luôn output vào file)
jupyter lab            # mở từng notebook trong book/ -> Run All -> Save

# Build book trên máy
jupyter-book build book/
# Mở file book/_build/html/index.html để xem
```

Mỗi lần push lên nhánh `main`, GitHub Actions (`.github/workflows/deploy.yml`) tự build và đăng book lên GitHub Pages.

## Cấu trúc repository

```
├── README.md
├── requirements.txt
├── .github/workflows/deploy.yml   # tự build + đăng book
├── book/                          # nguồn Jupyter Book
│   ├── _config.yml, _toc.yml
│   ├── index.md
│   ├── 01_EDA_tabular.ipynb
│   ├── 02_preprocessing_tabular.ipynb
│   ├── 06_text_preprocessing.ipynb
│   └── report.md
└── data/
    ├── raw/                       # dữ liệu gốc (tự tải, không commit)
    └── processed/                 # dữ liệu sau xử lý (không commit)
```

## Tài nguyên ngoài

- Jupyter Book 1: https://jupyter-book.readthedocs.io/v1/
- Adult dataset (UCI): https://archive.ics.uci.edu/dataset/2/adult
- IMDB dataset (Stanford): http://ai.stanford.edu/~amaas/data/sentiment/
