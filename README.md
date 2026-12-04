# N6 — Phần mềm Quản lý & Giảng dạy hỗ trợ Giáo viên

<p align="center">
  <img src="Logo_PhanMem.png" alt="Logo phần mềm" width="420">
</p>

Dự án cuối kỳ môn **Công nghệ Phần mềm**, nhóm 6. Khoa Công nghệ Thông tin, Trường Đại học Tôn Đức Thắng.
**Giảng viên hướng dẫn:** ThS. Võ Hoàng Quân

Ứng dụng desktop (C# WinForms, .NET Framework 4.7.2, SQL Server) giúp giáo viên giảm thời gian nhập liệu thủ công
và quản lý lớp học trực quan hơn. Ứng dụng cũng có các mini-game để tạo không khí sinh động trong giờ học.
Tính năng nổi bật:
- Điểm danh bằng **mã QR qua webcam**.
- **Ghi chú bằng giọng nói tiếng Việt** (Whisper, chạy offline).
- **Dự đoán học sinh có nguy cơ** bằng mô hình ONNX.
- 10 mini-game dùng ngay trên lớp.

---

## Mục lục

1. [Chức năng](#1-chức-năng)
2. [Công nghệ](#2-công-nghệ)
3. [Cấu trúc repo](#3-cấu-trúc-repo)
4. [Cài đặt và chạy](#4-cài-đặt-và-chạy)
5. [Kiểm thử](#5-kiểm-thử)
6. [Thành viên](#6-thành-viên)

---

## 1. Chức năng

Phần mềm có hai vai trò, mỗi vai trò có một giao diện riêng sau khi đăng nhập.

### Giáo viên

| Mục | Chức năng |
|---|---|
| 🏠 **Trang chủ** | Tổng quan nhanh, các thẻ truy cập tới từng chức năng |
| 👨‍🎓 **Quản lý lớp học** | Danh sách học sinh, nhập điểm. **Điểm danh thủ công** hoặc **điểm danh QR** (quét mã học sinh bằng webcam). **Quỹ lớp**: tạo khoản thu/chi, theo dõi tình trạng đóng tiền (dành cho GVCN) |
| ☁️ **Thời khóa biểu** | Xem lịch dạy theo tuần, gắn ghi chú cho từng tiết, import thời khóa biểu từ Excel |
| 📑 **Quản lý tài liệu** | Lưu và xem tài liệu giảng dạy (có xem PDF ngay trong ứng dụng), chia sẻ tài liệu cho giáo viên khác |
| 🎮 **Mini-games** | 10 trò chơi tương tác (xem bên dưới). Giáo viên tự nhập bộ câu hỏi hoặc import từ Excel |
| 📊 **Báo cáo** | Bảng điểm học kỳ, báo cáo chuyên cần, báo cáo tháng. Xuất ra **Excel** hoặc **PDF** |
| ✨ **Phân tích AI** | Phát hiện học sinh điểm thấp, điểm biến động bất thường, học sinh xuất sắc. Thống kê chuyên cần, so sánh giữa các lớp. **Dự đoán điểm cuối kỳ** để cảnh báo sớm học sinh cần hỗ trợ |
| 👤 **Hồ sơ cá nhân** | Cập nhật thông tin, ảnh đại diện, đổi mật khẩu |

**Thanh công cụ nổi** (Assistive Menu) luôn hiện trên màn hình trong giờ dạy:
- ⏰ **Hẹn giờ:** đồng hồ đếm ngược cho tiết học, có cảnh báo trước khi hết giờ.
- 🖊️ **Bảng trắng:** vẽ và viết tự do.
- 🎤 **Ghi chú học sinh:** ghi âm tiếng Việt và tự chuyển thành văn bản bằng Whisper, chạy offline.
- 📝 **Ghi chú TKB:** ghi chú nhanh cho tiết học.

**Mini-games:** Quiz nhanh · Gọi tên ngẫu nhiên (vòng quay may mắn) · Flashcard · Ghép chữ đoán hình · Nghe – chọn hình · Sắp xếp câu ·
Điền từ · Lật thẻ · Random số · Pass a ball.

### Admin

| Mục | Chức năng |
|---|---|
| 👨‍🏫 **Quản lý Giáo viên** | Duyệt tài khoản đăng ký mới (tự gửi email thông báo), phân công giảng dạy và chủ nhiệm, import bảng phân công từ Excel |
| 🏫 **Quản lý Lớp học** | Tạo lớp, thêm và chuyển học sinh giữa các lớp, import danh sách học sinh theo lớp hoặc theo khối từ Excel |
| 🎓 **Quản lý Trường học** | Quản lý môn học. **Khóa/mở nhập điểm** theo thời hạn. **Xét lên lớp / lưu ban** cuối năm. **Kho lưu trữ** điểm các năm cũ |
| 📊 **Báo cáo Admin** | Thống kê tổng hợp theo khối và lớp, xem hồ sơ học sinh |

### Tài khoản

- Giáo viên tự **đăng ký** tài khoản, sau đó Admin phải duyệt thì mới đăng nhập được.
- **Quên mật khẩu:** hệ thống gửi mã **OTP** qua email, mã có thời hạn.
- Có giao diện **sáng/tối** (nút 🌙).

---

## 2. Công nghệ

| Thành phần | Thư viện |
|---|---|
| Giao diện | WinForms, Bunifu UI, FontAwesome.Sharp |
| Cơ sở dữ liệu | SQL Server (ADO.NET), stored procedure và trigger trong `data.sql` |
| Biểu đồ | LiveCharts, ScottPlot |
| Excel / PDF | EPPlus, ExcelDataReader, PdfSharp, PdfiumViewer |
| Điểm danh QR | AForge.Video.DirectShow (webcam), ZXing.Net (đọc mã QR) |
| Giọng nói | NAudio (ghi âm), Whisper.net với mô hình `ggml-base.bin` |
| Dự đoán | Microsoft.ML.OnnxRuntime với mô hình `student_g3_predictor.onnx` |
| Email | System.Net.Mail (SMTP Gmail) |
| Kiểm thử | MSTest, Moq, FluentAssertions, coverlet |

**Mô hình dự đoán** (`AIAnalyzer.cs`) nhận 4 đặc trưng: điểm G1, điểm G2, số cột điểm thấp và số buổi vắng.
Đầu ra là điểm cuối kỳ dự đoán (G3). Học sinh có điểm dự đoán thấp được đưa vào danh sách cần hỗ trợ, kèm môn học cần chú ý.

---

## 3. Cấu trúc repo

```
.
├─ N6.sln
├─ Logo_PhanMem.png
├─ N6/                              project chính (WinForms)
│   ├─ Program.cs                   vòng đăng nhập → MenuAdmin (admin) hoặc menu/Dashboard (giáo viên)
│   ├─ login.cs, LoginDialog.cs, TeacherRegistrationForm.cs, ForgotPasswordForm.cs
│   ├─ menu.cs                      giao diện giáo viên, nạp các UC_* theo mã CN1–CN8
│   ├─ MenuAdmin.cs                 giao diện admin
│   ├─ UC_*.cs                      từng chức năng (Home, QuanLyLop, ThoiKhoaBieu, QuanLyTaiLieu,
│   │                               MiniGames, Baocao, PhanTichAI, QuanLyGiaoVien, QuanLyLopHocSinh,
│   │                               QuanLyTruongHoc, BaoCao_Admin)
│   ├─ frmAssistiveMenu.cs          thanh công cụ nổi; frmTimerPopup, PopupWhiteboard, frmGhiChuHocSinh, frmGhiChuTKB
│   ├─ DatabaseHelper.cs            toàn bộ truy vấn SQL Server
│   ├─ AIAnalyzer.cs                các thuật toán phân tích và dự đoán (không phụ thuộc UI)
│   ├─ EmailHelper.cs, ExportHelper.cs, ExcelHelper.cs
│   ├─ MiniGames/
│   │   ├─ Base/                    form game cơ sở, nhạc nền
│   │   ├─ Games/                   10 mini-game
│   │   ├─ Input/                   form nhập dữ liệu câu hỏi cho game
│   │   └─ Data/                    lưu và đọc dữ liệu game
│   ├─ Resources/                   hình ảnh, âm thanh
│   ├─ data/.../data.sql            script tạo CSDL: bảng, dữ liệu mẫu, stored procedure, trigger
│   ├─ ggml-base.bin                mô hình Whisper (Git LFS, ~148 MB)
│   ├─ student_g3_predictor.onnx    mô hình dự đoán điểm
│   └─ App.config                   chuỗi kết nối CSDL, cấu hình SMTP
└─ N6.Tests/                        unit test và integration test
```

---

## 4. Cài đặt và chạy

### Yêu cầu

- Windows 10/11
- **Visual Studio 2022**, có workload *.NET desktop development* (.NET Framework 4.7.2)
- **SQL Server** (Express hoặc Developer) và SQL Server Management Studio
- **Git LFS**, để tải mô hình Whisper `ggml-base.bin`
- Webcam: chỉ cần cho điểm danh QR. Micro: chỉ cần cho ghi chú bằng giọng nói.

### Bước 1. Clone repo

```bash
git lfs install
git clone https://github.com/minhkhang-it/CNPM-N6-TDTU-2025.git
cd CNPM-N6-TDTU-2025
```

Nếu đã clone trước khi cài Git LFS, file `ggml-base.bin` chỉ là một file text vài trăm byte. Khi đó chạy thêm `git lfs pull` trong thư mục repo.

### Bước 2. Tạo cơ sở dữ liệu

Mở `N6/data/quanlilophoc_giạngday/quanlilophoc_giạngday/data.sql` trong SSMS và chạy toàn bộ script (F5).
Script tạo database `quanlilophoc_giangday`, gồm các bảng, dữ liệu mẫu (môn học, mini-game, thời hạn nhập điểm), stored procedure và trigger.

Ứng dụng kết nối tới SQL Server bằng chuỗi sau (trong `N6/App.config`, mục `ConnectionString`):

```
Data Source=(local);Initial Catalog=quanlilophoc_giangday;Integrated Security=True;
```

Nếu SQL Server của bạn dùng instance có tên, ví dụ SQL Express, sửa `(local)` thành `.\SQLEXPRESS`.

### Bước 3. Cấu hình email (cho chức năng quên mật khẩu)

Trong `N6/App.config`, mục `<appSettings>`:

```xml
<add key="SmtpEmail"    value="email-gui@gmail.com" />
<add key="SmtpPassword" value="app-password-16-ky-tu" />
<add key="AdminEmail"   value="email-admin@gmail.com" />
```

`SmtpPassword` là **App Password** của Gmail (tạo trong phần bảo mật tài khoản Google, yêu cầu bật xác minh 2 bước), không phải mật khẩu đăng nhập Gmail.
Nếu bỏ qua bước này, các chức năng khác vẫn chạy bình thường, chỉ không gửi được OTP.

### Bước 4. Build và chạy

1. Mở `N6.sln` bằng Visual Studio.
2. Chuột phải vào Solution, chọn **Restore NuGet Packages**.
3. Đặt `N6` làm Startup Project, chọn cấu hình **Debug | Any CPU**, rồi nhấn **F5**.

Đảm bảo `ggml-base.bin` và `student_g3_predictor.onnx` được copy vào thư mục output (`bin\Debug`).
Nếu thiếu, chức năng ghi chú giọng nói hoặc dự đoán sẽ báo không tìm thấy mô hình.

### Đăng nhập lần đầu

- **Admin:** tài khoản mẫu được tạo sẵn trong `data.sql` (bảng `Admin`). **Hãy đổi mật khẩu sau khi đăng nhập.**
- **Giáo viên:** bấm *Đăng ký* ở màn hình đăng nhập, rồi đăng nhập bằng Admin để duyệt tài khoản vừa tạo.

---

## 5. Kiểm thử

Project `N6.Tests` dùng MSTest + Moq + FluentAssertions, gồm:
- `UnitTests/Forms`: logic của từng form;
- `UnitTests/Services`: `DatabaseHelper`, `EmailHelper`, `AIAnalyzer`, `GameDataManager`, đăng nhập;
- `UnitTests/Integration`: luồng nghiệp vụ đầy đủ;
- `UnitTests/Validators`: kiểm tra dữ liệu đăng ký.

Chạy bằng **Test → Run All Tests** trong Visual Studio, hoặc:

```bash
dotnet test N6.Tests/N6.Tests.csproj --settings N6.Tests/test.runsettings
```

Các integration test cần SQL Server đã có database `quanlilophoc_giangday`.

---

## 6. Thành viên

| MSSV | Họ và tên |
|---|---|
| 52300118 | Phạm Văn Minh Khang |
| 52300112 | Dương Gia Huy |
| 52300116 | Lâm Vĩ Khang |
| 52300007 | Bùi Gia Bảo |
| 52200310 | Trần Nhật Trường |

Giảng viên hướng dẫn: **ThS. Võ Hoàng Quân**
