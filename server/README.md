# 🏢 Dormitory Management System - Backend API

Hệ thống quản lý ký túc xá tập trung, cung cấp các API xử lý logic nghiệp vụ, quản lý sinh viên, phòng ở và thống kê. Dự án được xây dựng trên kiến trúc phân lớp giúp dễ dàng bảo trì và mở rộng.

---

## 🛠 Công nghệ sử dụng

Dự án tận dụng sức mạnh của hệ sinh thái JavaScript hiện đại:
* **Runtime:** [Node.js](https://nodejs.org/) (v18+)
* **Framework:** [Express.js](https://expressjs.com/)
* **Language:** [TypeScript](https://www.typescriptlang.org/)
* **Database:** [MySQL](https://www.mysql.com/)
* **ORM/Query Builder:** [MySQL2](https://github.com/sidorares/node-mysql2)
* **Tools:** `nodemon`, `ts-node`, `dotenv`, `husky`

---

## 📂 Cấu trúc thư mục (Architecture)

Dự án tuân thủ mô hình phân lớp (Layered Architecture) để tách biệt rạch ròi các thành phần:

```bash
src/
├── App/
│   ├── Controllers/    # Tiếp nhận request, điều hướng dữ liệu và phản hồi response
│   ├── Middlewares/    # Xử lý trung gian: Auth (JWT), Validation, Error Handling
│   └── Validations/    # Kiểm tra tính hợp lệ của dữ liệu đầu vào (Payload validation)
├── Config/             # Cấu hình Database kết nối (Pool), Biến môi trường
├── Interfaces/         # Định nghĩa các kiểu dữ liệu (Types/Interfaces) cho hệ thống
├── Routes/             # Định nghĩa danh sách các điểm cuối API (Endpoints)
├── Services/           # Nơi xử lý Logic nghiệp vụ chính và truy vấn DB
├── utils/              # Các hàm bổ trợ dùng chung (Logger, Format date, Custom Errors)
└── index.ts            # Entry point - Khởi tạo và cấu hình Express Server
```

---
## ⚙️ Cài đặt & Chạy dự án

### 1. Yêu cầu hệ thống
* **Node.js**: Phiên bản 18.x hoặc mới hơn.
* **MySQL Server**: Khuyên dùng cổng mặc định `3306`.

### 2. Các bước thiết lập
```bash
# Di chuyển vào thư mục backend
cd server

# Cài đặt các gói phụ thuộc
npm install

# Chạy development server
npm run dev
```



