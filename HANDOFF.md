# HANDOFF — smooth (fork)

Cập nhật: 30/12/2026 · phiên d3a528f7 · cloud · nhánh `main`

Fork của `fursonek/smooth`. Máy đang dùng bản tự dựng: 0.7.1 cộng thanh trượt độ trong suốt, đúng mã của `main` sau PR #2. Tệp exe đã dựng ở nhánh `claude/ban-dung-trong-suot`.

## Đang mở
- [ ] Thử khởi động lại máy khi không mở Claude — bước kế: xem Smooth có tự lên không; không lên thì kiểm mục `Run` của Windows (29/12, d3a528f7)
- [ ] Thử bộ cài trên một máy Windows 11 thứ hai — bước kế: tải thư mục `06-Tools\Smooth-cai-may-khac` trên Google Drive, chạy `Cai-Smooth.cmd`; mới thử trong Wine (29/12, d3a528f7)

## Chờ anh
- (không)

## Vừa xong
- 30/12 Gộp 0.7.1 và PR #2 vào `main`; chạy test trên Windows 11 thật đều đạt, trừ 2 test đọc mã nguồn thì đạt trên máy biên dịch (d3a528f7)
- 30/12 Thêm "Độ trong suốt của thanh" (commit `3236f4b`, `0b29fae`), cài lên máy, chụp thanh ở 70% thấy xuyên hình nền (d3a528f7)
- 29/12 Chuyển Smooth từ Google Drive sang `D:\AI_Dev_Space\apps\smooth\`, lên 0.7.0, sửa mục tự khởi động (d3a528f7)
- 29/12 Bố cục: ổ đĩa, RAM, CPU bên trái; ứng dụng ở giữa; ô thông báo và đồng hồ bên phải; bỏ hạn mức AI; Start mở tại nút (d3a528f7)
- 29/12 Commit `b0914c6`: máy chưa có cấu hình thì bắt đầu bằng bố cục trên (`Config::first`). PR #1 đã đóng, không gộp (d3a528f7)

## Quyết định còn hiệu lực
- 30/12 Dùng bản tự dựng, tự cập nhật đã tắt; ra bản mới thì gộp tag đó vào `main` rồi dựng lại (d3a528f7)
- 29/12 Nhánh `claude/bo-cuc-anh-hung` (bố cục mặc định, `b0914c6`) chỉ để tham khảo, không gộp vào `main` (d3a528f7)
- 30/12 Bộ cài cho máy khác vẫn là bản chính thức 0.7.0, chưa có thanh trượt (d3a528f7)

## Đã bác (đừng đề xuất lại)
- 29/12 Dải kính liền hết chiều ngang (`backing = "always"`): anh xem rồi bảo trả lại như cũ (d3a528f7)

## Bẫy đã gặp
- Cụm ứng dụng lệch khỏi giữa: hàng bên trái quá dài trên màn hình phóng 125% nên đẩy nó đi; chuyển `pill` sang `right` (đã kiểm: chụp thanh, tâm ở 960/1920 px) [tự ghi 29/12 d3a528f7]
- Tệp mới trong `AppData` tạo từ Claude desktop nằm sai chỗ: Claude là ứng dụng MSIX nên Windows chuyển vào kho riêng của nó; chép bằng WMI `CIM_DataFile` (đã kiểm: Smooth nhận `config.toml` mới) [tự ghi 29/12 d3a528f7]
- Biên dịch trên Linux: đích `x86_64-pc-windows-gnu` với `gcc-mingw-w64-x86-64` dựng được `smooth-shell`; Wine thiếu `winsqlite3.dll`, `coremessaging.dll` nên phải có DLL giả mới chạy `--version` [tự ghi 29/12 d3a528f7]
- Kính đặc dù kéo sắc độ thấp: Windows đang tắt Transparency effects (`EnableTransparency = 0`); thanh trượt độ trong suốt chạy cả khi tắt, chỉ mất lớp làm mờ (đã kiểm: test `a_clear_bar` và chụp thanh) [tự ghi 30/12 d3a528f7]
- Cài đè Smooth từ Claude desktop dễ ghi nhầm vào kho riêng của Claude: chạy `smooth.exe --install` qua WMI `Win32_Process.Create` để nó ở ngoài (đã kiểm: mã SHA-256 trong `Programs\Smooth` đúng bản mới) [tự ghi 30/12 d3a528f7]
- Test dựng chéo chạy trên máy Windows khác báo `NotFound` ở `catalogs_are_whole` và `everything_has_a_translation`: hai test này đọc mã nguồn theo đường dẫn lúc biên dịch; chạy chúng trên máy biên dịch (đã kiểm: đạt) [tự ghi 30/12 d3a528f7]
