# RustMount

Gắn Google Drive, OneDrive, Dropbox, S3, WebDAV, SFTP, FTP, SMB hoặc thư mục cục bộ thành ổ đĩa Windows.

## Tải về

Tải [`rustmount.exe`](https://github.com/Dohoang1/rustmount/raw/main/rustmount.exe) (Windows 64-bit, không cần cài đặt).

Một số chế độ gắn ổ cần cài thêm [WinFsp](https://winfsp.dev).

## Kiểm tra file (bản 1.0.0)

```powershell
Get-FileHash .\rustmount.exe -Algorithm SHA256
```

SHA256: `c803024e6b3df65466121de84ecd6ffa03005daa0683229e7ba95c01c3dbd88a`

File chưa có chữ ký số, nên Windows SmartScreen có thể hiện cảnh báo khi mở lần đầu.

## Thành phần bên thứ ba

Kèm sẵn [rclone](https://rclone.org) 1.76.1 (giấy phép MIT).
