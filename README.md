<div align="center">

![Banner lhtPDF](assets/branding/lhtpdf-banner.png)

# lhtPDF

### Làm việc với PDF đơn giản hơn

**Ứng dụng đọc, chỉnh sửa và xử lý tài liệu PDF dành cho Windows, hỗ trợ tiếng Việt.**

![Phiên bản](https://img.shields.io/github/v/release/lht99/lhtPDF?label=Version)
![Total Downloads](https://img.shields.io/github/downloads/lht99/lhtPDF/total?style=flat-square&color=blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE-MIT)
[![Apache](https://img.shields.io/badge/License-Apache_2.0-green)](LICENSE-APACHE)

**[TẢI LHTPDF](https://github.com/lht99/lhtPDF/releases/latest)** |
**[TRANG CHỦ](https://letuan.io.vn)** |
**[GÓP Ý / BÁO LỖI](https://github.com/lht99/lhtPDF/issues)**

</div>

---

## Giới thiệu

**lhtPDF** là ứng dụng Windows giúp người dùng mở, xem, chỉnh sửa và xử lý tài liệu PDF.

Phần mềm được phát triển dựa trên dự án mã nguồn mở [PdfCraft](https://github.com/storytold/pdfcraft), với bộ nhận diện lhtPDF và giao diện hỗ trợ tiếng Việt.

Một số chức năng phụ thuộc vào phiên bản ứng dụng và các thành phần được đóng gói.

## Tính năng nổi bật

| Tính năng | Mô tả |
| --- | --- |
| 📖 Đọc PDF | Mở và xem tài liệu PDF |
| ✏️ Chỉnh sửa | Chỉnh sửa và chú thích tài liệu |
| 📑 Quản lý trang | Sắp xếp, ghép và tách PDF |
| 📝 Biểu mẫu | Làm việc với biểu mẫu PDF |
| 🔍 OCR | Nhận dạng văn bản trong tài liệu |
| 📤 Xuất PDF | Xử lý và xuất tài liệu PDF |
| 🌐 Tiếng Việt | Giao diện tiếng Việt và tiếng Anh |

## Biểu tượng tài liệu

<div align="center">

<img src="assets/branding/lhtpdf-document-icon.png" alt="Biểu tượng tài liệu lhtPDF" width="180">

</div>



## Tải về
<!-- LHTPDF_DOWNLOAD_START -->
| Tệp | Mô tả |
| --- | --- |
| [Tải MSI Installer](https://github.com/lht99/lhtPDF/releases/download/26.12.23/lhtPDF-26.12.23-windows-x64.msi) | Cài đặt lhtPDF trên Windows |
| [Tải Portable ZIP](https://github.com/lht99/lhtPDF/releases/download/26.12.23/lhtPDF-26.12.23-windows-x64-portable.zip) | Giải nén và chạy ứng dụng |
<!-- LHTPDF_DOWNLOAD_END -->

### Lưu ý Windows SmartScreen

Ứng dụng có thể chưa được ký số bằng chứng thư được Windows tin cậy, vì vậy Windows SmartScreen có thể hiển thị cảnh báo.

Chỉ tải phần mềm từ kho GitHub chính thức hoặc website dự án. Nên kiểm tra mã SHA-256 trước khi sử dụng.

## Lịch sử phát hành

<!-- LHTPDF_RELEASE_HISTORY_START -->
### [26.12.23](https://github.com/lht99/lhtPDF/releases/tag/26.12.23) — 2026-12-18 (Stable)

- Kiểm tra cập nhật hiển thị trước ghi chú phát hành khi có bản mới. Nút Tải xuống lấy link trực tiếp đến tệp MSI hoặc Portable phù hợp từ GitHub Releases.
- About hiển thị tên, ngày phát hành và ghi chú theo tag của phiên bản đang chạy.
- Xem trước khi in hỗ trợ zoom từ 100% đến 300% và tăng độ phân giải theo mức zoom. Tỷ lệ bản in giữ nguyên.
- [Tải MSI](https://github.com/lht99/lhtPDF/releases/download/26.12.23/lhtPDF-26.12.23-windows-x64.msi)
- [Tải Portable ZIP](https://github.com/lht99/lhtPDF/releases/download/26.12.23/lhtPDF-26.12.23-windows-x64-portable.zip)

### [26.12.22](https://github.com/lht99/lhtPDF/releases/tag/26.12.22) — 2026-12-18 (Stable)

- Chữ PDF rõ hơn khi đọc và phóng to. Vùng đọc render theo kích thước pixel thực trên màn hình khi có thể, giảm nội suy làm mềm viền chữ.
- Tùy chỉnh thanh công cụ. Bấm nút + để tìm, thêm hoặc gỡ công cụ. Kéo thả để đổi thứ tự. Nút Xoay trang có sẵn cạnh Crop.
- Dễ thao tác hơn. Tăng kích thước menu khi bôi đen văn bản, các nút Lưu, In, Tìm kiếm và ba nút cạnh Support. Hộp thoại In có vùng xem trước rộng hơn. Thông b...
- [Tải MSI](https://github.com/lht99/lhtPDF/releases/download/26.12.22/lhtPDF-26.12.22-windows-x64.msi)
- [Tải Portable ZIP](https://github.com/lht99/lhtPDF/releases/download/26.12.22/lhtPDF-26.12.22-windows-x64-portable.zip)

### [26.12.20](https://github.com/lht99/lhtPDF/releases/tag/26.12.20) — 2026-12-18 (Pre-release)

- Cập nhật nền tảng lên upstream v0.23.2, sử dụng nguyên bộ font và bản dịch của upstream.
- Khôi phục icon lhtPDF cổ điển với chữ PDF trắng trên nền đỏ. Icon xuất hiện ngay bên trái nút Home trong cửa sổ ứng dụng.
- Tinh gọn hộp thoại About. Bỏ mục Contributions, các nhãn thương hiệu cũ và liên kết Discord. Kênh hỗ trợ chính thức là letuan.io.vn.
- [Tải MSI](https://github.com/lht99/lhtPDF/releases/download/26.12.20/lhtPDF-26.12.20-windows-x64.msi)
- [Tải Portable ZIP](https://github.com/lht99/lhtPDF/releases/download/26.12.20/lhtPDF-26.12.20-windows-x64-portable.zip)
<!-- LHTPDF_RELEASE_HISTORY_END -->

## Hướng dẫn sử dụng

**Bản cài đặt MSI:** Tải tệp MSI, mở tệp và làm theo hướng dẫn cài đặt.

**Bản Portable:** Tải ZIP, giải nén và chạy ứng dụng trong thư mục đã giải nén.

## Biên dịch từ mã nguồn

### Yêu cầu

- Rust stable với Windows MSVC target.
- Visual Studio C++ Build Tools.
- Windows SDK.
- WiX Toolset 5.0.2 để đóng gói MSI.
- Kết nối Internet khi cần tải tài nguyên mô hình OCR.

### Build ứng dụng

    cargo build --locked --release --target x86_64-pc-windows-msvc -p pdfcraft -p pdfcraft-cli

### Đóng gói Windows MSI và Portable

    powershell.exe -NoProfile -ExecutionPolicy Bypass -File packaging/windows/package.ps1 -Arch x64

Tên crate Rust nội bộ vẫn được giữ là `pdfcraft` để tương thích với mã nguồn gốc.

## Ghi công dự án gốc

lhtPDF là dự án phát triển độc lập dựa trên mã nguồn mở **PdfCraft**.

**Dự án gốc:** https://github.com/storytold/pdfcraft

Xin chân thành cảm ơn các tác giả, nhà phát triển và cộng đồng đóng góp cho PdfCraft đã xây dựng và chia sẻ nền tảng mã nguồn mở.

Các thông báo bản quyền, ghi công tác giả và giấy phép liên quan được giữ nguyên.

Tài liệu tham khảo:

- [README dự án gốc](README-UPSTREAM.md)
- [Thông tin ghi công](ATTRIBUTION.md)
- [Thông báo bản quyền](NOTICE)

lhtPDF không phải bản phát hành chính thức của ArtCraft. Tên thương mại, nhãn hiệu và logo ArtCraft không thuộc phạm vi giấy phép mã nguồn.

## Giấy phép

Mã nguồn nền tảng PdfCraft được cấp phép kép:

- [MIT License](LICENSE-MIT)
- [Apache License 2.0](LICENSE-APACHE)

Các thành phần bên thứ ba tuân theo giấy phép tương ứng.

## Liên hệ và hỗ trợ

**Website:** https://letuan.io.vn

**GitHub:** https://github.com/lht99/lhtPDF

**Góp ý và báo lỗi:** https://github.com/lht99/lhtPDF/issues

---

<div align="center">

**lhtPDF — Làm việc với PDF đơn giản hơn**

</div>
