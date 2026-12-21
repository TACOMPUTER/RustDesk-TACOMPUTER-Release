# RustDesk Mod by TACOMPUTER-ClaudeAI

Mod từ [RustDesk](https://github.com/rustdesk/rustdesk) (tác giả: RustDesk Team, trang chủ [rustdesk.com](https://rustdesk.com/)). Phiên bản gốc: **1.5.5**. Chỉ sử dụng cho chính tôi (và ILA).

> Đây là bản mod không chính thức, không liên kết với tác giả RustDesk. RustDesk là tên của dự án gốc.

## Tải về

Thay `v2026.12.10` bằng phiên bản mod muốn tải (xem mục [Releases](../../releases)). Các bản cũ v2026.12.08 và v2026.12.09 dựa trên RustDesk 1.5.4, tên file có `1.5.4` thay vì `1.5.5`.

**Windows (PowerShell) .exe (chạy ngay)**
```powershell
$v = "v2026.12.10"
iwr "https://github.com/TACOMPUTER/RustDesk-TACOMPUTER-Release/releases/download/$v/rustdesk-1.5.5-x86_64_Mod-ClaudeAI-$v.exe" -OutFile "$env:USERPROFILE\Downloads\rustdesk-mod.exe"
Start-Process "$env:USERPROFILE\Downloads\rustdesk-mod.exe"
```

**Windows (PowerShell) .msi (cài đặt)**
```powershell
$v = "v2026.12.10"
iwr "https://github.com/TACOMPUTER/RustDesk-TACOMPUTER-Release/releases/download/$v/rustdesk-1.5.5-x86_64_Mod-ClaudeAI-$v.msi" -OutFile "$env:USERPROFILE\Downloads\rustdesk-mod.msi"
Start-Process msiexec -ArgumentList "/i `"$env:USERPROFILE\Downloads\rustdesk-mod.msi`""
```

**Linux (Mint / Ubuntu / Debian)**
```bash
v=v2026.12.10
wget "https://github.com/TACOMPUTER/RustDesk-TACOMPUTER-Release/releases/download/$v/rustdesk-1.5.5-x86_64_Mod-ClaudeAI-$v.deb" -O rustdesk-mod.deb
sudo apt install ./rustdesk-mod.deb
```

Tên file: `rustdesk-<phiên bản gốc>-x86_64_Mod-ClaudeAI-<phiên bản mod>.<exe|msi|deb>`. Mã SHA256 nằm trong ghi chú của từng release.

## Change log

### v2026.12.10 (RustDesk 1.5.5)
- **Nâng lên RustDesk 1.5.5**: đưa toàn bộ phần mod sang bản gốc mới.
- **Sao lưu / Khôi phục**: mục mới trong Settings. Backup lưu Local Address Book, danh sách Recent, Favorites và các cài đặt (cổng Direct IP, độ dài mật khẩu...) vào một file `.tabackup`. Restore chọn file, khôi phục rồi tự khởi động lại app. Không sao lưu ID và mật khẩu của máy.

### v2026.12.09 (RustDesk 1.5.4)
- **Ngôn ngữ**: giao diện mặc định tiếng Việt.
- **Cập nhật**: tắt mặc định 2 mục tự kiểm tra / tự cập nhật phần mềm (tránh bị ghi đè bằng bản gốc).
- **About**: bố cục lại phần ghi chú Mod by TACOMPUTER-ClaudeAI.

### v2026.12.08 (RustDesk 1.5.4)
- **Local Address Book**: tab sổ địa chỉ máy nội bộ (tên tùy chỉnh, ID / IP / hostname, thêm, sửa, xóa, tìm kiếm, kết nối nhanh, nhập từ file cũ, lưu trong `Address_Book.txt`).
- **Kết nối bằng hostname**: `PC-KETOAN`, `PC-KETOAN:8289`, `pc.local`; dùng được cả ở ô nhập ID chính, không cần nhập port. Recent giữ tên hostname.
- **Recent / Favorites tách riêng**: xóa máy khỏi Recent không làm mất khỏi Favorites; thêm nút mở thư mục dữ liệu.
- **Trạng thái Online** (xanh) cho máy kết nối trực tiếp bằng IP / hostname.
- **Mặc định**: bật Direct IP Access (port 8289); mật khẩu một lần dài 8 ký tự.
- **About**: ghi chú bản quyền Mod by TACOMPUTER.
