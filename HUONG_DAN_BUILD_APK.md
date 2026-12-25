# Hướng dẫn Build File APK (`SmartDoorAI.apk`) Độc Lập Không Cần Máy Tính

Thư mục `6_SmartDoor_Mobile_App` chứa bộ mã nguồn App Android độc lập (sử dụng **Capacitor**), kết nối trực tiếp tới **ESP32-S3** (qua Wi-Fi LAN / AP `192.168.4.1`) và **Firebase Cloud** (qua 4G / Wi-Fi khác) mà **không cần chạy bất kỳ phần mềm nào trên máy tính**.

---

## Cách 1: Build APK tự động miễn phí bằng GitHub Actions (Không cần cài Android Studio)
1. Tạo 1 repository mới trên GitHub của bạn và đẩy toàn bộ thư mục `6_SmartDoor_Mobile_App` lên đó (bao gồm cả thư mục ẩn `.github/workflows/build-apk.yml`).
2. Vào tab **Actions** trên GitHub → chọn workflow **Build SmartDoor AI Android APK** → bấm **Run workflow**.
3. Đợi khoảng 2 phút, tải file **`SmartDoorAI-APK`** ở mục **Artifacts**, giải nén lấy file `app-debug.apk` chép vào điện thoại Android để cài đặt.

---

## Cách 2: Build trực tiếp trên máy tính (Nếu máy đã cài Android Studio + JDK 17)
Mở PowerShell tại thư mục `6_SmartDoor_Mobile_App` và chạy lần lượt:
```powershell
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Trong Android Studio, chọn menu **Build → Build Bundle(s) / APK(s) → Build APK(s)** để xuất file `.apk`.
