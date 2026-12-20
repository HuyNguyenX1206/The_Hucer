# Kiến trúc H1, nội thất và va chạm

Áp dụng cho [THE HUCER v0.1.0](https://github.com/Khanhshn/THE-HUCER/tree/0e30e85aa1f2e78064cf6c892c8d99de101884be). Tài liệu này mô tả dữ liệu tham chiếu và những việc cần kiểm tra.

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

## Kịch bản kiểm thử

| Mã | Thao tác | Kết quả mong đợi | Kết quả thực tế |
| --- | --- | --- | --- |
| DUONG-01 | Trong phòng 506 đi từ chỗ Minh qua hàng cuối rồi lên bàn đầu. | Đi qua được khoảng trống, không mắc góc bàn hoặc lọt sàn. | Đã rà EmptyDeskPassage và Scene02Checks. Ca tự động yêu cầu 20 ghế trống sau khi đứng lên và thử một đoạn ngang 2,15 m. Chưa thử toàn tuyến qua hàng cuối lên bàn đầu trong Unity. |
| DUONG-02 | Ở cảnh 2 cúi bằng Ctrl tại ngăn bàn của Minh và thử lấy đèn pin. | Đúng khoảng cách thì nhặt được, đứng lên ở lối trống không kẹt. | Scene02_H1_Night.unity đặt đèn tại (−3.28, 0.615, −3.105). Scene02Checks có kiểm tra ngắm khi cúi và nhặt đèn. Chưa thử Ctrl, E và đứng dậy trong game. |
| DUONG-03 | Ở cảnh 6 vào phòng giáo viên tầng 5, 4 và 3. | Tiếp cận được từng bàn riêng và tương tác được với chìa khóa. | Scene06Setup và Scene06Boundary ghép đúng tầng 5 → 404, tầng 4 → 207, tầng 3 → 603. Chưa thử đi từ cửa đến từng bàn và nhặt chìa. |
| DUONG-04 | Kết thúc một nhánh trò chuyện bình thường ở cảnh 5, đứng lên và đi tới giường. | Không mắc nội thất, nhấn E tại giường để tới cảnh 6. | Trong Scene05.unity, điểm đứng cách cạnh giường 0,61 m theo trục X. Chưa thử đi lại, nhấn E và chuyển cảnh sau hội thoại. |

## Kết quả đối chiếu v0.1.0

Trên Linux, dùng Python và Git để so khớp 380/380 tệp với kích thước và SHA-256 trong danh sách của Dương. Nội dung trùng từng byte với commit `0e30e85`. Không sửa hình học hoặc tọa độ.

- Đã đọc hai tệp `source_export_validation.json`. Các số mesh, đỉnh và vật liệu khớp bảng trên. Hai mã nguồn bắt đầu bằng `fdc53674` và `34ea464c`. Hai danh sách cửa giống nhau cả về thứ tự và vị trí, mỗi danh sách có 106 mã duy nhất.
- Cả 8 ảnh trong bảng đều có trong gói. `Surfaces.json` còn tham chiếu `Trang_Face` → [T38.png](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Scene05/T38.png). Ảnh này có trong bản gốc, nằm ngoài 380 tệp. Kiểm tra lại sau khi ghép nhóm.
- Giải nén Zstandard cho thấy cả hai tệp Blender có đầu tệp `BLENDER17-01v0503`. H1 có các chuỗi `SCScene`, `SCScene.001` và `OBROOM_506_SMALL`. Blender 4.3.2 không mở được hai tệp. Chưa đếm lại đối tượng, mesh hoặc ảnh nhúng trong Blender 5.3.

## Mốc chơi thử trên Unity 6000.4.7f1

Máy kiểm tra chưa có Unity. Các phím và hướng nhìn dưới đây là hướng dẫn tái hiện, chưa có thao tác trực tiếp hay kết quả Play Mode.

1. **DUONG-01** — Nhấn E đứng dậy, dùng WASD đi qua hàng cuối rồi quay về bàn đầu. [Scene02Checks](../../Assets/Editor/Scene02Checks.cs) dùng hai mốc NightPoint (4.30, 84.30, 15.175) và (2.15, 84.30, 15.175). Thử cả hai chiều và kiểm tra độ lệch cao dưới 0,08 m trên đoạn này. [EmptyDeskPassage](../../Assets/TheHucer/Gameplay/EmptyDeskPassage.cs) đổi collider ghế trống, giữ nguyên hình ảnh.
2. **DUONG-02** — Từ lối cạnh bàn Minh, giữ Ctrl, nhìn vào đèn dưới mặt bàn rồi nhấn E. Trở lại lối trống, thả Ctrl và kiểm tra có đứng thẳng được không.
3. **DUONG-03** — Theo [Scene06Setup](../../Assets/Editor/Scene06Setup.cs), tâm chìa ở X = 4.94, Z = 35.86 và Y lần lượt là 0.803, −2.797, −6.397 m. Đứng tại X ≈ 4.00 cùng Z trên sàn từng tầng, nhìn về +X xuống mặt bàn rồi nhấn E. Thử đi bộ từ cửa vì đặt nhân vật trực tiếp cạnh bàn không xác nhận được lối vào.
4. **DUONG-04** — Tắt điện thoại và nhấn E đứng tại (1.69, 0.015, 1.575). Giường có tâm (0.555, 0.305, 1.83), rộng 1,05 m theo X nên cạnh gần nằm ở X = 1.08. Khoảng cách tính từ điểm đứng chưa trừ bán kính nhân vật. Theo [Scene05Checks](../../Assets/Editor/Scene05Checks.cs), đi ngang rồi trở lại, nhìn về −X chếch xuống 46° và nhấn E. Xác nhận cảnh 6 tải xong.
