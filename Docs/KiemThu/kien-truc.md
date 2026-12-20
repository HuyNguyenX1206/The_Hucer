# Kiến trúc H1, nội thất và va chạm

Áp dụng cho [THE HUCER v0.1.0](https://github.com/Khanhshn/THE-HUCER/tree/0e30e85aa1f2e78064cf6c892c8d99de101884be). Lượt chạy tự động cuối đạt 25/25 kiểm tra trong 4 kịch bản. Tầng 5 và 3 cần lưu ý một điểm rẽ trong phòng giáo viên.

Quản lý kiến trúc H1, kiểm tra nội thất và va chạm trong phòng 506, phòng giáo viên và phòng trọ. Rà lối qua hàng ghế, điểm đứng và giường.

## Tệp cần xem

- [PhongTro_8m2.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/PhongTro_8m2/PhongTro_8m2.blend)
- [H1_HUCE_PS1_RETRO.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/H1_Floor6/H1_HUCE_PS1_RETRO.blend)
- [EmptyDeskPassage.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/EmptyDeskPassage.cs)
- [Scene05.unity](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Scenes/Scene05.unity)

## Dữ liệu đối chiếu

Trong Blender 5.3, tệp H1 có hai scene. Khi kiểm tra, Scene có 3 đối tượng và Scene.001 có 9.214 đối tượng, gồm ROOM_506_SMALL. Chọn Scene.001 để xem bản đồ. Script xuất có thể tự mở lại tệp và trở về Scene. Hãy kiểm tra scene đang hoạt động sau lệnh mở tệp trước khi xuất lại.

| Bản xuất | Mesh | Đỉnh | Vật liệu | Cửa trong JSON | Mã cửa riêng |
| --- | --- | --- | --- | --- | --- |
| Scene02 | 1285 | 1493535 | 73 | 106 | 106 |
| Scene06 | 1365 | 1518508 | 88 | 106 | 106 |

Hai tệp source_export_validation.json ghi hai mã nguồn Blender khác nhau. Giữ riêng H1_NightRoute.fbx và H1_Search.fbx.

Bảng dưới liên kết các vật liệu trong Surfaces.json với ảnh dùng trong phòng trọ. Có thể dùng danh sách để khoanh vùng vật liệu lỗi trước khi xuất lại.

| Vật liệu | Texture trong Scene05 |
| --- | --- |
| Gach 40 cm \| H1 | [T0.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T0.png) |
| Son xanh ghi \| H1 | [T2.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T2.png) |
| Voi nga \| H1 | [T3.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T3.png) |
| Go nau \| H1 | [T4.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T4.png) |
| Go canh tu \| H1 | [T5.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T5.png) |
| Chan hoa do \| anh tham chieu | [T16.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T16.png) |
| Go den \| H1 | [T17.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T17.png) |
| Gach nham | [T23.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T23.png) |

### Dữ liệu trong tệp Blender

| Tệp | Mesh đang dùng | Đỉnh | Xương | Ảnh nhúng |
| --- | --- | --- | --- | --- |
| [H1_HUCE_PS1_RETRO.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/H1_Floor6/H1_HUCE_PS1_RETRO.blend) | 6245 | 92425 | 0 | 29 |
| [PhongTro_8m2.blend](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/GameAsset/PhongTro_8m2/PhongTro_8m2.blend) | 464 | 5260 | 0 | 4 |

## Chạy thử trên Unity Player

Đã xác minh SHA-256 của [bản Windows x64 v0.1.0](https://github.com/Khanhshn/THE-HUCER/releases/tag/v0.1.0) theo `SHA256SUMS.txt` và mở menu bản phát hành trên Debian 13, Wine 10.0, Direct3D 11, 800 × 450. Unity Player báo phiên bản `6000.4.7f1 (f3c3c4248748)`, PhysX 4.1.2.

Bốn ca dưới đây chạy tự động trên bản sao riêng. Biên dịch lại phần C# gameplay từ `0e30e85` kèm mã kiểm thử để nạp cảnh, mô phỏng bàn phím và chuột qua Unity Input System, điều khiển hướng nhìn và đọc kết quả. Dùng hàm `MovePlayer` của game theo bước 0,02 giây, kiểm tra va chạm bằng CharacterController. Giữ nguyên dữ liệu cảnh và tài nguyên trong bản Windows. Không đưa DLL kiểm thử vào nhánh.

Chưa thử thủ công trên Windows, chưa chạy Play Mode của Unity Editor hoặc build lại từ kho nhóm. Wine báo lỗi tải AppUINativePlugin, thiếu phông LegacyRuntime và không có thiết bị âm thanh. Một số nhãn trên màn hình hiển thị thiếu chữ. Kết quả bên dưới chỉ đánh giá di chuyển, tương tác và chuyển cảnh.

## Kết quả kiểm thử

| Mã | Thao tác và tiêu chí | Kết quả thực tế |
| --- | --- | --- |
| DUONG-01 | Đứng lên ở phòng 506, đi qua hàng cuối đến bàn đầu, không mắc ghế hoặc lọt sàn. | **Đạt.** Sau khi nhấn E, cả 20 lối ghế trống đều mở. Đi tới R6 C3 và quay về được. Độ lệch cao lớn nhất trên mỗi đoạn là 0,01 m, dưới ngưỡng 0,08 m. |
| DUONG-02 | Cúi tại ngăn bàn Minh, lấy đèn pin và đứng lên ở lối trống. | **Đạt.** Khi giữ Ctrl, tia ngắm trúng đèn. Nhấn E đưa đèn vào kho đồ và ẩn vật thể. Đi ra lối trống, thả Ctrl, nhân vật trở lại tư thế đứng. |
| DUONG-03 | Đi từ hành lang đến từng bàn giáo viên ở tầng 5, 4, 3 rồi nhặt chìa. | **Đạt khi đi vòng góc bàn.** Cả ba đường NavMesh đều hoàn chỉnh. Lượt cuối đi bộ từ hành lang đến từng bàn, nhắm đúng chìa và nhấn E. Ba chìa 404, 207 và 603 đều vào kho đồ. Xem hai điểm rẽ cần chú ý bên dưới. |
| DUONG-04 | Kết thúc nhánh trò chuyện thường, đứng dậy, đi đến giường, nhấn E sang cảnh 6. | **Đạt.** Chọn “1 triệu”, tắt điện thoại và nhấn E đứng dậy. Đi ngang 0,46 m, trở lại và tiến về giường. Tia ngắm trúng giường. Sau khi nhấn E, cảnh 6 tải xong với 1.000.000 VNĐ. |

### Vị trí để tái hiện

Tọa độ thế giới Unity, đơn vị mét. Các cặp là (X, Z), các bộ ba là (X, Y, Z).

- **Phòng 506** — Nạp trực tiếp cảnh 2, chờ Minh tỉnh. Từ ghế (−3.20, 0.00, −2.66), nhấn E để tới (−4.32, 0.02, −2.66). Đi ngang theo +X qua khe ở Z = −2.70 đến lối giữa X = 1.30, đi theo −Z tới Z = −8.21 rồi rẽ về X = −0.40. Trở lại theo lối giữa. Tại (−2.15, 0.02, −2.70), cúi nhìn về đèn ở (−3.28, 0.615, −3.105). Sau khi nhặt, đi đến (−4.29, 0.02, −2.66) rồi đứng lên.
- **Phòng giáo viên** — Đặt Minh tại hành lang (−6.40, 35.10) trên từng tầng. Đi tới gần (4.00, 35.86), nhìn chếch xuống theo +X về chìa tại (4.94, 35.86). Cao độ chìa lần lượt là 0.803, −2.797 và −6.397. Lượt cuối kiểm tra riêng từng tầng, không đi cầu thang giữa các tầng.
- **Phòng trọ** — Nạp cảnh 5 từ đầu cuộc trò chuyện với mẹ, không kiểm tra thao tác mở khóa điện thoại. Sau khi đứng ở (1.69, 0.02, 1.58), thử lối bên ghế rồi tiến tới (1.51, 0.02, 1.58). Nhìn về −X chếch xuống 46° và nhấn E. Cảnh 6 được nạp bằng chuyển cảnh của game.

### Điểm rẽ cần lưu ý ở tầng 5 và 3

Lượt đầu, `NavMesh.CalculatePath` trả về `PathComplete` nhưng khi yêu cầu nhân vật tới sát điểm (1.98, 32.40) với sai số dưới 0,08 m, nhân vật dừng ở (1.98, 32.27) trên cả hai tầng. Hai phép kiểm tra đi bộ không đạt. Lượt này chỉ thử nhặt chìa ở hai tầng đó sau khi đặt nhân vật tại bàn.

Lượt cuối đổi riêng mốc đi của bài kiểm thử thành (1.98, 32.20), sau đó đi tiếp qua (3.36, 32.40) và (3.63, 32.73). Minh đến được bàn bằng cách đi bộ ở cả hai tầng. Tầng 4 giữ nguyên đường đi. Không chỉnh collider, NavMesh hay mô hình H1. Khi ghép dự án, cần kiểm tra lại khoảng cách đổi hướng của AI tại góc này trước khi kết luận có lỗi đường đi.

## Kết quả đối chiếu v0.1.0

Trên Linux, dùng Python và Git để so khớp 380/380 tệp với kích thước và SHA-256 trong danh sách của Dương. Nội dung trùng từng byte với commit `0e30e85`. Không sửa hình học hoặc tọa độ.

- Đã đọc hai tệp `source_export_validation.json`. Các số mesh, đỉnh và vật liệu khớp bảng trên. Hai mã nguồn bắt đầu bằng `fdc53674` và `34ea464c`. Hai danh sách cửa giống nhau cả về thứ tự và vị trí, mỗi danh sách có 106 mã duy nhất.
- Cả 8 ảnh trong bảng đều có trong gói. `Surfaces.json` còn tham chiếu `Trang_Face` → [T38.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T38.png). Ảnh này có trong bản gốc, nằm ngoài 380 tệp. Kiểm tra lại sau khi ghép nhóm.
- Giải nén Zstandard cho thấy cả hai tệp Blender có đầu tệp `BLENDER17-01v0503`. H1 có các chuỗi `SCScene`, `SCScene.001` và `OBROOM_506_SMALL`. Blender 4.3.2 không mở được hai tệp. Chưa đếm lại đối tượng, mesh hoặc ảnh nhúng trong Blender 5.3.
