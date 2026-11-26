# Hướng dẫn đóng gói thành file APK cho Android

Dự án này đóng gói nguyên bản ứng dụng web `personal_nutrition_tracker.html` (nằm tại `app/src/main/assets/index.html`) vào Android WebView với `localStorage` lưu dữ liệu bền vững ngay trên điện thoại.

## Cách 1: Build APK bằng Android Studio (trên máy Windows)
1. Giải nén file zip này ra một thư mục (ví dụ `C:\dev\nutritrack_android_apk`).
2. Mở **Android Studio** → chọn **Open** → chọn thư mục vừa giải nén.
3. Chờ Gradle đồng bộ xong (~1–2 phút).
4. Trên thanh menu chọn **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. File `.apk` sẽ nằm tại `app/build/outputs/apk/debug/app-debug.apk` — chép sang điện thoại Android và cài đặt trực tiếp.

## Cách 2: Tự động build APK miễn phí bằng GitHub Actions (không cần cài Android Studio)
1. Tạo một repository mới trên GitHub và đẩy toàn bộ thư mục này lên nhánh `main`.
2. Mở tab **Actions** trên GitHub → chọn workflow **Build Android APK** → chờ ~2 phút.
3. Tải file **NutriTrack-Android-APK** (`app-debug.apk`) về điện thoại Android và cài đặt.
