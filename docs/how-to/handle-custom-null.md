# Cách xử lý giá trị Null tùy chỉnh

Trong thực tế, dữ liệu khuyết thiếu có thể được biểu diễn
bằng các giá trị như N/A, unknown hoặc chuỗi rỗng.

## Chuẩn hóa giá trị khuyết thiếu

Sử dụng Pandas để chuyển các giá trị đặc biệt thành giá trị NA.

```python
import pandas as pd

df = pd.DataFrame({
    "name": ["Alice", "N/A", "Bob"],
    "age": [25, "unknown", 30]
})

df = df.replace(
    ["N/A", "unknown", ""],
    pd.NA
)
```

## Làm sạch dữ liệu

Sau khi chuẩn hóa, truyền DataFrame vào AutoCleaner.

```python
from pydataclean import AutoCleaner

clean_df = AutoCleaner().fit_transform(df)
print(clean_df)
```

## Kiểm tra giá trị khuyết thiếu

```python
print(clean_df.isnull().sum())
```

Lưu ý: AutoCleaner là API minh họa của dự án thực hành.
