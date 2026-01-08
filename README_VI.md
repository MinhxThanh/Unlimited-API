# Google ImageFx Image Generation API

Một máy chủ FastAPI nhẹ cung cấp các endpoint tương thích với OpenAI để tạo và chỉnh sửa hình ảnh sử dụng API ImageFx của Google

<div align="center">
    <a href="https://github.com/MinhxThanh/Unlimited-API" target="_blank">
       <img src="https://img.shields.io/github/stars/MinhxThanh/Unlimited-API?style=for-the-badge&logo=github&logoColor=white&labelColor=black&color=yellow" alt="GitHub stars" />
    </a>
    <a href="https://www.whomeai.com/" target="_blank">
       <img src="https://img.shields.io/badge/Web-WhomeAI.com-black?style=for-the-badge&logo=googlechrome&logoColor=white" alt="WhomeAI" />
    </a>
    <a href="https://www.facebook.com/mr.minhthanh" target="_blank">
       <img src="https://img.shields.io/badge/Facebook-Chat-blue?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook" />
    </a>
</div>

<div align="center">
  <h3>⭐ Hãy cho một ngôi sao nếu bạn thích dự án này! ⭐</h3>
</div>

<div align="center">
<a href="https://www.buymeacoffee.com/mr.thanh" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>
</div>

## Tổng quan

API này bọc API ImageFx của Google với các endpoint tương thích với OpenAI, giúp dễ dàng tích hợp khả năng tạo hình ảnh của Google vào các ứng dụng hiện có sử dụng định dạng tạo hình ảnh của OpenAI.

## Tính năng

- **Giao diện tương thích OpenAI**: Các endpoint chuẩn `/v1/images/generations` và `/v1/images/image-edit`
- **Tạo hình ảnh từ văn bản**: Tạo hình ảnh từ prompt văn bản sử dụng Imagen 4 và Nano Banana
- **Chỉnh sửa hình ảnh từ hình ảnh**: Tải lên hình ảnh tham chiếu và tạo hình ảnh mới sử dụng mô hình R2I
- **Xác thực bằng API Key**: Truy cập an toàn với xác thực Bearer token
- **Nhiều định dạng hình ảnh**: Hỗ trợ định dạng phản hồi `b64_json`
- **Nhiều tỷ lệ khung hình**: Tạo hình ảnh vuông (1:1), ngang (16:9) và dọc (9:16)
- **Tham số có thể cấu hình**: Kiểm soát số lượng hình ảnh, kích thước và seed để tái tạo kết quả

## Cài đặt

### Yêu cầu

- Python 3.8+
- pip

### Cài đặt Dependencies

```bash
pip install -r requirements.txt
```

### Cấu hình

#### 1. Xác thực Google ImageFx

Bạn cần một Google ImageFx bearer token để sử dụng API này.

📹 **Video hướng dẫn**: Cách lấy Google ImageFx Token

https://github.com/user-attachments/assets/b3d9eaf5-55ad-492d-ac1e-c058119ade57

Cấu hình theo một trong hai cách:

**Tùy chọn A: File cấu hình (Được khuyến nghị)**

Chỉnh sửa token trong `config/google_flow_token.json`:

```json
{
  "bearer_token": "your_google_flow_bearer_token_here"
}
```

**Tùy chọn B: Biến môi trường**

```bash
export GOOGLE_FLOW_TOKEN="your_bearer_token_here"
```

#### 2. Xác thực API Key

API sử dụng xác thực Bearer token. API key mặc định là `sk-demo` (được cấu hình trong `main.py`).

Để thay đổi, chỉnh sửa biến `ARK_API_KEY` trong `main.py`:

```python
ARK_API_KEY = "your-custom-api-key"
```

## Chạy Server

### Sử dụng uvicorn trực tiếp

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

### Sử dụng Docker

```bash
docker build -t image-api .
docker run -p 8000:8000 image-api
```

API sẽ có sẵn tại `http://localhost:8000`

## Sử dụng API

### Các Endpoint có sẵn

- `GET /v1/models` - Liệt kê các mô hình có sẵn
- `POST /v1/images/generations` - Tạo hình ảnh từ prompt văn bản
- `POST /v1/images/image-edit` - Tạo hình ảnh sử dụng hình ảnh tham chiếu

### Các Mô hình được hỗ trợ

