# iBuilderNX

**Chơi game Nintendo Switch trực tiếp trên iPhone và iPad — build ngay trên thiết bị, không cần JIT hay máy tính.**

iBuilderNX chuyển các bản dump của bạn thành game ARM64 + Metal 4 chạy trực tiếp trên iOS, với lõi Rust và engine [nxnative](https://github.com/seedds/nxnative) / [NX2Apple](https://github.com/LNPANDY/NX2Apple).

<p align="center">
  <img src="docs/screenshots/ipad-library.png" width="520" alt="Thư viện trên iPad">
  <img src="docs/screenshots/iphone-build.png" width="200" alt="Mục Build trên iPhone">
</p>

> [!WARNING]
> **Ứng dụng không kèm theo và không tải game, khóa hay firmware.** Chỉ dùng iBuilderNX với game và `prod.keys` được dump từ máy chơi game của chính bạn. Chỉ dành cho mục đích cá nhân và giáo dục; không liên kết với Nintendo hay Apple.

## Cài đặt

Thêm nguồn này vào **SideStore** hoặc **AltStore** (cập nhật iBuilder 0.1.x tại chỗ, giữ nguyên save và `prod.keys`):

```text
https://raw.githubusercontent.com/Absenti/iBuilder/main/apps.json
```

Hoặc tải `.ipa` mới nhất trực tiếp từ [Releases](https://github.com/Absenti/iBuilder/releases).

## Tính năng

* **Chuyển đổi hoàn toàn trên thiết bị**: hỗ trợ `.nsp`, `.xci`, `.nsz`, thư mục dump đã giải nén và `.nup` (Switch 2), kèm update và DLC. Có thể tạm dừng, tiếp tục và xếp hàng build bất cứ lúc nào.
* **ARM64 và Metal 4 gốc**: viết lại mã trước khi chạy, không dùng JIT. Mặc định, mọi shader được build trước lần chạy đầu; shader phát sinh trong game sẽ được dịch khi chơi và lưu lại.
* **Nguồn linh hoạt**: ứng dụng Tệp / iCloud Drive, NAS qua SFTP (lưu thông tin trong Keychain) hoặc mạng nội bộ. Bạn chọn update và DLC muốn thêm.
* **Xuất IPA độc lập**: xuất mỗi game đã build thành `.ipa` cho SideStore, AltStore hoặc LiveContainer, kèm cài đặt, mod và điều khiển riêng ([hướng dẫn](docs/EXPORT-LIVECONTAINER.md)).
* **Trải nghiệm chơi đầy đủ**: tay cầm, rung, bố cục cảm ứng có thể kéo sát mép, MetalFX và tạo khung hình, preset theo game, mod Atmosphere, bản vá `.pchtxt` và cheat.
* **Bộ sưu tập**: chọn game nào sẽ khởi chạy trong một tựa game có nhiều game.
* **Game 32-bit thử nghiệm**: ứng dụng sẽ thử chạy và báo trạng thái; game có thể không mở được hoặc dừng giữa chừng.
* **Giải mã kho shader tích hợp** (Oodle, LZ5): đọc shader của game dùng các định dạng này mà không cần chứng chỉ ký của bạn.
* **10 ngôn ngữ**: tiếng Việt, Anh, Pháp, Đức, Ý, Tây Ban Nha, Bồ Đào Nha Brazil, Nhật, Hàn và Trung giản thể.

## Yêu cầu

* **iPhone hoặc iPad chạy iOS 26 trở lên**, dùng chip **A14 trở lên** (Metal 4). Máy có RAM từ 6 GB và GPU A17 trở lên (hỗ trợ texture BC gốc) cho kết quả tốt nhất.
* **SideStore / AltStore** (hoặc công cụ ký ứng dụng giữ lại entitlement `increased-memory-limit`).
* **Bản thử nghiệm (v0.2.7)**: mức tương thích tùy từng game.

## Build từ mã nguồn

Cần macOS với Xcode 27 (Xcode 26.6 không biên dịch được ứng dụng), Rust (`aarch64-apple-ios`), .NET 9 SDK, `cmake`, `xcodegen`, `ldid` và Python 3 (`brew install cmake ldid xcodegen`).

```bash
./scripts/fetch-deps.sh device --app-only   # các dependency bên thứ ba đã ghim phiên bản (zsign, OpenSSL, zstd, SPIRV-Cross, glslang)
./scripts/fetch-engine-inputs.sh            # phần engine build sẵn của ứng dụng (host, shader bridge, bảng game, font), kiểm tra bằng sha256
export IBUILDER_ENGINE_NEXT_DM=$PWD/target/engine-inputs/engine
./scripts/package-ipa.sh device             # build, ký ad hoc và xác minh .ipa trong dist/
```

Nếu phiên bản này chưa có gói engine, hãy tự build phần đó: xem [docs/BUILDING.md](docs/BUILDING.md) để biết cách build cho simulator, chạy kiểm tra và các tùy chọn nâng cao; xem [docs/README.md](docs/README.md) để mở danh mục tài liệu.

## Ghi công và giấy phép

Được xây dựng dựa trên [nxnative](https://github.com/seedds/nxnative) (MIT), [NX2Apple](https://github.com/LNPANDY/NX2Apple) (MIT), bộ dịch shader của Ryujinx, SPIRV-Cross, glslang, zsign, OpenSSL và zstd — xem [NOTICE.md](NOTICE.md).
iBuilderNX phát hành theo [Giấy phép MIT](LICENSE). Hoan nghênh đóng góp ([CONTRIBUTING.md](CONTRIBUTING.md)).

<sub>"Nintendo" và "Switch" là nhãn hiệu của Nintendo.</sub>
