# Thiệp cưới Nhật Thanh & Mai Lê

## Đưa lên GitHub Pages

1. Tạo repository mới tên `nhatthanh-maile`, chọn **Public**.
2. Bấm **Add file → Upload files**, kéo toàn bộ file trong thư mục này vào (gồm cả `.nojekyll`), bấm **Commit changes**.
3. Vào **Settings → Pages**, mục **Source** chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, bấm **Save**.
4. Sau 1–2 phút, thiệp chạy tại: `https://<tên-tài-khoản>.github.io/nhatthanh-maile/`

## Nối Google Sheet

1. Triển khai Apps Script theo hướng dẫn (file `.gs` gửi riêng, không đưa lên GitHub vì có mã chỉnh sửa).
2. Mở `index.html`, tìm dòng `var API_CO_DINH = "";`, dán địa chỉ Web App vào giữa hai dấu ngoặc kép, commit lại.

## Tắt chế độ chỉnh sửa trước khi gửi khách

Trong `index.html`, đổi `var CHO_SUA = true;` thành `var CHO_SUA = false;`, commit lại.
