# Base image Python 3.13 bản slim
FROM python:3.13.10-slim

# Copy file thực thi uv từ image chính thức của Astral (Multi-stage build pattern)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

# Thiết lập thư mục làm việc
WORKDIR /app

# Đưa môi trường ảo .venv vào biến môi trường PATH
ENV PATH="/app/.venv/bin:$PATH"

# Copy các file khai báo thư viện TRƯỚC (tận dụng Layer Caching)
COPY "pyproject.toml" "uv.lock" ".python-version" ./

# Cài đúng chính xác phiên bản thư viện từ uv.lock
RUN uv sync --locked

# Copy mã nguồn pipeline SAU CÙNG
COPY pipeline.py pipeline.py

# Lệnh mặc định khi chạy container
ENTRYPOINT ["uv", "run", "python", "pipeline.py"]