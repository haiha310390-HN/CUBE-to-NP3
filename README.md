# CUBE to NP3

Web app chuyển LUT `.cube` sang Nikon Picture Control `.NP3` (Flexible Color), chạy hoàn toàn trên trình duyệt, không cần server.

## Đưa lên GitHub Pages
1. Tạo repo, ví dụ `cube-to-np3`, upload `index.html`, `README.md`, `LICENSE`, `NOTICE.md` vào thư mục gốc.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.
3. Sau 1–2 phút app chạy tại `https://<tên-github>.github.io/cube-to-np3/`.

## Cách dùng
1. **Chọn ảnh** (để xem trước) rồi **Chọn LUT .cube**. App tự chuyển sang thông số Picture Control (khoảng 20–40 giây).
2. **Bên trái – Cube:** chỉnh màu thủ công (Độ sáng, Tương phản, Bão hòa, Vùng sáng/tối, 8 dải màu Hue/Chroma/Bright). Khi bạn thả thanh trượt, **bên phải – NP3** tự chuyển theo.
3. **Bên phải – Picture Control:** Sharpening, Mid-range, Clarity, Contrast, Highlights, Shadows, White/Black Level, Saturation, Color Blender (8 dải), Color Grading. Vẫn kéo tay được.
4. **🖊 Bút:** bấm vào ảnh (hoặc nút "Cân NP3" trên từng dải màu bên Cube) để NP3 tự cân đúng màu đó theo Cube.
5. **💾 Xuất file .NP3** rồi chép vào `NIKON/CUSTOMPC` của thẻ nhớ hoặc nạp qua Nikon Imaging Cloud.

## Lưu ý
- Bản xem trước NP3 là **mô phỏng** đo từ NX Studio, kết quả trên máy ảnh có thể lệch. Nên tắt Active D-Lighting.
- LUT được coi là áp thẳng lên ảnh sRGB. White Level giới hạn tối đa +40 để tránh cháy vùng sáng.
- Tên Picture Control chỉ gồm chữ và số, tối đa 19 ký tự.

## Giấy phép
Dự án nhúng mã **AGPL-3.0-only** của YCX81/lut-to-np3 nên được phát hành theo **AGPL-3.0-only** (xem `LICENSE`, `NOTICE.md`). Bắt buộc giữ ghi công và công khai mã nguồn khi triển khai trang web.
