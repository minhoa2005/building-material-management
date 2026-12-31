# WMSD · Quản lý kho gạch Tân Thương

WMSD là hệ thống quản lý kho gạch ốp lát cho Tân Thương Tile. Nhân viên theo dõi hàng theo lô, quy cách đóng gói và vị trí lưu trữ, từ lúc nhận hàng, cất lên kệ đến khi xuất bán hoặc trả nhà cung cấp.

Repo này chứa API của hệ thống. Giao diện web được phát triển ở repo riêng. [WMSD Frontend](https://github.com/minhoa2005/building-material-management_fe)

## Nghiệp vụ chính

| Quy trình | Thao tác được hỗ trợ |
| --- | --- |
| Mua hàng, nhận hàng và cất hàng | Lập đề nghị bổ sung, theo dõi đơn mua, kiểm hàng theo đợt giao và cất hàng từ khu tập kết vào vị trí lưu trữ. |
| Bán hàng và xuất kho | Tiếp nhận yêu cầu của khách, kiểm tra lượng có thể bán, lấy hàng và ghi nhận xuất kho. |
| Chuyển vị trí trong kho | Chuyển một phần hoặc toàn bộ lượng hàng giữa các vị trí và ghi nhận số lượng thực tế. |
| Kiểm kê | Lập kế hoạch, ghi nhận số đếm, yêu cầu đếm lại khi cần và chốt kết quả. |
| Khách trả hàng | Duyệt đề nghị trả, tiếp nhận và kiểm tra hàng trả theo từng đợt. |
| Trả hàng nhà cung cấp | Lập và duyệt đề nghị, lấy hàng, đóng gói và ghi nhận xuất trả. |

Hệ thống còn hỗ trợ quản lý danh mục và tồn đầu kỳ, tra cứu tồn kho và cam kết giữ hàng, xem báo cáo nhập xuất tồn và lịch sử chứng từ.

## Công nghệ

- **Backend** dùng Node.js, Express và Mongoose. API kiểm tra quyền theo vai trò và phạm vi kho. Các nghiệp vụ cập nhật tồn kho sử dụng giao dịch MongoDB.
- **Frontend** dùng React, TypeScript, Vite, Ant Design và Redux Toolkit với RTK Query.

## Chạy tại máy cá nhân

Chuẩn bị Git, Node.js 26 theo cấu hình CI và một MongoDB replica set hoặc cụm Atlas dành cho phát triển. Cài pnpm nếu chạy giao diện web.

### 1. Khởi động backend

```bash
git clone https://github.com/minhoa2005/building-material-management.git
cd building-material-management
npm ci
cp .env.example .env
```

Điền cấu hình trong `.env` theo mẫu. [.env.example](.env.example)

| Biến | Giá trị dùng khi phát triển |
| --- | --- |
| `MONGODB_URI` | Chuỗi kết nối đến cơ sở dữ liệu phát triển. |
| `JWT_SECRET`, `REFRESH_TOKEN_SECRET` | Hai khóa ngẫu nhiên riêng cho môi trường phát triển. |
| `PORT` | Giữ `3333` để dùng các địa chỉ bên dưới. |
| `APP_URL` | `http://localhost:5173` nếu chạy giao diện web bằng Vite. |

```bash
npm run dev
```

Khi API đã kết nối MongoDB và mở cổng, truy cập `http://localhost:3333/api/health` để kiểm tra. Các endpoint bắt đầu bằng `/api`. [Danh sách route](src/routes.js)

### 2. Khởi động giao diện web

Trong cửa sổ terminal khác, clone frontend vào thư mục cạnh backend.

```bash
git clone https://github.com/minhoa2005/building-material-management_fe.git
cd building-material-management_fe
pnpm install --frozen-lockfile
cp .env.example .env
```

Cấu hình `.env` của frontend để Vite chuyển tiếp các yêu cầu `/api` tới backend.

```dotenv
VITE_API_URL=/api
VITE_API_PROXY_TARGET=http://127.0.0.1:3333
VITE_ENABLE_MOCKS=false
```

Chạy `pnpm dev`, mở `http://localhost:5173` và đăng nhập bằng tài khoản đã được thiết lập trong cơ sở dữ liệu phát triển.

## Kiểm thử và tài liệu

Chạy các lệnh sau từ thư mục backend.

```bash
npm run docs:check
npm run test:unit
```

- Quy trình, vai trò và kết quả của từng bước. [Sổ tay nghiệp vụ](git_doc/README.md)
- Tra cứu chức năng theo mã UC. [Danh mục use case](git_doc/USE_CASES.md)
- Quy tắc về quyền, chứng từ và giao dịch. [Hướng dẫn dự án](git_doc/PROJECT_GUIDE.md)
- Đối chiếu collection MongoDB với model. [Bản đồ dữ liệu](git_doc/MODEL_MAP.md)
