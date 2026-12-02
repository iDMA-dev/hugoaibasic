# Hugo AI Basic - Nhật Ký Cập Nhật (Changelog)
> **Phiên bản hiện tại:** `v1.0.1`  
> **Tác giả / Hỗ trợ:** DEV by Hugo (telegram: [@Hugo997911](https://t.me/Hugo997911))

---

> **Phiên bản hiện tại:** `v1.0.1`  
> **Tác giả / Hỗ trợ:** DEV by Hugo (telegram: [@Hugo997911](https://t.me/Hugo997911))

---

## [v1.0.1] - 2026-12-02 - Tăng Cường Bảo Mật Cập Nhật Tự Động, IPC Hai Chiều & Tối Ưu Hiệu Năng FPS/CPU
1. **Bảo mật Cập Nhật Tự Động 5 Lớp & Tự Mở Lại Nâng Quyền (`UpdateManager.cs`, `MainWindow.xaml.cs`):** Giữ trọn vẹn chữ ký phát hành RSA và `ManifestAssetUrl` qua mọi điểm clone UI tự nguyện/bắt buộc, phân tách rõ mã thoát lỗi mở lại tiến trình (`exit 3` / `exit 5`), chỉ dọn tệp tạm do lượt cập nhật tạo và tự động mở lại `HugoAIBasic.exe` ở quyền Administrator (`TokenElevation=1`).
2. **Xác thực Named Pipe IPC Hai Chiều & Cô Lập Tiến Trình Worker (`RecoilEngineManager.cs`, `recoil_worker_daemon.py`):** Bắt tay mật mã hai chiều với `HugoBasicCore.exe` (`--onefile`), đóng sạch pipe handle trước khi tái khởi tạo và giới hạn dọn dẹp đúng cây tiến trình thuộc bản cài hiện tại.
3. **Bảo vệ Định Danh Thiết Bị Nguyên Tử & Cổng Build Bảo Mật (`HardwareAuthManager.cs`, `utils.py`, `build_and_package.py`):** Ghi nguyên tử `device_proof.dpapi` ở cả C# và Python, bắt buộc Obfuscar thành công trong luồng build release và loại bỏ mật khẩu PFX khỏi mã nguồn/tham số dòng lệnh.
4. **Sửa lỗi `Alt + Tab` kích hoạt nhầm quét Balo & Luồng nhận diện tư thế Persistent (`recoil_worker_daemon.py`, `vision.py`):** Bổ sung `VK_TAB` vào danh sách loại trừ khi giữ phím `Alt`, bỏ qua nạp lại ~75 ảnh mẫu PNG khi giữ nguyên độ phân giải và tái sử dụng luồng `HugoStanceScanner` duy nhất.
5. **Khử xung `mouse_event(0, 0)`, Deep-Idle `0% CPU` & Bộ nhớ đệm UI (`MouseManager.cs`, `AIManager.cs`, `CaptureManager.cs`):** Bỏ qua lệnh chuột `(0, 0)` ở vùng tâm khóa, nghỉ sâu `25ms` khi tắt AI Aim/Overlay, lưu đệm mã phím `ToggleAppUiKey` và cập nhật HUD bất đồng bộ không gây trễ khung hình.

---

### Hướng Dẫn Cập Nhật Nhanh
1. Bấm nút **CẬP NHẬT** ngay trên thanh Topbar của ứng dụng (hoặc tải gói **`HugoAIBasic_v1.0.1.zip`** bên dưới và giải nén ra thư mục trên máy tính).
2. Mở **`HugoAIBasic.exe`** để tự động nhận diện bản quyền PC HWID và sử dụng ngay (không cần thiết bị USB).
- **Hỗ trợ trực tuyến 24/7:** DEV by Hugo (telegram: `@Hugo997911`)

---

### Hướng Dẫn Cập Nhật Nhanh
1. Bấm nút **CẬP NHẬT** ngay trên thanh Topbar của ứng dụng (hoặc tải gói **`HugoAIBasic_v1.0.1.zip`** bên dưới và giải nén ra thư mục trên máy tính).
2. Mở **`HugoAIBasic.exe`** để tự động nhận diện bản quyền PC HWID và sử dụng ngay (không cần thiết bị USB).
- **Hỗ trợ trực tuyến 24/7:** DEV by Hugo (telegram: `@Hugo997911`)
