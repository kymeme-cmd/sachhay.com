# Sách Hay — sachhay.com

Website bán sách trực tuyến chạy hoàn toàn trên nền tảng **Cloudflare**: giao diện React (Vite + Tailwind) và API Hono trên **Cloudflare Workers**, dữ liệu lưu ở **D1** (SQLite), ảnh bìa ở **R2**, kèm **chatbot tư vấn sách** dùng RAG (Workers AI + Vectorize).

## Tính năng

**Khách hàng**
- Duyệt, tìm kiếm sách theo tên/tác giả (không phân biệt dấu), lọc theo danh mục và khoảng giá
- Trang chi tiết sách: thông tin tác giả, sách liên quan, sách đã xem gần đây
- Đánh giá sao và bình luận (chỉ người đã nhận hàng — có đơn `delivered` chứa cuốn sách)
- Giỏ hàng, đặt hàng, xem lịch sử và chi tiết đơn hàng
- Đăng ký / đăng nhập bằng JWT (access token + refresh token)
- Chatbot AI tư vấn sách, giá, tồn kho, chính sách và đơn hàng của chính người dùng. Chatbot chỉ trả lời dựa trên dữ liệu thật trong D1: nếu không tìm thấy dữ liệu liên quan, nó trả câu cố định mà không gọi LLM; nếu câu trả lời chứa số tiền không có trong ngữ cảnh, câu đó bị thay bằng bản soạn sẵn từ D1

**Quản trị (admin)**
- Thống kê tổng quan, danh sách người dùng
- Quản lý sách, danh mục, tồn kho
- Cập nhật trạng thái đơn hàng
- Tải ảnh bìa lên R2
- Đồng bộ dữ liệu sách vào Vectorize cho chatbot (`POST /api/admin/ai/sync`)

## Công nghệ

| Phần | Công nghệ |
|------|-----------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, Zustand, React Hook Form + Zod, Axios |
| Backend | Cloudflare Workers, Hono, Zod, jose (JWT), PBKDF2 (băm mật khẩu) |
| Dữ liệu | Cloudflare D1, R2, KV |
| AI | Workers AI (embedding `@cf/baai/bge-m3`, LLM `@cf/aisingapore/gemma-sea-lion-v4-27b-it`), Vectorize |
| Kiểm thử | Vitest |

## Cấu trúc thư mục

```
.
├── backend/
│   ├── migrations/        # Lược đồ CSDL D1 và dữ liệu mẫu (0001 → 0010)
│   ├── seed/              # Ảnh bìa mẫu, script tải ảnh lên R2, script đặt lại mật khẩu
│   ├── src/
│   │   ├── ai/            # Chatbot RAG, tìm kiếm từ khóa
│   │   ├── auth/          # JWT, băm mật khẩu, phiên đăng nhập
│   │   ├── db/            # Truy vấn D1
│   │   ├── middleware/    # Xác thực, xử lý lỗi
│   │   ├── routes/        # Các nhóm API
│   │   ├── validation/    # Schema Zod
│   │   └── index.ts       # Điểm vào Worker (routes + cron)
│   └── wrangler.toml      # Cấu hình Worker, bindings, môi trường
└── frontend/
    ├── public/covers/     # Ảnh bìa tĩnh
    └── src/
        ├── api/           # Axios client
        ├── components/    # Thành phần giao diện (book, chat, common, layout, order)
        ├── hooks/         # Hook tùy chỉnh
        ├── pages/         # Các trang
        ├── store/         # Zustand store
        └── utils/
```

## Chạy trên máy

Yêu cầu: **Node.js 20+** và npm. Không cần tài khoản Cloudflare để chạy local — Wrangler giả lập D1/R2/KV trong thư mục `backend/.wrangler/`.

### 1. Cài thư viện

```bash
cd backend && npm install
cd ../frontend && npm install
```

### 2. Khởi tạo CSDL local

```bash
cd backend
npm run migrate        # tạo bảng (0001_schema.sql)
npm run seed           # nạp sách mẫu (0002, 0003)
```

Các migration còn lại (`0004` → `0010`) phải chạy lần lượt theo số thứ tự (Git Bash / macOS / Linux):

```bash
for f in migrations/000[4-9]_*.sql migrations/0010_*.sql; do
  npx wrangler d1 execute ecommerce --local --file="./$f"
done
```

Tải ảnh bìa mẫu lên R2 local (tùy chọn):

```bash
npm run seed:covers
```

### 3. Chạy

Mở hai terminal:

```bash
# Terminal 1 — API tại http://localhost:8787
cd backend && npm run dev

# Terminal 2 — giao diện tại http://localhost:5173
cd frontend && npm run dev
```

