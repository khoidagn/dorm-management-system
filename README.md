# 🏢 Dormitory Management System (DormBK)

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![NodeJS](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)

Hệ thống quản lý ký túc xá toàn diện dành cho sinh viên và quản trị viên. Dự án giúp tối ưu hóa việc quản lý phòng ở, hồ sơ sinh viên, theo dõi vi phạm kỷ luật và cung cấp các báo cáo thống kê trực quan.

---

## 🌟 Tính năng nổi bật

### 🔐 Quản trị viên (Admin)
* **Dashboard:** Thống kê tổng quan tỷ lệ lấp đầy phòng, biểu đồ vi phạm và phân bổ sinh viên theo khoa.
* **Quản lý Sinh viên:** Thêm mới, chỉnh sửa, xóa và tìm kiếm sinh viên theo MSSV, tên hoặc tòa nhà.
* **Quản lý Phòng:** Theo dõi danh sách phòng, trạng thái cơ sở vật chất (máy lạnh/quạt), và số lượng chỗ trống.
* **Kỷ luật:** Ghi nhận các hành vi vi phạm kỷ luật và lưu trữ lịch sử.
* **Xếp phòng:** Hỗ trợ tính năng gán phòng và chuyển phòng cho sinh viên linh hoạt.

### 💻 Giao diện người dùng
* Giao diện hiện đại, phản hồi nhanh (Responsive) sử dụng **Tailwind CSS** và **ShadcnUI**.
* Hệ thống thông báo (Toaster) cho các thao tác CRUD thành công/thất bại.

---

## 📸 Screenshots Statistic

![Statistic](assets/statistic.png)


---

## 🏗 Cấu trúc dự án (Monorepo)

Dự án được chia làm hai phần chính:

```bash
.
├── client/           # Frontend (React + Vite + TypeScript)
├── server/           # Backend (Node.js + Express + MySQL)
├── README.md         # File hướng dẫn tổng thể (Bạn đang ở đây)
```

