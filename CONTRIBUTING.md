# Contributing to PyDataClean

Cảm ơn bạn đã quan tâm và đóng góp cho dự án PyDataClean.

## 1. Thiết lập môi trường phát triển

Clone repository về máy tính cá nhân.

```bash
git clone <repository-url>
cd pydataclean
```

Tạo môi trường ảo Python.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas pytest
```

## 2. Tạo nhánh phát triển

```bash
git checkout -b feat/new-feature
```

## 3. Quy chuẩn viết commit

Dự án sử dụng Conventional Commits:

- `feat:` Thêm tính năng mới.
- `fix:` Sửa lỗi.
- `docs:` Cập nhật tài liệu.
- `test:` Bổ sung kiểm thử.
- `refactor:` Tái cấu trúc mã nguồn.

Ví dụ:

```bash
git commit -m "feat: add missing value handler"
git commit -m "fix: handle null values"
git commit -m "docs: update README"
```

## 4. Kiểm thử trước khi gửi Pull Request

```bash
pytest
```

Đảm bảo tất cả các bài kiểm thử đều thành công.

## 5. Gửi Pull Request

- Push nhánh phát triển lên GitHub.
- Tạo Pull Request vào nhánh main.
- Mô tả rõ nội dung thay đổi.
- Cập nhật tài liệu liên quan.
- Chờ Maintainer review và phê duyệt.
