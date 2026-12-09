# TAKI Office Việt — bản cài đặt

Bộ ứng dụng văn phòng chạy ngay trên máy: **Văn bản** (.docx), **Bảng tính** (.xlsx, .csv), **Trình chiếu** (.pptx), **PDF**, **HTML** và **Markdown**.

- Miễn phí, không quảng cáo, không cần key kích hoạt.
- Không cần mạng, không cần tài khoản, không cần cài Microsoft Office.
- Tài liệu chỉ nằm trên máy của bạn.

![Trang chủ TAKI Office Việt](anh/01-trang-chu.png)

Xem thêm ảnh ở mục [Ảnh chụp ứng dụng](#ảnh-chụp-ứng-dụng).

## ⬇️ Tải về

**[Tải bản mới nhất](https://github.com/TakiAcademy-AI/taki-office-viet-releases/releases/latest)**, rồi chọn tệp ở mục **Assets**:

| Hệ điều hành | Tệp |
|---|---|
| Windows 10/11 (64-bit) | `TAKI-Office-Viet-<phiên bản>-win-x64.exe` |
| Ubuntu, Debian (64-bit) | `TAKI-Office-Viet-<phiên bản>-linux-amd64.deb` |
| Linux khác (64-bit) | `TAKI-Office-Viet-<phiên bản>-linux-x86_64.AppImage` |
| macOS, máy chip Apple (M1–M4) | `TAKI-Office-Viet-<phiên bản>-mac-arm64.dmg` |
| macOS, máy Intel | `TAKI-Office-Viet-<phiên bản>-mac-x64.dmg` |

Cần ổ đĩa còn trống khoảng 600 MB.

## Ảnh chụp ứng dụng

Bấm vào ảnh để xem cỡ lớn. Tài liệu trong ảnh là dữ liệu minh họa.

| [![Văn bản .docx](anh/02-van-ban.png)](anh/02-van-ban.png) | [![Bảng tính có biểu đồ](anh/03-bang-tinh.png)](anh/03-bang-tinh.png) |
|---|---|
| [![Thiết kế trình chiếu](anh/04-trinh-chieu.png)](anh/04-trinh-chieu.png) | [![Trình chiếu toàn màn hình](anh/05-trinh-chieu-toan-man-hinh.png)](anh/05-trinh-chieu-toan-man-hinh.png) |
| [![Đọc và chú thích PDF](anh/06-pdf.png)](anh/06-pdf.png) | [![Sửa HTML, xem trước](anh/07-html.png)](anh/07-html.png) |
| [![Markdown chia đôi](anh/08-markdown.png)](anh/08-markdown.png) | [![Chế độ tối](anh/09-che-do-toi.png)](anh/09-che-do-toi.png) |

## Cài đặt trên Windows

1. Mở tệp `.exe` vừa tải về.
2. Nếu Windows hiện **"Windows protected your PC"**, bấm **More info**, rồi **Run anyway**. Cảnh báo này xuất hiện vì bộ cài chưa được ký số.
3. Làm theo các bước trên màn hình rồi bấm **Hoàn tất**.

- Bộ cài chỉ cài cho tài khoản Windows đang dùng, nên không cần quyền quản trị.
- Bộ cài **không đổi** chương trình mở tệp mặc định của máy. TAKI Office Việt được thêm vào menu **«Mở bằng»**: bấm phải chuột vào tệp → «Mở bằng».
- Muốn luôn mở một loại tệp bằng TAKI Office Việt: bấm phải chuột vào tệp → «Mở bằng» → «Chọn ứng dụng khác» → TAKI Office Việt → «Luôn dùng ứng dụng này».

## Cài đặt trên Linux

- **Ubuntu/Debian:** `sudo apt install ./TAKI-Office-Viet-<phiên bản>-linux-amd64.deb`
- **AppImage:** `chmod +x TAKI-Office-Viet-<phiên bản>-linux-x86_64.AppImage` rồi chạy tệp. Một số bản phân phối cần cài thêm `libfuse2`.

## Cài đặt trên macOS

1. Mở tệp `.dmg`, kéo **TAKI Office Viet** vào thư mục **Applications**.
2. Mở ứng dụng từ Launchpad hoặc thư mục **Applications**. Từ bản 0.9.0, ứng dụng được ký số (Developer ID) và Apple công chứng (notarize), nên macOS mở ngay, không cần bấm **Open Anyway** hay chạy lệnh Terminal.
- Có thể dùng tệp `.zip` thay cho `.dmg`: giải nén rồi kéo ứng dụng vào **Applications**.
- Bản 0.8.0 trở về trước chưa được công chứng: lần đầu mở, vào **System Settings → Privacy & Security**, bấm **Open Anyway**; nếu macOS báo ứng dụng "bị hỏng", chạy `xattr -dr com.apple.quarantine "/Applications/TAKI Office Viet.app"` trong Terminal.

Không biết máy dùng chip gì: bấm menu Apple (góc trên bên trái) → **About This Mac**. Dòng "Chip: Apple M…" thì dùng bản `arm64`; dòng "Processor: Intel" thì dùng bản `x64`.

## Cập nhật và gỡ cài đặt (Windows)

- **Cập nhật:** tải bản mới ở trang trên rồi cài đè lên bản cũ. Ứng dụng chưa có chức năng tự cập nhật. Cài đặt, danh sách tệp gần đây và bản nháp khôi phục được giữ nguyên.
- **Gỡ cài đặt:** vào Settings → Apps → TAKI Office Việt → Uninstall. Dữ liệu ở `%APPDATA%\taki-office-viet` được giữ lại; xoá thư mục này nếu muốn xoá sạch.

## Kiểm tra tệp tải về

Mỗi bản phát hành có ghi mã **SHA-256**. Để kiểm tra tệp đã tải về, mở PowerShell và chạy:

```powershell
Get-FileHash .\TAKI-Office-Viet-0.8.0-win-x64.exe -Algorithm SHA256
```

Nếu mã khác với mã ghi ở trang phát hành, đừng cài tệp đó.

TAKI Office Việt miễn phí. Ai thu tiền của bạn để cài hay "kích hoạt" thì đó không phải là nhóm phát triển.

## Giấy phép

MIT, xem [LICENSE](LICENSE).
