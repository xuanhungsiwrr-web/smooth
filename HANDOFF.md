# HANDOFF — smooth (fork)

Cập nhật: 29/12/2026 · phiên d3a528f7 · cloud · nhánh `claude/bo-cuc-anh-hung`

Fork của `fursonek/smooth`. Máy đang dùng bản chính thức 0.7.0 kèm cấu hình riêng, không dùng bản dựng từ nhánh này.

## Đang mở
- [ ] Thử khởi động lại máy khi không mở Claude — bước kế: xem Smooth có tự lên không; không lên thì kiểm mục `Run` của Windows (29/12, d3a528f7)
- [ ] Thử bộ cài trên một máy Windows 11 thứ hai — bước kế: tải thư mục `06-Tools\Smooth-cai-may-khac` trên Google Drive, chạy `Cai-Smooth.cmd`; mới thử trong Wine (29/12, d3a528f7)

## Chờ anh
- (không)

## Vừa xong
- 29/12 Chuyển Smooth từ Google Drive sang `D:\AI_Dev_Space\apps\smooth\`, lên 0.7.0, sửa mục tự khởi động (d3a528f7)
- 29/12 Bố cục: ổ đĩa, RAM, CPU bên trái; ứng dụng ở giữa; ô thông báo và đồng hồ bên phải; bỏ hạn mức AI; Start mở tại nút (d3a528f7)
- 29/12 Commit `b0914c6`: máy chưa có cấu hình thì bắt đầu bằng bố cục trên (`Config::first`). PR #1 đã đóng, không gộp (d3a528f7)

## Quyết định còn hiệu lực
- 29/12 Dùng bản chính thức kèm tệp cấu hình; giữ nhánh này để tham khảo, không gộp vào `main` (d3a528f7)

## Đã bác (đừng đề xuất lại)
- 29/12 Dải kính liền hết chiều ngang (`backing = "always"`): anh xem rồi bảo trả lại như cũ (d3a528f7)

## Bẫy đã gặp
- Cụm ứng dụng lệch khỏi giữa: hàng bên trái quá dài trên màn hình phóng 125% nên đẩy nó đi; chuyển `pill` sang `right` (đã kiểm: chụp thanh, tâm ở 960/1920 px) [tự ghi 29/12 d3a528f7]
- Tệp mới trong `AppData` tạo từ Claude desktop nằm sai chỗ: Claude là ứng dụng MSIX nên Windows chuyển vào kho riêng của nó; chép bằng WMI `CIM_DataFile` (đã kiểm: Smooth nhận `config.toml` mới) [tự ghi 29/12 d3a528f7]
- Biên dịch trên Linux: đích `x86_64-pc-windows-gnu` với `gcc-mingw-w64-x86-64` dựng được `smooth-shell`; Wine thiếu `winsqlite3.dll`, `coremessaging.dll` nên phải có DLL giả mới chạy `--version`; giao diện bản này chưa thử trên Windows thật [tự ghi 29/12 d3a528f7]
