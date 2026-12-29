[English](README.md) | Tiếng Việt

[Kiến trúc](docs/ARCHITECTURE.md) · [Luật chơi](docs/GAME_RULES.md) · [Cài máy chủ trực tuyến](docs/ONLINE_DEPLOYMENT.md) · [Kết quả kiểm thử](docs/TEST_REPORT.md) · [Tình trạng triển khai](docs/IMPLEMENTATION_STATUS.md)

# ChessMaster Royal Edition

> **Một bàn cờ đáng để ngồi xuống chơi.** Bàn cẩm thạch, bốn mức AI và xem lại toàn bộ ván đấu, trên macOS, Windows và Linux.

[![Release](https://img.shields.io/github/v/release/jtuongdang/jiexiangtech-royal-chess)](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/jtuongdang/jiexiangtech-royal-chess/ci.yml?label=CI)](https://github.com/jtuongdang/jiexiangtech-royal-chess/actions)
![Java 17](https://img.shields.io/badge/Java-17-e76f00)
![Swing](https://img.shields.io/badge/UI-Swing%20%2B%20Java2D-5382a1)
![AI levels: 4](https://img.shields.io/badge/AI%20levels-4-gold)
![License: all rights reserved](https://img.shields.io/badge/License-All%20rights%20reserved-lightgrey)

![Ván đấu ở góc nhìn Royal Arena](docs/screenshots/royal-focus-actual.png)

---

## Tổng quan

ChessMaster là game cờ vua trên máy tính, viết bằng Java. Bạn có thể đấu với máy, đấu với bạn bè trên cùng máy, hoặc gặp nhau trực tuyến bằng mã mời. Ván đấu lưu trong cơ sở dữ liệu trên máy, nên có thể tắt ứng dụng giữa chừng rồi chơi tiếp với đồng hồ đúng lúc dừng.

```
Ván mới → chọn bên, thời gian và mức AI
  → Mỗi nước đi được kiểm tra luật và lưu lại
  → Tắt ứng dụng: đồng hồ dừng
  → Mở lại: chơi tiếp, xem lại, phân tích hoặc xuất PGN
```

---

## Hình ảnh

| Trang chủ | Bàn cờ Classic 2D |
| :---: | :---: |
| ![Trang chủ với chơi nhanh và ván gần đây](docs/screenshots/dashboard.png) | ![Ván đấu trên bàn Classic 2D](docs/screenshots/gameplay.png) |
| **Lịch sử ván đấu** | **Câu đố** |
| ![Lịch sử ván đấu có tìm kiếm](docs/screenshots/history.png) | ![Câu đố chiếu hết một nước](docs/screenshots/puzzles.png) |

---

## Tính năng

- **Hai góc nhìn**: bàn phẳng cổ điển và Royal Arena phối cảnh, đổi được ngay trong ván
- **Bốn mức AI**, có thể thêm Stockfish cho mức khó nhất và phân tích
- **Lưu và chơi tiếp** sau từng nước đi
- **Lịch sử và xem lại**, phân tích thế cờ, nhập và xuất PGN
- **Trực tuyến (beta)**: phòng riêng 1v1 bằng mã mời 12 ký tự
- **Xếp hạng công bằng**: ván có dùng gợi ý hoặc hoàn tác không được tính điểm
- **Bốn câu đố chiếu hết một nước**, bảng xếp hạng trên máy và thành tích
- **Tiếng Anh và tiếng Việt**

### Các mức AI

| Mức | Cách chơi |
| --- | --- |
| Dễ | Đi ngẫu nhiên các nước hợp lệ |
| Trung bình | Tìm kiếm minimax |
| Khó | Minimax có cắt tỉa alpha-beta |
| Chuyên gia | Tìm sâu hơn theo thời gian, xét tiếp các nước ăn quân; dùng Stockfish nếu có |

---

## Cài đặt

Tải [bản mới nhất](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest). Các gói đã kèm Java, trừ tệp JAR.

| Nền tảng | Tệp | Cách mở |
|---|---|---|
| macOS, Apple silicon | [DMG](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest/download/royal-chess-macos-arm64.dmg) hoặc [ZIP](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest/download/royal-chess-macos-arm64.zip) | Kéo `ChessMaster Royal.app` vào Applications |
| Windows x64 | [ZIP](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest/download/royal-chess-windows-x64.zip) | Giải nén rồi chạy `ChessMasterRoyal.exe` |
| Linux x86_64 | [Tệp nén](https://github.com/jtuongdang/jiexiangtech-royal-chess/releases/latest/download/royal-chess-linux-x86_64.tar.gz) | Giải nén rồi chạy `ChessMasterRoyal/bin/ChessMasterRoyal` |
| Máy có Java 17 trở lên | Tệp JAR ở trang phát hành | `java -jar royal-chess-1.3.0-all.jar` |

Bản macOS chưa được Apple công chứng, nên lần mở đầu có thể bị chặn.

### Thêm Stockfish (tùy chọn)

Cài [Stockfish](https://github.com/official-stockfish/Stockfish) và đưa `stockfish` vào `PATH`, hoặc chỉ đường dẫn:

```sh
export CHESSMASTER_STOCKFISH=/duong/dan/stockfish
```

Nếu không có, game dùng bộ máy tích hợp.

---

## Dựng từ mã nguồn

Cần JDK 17 và Maven.

```sh
git clone https://github.com/jtuongdang/jiexiangtech-royal-chess.git
cd jiexiangtech-royal-chess
mvn clean verify
scripts/run.sh
```

Trên Windows, chạy `scripts\run.bat` sau khi Maven xong.

Đóng gói ứng dụng trên đúng hệ điều hành cần dùng:

| Hệ điều hành | Lệnh |
| --- | --- |
| Ứng dụng macOS | `scripts/package-macos.sh dist/macos-arm64 app-image` |
| DMG macOS | `scripts/package-macos.sh dist/macos-arm64 dmg` |
| Windows (PowerShell) | `./scripts/package-desktop.ps1 -Destination dist/windows` |
| Linux | `scripts/package-linux.sh dist/linux app-image` |

---

## Kiểm thử

`mvn clean verify` chạy toàn bộ kiểm thử. Bản 1.3.0 đạt 39/39 bài, gồm cả phần MongoDB. CI chạy trên macOS, Windows và Linux.

Bộ luật còn được kiểm tra bằng cách đếm mọi thế cờ đi được từ vị trí ban đầu:

| Độ sâu | Số thế cờ |
| ---: | ---: |
| 1 | 20 |
| 2 | 400 |
| 3 | 8.902 |
| 4 | 197.281 |

---

## Kiến trúc

```mermaid
flowchart LR
    Desktop["Ứng dụng Desktop"] --> Application["Ván đấu"]
    Desktop --> Infrastructure["Lưu trữ và AI"]
    Infrastructure --> Application
    Application --> Domain["Luật cờ"]
    Infrastructure --> SQLite[("SQLite")]
    Infrastructure -. tùy chọn .-> Stockfish["Stockfish"]
    Desktop -. trực tuyến .-> Server["Máy chủ phòng"]
    Server --> Domain
    Server --> Mongo[("MongoDB")]
```

## Cấu trúc thư mục

```
jiexiangtech-royal-chess/
├── chess-domain/            # Luật, thế cờ, ký hiệu và đồng hồ
├── chess-application/       # Tài khoản, ván đấu và câu đố
├── chess-infrastructure/    # SQLite và các bộ máy AI
├── chess-desktop/           # Giao diện Swing và hình ảnh
├── chess-online-protocol/   # Thông điệp dùng chung với máy chủ
├── chess-server/            # Phòng trực tuyến, WebSocket, MongoDB
├── scripts/                 # Dựng, chạy và đóng gói
└── docs/                    # Kiến trúc, luật, kiểm thử, thiết kế
```

---

## Xử lý sự cố

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---------|-------|-----|
| Vào trực tuyến mất khoảng một phút | Máy chủ miễn phí đang ngủ | Chờ rồi thử lại |
| Không tạo được phòng trực tuyến | Tạo phòng cần khóa của người tổ chức | Xin mã phòng rồi tham gia |
| `run.sh` yêu cầu build trước | Chưa có tệp JAR | Chạy `mvn clean verify` |

**Giới hạn đã biết:** một số thế cờ chết hiếm gặp chưa được nhận là hòa. Xem [tình trạng triển khai](docs/IMPLEMENTATION_STATUS.md).

## Giấy phép

© 2026 JIEXIANGTECH (杰祥科技). Giữ mọi quyền. Bạn được xem mã nguồn và chơi các bản phát hành chính thức cho mục đích cá nhân, phi thương mại. Muốn dùng lại mã, hình ảnh hay thương hiệu cần có văn bản đồng ý. Xem [LICENSE](LICENSE) và [giấy phép bên thứ ba](THIRD_PARTY.md).
