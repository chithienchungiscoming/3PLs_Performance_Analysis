# Đưa dashboard HTML lên repository hiện tại

## File được cung cấp

- `index.html`: dashboard độc lập, gồm giao diện, JavaScript và dữ liệu tổng hợp từ Excel.
- `.nojekyll`: file trống để phục vụ trang tĩnh trực tiếp trên GitHub Pages.
- File hướng dẫn này: không bắt buộc tải lên repository.

Mở `index.html` bằng Chrome hoặc Edge để xem trên máy. Không cần cài thư viện, không cần kết nối internet để lọc hay vẽ biểu đồ. Các liên kết đến GitHub và workbook cần internet.

## 1. Thêm vào repository bằng GitHub Desktop

1. Giải nén gói dashboard.
2. Trong GitHub Desktop, chọn repository `3PLs_Performance_Analysis`.
3. Chọn **Repository → Show in Explorer**.
4. Copy `index.html` và `.nojekyll` vào thư mục gốc của repository, cùng cấp với `README.md`. Giữ nguyên các file Excel và thư mục ảnh đang có.

```text
3PLs_Performance_Analysis/
├── index.html
├── .nojekyll
├── README.md
├── 3pl_performance_analysis.xlsx
└── images/
```

5. Quay lại GitHub Desktop. Nhập Summary: `Add interactive 3PL dashboard`.
6. Bấm **Commit to main**, sau đó **Push origin**.

Không cần tạo repository mới. Không tải nguyên file ZIP thay cho các file bên trong.

## 2. Bật GitHub Pages

Trên trang GitHub của repository:

1. Mở **Settings → Pages**.
2. Trong **Build and deployment → Source**, chọn **Deploy from a branch**.
3. Chọn branch **main** và folder **/(root)**.
4. Bấm **Save**.
5. Chờ workflow triển khai hoàn tất. Nếu cần theo dõi, mở tab **Actions** và tìm workflow Pages.
6. Quay lại **Settings → Pages**, mở địa chỉ trang do GitHub cung cấp.

Với tên tài khoản và repository hiện tại, địa chỉ dự kiến sau khi triển khai thành công là:

https://chithienchungiscoming.github.io/3PLs_Performance_Analysis/

Đây là địa chỉ dự kiến, không phải xác nhận dashboard đã được triển khai. Nếu đổi tên repository hoặc dùng tên miền riêng, hãy dùng URL hiển thị trong Settings → Pages.

Hướng dẫn chính thức: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 3. Thêm liên kết vào README

Thêm đoạn sau gần đầu README, rồi commit và push:

```markdown
## Interactive dashboard

[Explore the interactive 3PL dashboard](https://chithienchungiscoming.github.io/3PLs_Performance_Analysis/)

Filter by carrier and route, compare delivery and return metrics, switch between hours and days, and export filtered summaries as CSV.

The dashboard uses a saved Excel data snapshot. Workbook edits do not automatically update the website.
```

## 4. Kiểm tra trang sau khi triển khai

- Trang mở được và không hiện lỗi 404.
- Chọn một route và bật/tắt hãng: thẻ chỉ tiêu, biểu đồ và bảng cùng cập nhật.
- Chọn riêng Carrier D và Cross region: hiển thị không có dữ liệu, không phải 0%.
- Đổi Hours sang Days: thời gian được chia cho 24.
- Export filtered CSV tải bảng theo bộ lọc hiện tại.
- View project và Excel workbook mở đúng repository/file của bạn.

Nếu gặp 404, kiểm tra file tên chính xác là `index.html` (không phải `index.html.txt`), nằm đúng thư mục gốc và Pages đã deploy thành công.

## Phạm vi dữ liệu và cập nhật

- Nguồn: bản portfolio `3pl_performance_analysis_1.xlsx` được dùng trong cuộc trò chuyện, với các sheet đã đổi tên.
- Dashboard chứa số liệu tổng hợp của 95.999 đơn, không chứa thông tin từng mã đơn.
- Tỷ lệ được tính từ tổng tử số và mẫu số tương ứng, không lấy trung bình giản đơn của các phần trăm.
- Biểu đồ thời gian và phí mở rộng cách nhóm hiện có sang đủ 6 route, đồng thời cho phép chọn từng tuyến của phần 4a.
- Các chỉ tiêu lấy/hoàn đúng hạn được tổng hợp từ nhãn đã lưu trong workbook. Trang không sửa lại logic phân loại của Excel.
- Dữ liệu được nhúng trực tiếp trong HTML; không tự đọc Excel khi mở trang. Khi có workbook mới, cần tạo lại số liệu và cập nhật `index.html`.
- Đã kiểm tra logic lọc, tổng hợp, trạng thái không dữ liệu, đổi đơn vị và xuất CSV bằng kiểm thử JavaScript. Môi trường hiện tại không mở được trình duyệt để kiểm tra giao diện trực quan; cần xem lại trên Chrome/Edge trước khi chia sẻ rộng rãi.

Trang HTML và README đều là các phần của cùng repository; không thay thế file Excel.