- `nano-banana` - Nano Banana cho tạo hình ảnh từ văn bản
- `IMAGEN_4` - Imagen 4 cho tạo hình ảnh từ văn bản
- `nano-banana-r2i` - Mô hình R2I cho tạo hình ảnh từ hình ảnh với hình ảnh tham chiếu

### 1. Tạo hình ảnh từ văn bản

Tạo hình ảnh từ prompt văn bản sử dụng mô hình Imagen 4.

#### Ví dụ cơ bản

```bash
curl -X POST "http://localhost:8000/v1/images/generations" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-demo" \
  -d '{
    "model": "nano-banana",
    "prompt": "a beautiful cat walking on water in a lake",
    "n": 1,
    "size": "1024x1792"
  }'
```

#### Tạo nhiều hình ảnh

```bash
curl -X POST "http://localhost:8000/v1/images/generations" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-demo" \
  -d '{
    "model": "nano-banana",
    "prompt": "a serene mountain landscape at sunset",
    "n": 4,
    "size": "1792x1024"
  }'
```

#### Với Seed tùy chỉnh (Kết quả có thể tái tạo)

```bash
curl -X POST "http://localhost:8000/v1/images/generations" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-demo" \
  -d '{
    "model": "nano-banana",
    "prompt": "a cozy cabin in the woods at dusk",
    "n": 2,
    "size": "1024x1024",
    "seed": 123456
  }'
```

### 2. Chỉnh sửa hình ảnh từ hình ảnh

Tải lên hình ảnh tham chiếu và tạo hình ảnh mới dựa trên chúng sử dụng mô hình R2I.

```bash
curl -X POST "http://localhost:8000/v1/images/image-edit" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-demo" \
  -d '{
    "model": "nano-banana-r2i",
    "prompt": "Generate a close-up image of a dog lying on lush grass",
    "images": ["base64_encoded_image_1", "base64_encoded_image_2"],
    "n": 2,
    "size": "1024x1792"
  }'
```

**Cách hoạt động:**
1. Tất cả hình ảnh trong mảng `images` được tải lên Google ImageFx
2. Các hình ảnh đã tải lên được sử dụng làm hình ảnh tham chiếu cho mô hình R2I
3. API tạo `n` hình ảnh mới dựa trên prompt và hình ảnh tham chiếu
4. Các hình ảnh được tạo được trả về ở định dạng base64

### Tham số Request

#### Tạo hình ảnh từ văn bản (`/v1/images/generations`)

| Tham số | Kiểu | Bắt buộc | Mặc định | Mô tả |
|-----------|------|----------|---------|-------------|
| `model` | string | Có | - | Mô hình sử dụng: `nano-banana` |
| `prompt` | string | Có | - | Mô tả văn bản của hình ảnh mong muốn |
| `n` | integer | Không | 1 | Số lượng hình ảnh cần tạo (1-4) |
| `size` | string | Không | "1024x1792" | Kích thước hình ảnh (xem các kích thước được hỗ trợ) |
| `response_format` | string | Không | "b64_json" | Định dạng phản hồi (hiện tại chỉ hỗ trợ `b64_json`) |
| `seed` | integer | Không | auto | Seed để tái tạo kết quả |

#### Chỉnh sửa hình ảnh từ hình ảnh (`/v1/images/image-edit`)

| Tham số | Kiểu | Bắt buộc | Mặc định | Mô tả |
|-----------|------|----------|---------|-------------|
| `model` | string | Có | - | Mô hình sử dụng: `nano-banana-r2i` |
| `prompt` | string | Có | - | Mô tả văn bản cho việc chuyển đổi |
| `images` | array | Có | - | Mảng các hình ảnh được mã hóa base64 |
| `n` | integer | Không | 1 | Số lượng hình ảnh cần tạo (1-4) |
| `size` | string | Không | "1024x1792" | Kích thước hình ảnh (xem các kích thước được hỗ trợ) |
| `response_format` | string | Không | "b64_json" | Định dạng phản hồi (hiện tại chỉ hỗ trợ `b64_json`) |
| `seed` | integer | Không | auto | Seed để tái tạo kết quả |

### Kích thước hình ảnh được hỗ trợ

- `1792x1024` - Ngang (16:9)
- `1024x1792` - Dọc (9:16)
- `1024x1024` - Vuông (1:1)

