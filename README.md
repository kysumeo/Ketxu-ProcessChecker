# Ketxu's Tools - Process Checker

Công cụ giám sát tiến trình Windows nhẹ, viết bằng native C++17 (Win32 / GDI+), giao diện **Fluent Dark 2 cột** kết hợp luật phân tích hành vi tại chỗ, tra cứu **VirusTotal** và phân tích mã độc bằng **AI (Gemini / OpenAI-compatible)**.

[![Download Latest Release](https://img.shields.io/github/v/release/kysumeo/Ketxu-ProcessChecker?label=T%E1%BA%A3i%20b%E1%BA%A3n%20m%E1%BB%9Bi%20nh%E1%BA%A5t&style=for-the-badge&color=0078D4)](https://github.com/kysumeo/Ketxu-ProcessChecker/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(x64)-202026?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-Freeware-10A37F?style=for-the-badge)](LICENSE)


---
<img width="1380" height="820" alt="1" src="https://github.com/user-attachments/assets/1647acdd-3287-4236-bea1-0d9c39774cf4" />

<img width="372" height="163" alt="2" src="https://github.com/user-attachments/assets/15b61c3c-5148-483f-a6fa-addb37783394" />

<img width="850" height="615" alt="3" src="https://github.com/user-attachments/assets/936673fc-c26f-4b8a-8996-58345a6136eb" />

<img width="558" height="327" alt="4" src="https://github.com/user-attachments/assets/b504f21f-da95-41cb-88fb-a6fdeb54fc72" />
<img width="566" height="659" alt="5" src="https://github.com/user-attachments/assets/1368b1cc-0ea3-4464-8d09-2f19aa43854d" />


## Tải xuống

Tải trực tiếp file thực thi mới nhất (chạy ngay, không cần cài đặt):

👉 **[Tải bản Latest Release tại đây](https://github.com/kysumeo/Ketxu-ProcessChecker/releases/latest)**

> **Lưu ý:** Ứng dụng chạy dạng single-file `.exe`. Khi cấu hình, app sẽ tự tạo các file dữ liệu đi kèm (`config.ini`, `whitelist.dat` đã mã hóa và thư mục `logs\`) ngay trong thư mục chứa file `.exe`.

---

## Tính năng chính

* **Giám sát thời gian thực (Hybrid):** Kết hợp bắt sự kiện tạo tiến trình tức thì qua WMI (`Win32_ProcessStartTrace`) và quét nền định kỳ 30 giây để kiểm tra kết nối mạng TCP mới phát sinh.
* **Giao diện Fluent Dark 2 cột:** Danh sách tiến trình bên trái (hiển thị icon `.exe`, kéo rộng cột, tooltip khi đường dẫn dài) và bảng Chi tiết bên phải dễ đọc.
* **Tích hợp AI phân tích tiến trình & file:**
  * Hỗ trợ **Google Gemini API** (miễn phí, tự động dò và xoay vòng model còn sống khi gặp lỗi 404/429/503) hoặc bất kỳ API chuẩn OpenAI nào (OpenAI, DeepSeek, Groq...).
  * Hỗ trợ gửi nội dung file trực tiếp cho AI kiểm tra mã độc: đọc tối đa **1.000 dòng (trần 100 KB)** với file mã nguồn/văn bản (`.bat`, `.ps1`, `.lsp`, `.cpp`, `.py`, `.js`...) hoặc trích xuất **1 KB Hex Header + Strings** với file nhị phân (`.exe`, `.dll`...).
* **Tra cứu VirusTotal nhanh:** Tính SHA-256 tại chỗ và tra cứu qua API. Nếu file chưa có trên hệ thống (HTTP 404), app hỗ trợ mở nhanh trang Upload và trỏ sẵn file trong Explorer để kéo thả.
* **Menu chuột phải Windows (Single Instance):** Tích hợp 2 nút *Hỏi AI về file này* và *Check VirusTotal file này* ngoài Explorer, tự đẩy kết quả về đúng 1 cửa sổ đang chạy mà không mở thêm tiến trình thừa.
* **Thông báo Toast thông minh:** Tự động lọc bớt các tiến trình hệ thống/nền ồn ào và tiến trình con cùng tên (như tab trình duyệt), nhưng luôn bật cảnh báo ngay khi có tiến trình đạt điểm khả nghi `≥ 2`.
* **Bảo mật cấu hình:** Toàn bộ API Key (`config.ini`) và danh sách tin cậy (`whitelist.dat`) đều được mã hóa bằng **Windows DPAPI** gắn với tài khoản Windows hiện tại.

---

## Cách thức hoạt động

1. **Thu thập & Cache thông minh:**
   * Dùng `CreateToolhelp32Snapshot`, `NtQuerySystemInformation` (lấy `CreateTime` toàn hệ thống kể cả khi chưa có quyền Admin để lọc chính xác PID tái sử dụng) và `GetExtendedTcpTable`.
   * Cache thông tin tiến trình theo cặp `(PID, CreateTime)` trên 1 luồng nền duy nhất để giảm tải CPU/RAM; chỉ kiểm tra sâu khi có tiến trình mới khởi chạy.
2. **Chấm điểm luật local (Heuristic):**
   * Chạy từ thư mục nhạy cảm (`Temp`, `AppData\Roaming`, `Downloads`, `Users\Public`, `ProgramData`...).
   * Giả mạo tên tiến trình hệ thống (`svchost.exe`, `lsass.exe`...) sai đường dẫn, tên gần giống (typosquat), hoặc đuôi kép giả tài liệu (`.pdf.exe`, `.docx.exe`...).
   * Quan hệ cha – con bất thường (ví dụ: Office/PDF sinh ra `cmd.exe`/`powershell.exe`, hoặc tiến trình hệ thống sai Parent).
   * Dòng lệnh (Command Line) chứa dấu hiệu tấn công: PowerShell `-enc`, tải mã từ mạng (`DownloadString`, `certutil`, `bitsadmin`), chạy ẩn, xóa backup/recovery (`vssadmin delete`, `bcdedit`).
   * Mở cổng nghe lạ từ thư mục đáng ngờ hoặc kết nối ra IP công cộng qua cổng không phổ biến.
3. **Phân tầng cảnh báo:**
   * `0 – 1`: Bình thường
   * `2`: Thấp
   * `3 – 4`: Trung bình
   * `≥ 5`: Cao

---

## Hướng dẫn sử dụng

1. **Chạy ứng dụng:** Mở `Ketxu_Tools_ProcessChecker.exe`.
   * Để đọc đầy đủ đường dẫn và Command Line của các tiến trình hệ thống, bấm nút **`🛡 Chạy Admin`** ở góc phải thanh tiêu đề.
2. **Cài đặt API Key (Tùy chọn):**
   * Bấm **Cài đặt** $\rightarrow$ dán **Gemini API Key** và/hoặc **VirusTotal API Key** (có sẵn link lấy key miễn phí trong form).
   * Khi điền đủ key tương ứng, 2 tùy chọn đăng ký **Menu chuột phải** sẽ tự sáng lên để bạn tick chọn.
   * Có thể bật **Khởi động cùng Windows** (đăng ký qua Task Scheduler quyền cao nhất, tự thu xuống khay hệ thống khi mở máy).
   * Bấm **Lưu & Mã hóa**.
3. **Thao tác với tiến trình:**
   * Chọn một tiến trình ở bảng trái để xem đường dẫn, Command Line, thời điểm khởi tạo tiến trình/tiến trình cha và lý do chấm điểm.
   * Dùng các nút trong khung Chi tiết bên phải: **Hỏi AI**, **Quét VT**, **Thư mục**, **Whitelist**, **Kill**, hoặc **Xuất log** (lưu file báo cáo vào thư mục `logs\`).
   * Bấm **`▾ Thu khay`** để thu gọn app xuống khay hệ thống (System Tray).

---

## Lưu ý bảo mật

* Công cụ đóng vai trò **hỗ trợ phát hiện sớm và điều tra nhanh (Triage)**, không thay thế phần mềm Antivirus/EDR chuyên dụng.
* Khi sử dụng tính năng **Hỏi AI về file này**, nội dung trích xuất từ file sẽ được gửi tới nhà cung cấp API AI bạn cấu hình — tránh gửi các file chứa mật khẩu, khóa bí mật hoặc dữ liệu nhạy cảm.
* File `config.ini` và `whitelist.dat` được mã hóa bằng Windows DPAPI nên chỉ giải mã được trên đúng máy tính và tài khoản Windows đã tạo ra nó.

---

## Giấy phép

Phần mềm được phát hành miễn phí dưới dạng bản thực thi (Freeware). Xem chi tiết tại [LICENSE](LICENSE).
