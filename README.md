# 🚀 PyDataClean: Thư viện làm sạch dữ liệu tự động cho Python

![License](https://img.shields.io/badge/license-MIT-blue)
![Python](https://img.shields.io/badge/python-3.12-blue)

PyDataClean là thư viện Python giúp tự động hóa quá trình xử lý
giá trị khuyết thiếu (Missing Values) và chuẩn hóa kiểu dữ liệu
cho Pandas DataFrame.

## ⚡ QuickStart (Minimal Working Example - MWE)

```python
from pydataclean import AutoCleaner
import pandas as pd

# 1. Khởi tạo dữ liệu mẫu
df = pd.DataFrame({
    "name": ["Alice", "Bob", None],
    "age": [25, None, 30]
})

# 2. Xử lý làm sạch tự động
clean_df = AutoCleaner().fit_transform(df)

print(clean_df)
```

## 📦 Cài đặt

```bash
pip install pydataclean
```

## 📚 Tài liệu chi tiết

Website tài liệu sẽ được triển khai bằng MkDocs và GitHub Pages.

## 🤝 Đóng góp

Vui lòng đọc [CONTRIBUTING.md](CONTRIBUTING.md) trước khi gửi
Pull Request.

## 📜 Giấy phép

Dự án được định hướng phát hành theo giấy phép MIT License.
