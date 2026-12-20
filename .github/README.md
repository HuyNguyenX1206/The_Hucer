# The Hucer

Kho làm việc của nhóm phát triển **The Hucer** trên Unity 6000.4.7f1. Nhóm đang ghép các phần từ [bản gốc v0.1.0](https://github.com/Khanhshn/THE-HUCER/tree/0e30e85aa1f2e78064cf6c892c8d99de101884be). Mỗi thành viên dùng tài khoản riêng và gửi một pull request (PR) để nhóm kiểm tra trước khi ghép vào `main`.

[Tải bản Windows đã phát hành](https://github.com/Khanhshn/THE-HUCER/releases/tag/v0.1.0) · [Xem các PR của nhóm](https://github.com/Khanhshn/The_Hucer/pulls)

## Đưa phần của bạn lên GitHub

**Dùng gói có chữ GitHub trong tên.** Giải nén gói của bạn, mở `DOC_TRUOC.txt` để biết tên nhánh, số tệp và phần việc được phân công. Để gửi tệp lần đầu, bạn chỉ cần GitHub Desktop và trình duyệt.

### 1. Tạo bản sao bằng tài khoản cá nhân

- Đăng nhập [GitHub](https://github.com) và [GitHub Desktop](https://desktop.github.com/) bằng tài khoản của bạn.
- Vào [Khanhshn/The_Hucer](https://github.com/Khanhshn/The_Hucer). Nếu chưa có quyền ghi, chọn **Fork → Create fork**, để chủ sở hữu là tài khoản của bạn. Nếu bạn đã có fork, mở fork đó và đồng bộ nhánh `main` trước khi bắt đầu.
- Chủ repo và người có quyền ghi có thể dùng trực tiếp kho nhóm và tạo nhánh riêng ở bước 2.

### 2. Clone về máy và tạo nhánh

1. Trên trang fork của bạn, chọn **Code → HTTPS** và sao chép URL. Kiểm tra đúng tên tài khoản trước `/The_Hucer.git`.
2. Trong GitHub Desktop, chọn **File → Clone repository → URL**, dán URL và chọn một thư mục mới, chẳng hạn `D:\Git\The_Hucer`. Bấm **Clone**. Nếu được hỏi mục đích của fork, chọn **To contribute to the parent project**.
3. Từ nhánh `main`, bấm **Current branch → New branch**. Nhập tên nhánh ghi trong `DOC_TRUOC.txt` rồi chọn **Create branch**.

### 3. Chép tệp vào đúng chỗ

Trong GitHub Desktop chọn **Repository → Show in Explorer**. Mở thêm cửa sổ thứ hai tại thư mục `Nguon` của gói đã giải nén.

- **Chép các mục bên trong `Nguon`** vào thư mục gốc của bản clone, ngang cấp với `.gitignore`. Khi Windows hỏi ghép các thư mục trùng tên, chọn ghép. Nếu có tệp cùng đường dẫn đã tồn tại, đối chiếu nội dung trước khi thay thế.
- Giữ tên thư mục, tệp và các tệp `.meta` đi kèm. Ví dụ, đường dẫn đúng là `Assets/TheHucer/Gameplay/MinhSaveGame.cs`. Nếu thấy `Nguon/Assets/...` hoặc `Assets/Assets/...`, hãy sửa lại trước khi commit.
- Để file ZIP, danh sách giao việc, `DOC_TRUOC.txt` và các bảng theo dõi ngoài repo. Chỉ đưa tài liệu trong `DeXuat` vào khi đã rà soát và ghi kết quả thực tế. Khi đó chép `Docs` bên trong `DeXuat` vào gốc repo.
- **Chờ nhóm ghép đủ các phần trước khi mở kho mới trong Unity.** Mở một dự án thiếu tài nguyên có thể sinh thêm `.meta` và gây xung đột. Dùng bản gốc đầy đủ nếu cần kiểm thử sớm.

### 4. Commit rồi đẩy nhánh

1. Mở **Changes** trong GitHub Desktop. Đối chiếu đường dẫn với `Danh_sach.csv`. Số tệp mới có thể giảm nếu một phần đã có trên nhánh. Nếu không có thay đổi, kiểm tra đúng thư mục, nhánh và phần đã được ghép.
2. Trong **Summary**, mô tả đúng công việc, ví dụ `Nhập dữ liệu vật phẩm từ v0.1.0`. Ghi thay đổi mới hoặc kết quả kiểm thử trong commit riêng nếu có.
3. Bấm **Commit to …** và kiểm tra tên nhánh riêng. Chọn **Publish branch** lần đầu, hoặc **Push origin** nếu nhánh đã có trên GitHub. Commit chỉ lưu ở máy, bước này mới đưa tệp lên GitHub.

### 5. Gửi pull request về kho nhóm

Vào [trang so sánh](https://github.com/Khanhshn/The_Hucer/compare). Nếu dùng fork, chọn **compare across forks**.

| Mục | Chọn |
| --- | --- |
| Base repository | `Khanhshn/The_Hucer` |
| Base | `main` |
| Head repository | Fork của bạn hoặc kho nhóm nếu có quyền ghi |
| Compare | Nhánh bạn vừa đẩy |

Kiểm tra danh sách tệp, bấm **Create pull request**, ghi rõ phần đã nhập từ v0.1.0, phần tự chỉnh sửa và những gì đã hoặc chưa kiểm tra. Xác nhận **Create pull request** và gửi liên kết PR cho trưởng nhóm. Khi cần sửa, tiếp tục commit và push trên cùng nhánh để cập nhật PR.

## Kiểm tra trước khi ghép

- Repo này công khai. Chỉ đưa lên tài liệu, hình ảnh và mã được phép chia sẻ. Loại thông tin đăng nhập, ảnh tham chiếu cá nhân, dữ liệu lưu game và hồ sơ nội bộ.
- Kiểm tra mục **Files changed** của từng PR. Nếu chỉ nhập nguồn, tổng tám gói có 1.261 tệp. Hai tệp cấu hình Git đã có trên `main`. Các tài liệu mới được tính riêng.
- Sau khi ghép đủ, mở dự án bằng Unity 6000.4.7f1, vào `Assets/Scenes/MainMenu.unity`, bấm **Play** và kiểm tra Console trước khi build. Giữ các bản build trong GitHub Releases.

Tham khảo [hướng dẫn clone và fork của GitHub Desktop](https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop) và [cách tạo PR từ fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