Vite chuyển tiếp mọi request `/api` sang `http://localhost:8787`, nên không cần đặt `VITE_API_URL` khi phát triển.

> Ở môi trường local, chatbot trả về `503` vì Workers AI và Vectorize chỉ được gắn cho môi trường production.

### 4. Tạo tài khoản admin

Mật khẩu chỉ được lưu dạng mã băm, nên dùng script để tạo hoặc nâng quyền:

```bash
cd backend
node seed/reset-password.mjs <email> <mật-khẩu> --admin            # local
node seed/reset-password.mjs <email> <mật-khẩu> --admin --remote   # production
```

## Kiểm thử và kiểm tra mã

```bash
cd backend
npm test             # Vitest
npm run typecheck    # tsc --noEmit
npm run lint

cd ../frontend
npm run build        # tsc + vite build
npm run lint
```

## Triển khai lên Cloudflare

Ở môi trường production, frontend và API chạy chung một Worker: `/api/*` và `/health` do code Worker xử lý, các đường dẫn khác trả file tĩnh trong `frontend/dist` (đường dẫn không khớp file nào trả `index.html` để React Router xử lý).

### Chuẩn bị tài nguyên (làm một lần)

```bash
cd backend
npx wrangler login
npx wrangler r2 bucket create ecommerce-assets
npx wrangler vectorize create sachhay-index --dimensions=1024 --metric=cosine

# Khóa bí mật — không ghi vào wrangler.toml
npx wrangler secret put JWT_SECRET --env production
npx wrangler secret put REFRESH_SECRET --env production
```

Chạy migration lên D1 thật bằng `--remote` thay cho `--local` (tên database production trong `wrangler.toml` là `d1`):

```bash
for f in migrations/000[1-9]_*.sql migrations/0010_*.sql; do
  npx wrangler d1 execute d1 --remote --env production --file="./$f"
done
npm run seed:covers:remote
```

### Deploy

```bash
cd backend
npm run deploy:prod    # build frontend rồi deploy Worker với --env production
```

Sau khi deploy, đăng nhập bằng tài khoản admin, vào trang **Quản trị** và bấm **Đồng bộ dữ liệu AI** (gọi `POST /api/admin/ai/sync`) để nạp dữ liệu sách vào Vectorize cho chatbot.

### Biến môi trường

| Biến | Mô tả |
|------|-------|
| `JWT_SECRET`, `REFRESH_SECRET` | Khóa ký token (đặt bằng `wrangler secret put` ở production) |
| `JWT_EXPIRES_IN`, `REFRESH_TOKEN_EXPIRES_IN` | Thời hạn token (mặc định `15m` / `7d`) |
| `CORS_ORIGINS` | Các origin frontend được gọi API, phân tách bằng dấu phẩy |
| `STREAM_URL`, `TRACK_GROUP` | Điểm nhận và mã nhóm cho thống kê lượt truy cập (`POST /api/track`) |
| `VITE_API_URL` (frontend) | URL API khi frontend được build và host riêng (xem `frontend/.env.production`) |

### Tác vụ định kỳ

Cron chạy lúc 2h sáng UTC mỗi ngày: xóa phiên đăng nhập hết hạn và bộ đếm giới hạn tin nhắn chatbot cũ hơn 2 ngày.

## Tổng quan API

Tất cả endpoint có tiền tố `/api`.

| Nhóm | Endpoint chính | Quyền |
|------|----------------|-------|
| Xác thực | `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `GET /auth/me` | Công khai / đã đăng nhập |
| Danh mục | `GET /categories`, `GET /categories/:id` | Công khai (ghi: admin) |
| Sách | `GET /products`, `GET /products/:id`, `GET /products/:id/images` | Công khai (ghi: admin) |
| Đánh giá | `GET /products/:id/reviews`, `PUT`/`DELETE /products/:id/reviews` | Đọc công khai, ghi: người đã mua |
| Giỏ hàng | `GET /cart`, `POST /cart/items`, `PUT`/`DELETE /cart/items/:itemId` | Đã đăng nhập |
| Đơn hàng | `POST /orders`, `GET /orders`, `GET /orders/:id` | Đã đăng nhập |
| Chatbot | `POST /chat` | Công khai; tối đa 20 tin nhắn/người mỗi khung thời gian và 2000 tin/ngày cho toàn hệ thống |
| Quản trị | `/admin/stats`, `/admin/users`, `/admin/orders`, `/admin/products`, `/admin/categories`, `/admin/inventory`, `/admin/ai/sync` | Admin |
| Ảnh | `POST /upload/image` (admin), `GET /images/*` (công khai) | — |
| Thống kê | `POST /track` | Công khai |

Kiểm tra tình trạng dịch vụ: `GET /health`.
