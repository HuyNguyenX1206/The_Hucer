# Dữ liệu vật phẩm, đạo cụ và cân bằng câu đố

Áp dụng cho [THE HUCER v0.1.0](https://github.com/Khanhshn/THE-HUCER/tree/0e30e85aa1f2e78064cf6c892c8d99de101884be). Tài liệu này mô tả dữ liệu tham chiếu và những việc cần kiểm tra.

Theo dõi 13 vật phẩm của màn tìm đồ, các chìa khóa và chuỗi thao tác tại 505. So sánh đường đi khi có tiền và khi hết tiền.

## Tệp cần xem

- [items.json](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Resources/BackpackHUD/items.json)
- [Minh_Phone.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/MINH_PHONE/Minh_Phone.blend)
- [VM_Bao_bi.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene06/Textures/VM_Bao_bi.png)
- [Scene06.unity](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Scenes/Scene06.unity)

## Dữ liệu đối chiếu

Sáu mảnh bản vẽ, thẻ sinh viên, bút chì và tẩy là chín món cần đặt tại bàn. Ba chìa và đồng vàng phục vụ quá trình thu thập. Bút chì có thể mua bằng đồng vàng hoặc 1.000.000 VNĐ. Kiểm tra cả hai tuyến.

| Vật phẩm | Vị trí |
| --- | --- |
| Mảnh 1 | 508 · mặt bàn dãy 2 |
| Mảnh 2 | 404 · ngăn bàn dãy 4 |
| Mảnh 3 | 207 · ngăn bàn dãy 5 |
| Mảnh 4 | 309 · mặt bàn dãy 3 |
| Mảnh 5 | 603 · ngăn bàn dãy 2 |
| Mảnh 6 | 609 · ngăn bàn dãy 5 |
| Thẻ sinh viên | 402 · mặt bàn dãy 1 |
| Bút chì | Khay máy tầng 3 sau khi thanh toán |
| Tẩy | Thùng rác đen sảnh cầu thang phụ tầng 6 |
| Chìa 404 | Bàn riêng phòng giáo viên tầng 5 |
| Chìa 207 | Bàn riêng phòng giáo viên tầng 4 |
| Chìa 603 | Bàn riêng phòng giáo viên tầng 3 |
| Đồng vàng | Thùng rác đen sảnh cầu thang phụ tầng 2 |

Các chìa 404, 207 và 603 mở hai cửa của từng phòng. Lưu sau khi mua bút nhưng trước khi nhặt ở khay rồi tải lại để kiểm tra khả năng tiếp tục.

### Dữ liệu trong tệp Blender

| Tệp | Mesh đang dùng | Đỉnh | Xương | Ảnh nhúng |
| --- | --- | --- | --- | --- |
| [Minh_Phone.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/Characters3D/MINH_PHONE/Minh_Phone.blend) | 3 | 4189 | 0 | 0 |

## Kịch bản kiểm thử

| Mã | Thao tác | Kết quả mong đợi | Kết quả thực tế |
| --- | --- | --- | --- |
| LINH-01 | Vào cảnh 6 với 0 VNĐ, tìm đồng vàng ở thùng rác cầu thang phụ tầng 2 rồi tới máy tầng 3. | Có thể đổi đồng vàng lấy bút chì và nhặt bút tại khay. | Chưa thử trên runtime Unity (máy chưa cài Unity 6000.4.7f1). Đã đối chiếu mã `Scene06Setup.cs` & `Scene06Boundary.Buy(true, true)`: đồng vàng đặt tại thùng rác tầng 2; khi đổi tại máy tầng 3, hàm tiêu thụ `coin`, bật `data.paid = true` và kích hoạt `tray` mà không trừ `data.money`. |
| LINH-02 | Cầm sai chìa trước cửa 404 rồi chọn đúng chìa và nhấn E. | Lượt đầu giữ chìa, lượt sau mở hai cửa phòng và tiêu thụ đúng chìa 404. | Chưa thử trên runtime Unity. Đã đối chiếu `Scene06Boundary.Interact`: khi `Player.HeldItem != "key_404"`, hàm giữ nguyên khóa và nhắc nhấn Tab chọn chìa; khi cầm đúng `key_404`, `Player.Consume` tiêu thụ chìa và `SetDoors()` mở cả 2 cửa `FRONT`/`REAR` của phòng 404. |
| LINH-03 | Thử bàn 505 khi thiếu một món, sau đó mang đủ chín món. | Chỉ bắt đầu ghép bản vẽ khi đã đủ bộ. | Chưa thử trên runtime Unity. Đã đối chiếu `Scene06Boundary.Interact` tại `c6_ritual`: khi `!Complete` (thiếu ít nhất 1 trong 9 món `Main`), hàm báo danh sách món còn thiếu và trả về `false`; chỉ khởi động `data.ritual = 1` và bật `offerings` khi đủ 9 món. |
| LINH-04 | Nhận hồ sơ, lưu vào ô trống và tải lại. | Có thể rời H1 để vào cảnh 7, hồ sơ không chiếm ô ba lô. | Chưa thử trên runtime Unity. Đã đối chiếu `Scene06Release.Release()`: hồ sơ được ghi nhận bằng `data.ritual = 6` (`Finished == true`) và không gọi `Player.Collect`, nên không chiếm ô ba lô; khi lưu/tải lại, `Resume` gọi `SetDeparture(Finished)` mở cổng rời H1 sang `Scene07`. |

## Bàn giao

- **Thứ tự nhặt tham chiếu & ô ba lô:** Tuyến chuẩn thu thập 13 món theo thứ tự `drawing_01` → `key_404` → `drawing_02` → `student_card` → `key_207` → `drawing_03` → `coin` → `pencil` → `drawing_04` → `key_603` → `drawing_05` → `drawing_06` → `eraser`. Ba chìa khóa và đồng vàng được tiêu thụ trong quá trình mở phòng/đổi bút, nên tối đa chỉ giữ 9 món nghi thức + đèn pin (10 món) trước khi vào nghi thức 505 (không bị kẹt ô ba lô trừ khi mua dư thanh năng lượng khiến `CanTake` chặn nhặt).
- **Đối chiếu bản dịch với Quang:** Trong `Assets/TheHucer/Resources/BackpackHUD/items.json` (19 mục), 3 món đầu (`flashlight`, `drawing`, `notebook`) đã có `nameEn`/`descriptionEn`, còn **16 món mới của Cảnh 6** (`drawing_01`–`06`, `key_207/404/603`, `pencil`, `eraser`, `student_card`, `coin`, `bar30/50/100`) hiện chỉ có `name`/`description` tiếng Việt.
- **Phối hợp với Phương:** Điều kiện nhận vật phẩm (`CanTake` kiểm tra đầy ba lô và `data.paid` với `pencil`) cùng kiểm thử lưu/tải trạng thái khay bút (`tray`) đã được tích hợp trong `Scene06Checks.cs`.
- **Phiên bản & môi trường:** `THE HUCER v0.1.0` (`0e30e85aa1f2e78064cf6c892c8d99de101884be`), gói `07_Linh_V2` (118 tệp nguồn khớp SHA-256 trong `Danh_sach.csv`). Kiểm tra tĩnh trên Windows; chờ chạy thực tế `Scene01StoryChecks.Check6()` trên Unity `6000.4.7f1` sau khi nhóm ghép đủ 8 phần.
