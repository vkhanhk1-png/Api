# LC79 Super Hybrid AI Analyzer v3.0 API (TX & MD5)

API tích hợp sẵn thuật toán phân tích **SuperHybridAIEngine v3.0** cho cả **TX (TXHU)** và **MD5 (TXMD5)**, sẵn sàng deploy lên GitHub & Render.

## Các đường dẫn API sau khi deploy lên Render
- **Tổng hợp TX & MD5:** `https://<ten-web-cua-ban>.onrender.com/` hoặc `/api/all`
- **API Phân tích TX (Tài Xỉu Thường):** `https://<ten-web-cua-ban>.onrender.com/api/tx`
- **API Phân tích MD5 (Tài Xỉu MD5):** `https://<ten-web-cua-ban>.onrender.com/api/md5`
- **Kiểm tra hoạt động (Health Check):** `https://<ten-web-cua-ban>.onrender.com/health`

## Cách đưa lên GitHub và chạy trên Render
1. Tạo repository mới trên GitHub và tải toàn bộ các tệp trong thư mục này lên (hoặc chỉ cần tệp `index.js` và `package.json`).
2. Vào [Render.com](https://render.com) -> **New +** -> **Web Service** -> Chọn repository GitHub vừa tạo.
3. Cấu hình:
   - **Runtime:** `Node`
   - **Build Command:** để trống (hoặc `npm install`)
   - **Start Command:** `node index.js`
4. Nhấn **Create Web Service** và lấy đường link `.onrender.com` gắn trực tiếp vào các tool.
