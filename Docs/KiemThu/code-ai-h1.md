# Lập trình AI, tương tác H1 và giải đố

Áp dụng cho [THE HUCER v0.1.0](https://github.com/Khanhshn/THE-HUCER/tree/0e30e85aa1f2e78064cf6c892c8d99de101884be). Tài liệu này mô tả dữ liệu tham chiếu và những việc cần kiểm tra.

Lập trình cửa, AI truy đuổi và tuần tra, logic điện thoại, nhặt đồ và giải đố. Kiểm tra dữ liệu chuyển từ cảnh 5 sang cảnh 6.

## Tệp cần xem

- [Scene03Chase.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene03Chase.cs)
- [Scene06Patrol.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene06Patrol.cs)
- [Scene06Boundary.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene06Boundary.cs)
- [Scene05Story.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene05Story.cs)

## Dữ liệu đối chiếu

Scene03Chase.cs đặt tốc độ của H. bằng 1,3 lần tốc độ đi bộ của Minh (`PursuitSpeed = player.walkSpeed * 1.3f`) và giới hạn đuổi ở 120,67 m (`PursuitLimit = 120.67f`). Tại cửa 505, thời gian chờ là 5 giây (`Watch505 = 5f`) và thời gian mờ dần là 1,45 giây (`Fade505 = 1.45f`).

Scene06Patrol.cs kiểm tra cùng tầng (`Floor(a) == Floor(b)`) và bình phương khoảng cách không quá 100 (`(a - b).sqrMagnitude <= 100`). Đã kiểm tra thêm trường hợp biên 9,99 m, đúng 10 m, 10,01 m trên các tầng F1–F6 và trường hợp khác tầng. Xác nhận NavMesh có đường hợp lệ (`NavMesh.CalculatePath` trả về `PathComplete`) trước khi kết luận lỗi chuyển động.

### Phân công mã C#

| Mã nguồn | Nhóm | Số dòng |
| --- | --- | --- |
| [MinhEquipment.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/MinhEquipment.cs) | Gameplay | 183 |
| [Scene01Door.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene01Door.cs) | Gameplay | 47 |
| [Scene02Story.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene02Story.cs) | Gameplay | 221 |
| [Scene03Chase.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene03Chase.cs) | Gameplay | 242 |
| [Scene03Ha.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene03Ha.cs) | Gameplay | 120 |
| [Scene05Feed.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene05Feed.cs) | Gameplay | 104 |
| [Scene05Messages.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene05Messages.cs) | Gameplay | 152 |
| [Scene05News.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene05News.cs) | Gameplay | 40 |
| [Scene05Reader.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene05Reader.cs) | Gameplay | 148 |
| [Scene05Story.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene05Story.cs) | Gameplay | 211 |
| [Scene06Boundary.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene06Boundary.cs) | Gameplay | 257 |
| [Scene06Interface.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene06Interface.cs) | Gameplay | 162 |
| [Scene06Patrol.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene06Patrol.cs) | Gameplay | 148 |
| [Scene06Release.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/Scene06Release.cs) | Gameplay | 146 |
| [WorldInteractable.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/TheHucer/Gameplay/WorldInteractable.cs) | Gameplay | 58 |
| [Scene02Checks.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene02Checks.cs) | Unity Editor | 199 |
| [Scene02Setup.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene02Setup.cs) | Unity Editor | 140 |
| [Scene03Checks.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene03Checks.cs) | Unity Editor | 129 |
| [Scene03Setup.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene03Setup.cs) | Unity Editor | 59 |
| [Scene05Checks.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene05Checks.cs) | Unity Editor | 239 |
| [Scene05Setup.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene05Setup.cs) | Unity Editor | 207 |
| [Scene05Snapshots.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene05Snapshots.cs) | Unity Editor | 96 |
| [Scene06Checks.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene06Checks.cs) | Unity Editor | 312 |
| [Scene06Map.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene06Map.cs) | Unity Editor | 114 |
| [Scene06Setup.cs](https://github.com/Khanhshn/THE-HUCER/blob/0e30e85aa1f2e78064cf6c892c8d99de101884be/Assets/Editor/Scene06Setup.cs) | Unity Editor | 240 |

Số dòng chỉ giúp ước lượng phạm vi đọc mã. Các lớp partial nằm trong nhiều tệp, nên cần kiểm thử trên bản clone đầy đủ.

### Việc lập trình đầu tiên

Đã rà soát `Scene06Checks.cs` và bổ sung hai nhóm kiểm thử tự động:
1. Kiểm thử biên cho `Scene06Boundary.Sees` trên cả 6 tầng (F1–F6) ở hai điểm cùng độ cao cách nhau `9,99 m`, `10 m`, `10,01 m` và kiểm thử khi lệch sang tầng khác (`+3,6 m` và biên giữa tầng `+1,81 m`).
2. Kiểm thử lưu và tải lại (`MinhSaveGame.TrySaveAt` / `TryLoadAt`) ngay sau khi mua bút chì ở máy bán hàng tầng 3 (`q.Buy(true)`) khi bút đang nằm ở khay chờ nhặt: xác nhận `Progress.paid == true`, `tray.gameObject.activeSelf && tray.available`, số dư không bị trừ lần hai, máy từ chối mua lặp và người chơi chỉ nhặt bút được đúng một lần.

## Kịch bản kiểm thử

| Mã | Thao tác | Kết quả mong đợi | Kết quả thực tế |
| --- | --- | --- | --- |
| PHUONG-01 | Ở cảnh 2, thử lặp một cửa trước rồi thử cửa sau khi chưa đủ ba cửa chính. Sau đó thử đủ cả ba và quay lại cửa sau. | Cửa trùng chỉ tính một lần. Cuộc đuổi bắt chỉ bắt đầu sau khi thử đủ ba cửa rồi tới cửa sau. | Chưa thử trên bản build/Unity (máy chưa cài Unity 6000.4.7f1 và kho nhóm đang chờ ghép đủ 8 phần). Đã rà soát logic `Scene02Story.TryExit`: mảng `tried[]` gán `tried[index] = true` nên cửa lặp chỉ tính 1 lần, cửa sau (`index == exits.Length - 1`) bị chặn khi `tried.Take(exits.Length - 1).Any(v => !v)` và chỉ gọi `Apparition()` khi `AllExitsTried`. |
| PHUONG-02 | Gọi Sees ở hai điểm cùng tầng cách nhau 9,99 m, 10 m và 10,01 m rồi thử hai tầng khác nhau. | Cùng tầng nhận hai giá trị đầu, bỏ giá trị cuối. Khác tầng trả về false. | Đã chạy kiểm chứng bằng trình biên dịch `.NET 10.0.401` trên Windows đối với công thức `Floor` & `Sees` và bổ sung ca kiểm thử vào `Assets/Editor/Scene06Checks.cs`: cùng tầng (F1–F6) tại `9,99 m` → `true`, `10 m` → `true`, `10,01 m` → `false`; khác tầng (`dy = 3,6 m` hoặc vượt ngưỡng `1,81 m`) → `false`. Chờ chạy lại trong Unity Editor sau khi nhóm ghép đủ 8 phần. |
| PHUONG-03 | Chọn 100k trong cuộc trò chuyện với mẹ. Lưu khi đã nhận tiền, tải lại và đi ngủ để vào cảnh 6. | Số dư sang cảnh 6 là 3.000.000 VNĐ, không cộng hai lần. | Chưa thử trong runtime Unity. Đã đối chiếu mã `Scene05Messages.Transcript` & `Scene05Story.Restore`/`Sleep`: lựa chọn `first == 1` (`"100k"`) tạo tin nhắn chuyển `3000000`; khi tải lại, `Restore` đặt `Balance = 0` trước khi cộng lại `messages[i].credit` theo `Count`, và `Sleep()` gán `Scene06Boundary.Balance = Balance` (`3.000.000 VNĐ`), không cộng hai lần. |
| PHUONG-04 | Mua bút chì, lưu trước khi nhặt bút ở khay rồi tải lại. | Nhặt được bút một lần, số dư không bị trừ lần hai. | Chưa thử trong runtime Unity. Đã đối chiếu `Scene06Boundary.Buy`/`CanTake`, `MinhSaveGame` (`WorldState` lưu `active` & `available` của `tray` cùng `Progress.paid`) và đã bổ sung ca kiểm thử tự động lưu/tải khay bút vào `Assets/Editor/Scene06Checks.cs`. |

## Bàn giao

- **Phiên bản tham chiếu:** `THE HUCER v0.1.0` (`0e30e85aa1f2e78064cf6c892c8d99de101884be`), gói `02_Phuong_V2` (54 tệp nguồn khớp SHA-256 trong `Danh_sach.csv`).
- **Môi trường rà soát:** Windows (PowerShell 5.1, `.NET SDK 10.0.401`, Git). Máy hiện chưa cài đặt Unity `6000.4.7f1` và kho `Khanhshn/The_Hucer` đang trong giai đoạn ghép 8 gói thành viên.
- **Phần còn vướng / Cần phối hợp tiếp:** Sau khi nhóm ghép đủ 8 nhánh vào `main`, mở dự án hoàn chỉnh trên Unity `6000.4.7f1` để chạy thực tế `Scene01StoryChecks.Check6()` xác nhận các ca mới trong `Scene06Checks.cs` cũng như chơi kiểm chứng trực tiếp `PHUONG-01`, `PHUONG-03`, `PHUONG-04`. Phối hợp với Khánh (`MinhSaveGame` / `Progress`), Linh (mã vật phẩm phòng 505) và Dương (NavMesh/đường đi H1).
