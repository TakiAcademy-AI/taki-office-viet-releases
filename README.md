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

Bấm vào ảnh để xem cỡ lớn.

| Văn bản (.docx) | Bảng tính (.xlsx) | Trình chiếu (.pptx) |
|---|---|---|
| [![Soạn văn bản, có dàn ý bên trái](anh/10-word-soan-thao.png)](anh/10-word-soan-thao.png) | [![Bảng tính thu chi](anh/20-excel-bang-tinh.png)](anh/20-excel-bang-tinh.png) | [![Chỉnh sửa trang trình chiếu](anh/30-powerpoint-chinh-sua.png)](anh/30-powerpoint-chinh-sua.png) |
| Soạn thảo, dàn ý theo đề mục | Công thức, định dạng số kiểu Việt Nam | Sửa từng trang, định dạng chữ, chèn hình |
| **PDF** | **HTML** | **Markdown** |
| [![Đọc và chú thích PDF](anh/40-pdf-doc-chu-thich.png)](anh/40-pdf-doc-chu-thich.png) | [![Sửa mã HTML và xem trước](anh/50-html-ma-va-xem-truoc.png)](anh/50-html-ma-va-xem-truoc.png) | [![Markdown chia đôi màn hình](anh/51-markdown-chia-doi.png)](anh/51-markdown-chia-doi.png) |
| Đọc, đánh dấu, ghi chú, tổ chức trang | Sửa mã, xem trước ngay bên cạnh | Viết bên trái, xem kết quả bên phải |
| **Trình chiếu toàn màn hình** | **Nhận dạng chữ (OCR) trong PDF** | **Phân tích dữ liệu bảng tính** |
| [![Trình chiếu](anh/31-trinh-chieu.png)](anh/31-trinh-chieu.png) | [![OCR tiếng Việt cho PDF](anh/93-pdf-ocr.png)](anh/93-pdf-ocr.png) | [![Phân tích dữ liệu](anh/94-excel-phan-tich.png)](anh/94-excel-phan-tich.png) |
| Trình bày ngay trong ứng dụng | Lấy chữ tiếng Việt từ bản scan | Tạo biểu đồ từ vùng dữ liệu |
| **Thiết kế trang chiếu** | **Chế độ tối** | |
| [![Thiết kế trình chiếu](anh/97-powerpoint-thiet-ke.png)](anh/97-powerpoint-thiet-ke.png) | [![Chế độ tối](anh/73-che-do-toi.png)](anh/73-che-do-toi.png) | |
| Chủ đề màu, phông chữ, cỡ trang 16:9 hoặc 4:3 | Đổi sáng / tối trong Cài đặt | |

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
2. Mở ứng dụng lần đầu, macOS sẽ báo không kiểm tra được ứng dụng (ứng dụng chưa được Apple công chứng). Bấm **Done**, vào **System Settings → Privacy & Security**, bấm **Open Anyway**, rồi xác nhận.
3. Nếu macOS báo ứng dụng "bị hỏng", mở Terminal và chạy lệnh dưới đây, rồi mở lại ứng dụng:

```bash
xattr -dr com.apple.quarantine "/Applications/TAKI Office Viet.app"
```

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
