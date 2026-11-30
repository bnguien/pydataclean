# Bài học đầu tiên: Làm sạch dữ liệu

Trong bài học này, bạn sẽ học cách sử dụng PyDataClean
để xử lý một tập dữ liệu đơn giản.

## Bước 1: Cài đặt thư viện

```bash
pip install pydataclean pandas
```

## Bước 2: Khởi tạo dữ liệu

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Alice", "Bob", None],
    "age": [25, None, 30]
})

print(df)
```

## Bước 3: Làm sạch dữ liệu

```python
from pydataclean import AutoCleaner

cleaner = AutoCleaner()
clean_df = cleaner.fit_transform(df)
```

## Bước 4: Kiểm tra kết quả

```python
print(clean_df)
print(clean_df.isnull().sum())
```

## Tổng kết

Bạn đã học cách khởi tạo DataFrame, sử dụng AutoCleaner
và kiểm tra các giá trị khuyết thiếu sau khi xử lý.

Lưu ý: Đây là ví dụ API minh họa của dự án thực hành.
