# Map AI Claude – Bản đồ AI dẫn đường

Bản đồ dẫn đường cho **ô tô và xe máy tại Việt Nam**, chạy hoàn toàn trên trình duyệt (một file `index.html`).

## Tính năng
- Trợ lý hiểu câu lệnh tiếng Việt (gõ hoặc nói): “từ chợ Bến Thành đến sân bay Tân Sơn Nhất bằng xe máy”, “đi Hồ Gươm bằng ô tô, tránh cao tốc”.
- Xe máy luôn được dẫn tránh đường cao tốc.
- Nhiều tuyến gợi ý, giờ đến nơi, lượng xăng và chi phí xăng.
- Cộng thêm thời gian giờ cao điểm (ước tính, không phải dữ liệu kẹt xe thời gian thực).
- Dẫn đường theo GPS, đọc chỉ dẫn bằng giọng tiếng Việt, tự tìm lại đường khi đi lệch.

## Cách dùng
Mở trang qua https để GPS và nhận giọng nói hoạt động, ví dụ bật **GitHub Pages** (Settings → Pages → nhánh `main`, thư mục `/`), hoặc chạy thử trên máy:

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```

## Dữ liệu
Bản đồ © OpenStreetMap, tìm địa chỉ bằng Nominatim, tìm đường bằng OSRM (routing.openstreetmap.de). Các dịch vụ miễn phí này phù hợp cho mức dùng cá nhân. Thời gian là ước tính – luôn tuân thủ biển báo và hướng dẫn của CSGT.
