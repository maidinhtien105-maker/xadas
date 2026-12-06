# VisionDrive ADAS — Hướng dẫn Build & Chạy trên Android Auto

Dự án Android hoàn chỉnh (`com.visiondrive.adas`) hỗ trợ kết nối **Android Auto** thông qua `CarAppService` (`NavigationTemplate` + `SurfaceCallback` + `OpenGL ES 3.0`) và chạy nền Camera2 + IMU Kalman + TFLite ADAS.

## 1. Mở và Build bằng Android Studio
1. Giải nén thư mục dự án (hoặc mở trực tiếp thư mục `native/android`) bằng **Android Studio Ladybug (2024.2+)** trở lên.
2. Yêu cầu JDK **17** và Android SDK **API 35** (`minSdk = 28`).
3. Nhấn **Sync Project with Gradle Files** để tự động tải `androidx.car.app:app:1.4.0`, `app-projected:1.4.0`, `tensorflow-lite:2.16.1`, `tensorflow-lite-gpu:2.16.1`.
4. Chạy Unit Test toán học ADAS:
   ```bash
   ./gradlew testDebugUnitTest
   ```
   *(Hoặc chuột phải vào `ADASMathUnitTest.kt` trong Android Studio -> Run)*.

## 2. Tích hợp mô hình AI TFLite (tùy chọn — app vẫn chạy an toàn nếu chưa có)
- Nếu chưa chép file `.tflite` vào `app/src/main/assets/`, app vẫn khởi động bình thường trên Android Auto ở chế độ **LDW (làn đường) + IMU Kalman + Radar 3D**.
- Để bật đầy đủ **FCW (nhận diện ô tô/xe máy/người đi bộ)** và **TSR (biển báo VN QCVN 41:2019)**, xuất 2 file sau vào `app/src/main/assets/`:
  - `yolov11n_adas_fp16.tflite`
  - `vn_tsr_classifier.tflite`
  Bạn có thể chạy script `scripts/prepare_models.sh` hoặc `python3 ai_models/export_models.py`.

## 3. Chạy thử ngay trên máy tính với Android Auto DHU (Desktop Head Unit)
1. Cài đặt **Desktop Head Unit** trong Android Studio SDK Manager (*SDK Tools -> Android Auto Desktop Head Unit Emulator*).
2. Cắm điện thoại Android (đã bật USB Debugging) và cài app qua nút **Run** của Android Studio. Mở app trên điện thoại 1 lần để cấp quyền **Camera** và **Vị trí chính xác (GPS)**.
3. Trên điện thoại, mở **Cài đặt -> Android Auto -> cuộn xuống bấm 10 lần vào mục Phiên bản (Version)** để bật **Chế độ nhà phát triển (Developer Mode)** -> bấm dấu 3 chấm góc trên phải -> chọn **Start head unit server**.
4. Trên máy tính, chạy lệnh:
   ```bash
   adb forward tcp:5277 tcp:5277
   ~/Android/Sdk/extras/google/auto/desktop-head-unit
   ```
5. Trên màn hình giả lập DHU, vào danh mục bản đồ/dẫn đường và chọn **VisionDrive ADAS** để thấy cảnh 3D Tesla FSD render ở 60 FPS qua OpenGL ES 3.0.

## 4. Chạy trên màn hình ô tô thực tế
Vì app cài trực tiếp từ Android Studio (sideload) chưa qua Google Play, bạn cần bật một tùy chọn trên điện thoại:
1. Mở cài đặt **Android Auto** trên điện thoại -> bật **Chế độ nhà phát triển** (như bước 3).
2. Bấm menu 3 chấm -> **Cài đặt nhà phát triển (Developer settings)** -> tích chọn **Nguồn không xác định (Unknown sources)**.
3. Cắm điện thoại vào cổng USB Android Auto của xe (hoặc kết nối Android Auto không dây), gắn điện thoại chắc chắn lên giá đỡ taplo/kính lái hướng camera sau thẳng về phía đường, sau đó mở **VisionDrive ADAS** trên màn hình xe.
4. Màn hình điện thoại sẽ tự động giảm độ sáng tối thiểu (OLED Dimming) để chống quá nhiệt và tiết kiệm pin khi đang chiếu 3D lên màn hình xe.
