# Tài liệu iBuilderNX

Bắt đầu với [ARCHITECTURE.md](ARCHITECTURE.md) để xem tổng quan kiến trúc. Các đường dẫn trong tài liệu tính từ thư mục gốc của repo. Một số tài liệu ghi chú nội bộ bằng tiếng Pháp được đánh dấu **(FR)**.

## Tổng quan và build

* [ARCHITECTURE.md](ARCHITECTURE.md): luồng xử lý từ đầu đến cuối, các stage, crate, app, engine host, nơi lưu dữ liệu trên điện thoại và cấu trúc IPA đã xuất.
* [APP.md](APP.md): app SwiftUI, các lớp, tab, nguồn game, mod và hàng đợi build.
* [BUILDING.md](BUILDING.md): yêu cầu build, các bước kiểm tra, IPA, font, framework id, engine host và quy trình CI/phát hành.
* [RELEASE-PIPELINE.md](RELEASE-PIPELINE.md) (FR): nguồn SideStore, `scripts/release-local.sh` và workflow cập nhật engine.
* [LOCALIZATION.md](LOCALIZATION.md): mười ngôn ngữ của app và các script bản địa hóa.
* [DIAGNOSTICS.md](DIAGNOSTICS.md): thư mục chẩn đoán ẩn của app và cách lấy dữ liệu.
* Quy tắc đóng góp: [../CONTRIBUTING.md](../CONTRIBUTING.md). Bảo mật: [../SECURITY.md](../SECURITY.md). Giấy phép: [../NOTICE.md](../NOTICE.md).

## Engine

* [ENGINE.md](ENGINE.md): engine host, `engine-patches/` và `engine-patches-next/`, cách build và kiểm tra host, các tùy chọn `DM_*`.
* [ENGINE-UPSTREAM-SYNC.md](ENGINE-UPSTREAM-SYNC.md) (FR): chuyển sang nền tảng nxnative / NX2Apple mới hơn.
* [ENGINE-ACCEL.md](ENGINE-ACCEL.md) (FR): giải thích các tùy chọn tăng tốc của engine.
* [ENGINE-LOOKAHEAD.md](ENGINE-LOOKAHEAD.md) (FR): cơ chế gộp MSAA resolve look-ahead và cách đối chiếu với engine.
* [HOST-OTA.md](HOST-OTA.md) (FR): gói profile có chữ ký và cập nhật engine host (`hc-ota`).
* [UPSTREAM-PROFILES.md](UPSTREAM-PROFILES.md): lấy profile cho game app chưa đóng gói từ bảng của repo engine.
* [PERFORMANCE-TUNING.md](PERFORMANCE-TUNING.md) (FR): tùy chọn hiệu năng và preset theo game.
* [MEMORYLESS-PROOF.md](MEMORYLESS-PROOF.md) (FR): quy trình trên thiết bị để kiểm tra đường render memoryless.

## Shader

* [SHADERS-PREPARE.md](SHADERS-PREPARE.md) (FR): biên dịch trước thư viện shader của game đã build.
* [SHADERS-OCARINA.md](SHADERS-OCARINA.md) (FR): đo shader của một game nặng và cache trên thiết bị.
* [SHADER-CHAIN-PORT.md](SHADER-CHAIN-PORT.md) (FR): chuyển stage 3 sang chuỗi shader của engine mới.
* [SHADER-SPLIT-PORT-v153.md](SHADER-SPLIT-PORT-v153.md) (FR): chuyển bước tách shader.
* [SHADER-CHAIN-PORT-v154.md](SHADER-CHAIN-PORT-v154.md) (FR) và [SHADER-SPLIT-PORT-v154.md](SHADER-SPLIT-PORT-v154.md) (FR): chuyển sang chuỗi shader v1.5.4.
* [PLAN-ONDEVICE-AIR-COMPILER.md](PLAN-ONDEVICE-AIR-COMPILER.md) (FR): kế hoạch cho compiler `.metallib` chạy trên thiết bị (`ibuilder-air`).

## Game và xuất IPA

* [DIRECT-ARCHIVE.md](DIRECT-ARCHIVE.md): chạy game từ `.nsp` / `.xci` và đọc RomFS trực tiếp thay vì giải nén.
* [DLC.md](DLC.md) (FR): update và DLC trong quá trình build và khi chơi.
* [EXPORT-LIVECONTAINER.md](EXPORT-LIVECONTAINER.md) (FR): xuất game đã build thành IPA cho LiveContainer hoặc SideStore.

## Tham khảo

Mỗi tài liệu dưới đây mô tả một phần của chuỗi xử lý:

* [reference/pipeline.md](reference/pipeline.md): điều phối pipeline, C ABI, CLI trên Mac và thiết kế bộ nhớ.
* [reference/profile-and-nup.md](reference/profile-and-nup.md): tạo profile và container `.nup` của Switch 2.
* [reference/rewrite.md](reference/rewrite.md): bộ viết lại module NSO.
* [reference/shaders.md](reference/shaders.md): stage 3, tách shader thành thư viện.
* [reference/shader-split.md](reference/shader-split.md): bước tách shader.
* [reference/assemble-sign-pack.md](reference/assemble-sign-pack.md): lắp ráp Mach-O, ký và đóng gói `.nxgame`.
* [reference/mods.md](reference/mods.md): mod và cheat.