Chỉ có ba tỷ lệ khung hình này hiện được hỗ trợ bởi API Google ImageFx.

### Định dạng phản hồi

Tất cả các endpoint trả về phản hồi ở định dạng tương thích với OpenAI:

```json
{
  "created": 1640995200,
  "data": [
    {
      "b64_json": "iVBORw0KGgoAAAANSUhEUgAA...",
      "revised_prompt": "a beautiful cat walking on water in a lake"
    },
    {
      "b64_json": "iVBORw0KGgoAAAANSUhEUgAA...",
      "revised_prompt": "a beautiful cat walking on water in a lake"
    }
  ]
}
```

## Xử lý lỗi

API trả về các mã trạng thái HTTP chuẩn:

- `200 OK` - Request thành công
- `400 Bad Request` - Mô hình hoặc tham số không hợp lệ
- `401 Unauthorized` - API key không hợp lệ hoặc thiếu
- `500 Internal Server Error` - Lỗi API Google ImageFx hoặc vấn đề cấu hình

### Ví dụ phản hồi lỗi

```json
{
  "error": "Invalid API key"
}
```

```json
{
  "error": "Model not supported for image generation"
}
```

```json
{
  "error": "Google token not configured"
}
```

## Cấu trúc dự án

```
API-Image-Advance/
├── main.py                       # Ứng dụng FastAPI
├── requirements.txt              # Dependencies Python
├── .env                          # Biến môi trường (tùy chọn)
├── Dockerfile                    # Cấu hình Docker
├── run_image_api.sh              # Script khởi động server
├── config/
│   └── google_flow_token.json    # Token xác thực Google ImageFx
└── providers/
    ├── __init__.py               # Khởi tạo package
    └── google_flow.py            # Triển khai provider API Google ImageFx
```

## Phát triển

### Chạy ở chế độ phát triển

```bash
uvicorn main:app --reload --port 8000
```

Cờ `--reload` cho phép tự động tải lại khi có thay đổi code.

### Kiểm thử API

#### Kiểm tra danh sách mô hình

```bash
curl http://localhost:8000/v1/models
```

#### Kiểm tra tạo hình ảnh

```bash
curl -X POST "http://localhost:8000/v1/images/generations" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-demo" \
  -d '{
    "model": "nano-banana",
    "prompt": "image a cat",
    "n": 1
  }'
```

## Lưu ý và giới hạn

- API yêu cầu một Google ImageFx bearer token hợp lệ để hoạt động
- Token có thể hết hạn và cần được làm mới định kỳ
- API tự động ánh xạ định dạng kích thước OpenAI sang tỷ lệ khung hình Google ImageFx
- Chỉ hỗ trợ ba tỷ lệ khung hình (ngang, dọc, vuông)
- Định dạng phản hồi hiện chỉ giới hạn ở `b64_json` (hình ảnh được mã hóa base64)
- Số lượng hình ảnh tối đa mỗi request là 4
- Chỉnh sửa hình ảnh từ hình ảnh yêu cầu mô hình `nano-banana-r2i`

## Cân nhắc bảo mật

- Thay đổi API key mặc định (`sk-demo`) trong môi trường production
- Giữ Google ImageFx bearer token của bạn an toàn và không bao giờ commit vào version control
- Sử dụng biến môi trường hoặc quản lý cấu hình an toàn cho dữ liệu nhạy cảm
- Cân nhắc triển khai rate limiting cho các deployment production
- Sử dụng HTTPS trong môi trường production

## Khắc phục sự cố

### Lỗi "Google token not configured"

Đảm bảo bạn đã:
- Tạo `config/google_flow_token.json` với bearer token của bạn, HOẶC
- Đặt biến môi trường `GOOGLE_FLOW_TOKEN`

### Lỗi "Invalid API key"

Đảm bảo request của bạn bao gồm header `Authorization: Bearer sk-demo` (hoặc API key tùy chỉnh của bạn).

### Lỗi kết nối

Xác minh rằng:
- Bạn có kết nối internet
- API Google ImageFx có thể truy cập từ mạng của bạn
- Bearer token của bạn hợp lệ và chưa hết hạn

## Giấy phép

Dự án này được cấp phép theo MIT License - xem file [LICENSE](LICENSE) để biết thêm chi tiết.

