# ML Office

**Soạn tài liệu, chuẩn bị bài dạy và xử lý công việc văn phòng trong một ứng dụng.** ML Office kết hợp văn bản, bảng tính, trình chiếu, PDF/OCR, thời khóa biểu, ngân hàng câu hỏi và trợ lý ML AI.

Các công cụ Office cục bộ được dùng miễn phí, không giới hạn thời gian. **ML +** và **ML Ultra** là các gói AI riêng.

## Tải ML Office 0.4.1

Bộ phát hành `v0.4.1` tập hợp các bản x64 cho macOS Intel, Windows và Linux tại [trang Releases](https://github.com/tranbao209/ml-office-releases/releases/tag/v0.4.1). Chọn đúng tệp theo hệ điều hành và đối chiếu SHA-256 trong `SHA256SUMS.txt`. Phạm vi kiểm thử và trạng thái ký mã được ghi trong ghi chú phát hành.

| Hệ điều hành | Tệp |
| --- | --- |
| macOS Intel · x64 | [Bộ cài DMG](https://github.com/tranbao209/ml-office-releases/releases/download/v0.4.1/ML-Office-0.4.1-mac-x64.dmg) · [ZIP](https://github.com/tranbao209/ml-office-releases/releases/download/v0.4.1/ML-Office-0.4.1-mac-x64.zip) |
| Windows · x64 | [Bộ cài EXE](https://github.com/tranbao209/ml-office-releases/releases/download/v0.4.1/ML-Office-Setup-0.4.1-win-x64.exe) |
| Linux desktop · x64 | [AppImage](https://github.com/tranbao209/ml-office-releases/releases/download/v0.4.1/ML-Office-0.4.1-linux-x86_64.AppImage) |

Apple Silicon/ARM64 không nằm trong bộ tệp 0.4.1 này. Bản ARM64 0.3.2 vẫn ở [bản phát hành trước](https://github.com/tranbao209/ml-office-releases/releases/tag/v0.3.2).

[Xem ghi chú phát hành](https://github.com/tranbao209/ml-office-releases/releases/tag/v0.4.1) · [Mã kiểm tra SHA-256](https://github.com/tranbao209/ml-office-releases/releases/download/v0.4.1/SHA256SUMS.txt)

## Làm được gì?

- **Văn bản, bảng tính, trình chiếu:** tạo, mở và chỉnh sửa tài liệu Office trong nhiều tab; dùng mẫu Word và PowerPoint để bắt đầu công việc.
- **PDF và OCR:** trích chữ tiếng Việt/Anh từ PDF hoặc ảnh scan, xử lý PDF và xuất Word để biên tập tiếp.
- **Thời khóa biểu:** nhập Excel hoặc ảnh, chọn buổi, hợp nhất lịch sáng/chiều, lọc theo giáo viên/lớp và chỉnh sửa tiết.
- **Soạn bài và đề kiểm tra:** quản lý ngân hàng câu hỏi, trộn/xuất đề Word, tạo phiếu bài tập và tổ chức trò chơi học tập.
- **ML AI:** hỏi đáp, tóm tắt, dịch, soạn tài liệu, tạo câu hỏi và mindmap theo yêu cầu và nội dung người dùng cung cấp.

## Những thay đổi của 0.4.1

AI được cập nhật để đọc nội dung có kiểm tra phiên tài liệu, nạp hướng dẫn phù hợp với yêu cầu và hiển thị bản xem trước khi đề xuất thay thế vùng chọn Word. Người dùng bấm **Áp dụng** để thực hiện thay đổi.

Bản này cũng bổ sung luồng đọc XLS cũ cho thời khóa biểu và AI, hủy được tiến trình chuyển XLS khi dừng tác vụ, cập nhật xử lý PDF/OCR và bộ mẫu tài liệu.

## Cài đặt

**Windows:** tải đúng EXE x64 trong release, đối chiếu SHA-256 rồi chạy trình cài đặt. Bộ cài 0.4.1 chưa ký Authenticode; Windows có thể hiện cảnh báo khi mở.

**macOS Intel:** tải DMG hoặc ZIP x64, thoát ML Office đang chạy, rồi chép cả ứng dụng **ML Office** vào **Applications**. Không chép đè riêng `app.asar`. Bản macOS 0.4.1 chưa ký mã và chưa được Apple notarize.

**Linux:** sau khi tải đúng AppImage từ release và đối chiếu SHA-256:

```sh
chmod +x ML-Office-0.4.1-linux-x86_64.AppImage
./ML-Office-0.4.1-linux-x86_64.AppImage
```

Cần môi trường Linux desktop và thư viện hệ thống phù hợp với Electron/converter đi kèm. Bản Linux đã qua kiểm thử tự động và smoke ứng dụng đóng gói trên Ubuntu 22.04 x64; kết quả này chưa xác nhận tương thích với mọi bản phân phối. Xem ghi chú phát hành để biết phạm vi kiểm thử và trạng thái ký mã Windows.

## Dữ liệu và AI

Tài liệu, câu hỏi và thời khóa biểu được lưu trên máy. Office và OCR cục bộ không yêu cầu đăng nhập. Các chức năng AI trực tuyến, tìm kiếm web, kho cộng đồng và học liệu online cần mạng; nội dung phục vụ yêu cầu được chuyển đến dịch vụ tương ứng khi sử dụng. Có thể cấu hình nhà cung cấp hoặc máy chủ cục bộ được ứng dụng hỗ trợ; hạn mức phụ thuộc dịch vụ đó.

Hướng dẫn nghiệp vụ chỉ giúp AI làm đúng công việc, không cấp quyền chạy script hoặc truy cập tệp tùy ý. Với sửa vùng chọn Word, cần xem bản đề xuất và bấm **Áp dụng**. Hãy kiểm tra kết quả AI/OCR trước khi sử dụng, nhất là số liệu, căn cứ và bảng từ tài liệu scan. Không cam kết tương thích Microsoft Office hay độ chính xác OCR/AI 100%.

## Công nghệ và thành phần đi kèm

ML Office 0.4.1 dùng giao diện Electron/React/TypeScript, các mô-đun xử lý bằng Rust và trình soạn thảo Libera tích hợp. Bộ cài có phân phối thành phần từ Libera Suite, Euro-Office/ONLYOFFICE và các thư viện khác; không phải ứng dụng viết thuần Rust.

Thông tin ghi công, giấy phép và nguồn converter được đóng gói cùng ứng dụng; xem `THIRD_PARTY_NOTICES.md` và thư mục `payload/licenses` trong Resources của bộ cài. Mỗi thành phần giữ giấy phép riêng.

Kho này giới thiệu và phân phối bộ cài; mã nguồn phát triển được quản lý riêng tư. Khi báo lỗi, cung cấp phiên bản, hệ điều hành và bước tái hiện; tránh gửi khóa API hoặc tài liệu chứa dữ liệu cá nhân.
