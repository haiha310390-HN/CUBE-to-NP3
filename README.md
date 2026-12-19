# CUBE to NP3

Web app chuyển LUT `.cube` sang tham số Nikon Picture Control (`.np3.json`), chạy hoàn toàn trên trình duyệt, không cần server.

## Đưa lên GitHub Pages

1. Tạo repo mới, ví dụ `cube-to-np3`, rồi upload `index.html` và `README.md` vào thư mục gốc.
2. Vào **Settings → Pages**.
3. Ở mục **Build and deployment**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, bấm **Save**.
4. Sau 1–2 phút, app chạy tại `https://<tên-github>.github.io/cube-to-np3/`.

## Cách dùng

1. Bấm **Chọn ảnh** rồi **Chọn LUT .cube**. App tự chuyển đổi ngay.
2. Chọn **Số dải màu** (8 / 12 / 16 / 24) cho Color Blender.
3. Bấm **🖊** trên một dải màu để tự cân lại dải đó theo Cube.
4. Bật **🖊 Bút chọn màu**, bấm vào ảnh hoặc dải màu đối chiếu: NP3 tự cân để đúng màu đó khớp Cube. Dùng **Hoàn tác bút** nếu cần, **Esc** để tắt bút.
5. Bấm **Xuất .np3**.
