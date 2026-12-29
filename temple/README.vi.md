# Atziri's Temple — Sổ tay xây GIGA 53 phòng, 1 chain

[English](README.md) · **Tiếng Việt**

Đây là bản dịch tiếng Việt của `PoE2-GIGA-53.pdf`, tiêu đề gốc "GIGA 神庙 · 53 格单链施工手册" (Sổ tay thi công Temple GIGA 53 ô, 1 chain). Sổ tay gồm 17 trang tiếng Trung, hướng dẫn xây **[Atziri's Temple](https://poe2db.tw/us/Atziris_Temple) 53 phòng, chỉ 1 chain** trong Path of Exile 2 bản 1.0.

- **Planner:** [Sulozor](https://sulozor.github.io/#/atziri-temple?t=AjlhOmE6YTphOjIAEioSKhIqYWgAKWlweQASOjEiEjEAmAAqYQBIInGAAAASOgAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOv75AwYMGAAAAIAA). Mọi ảnh bàn cờ bên dưới đều có link tới đúng trạng thái đó trên planner.
- **Video:** layout lấy từ RsFearless, "Explaining GIGA temple layout" ([VOD Twitch](https://www.twitch.tv/videos/2966215006)).
- **PDF gốc:** [`PoE2-GIGA-53.pdf`](PoE2-GIGA-53.pdf).

Tên phòng, tên Medallion và tên thao tác trong game được **giữ nguyên tiếng Anh** như trong client, để bạn tìm thẻ cho dễ.

Sổ tay mặc định là **bạn đã đánh Queen (Atziri)**. Nếu bạn đang chuyển một temple cũ sang layout này, hãy bắt đầu từ [trang 4 — căn lại bàn cờ cũ](#4--đã-đánh-queen-căn-lại-bàn-cờ-cũ-trước).

## Mục lục

| Phần | Trang PDF |
| --- | --- |
| [Đọc bàn cờ và bàn cờ cũ](#1--tổng-quan) | 01–04 |
| [Xây từng bước (A → F)](#bước-a--trải-16-ô-path-chừa-cửa-cho-mỗi-workshop) | 05–13 |
| [Rút đường tạm và nâng cấp](#14--trước-khi-rút-đường-xác-nhận-còn-lối-thứ-hai) | 14–15 |
| [Checklist từng phòng](#16--checklist-53-phòng) | 16 |
| [Mốc thời gian video và phạm vi kiểm tra](#17--mốc-thời-gian-video) | 17 |

## Toạ độ

- Toạ độ ghi dạng **xy**, tức (x, y), đếm từ 0.
- **Góc trên cùng là 00**.
- Đi một bước **xuống phải** thì x cộng 1, nên 00 → **10**.
- Đi một bước **xuống trái** thì y cộng 1, nên 00 → **01**.
- **Cửa vào** cố định ở **48**. **Architect** ở **53**.
- Số trong ô trống là **số loại phòng có thể đặt ở ô đó**.
- Các vòng tròn vàng đánh số trong bản gốc ứng với toạ độ ghi cạnh mỗi bàn cờ. Ảnh ở đây không có vòng, nên mỗi bàn cờ có thêm bảng "Đánh dấu / Ô / Ghi chú" bên dưới.

## Các loại phòng

"Viết tắt" là chữ Hán một ký tự dùng trong các bước xây. Tên tiếng Anh là **tên phòng ở tier 1** trong client 1.0, đã đối chiếu với poe2db.

| Viết tắt | Tiếng Trung | Phòng (tên tier 1) | Loại phòng | Số lượng | Vai trò trong layout này |
| --- | --- | --- | --- | --- | --- |
| 路 | 道路 | **Path** | Path | 1 | 47 là đường cố định. Thêm 15 ô Path tạm |
| 电 | 发电机 | **Dynamo** | Generator | 1 | Sát 47; phía còn lại nối với Thaumaturge 67 |
| 魔 | 魔像工坊 | **Workshop** | Golem Works | 8 | Tăng hiệu lực các phòng như Garrison, Commander |
| 铁 | 铁匠铺 | **Bronzeworks** | Smithy | 9 | Nối các Golem Works thành chuỗi, cũng nối được Armoury |
| 械 | 军械库 | **Depot** | Armoury | 6 | Nối Smithy, Alchemy và Garrison |
| 兵 | 普通兵营 | **Guardhouse** | Garrison | 7 | Thêm số pack quái; xen kẽ với Commander |
| 团 | 军团兵营 | **Legion Barracks** | Legion Barracks | 2 | Guardhouse nằm sát Spymaster sẽ biến thành phòng này; thêm pack rare |
| 谍 | 间谍 | **Spymaster's Study** | Spymaster | 1 | Biến các Guardhouse kề bên thành Legion Barracks |
| 将 | 指挥官 | **Commander's Chamber** | Commander | 6 | Tăng hiệu lực (effectiveness) của quái rare |
| 炼 | 炼金室 | **Chamber of Souls** | Alchemy Lab | 5 | Tăng rarity của item quái rơi ra |
| 奇 | 奇术室 | **Thaumaturge's Laboratory** | Thaumaturge | 4 | Nối được với Alchemy, Corruption, Sacrifice và Generator |
| 献 | 献祭室 | **Altar of Sacrifice** | Sacrificial Chamber | 1 | Chỉ có 1 trên chain chính, ở 44; phải giữ điểm nối này |
| 腐 | 腐化室 | **Crimson Hall** | Corruption Chamber | 2 | 45 ở giữa chain; 52 ở cuối chain |

Số lượng không tính Path tạm.

### Ba chỗ dễ đếm sai

- **Cửa vào và Architect không tính.** Cửa vào 48 và Architect 53 không nằm trong "53 phòng" của planner. Con số này có tính Path 47, nên thực ra là **52 phòng chức năng + 1 Path**.
- **Tổng cộng 9 Guardhouse.** 13 và 24 đều bắt đầu là Guardhouse. Cộng với 7 Guardhouse thường, bạn phải đặt thành công **9 thẻ Guardhouse**.
- **Phân biệt Smithy và Golem Works:**
  - **Bronzeworks** (Smithy) là cái **đe vuông màu xám**.
  - **Workshop** (Golem Works) là **bàn tay kim loại dựng đứng**.
  - Hai phòng ở tường trái của bàn cờ cũ chính là một Smithy và một Golem Works. Trong bàn cờ mới, tất cả chúng chuyển lên **cạnh trên và cạnh phải**, theo thứ tự khác.

### Medallion

- **Juatalotli's Medallion** bảo vệ phòng khỏi lần destabilisation (sập phòng) kế tiếp.
- **Quipolatl's Medallion** nâng tier một phòng.
- **Uromoti's Medallion** thêm một phòng do bạn chọn.
- **Puhuarte's Medallion** đổi lại (reroll) các thẻ phòng.

Dùng các Medallion thêm phòng trong **giai đoạn planning**. Khi đã vào temple, đừng trông vào chúng để vá cửa.

---

## 1 — Tổng quan

[![Bàn cờ hoàn chỉnh 53 phòng](assets/board-53-final.jpg)](https://sulozor.github.io/#/atziri-temple?t=AjlhOmE6YTphOjIAEioSKhIqYWgAKWlweQASOjEiEjEAmAAqYQBIInGAAAASOgAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOv75AwYMGAAAAIAA)

**53 phòng / 1 chain / 22 dấu nâng cấp.** Bấm vào bàn cờ để mở bản gốc của Sulozor.

**Chừa chỗ cho các Golem Works trước, rồi dùng Smithy nối hai nửa lại.**

- Nếu bạn xây thẳng theo bàn cờ hoàn chỉnh từ cửa vào, bạn sẽ **kẹt ở 85**.
- Thay vào đó:
  1. Trải một đường Path tạm tới **10**.
  2. Xây tường ngoài từ góc trên xuống cạnh phải tới **85**.
  3. Xây từ cửa vào tới **87**.
  4. Nối hai nửa bằng **Smithy ở 86**.

## 2 — So sánh phiên bản: để trống hai phòng video thêm vào

| Mục tiêu — 53 phòng | Bản khác của streamer — 55 phòng |
| --- | --- |
| 1 chain · **04 và 15 để trống** · [planner](https://sulozor.github.io/#/atziri-temple?t=AjlhOmE6YTphOjIAEioSKhIqYWgAKWlweQASOjEiEjEAmAAqYQBIInGAAAASOgAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOv75AwYMGAAAAIAA) | 2 chain · **thêm mỗi ô 04 và 15 một Legion Barracks** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAESkRKREpYGgAKWlweQAROTEiEjEAmAApYCJIInGAAAAROQAiMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg) |
| ![](assets/board-53-final.jpg) | ![](assets/board-55-alt.jpg) |

Hai ảnh cận cảnh trong bản gốc đều lấy Spymaster ở **14** làm tâm.

1. **Bản 53 phòng giữ hai cửa của Spymaster.**
   - 14 nối với 13 và 24.
   - 13 được Armoury 03 đỡ, còn 24 nối tiếp sang Armoury 25.
   - 04 và 15 đều để trống.
   - 23 là Guardhouse thường ở vòng trong. Không tính nó là Legion Barracks thứ ba.
2. **Bản 55 phòng thêm một Legion Barracks ở cả 04 và 15.**
   - Cả hai ô đều kề 14.
   - Share code đó hiện **hai chain** trên planner, và ô 14 có báo rẽ nhánh.
   - Bản đó cũng thiếu một số tier nâng cấp so với bàn cờ của bạn, nên không so trực tiếp phần thưởng của hai trang được.
3. **Sổ tay này dùng thứ tự xây đã thử trên planner.**
   - Trong video, khoảng **05:38–05:44** có Smithy ở 11 và Armoury ở 12. Sau khoảng **10:10** thì tường trái được làm lại.
   - Sổ tay này rút đường tạm về 31 trước, rồi xây thẳng từ 00 tới 03. Như vậy bỏ được hai phòng trung gian đó.

> **Phạm vi kiểm tra:** tác giả lấy mẫu khung hình video và share code trong chat theo mốc thời gian. Video không có phụ đề dùng được, nên lời giải thích của streamer chưa được kiểm chứng. Phần dưới tách riêng ba loại: những gì thấy trên màn hình, những gì đã thử trên planner, và thao tác bạn còn phải xác nhận trong game.

## 3 — Tên thẻ

Khi chọn thẻ, hãy **đọc tên tiếng Anh trước, rồi mới nhìn icon**. Icon lấy từ thanh thẻ và bàn cờ hoàn chỉnh của Sulozor. Các trang xây dùng chữ viết tắt một ký tự trong [bảng loại phòng](#các-loại-phòng). Số lượng không tính Path tạm.

## 4 — Đã đánh Queen: căn lại bàn cờ cũ trước

[![Bàn cờ cũ, dựng lại](assets/board-old.jpg)](https://sulozor.github.io/#/atziri-temple?t=ABmQAAAAAAAAAFEIaAAAAAAAAEAIAAAAAAAAAGEICAgAAACYADkAAAgAAAAAAAAAAAgAAAAAAAAAAAgIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

- Bàn cờ Sulozor này được dựng lại từ ảnh phóng to cuối cùng của bạn.
- Nếu bàn cờ đã thay đổi sau khi bạn đóng temple, hãy làm theo **những phòng đang còn thật**.
- Trong ảnh, Architect ở **73**. 53 là ô đích, và bạn không thể dùng thẻ để dời Architect tới đó.

**Đếm từ cửa vào:**

| Ô | Ý nghĩa |
| --- | --- |
| 48 | Cửa vào cố định |
| ① 47 | Dùng lại, cùng với 46 |
| ② 36 | Đường cũ rẽ trái ở đây |
| 45 | Đường mới rẽ từ 46 sang đây |
| ③ 73 | Chỗ Architect đứng trong ảnh |
| 53 | Chỗ Architect trong share code gốc |

1. **Ngừng thêm phòng về bên trái từ Golem Works 03 và Smithy 04.**
   - Nếu bàn cờ vẫn như trong ảnh, đừng đặt thêm khoá hay Medallion nâng cấp cho hai phòng này.
   - Cuối cùng 03 sẽ thành Armoury, còn 04 để trống.
   - Các phòng cũ ở 00, 01, 02, 10 và 21 cũng xung đột với bàn cờ mới.
2. **Xử lý 73 trước, vì đây là xung đột cứng.**
   - 73 vừa là đường đi khi xây, vừa là ô Commander sau này.
   - Nếu Architect vẫn ở đây, hãy xử lý hắn trong giai đoạn chuẩn bị bằng một đường đi tới được. Sau khi đóng temple, kiểm tra xem hắn rơi vào ô nào.
   - Giết Architect làm tăng destabilisation, và bạn không chọn được ô 53 cho lần xuất hiện tiếp theo của hắn.
3. **Rút sạch nhánh cũ, rồi nối 46 sang 45.**
   - Nếu 47 và 46 còn, hãy dùng lại.
   - Nếu các đoạn đường cũ như 36, 35 vẫn chạm vào vùng đích, đừng trải đường mới vòng qua chúng cùng lúc.
   - Trước tiên xem ô cuối nào có thể bỏ. Đảm bảo vault cũ và các nhánh khác vẫn còn nối.

> **Nếu Architect không ở 73 cũng không ở 53:** so ô của hắn với đường tạm ở trang 5 và bàn cờ hoàn chỉnh ở trang 16. Nếu hắn chiếm một ô bạn cần xây, giải quyết xung đột đó trước. Nếu hắn ở vùng trống không cản gì, cứ làm tiếp, nhưng kiểm tra xem có mở thêm cửa không. Đừng mặc định bàn cờ của bạn giống hệt bản gốc.

---

## Bước A — Trải 16 ô Path, chừa cửa cho mỗi Workshop

**16 phòng / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=AAAAAAAAAAAAAAAICAgICAgIAAAAAAAAAAAIAAAAAAAAmAAIAAAAAAAAAAAIAAAAAAAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-a-path.jpg)

| Đánh dấu | Ô | Ghi chú |
| --- | --- | --- |
| ① | 47 — Path cố định | Từ cửa vào màu xanh, đi lên phải |
| ② | 75 — chỗ rẽ | Từ đây đường đi lên phải |
| ③ | 11 — cuối đường | Chừa điểm nối cho Golem Works ở 10 |

1. **48 cửa vào → 47 → 46 → 45 → 55 → 65 → 75.**
   - Từ cửa vào, đi lên phải ba bước tới 45, rồi xuống phải ba bước tới 75.
   - 47 là Path cố định duy nhất.
   - Tạm để trống 57; sau này đặt Dynamo ở đó.
2. **75 → 74 → 73 → 72 → 71 → 61 → 51 → 41 → 31 → 21 → 11.**
   - Từ 75 đi lên tới 71, rồi rẽ lên trái tới 11.
   - 11 cho Golem Works ở 10 một điểm nối.
   - **Không bao giờ trải Path lên các ô tường ngoài 00, 10 và 20.**
3. **Nếu một tay thẻ không đủ để trải hết, hãy nhớ ô cuối cùng.**
   - Mỗi vòng, trước tiên kiểm tra đầu đường lần trước còn không.
   - Đếm các ô liền nhau từ cửa vào, rồi đặt thẻ Path tiếp theo sau ô cuối.
   - Nếu thiếu thẻ Path, **đừng dùng Garrison hay Smithy thay thế**.

> **Khác với video:** khoảng 05:07, đường phía trong của video đi gần cửa vào. Sổ tay này cố ý dời đoạn đó sang 46, 45, 55 và 65, để 57 và 67 còn trống cho bước cuối. Trừ 47, cả 15 ô Path còn lại sau này đều phải rút.

## Bước B — Bắt đầu từ góc trên, làm hai Legion Barracks trước

**25 phòng / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWAAAAAAADIAAAgICAgIAGgAAAAAAAAIADEiAAAAmAAIAABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA) · [bàn cờ trước khi rút 11 và 21](https://sulozor.github.io/#/atziri-temple?t=ADlgOWAAAAAAAAAICAgICAgIAAAAAAAAAAAIAAAAAAAAmAAIAAAAAAAAAAAIAAAAAAAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-b-legion.jpg)

Trang này vẽ bàn cờ sau khi 11 và 21 đã rút. Ô đường tiếp theo dẫn về cửa vào là 31.

| Đánh dấu | Ô | Ghi chú |
| --- | --- | --- |
| ① | 30 — Golem Works | Nối về cửa vào qua 31 |
| ② | 14 — Spymaster | Mỗi bên một Legion Barracks |
| ③ | 25 — Armoury | Tạm dừng ở đây; chưa nối 35 |

1. **10 Golem Works → 00 Smithy → 20 Smithy → 30 Golem Works.**
   - 10 đặt được nhờ Path 11. 00 và 20 đều sát 10.
   - Path 31 vẫn phải nằm cạnh 30.
   - Mỗi lần đặt phòng, kiểm tra cửa nối thực tế. Đừng rút 11 trước.
2. **Xác nhận 30 đi về được 31, rồi chờ 11 và 21 rút.**
   - Trên planner, dọn đường theo thứ tự 11 rồi 21.
   - Trong game, phải giữ một đường liền mạch từ 31 về cửa vào.
   - Hai ô rút theo thứ tự nào cũng được, miễn là từ cửa vào vẫn đi tới được 00, 10, 20 và 30.
3. **01 Armoury → 02 Alchemy → 03 Armoury → 13 Garrison → 14 Spymaster → 24 Garrison → 25 Armoury.**
   - Đặt Guardhouse ở 13 trước, rồi đặt Spymaster ở 14 sát bên, rồi một Guardhouse nữa ở 24.
   - Kiểm tra cả hai đã thành Legion Barracks.
   - Tạm dừng ở 25: ô 35 đang chạm Path tạm 45.

> **Chưa đặt Commander đầu tiên.** Hoàn tất việc chuyển đổi ở 14 trước, rồi mới làm chuỗi Commander. Nếu 13 hoặc 24 vẫn là Guardhouse thường, xử lý chỗ đó trước. Để trống 04 và 15, và đừng thêm các phòng trung gian 11, 12 như trong video.

## Bước C1 — Mỗi lần cạnh trên dài thêm hai phòng, kiểm tra đường cũ

Bắt đầu từ Golem Works ở 30. Cả hai ảnh cận cảnh đều là bàn cờ sau khi đường cũ của nhóm đó đã rút.

### Nhóm 1 — xây 40 và 50 trước (25 phòng / 1 chain) · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YAAAADIAAAAACAgIAGgAAAAAAAAIADEiAAAAmAAIAABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-c1-40-50.jpg)

1. **40 — Smithy:** đặt Bronzeworks ở phía dưới bên phải của 30.
2. **50 — Golem Works:** rồi đặt Workshop. Đảm bảo 50 và 51 có cửa thông nhau.
3. **51 — Path giữ lại:** xác nhận 51 vẫn dẫn về cửa vào, rồi chờ 31 và 41 rút.

### Nhóm 2 — rồi xây 60 và 70 (25 phòng / 1 chain) · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgADIAAAAAAAAIAGgAAAAAAAAIADEiAAAAmAAIAABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-c1-60-70.jpg)

1. **60 — Smithy:** tiếp tục dọc cùng tường ngoài, sát 50.
2. **70 — Golem Works:** dùng ô trống cạnh 71. Tạm để trống góc phải 80.
3. **71 — Path giữ lại:** kiểm tra 70 đi tới được 71, rồi rút 51 và 61. Nhóm sau phải rẽ góc, nên vẫn cần 71.

> **Cả hai điểm dừng đều là 25 phòng.** Mỗi lần thêm hai phòng thì hai ô đường cũ rút đi. Số phòng không đổi, nhưng Golem Works bên phải tiến thêm hai ô. Nếu mất một phòng đích, quay lại bàn cờ gần nhất còn khớp.

## Bước C2 — Sau khi rẽ góc phải, chưa rút 71

**29 phòng / 2 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAIYGgAAAAAAAAIOTEiAAAAmAAIYABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA) · [giai đoạn trước, Golem Works ở 70](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgADIAAAAAAAAIAGgAAAAAAAAIADEiAAAAmAAIAABIIgAAAAAIAAAAMQAICAgIAAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-c2-corner.jpg)

Bàn cờ này vẫn giữ đoạn nối tạm sau khi rẽ. Chỉ bắt đầu dọn khi 83 đã đi về được cửa vào qua 73.

| Đánh dấu | Ô | Ghi chú |
| --- | --- | --- |
| ① | 71 — đường phía trong | Sát cả 70 và 81 |
| ② | 80 — Smithy | Góc phải; nối 70 và 81 |
| ③ | 83 — Golem Works | Kiểm tra cửa sang 73 |

1. **Đầu tiên, thêm Smithy ở 80, phía dưới bên phải.**
   - Tìm Golem Works ở 70, phía trên góc.
   - Ô ngoài cùng bên phải là 80. Chọn cái đe xám, Bronzeworks.
   - Đừng đặt phòng chức năng lên ô 71 phía trong.
2. **Rồi rẽ xuống trái, lần lượt thêm 81 Golem Works → 82 Smithy → 83 Golem Works.**
   - 81 sát 71. Đi tiếp xuống trái: Smithy ở 82, rồi Golem Works ở 83.
   - Kiểm tra 73 vẫn là Path thường và vẫn dẫn về cửa vào.
3. **Xác nhận từ 73 đi tới được 83, rồi mới để 71 và 72 rút.**
   - Ảnh là trạng thái hai chain trước khi rút đường.
   - Xác nhận cửa mới trước. Dọn xong thì mới đi tiếp tới 84 và 85.
   - Game không có nút nào để chọn ô sẽ sập.

> **Nếu không đặt được 83:** xem 73 có bị Architect, Garrison hay Commander chiếm không. Ở giai đoạn này 73 phải là đường đi, cho tới khi vòng ngoài đã nối tới 75.

## Bước C3 — Xây tường ngoài tới 85, giữ lối đi qua 75

**27 phòng / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAICAgIYAAAAAAIAAAAAAAAAAAIAAAAAAAAAAAIAAAAAA)

![](assets/step-c3-85.jpg)

Đây là bước kiểm tra kết quả của ba nhóm trên. Trong ảnh, 73 và 74 đã rút; bước tiếp theo là nối thêm một đoạn từ cửa vào.

| Đánh dấu | Ô | Ghi chú |
| --- | --- | --- |
| ① | 80 — Smithy | Chỗ rẽ ở góc phải |
| ② | 85 — Golem Works | Tường phải tạm dừng ở đây |
| ③ | 75 — đường cũ | Giữ lại cho tới khi nối xong 86 |

1. **40 Smithy → 50 Golem Works, rồi rút 31 và 41. Sau đó 60 Smithy → 70 Golem Works, rồi rút 51 và 61.**
   - 50 nằm sát Path 51, còn 70 sát Path 71.
   - Trước khi đặt thẻ Golem Works, kiểm tra ô đích nhận được thẻ đó.
   - Đường từ cửa vào tới Golem Works mới phải luôn thông. Nếu mất đường cũ sớm, hãy nối lại một điểm dùng được trước.
2. **80 Smithy → 81 Golem Works → 82 Smithy → 83 Golem Works, và chỉ sau đó mới rút 71 và 72.**
   - 80 là góc phải. 70 và 81 đều sát 71, nên ở góc này phải chờ thêm một nhóm.
   - Nối vòng ngoài tới 73 (cạnh 83) trước rồi mới rút. Đừng rút 71 ngay khi vừa đặt 81.
3. **84 Smithy → 85 Golem Works; rút 73 và 74; giữ 75.**
   - 75, cạnh 85, là điểm nối cuối cùng giữa cả bức tường ngoài và cửa vào.
   - Lúc này bạn phải đi được từ 47 theo 46, 45, 55, 65, 75 tới 85, rồi đi tiếp tới tận 25.

> **Để trống 86; đừng cắt 75 sớm.** Nếu 85 chỉ cho đặt Armoury, kiểm tra 75 còn là Path không. Dù bốc được Smithy thừa, cũng đừng đặt vào 86. Bước sau phải xây thêm một Golem Works từ phía 88 trước.

## Bước D1 — Ở góc dưới phải, chỉ thêm một Smithy ở 86

Hai ảnh cận cảnh cùng một khu vực. Trước tiên nối **47 → 57 Generator → 67 Thaumaturge → 68 Alchemy → 78 Armoury → 88 Smithy → 87 Golem Works**.

### Trước khi nối — chừa một ô trống ở giữa (33 phòng / 2 chain) · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAICAgIYAAAAAAIAAAAAAAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-d1-before.jpg)

1. **85 — Golem Works có sẵn:** xây nó từ góc trên xuống trước. 75 phía trong vẫn phải là Path.
2. **87 — Golem Works mới:** nối lên phải từ Smithy ở 88, góc dưới cùng.
3. **86 — ô trống:** ô nằm giữa hai bàn tay. Số 1 ở đó là số loại phòng có thể đặt.

### Sau khi nối — kiểm tra cửa hai bên (34 phòng / 2 chain) · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAICAgIYAAAAAAIAAAAOQAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-d1-after.jpg)

1. **85 — Golem Works có sẵn:** kiểm tra đoạn nối ngắn giữa nó và Smithy mới.
2. **87 — Golem Works mới:** phía bên kia của nó vẫn phải thông sang 88.
3. **86 — Smithy:** đặt Bronzeworks. Xác nhận 87 → 86 → 85 đã thông rồi mới xử lý đường cũ.

> **Vẫn còn hiện hai chain.** Sau khi chèn 86 có 34 phòng. Phải rút hết năm ô đường tạm 75, 65, 55, 45 và 46 thì mới về được trạng thái 29 phòng, 1 chain ở trang sau. 47 vẫn là Path cố định ở phía cửa vào.

## Bước D2 — Nối xong thì rút năm ô đường, về lại 29 phòng

**29 phòng / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAAAAAAYAAAAAAAAAAAOQAAAAAIQXAAYAAAAAAIAGkyOg) · [86 đã nối, chưa rút đường cũ](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIIgAAAAAAOQAAMQAICAgIYAAAAAAIAAAAOQAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-d2-29.jpg)

Đây là điểm kiểm tra sau khi rút đường. Planner hiện 29 phòng, 1 chain, và 47 là Path thường duy nhất ở phía cửa vào.

| Đánh dấu | Ô | Ghi chú |
| --- | --- | --- |
| ① | 57 — Generator | Sát 47, Path duy nhất còn lại |
| ② | 86 — Smithy | Hai bên đều là Golem Works |
| ③ | 25 — Armoury | Bước sau nối Alchemy từ đây |

1. **Mở một nhánh mới từ 47: 57 Generator → 67 Thaumaturge → 68 Alchemy → 78 Armoury.**
   - Tạm giữ đường cũ ở 75.
   - Generator ở 57 nối thẳng vào Path 47.
   - 67 là Thaumaturge. Từ 68 đi một bước xuống trái là Alchemy, rồi tới Armoury ở 78.
   - Đừng xây nhầm thành 67 → 77.
2. **88 Smithy → 87 Golem Works → 86 Smithy.**
   - 88 là góc dưới cùng. Đi ngược dọc tường phải, đặt Golem Works ở 87. Lúc này giữa 85 và 87 chỉ còn trống ô 86.
   - Trên planner, ô trống này chỉ còn một lựa chọn là Smithy. Đặt Bronzeworks vào.
3. **Xác nhận 47 đi tới 88 qua 57, rồi tới 85 qua 87 và 86. Chỉ sau đó mới xử lý đường cũ.**
   - Trên planner, rút lần lượt 75, 65, 55, 45 và 46.
   - Trong game, trước tiên xem đường về bị đứt ở đâu. Rồi dọn phần đường cũ còn lại từ đầu bị hở.
   - Giữ 47. Xác nhận 25 vẫn là đầu cuối.

> **Vì sao không xây thẳng bàn cờ hoàn chỉnh từ cửa vào:** khi thử trên bàn cờ trống, nếu xây thẳng từ 47 tới 87 rồi đặt Smithy ở 86, thì không còn đường tạm ở 75, và 85 chỉ còn cho đặt Armoury. Nếu bạn đã lỡ làm vậy, dừng ở 86 và xem [trang 14](#14--trước-khi-rút-đường-xác-nhận-còn-lối-thứ-hai) để khôi phục 75.

## Bước E — Từ 25 gập vào giữa, chuyển sang chuỗi Garrison

**42 phòng / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAApYGgAAAAAAAAROTEiAAAAmAApYABIInGAAAAROQAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg) · [bàn cờ 36 phòng, trước Garrison đầu tiên](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAAAAAAAAAYGgAAAAAAAAAOTEiAAAAmAAAYABIInGAAAAAOQAAMWl6cGkAYAAAAAAAADEAOQAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-e-42.jpg)

Xong giai đoạn này, bạn phải có 42 phòng và 1 chain. Mọi đường tạm phải đã biến mất.

| Đánh dấu | Ô | Ghi chú |
| --- | --- | --- |
| ① | 44 — Altar of Sacrifice | Nối Thaumaturge 34 và Corruption 45 |
| ② | 66 — Armoury | Dẫn sang Garrison ở 76 |
| ③ | 71 — Commander | Tiếp theo rẽ lên trái |

1. **25 Armoury → 35 Alchemy → 34 Thaumaturge → 44 Sacrifice → 45 Corruption.**
   - Trước tiên xác nhận 45 không còn là đường cũ.
   - 35 nối với Thaumaturge ở 34, và 44 nối 34 với 45.
   - 35 và 45 nằm cạnh nhau, nhưng không phải là lối đi thông trực tiếp.
2. **45 Corruption → 55 Thaumaturge → 65 Alchemy → 66 Armoury → 76 Garrison.**
   - Hai bên 45 là Sacrifice và Thaumaturge. Tier đích trên bàn cờ gốc là III.
   - Đừng đặt nhầm Alchemy ở 55.
   - Armoury ở 66 dùng để chuyển từ Alchemy về Garrison thường; 76 không được biến thành Legion Barracks.
3. **76 Garrison → 75 Commander → 74 Garrison → 73 Commander → 72 Garrison → 71 Commander.**
   - Đi lên dọc phía trong tường ngoài, xen kẽ Garrison và Commander.
   - Tới lúc này 75 mới đổi từ đường cũ thành Commander.
   - Kiểm tra 73 không bị Architect hay đường cũ chiếm.

> **44 là phòng trên chain chính. Đừng dùng nó làm công cụ dọn đường.** Trong lần thử này, 44 chỉ được đặt sau khi mọi đường tạm đã rút. Nếu game bắt bạn chọn mục tiêu hiến tế (sacrifice), chỉ chọn đầu nhánh mà bạn chắc chắn có thể mất. Nếu không có mục tiêu an toàn thì dừng lại; tuyệt đối đừng hiến 25 hay 47.

## Bước F — Gập ngược dọc phía trong cạnh trên, kết thúc ở Corruption 52

**53 phòng / 1 chain** · [planner](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAESkRKREpYGgAKWlweQAROTEiEjEAmAApYABIInGAAAAROQAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg) · [bàn cờ 50 phòng, trước khi kết thúc](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAESkRKREpYGgAKQAAAAAROTEiEjEAmAApYABIInGAAAAROQAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg)

![](assets/step-f-53.jpg)

Cấu trúc cuối cùng là 53 phòng, 1 chain. Lúc này kiểm tra loại phòng và cửa trước, rồi chỉnh tier theo [trang 15](#15--22-dấu-nâng-cấp-khác-với-khoá-bảo-vệ).

| Đánh dấu | Ô | Ghi chú |
| --- | --- | --- |
| ① | 21 — Garrison | Xuống trái tới Commander ở 22 |
| ② | 23 — Garrison | Không có cửa sang 13 hay 24 |
| ③ | 52 — Corruption Chamber | Sát Architect ở 53 |

1. **71 Commander → 61 Garrison → 51 Commander → 41 Garrison → 31 Commander → 21 Garrison.**
   - Từ 71 đi năm bước lên trái.
   - Dừng ở Garrison 21; đừng kéo dài tới 11.
   - Các Golem Works và Smithy ở tường ngoài sát đoạn này không thuộc chuỗi Garrison.
2. **21 Garrison → 22 Commander → 23 Garrison → 33 Armoury.**
   - 22 rẽ xuống trái, 23 là một bước nữa.
   - 23 kề 13 và 24 nhưng **không** sát Spymaster ở 14. Nó phải là Garrison thường; Commander 22 và Armoury 33 cung cấp điều kiện nâng cấp cho nó.
3. **33 Armoury → 32 Alchemy → 42 Thaumaturge → 52 Corruption.**
   - 32 là Alchemy, 42 là Thaumaturge, và 52 là Corruption Chamber, sát Architect ở 53.
   - Cuối cùng kiểm tra 11, 12, 04, 15, 43, 54 và 77 đều trống, và phía cửa vào chỉ còn Path 47.

> **Xây xong, kiểm tra riêng "53 phòng" và "1 chain".** Tổng số đúng nhưng vẫn có thể thừa một điểm nối. Trước tiên kiểm tra quanh 14 không có Legion Barracks thừa, rồi tìm các ô đường chưa rút. Architect có ô riêng; đi tới 52 không có nghĩa là lần nào cũng phải giết hắn.

---

## 14 — Trước khi rút đường, xác nhận còn lối thứ hai

Trên planner, bạn có thể chuột phải để xoá một ô. Còn trong game, thẻ bốc được, ô bị sập và thời điểm sập **không** do sổ tay này quyết định.

### Bảng rút đường theo từng bước

| Đã xây tới | Phải còn nối về cửa vào | Đường được rút ở bước này | Ô không được đụng |
| --- | --- | --- | --- |
| 30 Golem Works | 30 nối 31 | 11, 21 | 31 và đường phía sau |
| 50 Golem Works | 50 nối 51 | 31, 41 | 51 và đường phía sau |
| 70 Golem Works | 70 nối 71 | 51, 61 | 71: chưa rẽ góc xong |
| 83 Golem Works | 83 nối 73 | 71, 72 | 73 và đường phía sau |
| 85 Golem Works | 85 nối 75 | 73, 74 | 75: chờ nối xong 86 |
| 86 Smithy | 85 qua 86, 87 về 88 | 75, 65, 55, 45, 46 | Path 47 ở cửa vào và hai tường ngoài |

### Cách đánh giá trước và sau khi đóng temple

1. **Trước lần destabilisation tiếp theo, đi lại phần đường còn lại từ 48 tới cuối chain cũ.**
   - Che các ô sắp rút trên bàn cờ.
   - Nếu có phòng cần giữ mà bị mất đường tới, thì không được xoá theo kế hoạch.
   - Nếu game cho hiến tế (sacrifice), trước tiên xem mục tiêu có chọn được không; nếu không hiện lựa chọn thì không làm gì.
2. **Đường cũ không rút, hoặc phòng khác lại mất trước.**
   - Xem bàn cờ thật sau khi đóng temple.
   - Nếu đường vẫn còn, đừng cố đặt phòng mới đè lên.
   - Nếu mất phòng đích, xây lại về điểm kiểm tra gần nhất.
   - Nếu chỉ còn Path, hiệu ứng của các phòng trước đó đã mất, nên không thể tiếp tục đếm như phòng cũ.
3. **85 chỉ cho đặt Armoury, mà bạn đã đặt 86 rồi.**
   - Khi thử, sau khi thêm 46, 56, 66, 76 và 75 từ 47, ô 85 lại cho đặt Golem Works.
   - Đường cứu này có thể chạm vào 57, 67 và 86 ở nhiều chỗ. Hãy thử trước trên một bản sao bàn cờ, và xác định hết các cửa thừa. Đừng chọn cách này làm phương án đầu tiên.
4. **Bạn đang có khoá trong tay, hoặc còn thiếu một thẻ.**
   - Khi đường tạm đã xong việc, đừng khoá nó nữa. Ưu tiên khoá những đầu cuối khó thay và đang bị hở.
   - Nếu thiếu thẻ, chờ một vòng, hoặc dùng Medallion thêm phòng / reroll thẻ trong giai đoạn planning.
   - Nếu thiết bị trên chain chính cảnh báo dùng xong sẽ gây destabilisation, hãy bỏ qua.

> **Một chain vẫn có thể mất phòng.** PoE2DB ghi rằng phòng giữ điểm nối có thể biến lại thành Path. Giết Architect hoặc Queen làm tăng destabilisation. Khoá chỉ có tác dụng với lần destabilisation **kế tiếp**; đừng coi số phòng mất ước tính của planner hay một lần bảo vệ là bảo đảm lâu dài. Xem [PoE2DB — Temple Destabilisation](https://poe2db.tw/us/Temple_Destabilisation).

## 15 — 22 dấu nâng cấp khác với khoá bảo vệ

Share code có 22 ô mang icon Medallion. Đó là **thiết lập nâng cấp** trên planner. Không có nghĩa là ô nào cũng phải dùng thêm một Medallion.

| Loại phòng | Toạ độ có dấu | Số lượng | Tier đích trên bàn cờ chia sẻ |
| --- | --- | --- | --- |
| Golem Works | 10, 30, 50, 70, 81, 83 | 6 | II |
| Smithy | 20, 40, 60, 80, 82, 84 | 6 | III |
| Garrison | 21, 41, 61, 72, 74 | 5 | III |
| Commander | 31, 51, 71, 73 | 4 | III |
| Armoury | 78 | 1 | III |

### Trước tiên xem các phòng kề bên đã cho tier mấy

1. **Hoàn thành cả hai bên trước, rồi mới quyết định có dùng Quipolatl's Medallion hay không.**
   - 23 và 76 đều sát một Armoury và một Commander, và cả hai đều là III trên bàn cờ gốc.
   - 13 và 24 đều sát Spymaster và một Armoury, cũng là III.
   - Để hai bên thành hình trước, rồi mới so các Garrison và Commander có dấu. Medallion nâng cấp không cộng dồn trên cùng một phòng.
2. **Kiểm tra 78 trước, rồi tới 88. Đừng đặt Medallion mù quáng theo icon.**
   - 78 có dấu, nhưng hai phòng kề nó vốn đã là Alchemy 68 và Smithy 88. Nếu bảng thông tin đã hiện III thì không cần nâng nữa để khớp bàn cờ.
   - 57 Generator → 67 → 68 → 78 → 88 là bốn bước. Không thể suy ra Generator tier II trên planner cấp điện cho cả hàng.
3. **Giữ các phòng tier thấp của bản gốc; chưa cần đuổi theo tier tối đa.**
   - Smithy ở 00 và 86 chỉ lên tới II. Golem Works ở 85 và 87 chỉ là I.
   - Thaumaturge 34 trên bản gốc là II, còn Sacrifice 44 là I.
   - PoE2DB và planner mô tả nâng cấp Thaumaturge khác nhau. Xem tooltip trong game trước, và đừng phá chain chính chỉ để đuổi theo tier.
4. **Nhận diện bốn loại Medallion thường dùng:** xem [danh sách Medallion](#medallion) ở đầu trang.

> **Nếu tài nguyên có hạn:** trước tiên giữ các điểm nối để còn xây tiếp được. Khi cấu trúc đã ổn định, so bản xem trước nâng cấp của Golem Works và Commander. Golem Works ảnh hưởng một loạt phòng; Commander tăng hiệu lực quái rare. Tier ở đây chép theo share code; tác giả không mặc định nâng cấp luôn đem lại lợi ích cố định. Xem [PoE2DB — Room Upgrades](https://poe2db.tw/us/Room_Upgrades) và [Sulozor — cấp điện và kết nối](https://sulozor.github.io/#/mechanics).

## 16 — Checklist 53 phòng

Đọc cột trái trước, rồi cột phải, theo thứ tự đi qua bàn cờ hoàn chỉnh. Số thứ tự chỉ để kiểm tra. Thứ tự xây thật xem ở các bước A–F.

"+" là dấu nâng cấp trong share code. Cửa vào cố định 48 nằm trước ô #01, và Architect ở 53 nằm ngay sát ô cuối 52.

| # | Ô | Phòng | Tier | Nâng cấp | | # | Ô | Phòng | Tier | Nâng cấp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | **47** | Path | — | | | 28 | **24** | Legion Barracks | III | |
| 02 | **57** | Generator (Dynamo) | II | | | 29 | **25** | Armoury | II | |
| 03 | **67** | Thaumaturge | I | | | 30 | **35** | Alchemy | II | |
| 04 | **68** | Alchemy | II | | | 31 | **34** | Thaumaturge | II | |
| 05 | **78** | Armoury | III | + | | 32 | **44** | Sacrifice | I | |
| 06 | **88** | Smithy | III | | | 33 | **45** | Corruption | III | |
| 07 | **87** | Golem Works | I | | | 34 | **55** | Thaumaturge | I | |
| 08 | **86** | Smithy | II | | | 35 | **65** | Alchemy | II | |
| 09 | **85** | Golem Works | I | | | 36 | **66** | Armoury | II | |
| 10 | **84** | Smithy | III | + | | 37 | **76** | Garrison | III | |
| 11 | **83** | Golem Works | II | + | | 38 | **75** | Commander | II | |
| 12 | **82** | Smithy | III | + | | 39 | **74** | Garrison | III | + |
| 13 | **81** | Golem Works | II | + | | 40 | **73** | Commander | III | + |
| 14 | **80** | Smithy | III | + | | 41 | **72** | Garrison | III | + |
| 15 | **70** | Golem Works | II | + | | 42 | **71** | Commander | III | + |
| 16 | **60** | Smithy | III | + | | 43 | **61** | Garrison | III | + |
| 17 | **50** | Golem Works | II | + | | 44 | **51** | Commander | III | + |
| 18 | **40** | Smithy | III | + | | 45 | **41** | Garrison | III | + |
| 19 | **30** | Golem Works | II | + | | 46 | **31** | Commander | III | + |
| 20 | **20** | Smithy | III | + | | 47 | **21** | Garrison | III | + |
| 21 | **10** | Golem Works | II | + | | 48 | **22** | Commander | II | |
| 22 | **00** | Smithy | II | | | 49 | **23** | Garrison | III | |
| 23 | **01** | Armoury | III | | | 50 | **33** | Armoury | II | |
| 24 | **02** | Alchemy | I | | | 51 | **32** | Alchemy | II | |
| 25 | **03** | Armoury | II | | | 52 | **42** | Thaumaturge | I | |
| 26 | **13** | Legion Barracks | III | | | 53 | **52** | Corruption | II | |
| 27 | **14** | Spymaster | I | | | | | | | |

## 17 — Mốc thời gian video

RsFearless, *Explaining GIGA temple layout*. Bấm vào mốc thời gian để mở VOD Twitch ở đúng đoạn đó.

| Thời điểm | Xem gì | Ghi chú |
| --- | --- | --- |
| [02:00](https://www.twitch.tv/videos/2966215006?t=02m00s) | Bàn cờ hoàn chỉnh | Vị trí tương đối giữa các Golem Works vòng ngoài, Commander vòng trong và Spymaster 14 |
| [04:38](https://www.twitch.tv/videos/2966215006?t=04m38s) | Phác đường đi | Đường phía trong được vẽ trước. Nhiều ô xanh lúc này chưa phải phòng cuối cùng |
| [05:07](https://www.twitch.tv/videos/2966215006?t=05m07s) | Đường tạm thành hình | So với trang 5. Đường tạm chạy dọc các ô Golem Works dự kiến; đoạn ở cửa vào có khác |
| [05:38](https://www.twitch.tv/videos/2966215006?t=05m38s) | Phòng trung gian ở góc trên | Thấy Smithy ở 11. Khoảng 05:44 video chỉ vào Armoury ở 12 |
| [06:16](https://www.twitch.tv/videos/2966215006?t=06m16s) | Vòng ngoài và đoạn giữa | Cạnh trên đã tiến lên; Legion Barracks bên trái và các phòng giữa bắt đầu thành hình |
| [06:42](https://www.twitch.tv/videos/2966215006?t=06m42s) | Tường ngoài nối lại về cửa vào | Đường tạm cũ rút đi; vòng ngoài vòng từ góc trên xuống góc dưới |
| [08:08](https://www.twitch.tv/videos/2966215006?t=08m08s) | Bắt đầu chuỗi Garrison | Xem hướng tiến vào phía trong, quanh 66 và 76 |
| [08:55](https://www.twitch.tv/videos/2966215006?t=08m55s) | Gập ngược vòng trong | Commander và Garrison đã tiến dọc tường trong; tiếp theo rẽ vào giữa |
| [10:10](https://www.twitch.tv/videos/2966215006?t=10m10s) | Làm lại tường trái | Cách 01, 02 và 03 nối về 13. Đừng giữ 11 và 12 trung gian trong bàn cờ hoàn chỉnh |
| [12:00](https://www.twitch.tv/videos/2966215006?t=12m00s) | Bản bốn Legion Barracks | Một share code khác xuất hiện trong chat. Khi thêm Legion Barracks ở 04 và 15, số chain thay đổi |

### Cách kiểm tra và phạm vi áp dụng

- **Phương pháp:** chế độ In-Game của Sulozor, bắt đầu từ bàn cờ trống, đặt sẵn Architect ở 53.
  - Đặt phòng theo các bước A–F, và tự tay xoá đường tạm trên planner.
  - Kết quả cuối có 55 ô (tính cả cửa vào cố định và Architect), khớp share code từng ô về toạ độ và loại phòng.
  - Tier và dấu nâng cấp được đối chiếu riêng với share code.
- **Chưa thử trong game:** thẻ bốc mỗi vòng, xác suất rút đường, Architect dời chỗ và phần thưởng cuối cùng.
  - Video được tóm tắt từ các khung hình chính; lời bình chưa được kiểm chứng.
  - Bàn cờ cũ chỉ dùng để tìm xung đột.
- **Khi nào nên dừng:** nếu client của bạn không sáng ô, tên phòng khác, hoặc mở thêm cửa, hãy dừng ở điểm kiểm tra trước đó.

**Link:** [share code 53 phòng](https://sulozor.github.io/#/atziri-temple?t=AjlhOmE6YTphOjIAEioSKhIqYWgAKWlweQASOjEiEjEAmAAqYQBIInGAAAASOgAAMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOv75AwYMGAAAAIAA) · [share code so sánh 55 phòng](https://sulozor.github.io/#/atziri-temple?t=ADlgOWA5YDlgOTIAESkRKREpYGgAKWlweQAROTEiEjEAmAApYCJIInGAAAAROQAiMWl6cGkpYAAAAAAAADESOQAAAAAIQXAAYAAAAAAIAGkyOg) · [luật của planner](https://sulozor.github.io/#/mechanics) · [video](https://www.twitch.tv/videos/2966215006) · [PoE2DB — phòng và Medallion](https://poe2db.tw/us/Atziris_Temple) · [Room Upgrades](https://poe2db.tw/us/Room_Upgrades) · [Temple Destabilisation](https://poe2db.tw/us/Temple_Destabilisation)
