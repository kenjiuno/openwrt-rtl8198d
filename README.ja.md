# OpenWrt における RTL8198D / RTL9607C 対応状況

最終更新: 2026-12-01
（このドキュメントは Claude (Anthropic) が作成・更新しています）

本家 `openwrt/openwrt` における RTL8198D/RTL9607C (`rtl960x` サブターゲット) 対応の進捗を定点観測するための記録。

> **注記:** Web 検索で `openwrt rtl8198d` を検索すると個人の未完成フォークが上位に出てくることがあるが、本家へのマージ作業とは無関係であり参考にならない。本ドキュメントでは本家 `openwrt/openwrt` リポジトリの状況のみを扱う。

## 結論（2026-12-01 時点）

**`rtl960x` サブターゲットは本家 main に正式にマージされ、Ethernet (GMAC)・内蔵スイッチ (DSA) を含む基本機能を備えた実機デバイスが複数サポートされている。** 2025年秋の時点では「サブターゲット追加 PR が pending」という段階だったが、2026年を通じて GMAC ドライバ・DSA スイッチドライバが順次マージされ、RTL8198D 搭載の市販ルーター実機への対応も upstream に取り込まれた。

## マージ済みの主要マイルストーン

| 日付 | コミット | 内容 |
|---|---|---|
| 2025-09-29 | [`fa3c90c8`](https://github.com/openwrt/openwrt/commit/fa3c90c8) ([PR #20064](https://github.com/openwrt/openwrt/pull/20064)) | `rtl960x` サブターゲット新規追加（RTL9607C/RTL8198D 共通）。I2C・サーマル・内蔵MDIO・PCIe・CPU向けNIC・GPIO・SPI-NAND 等の基本ドライバを有効化。この時点では initramfs 起動のみ |
| 2026-08-03 | [`1a77cc5e`](https://github.com/openwrt/openwrt/commit/1a77cc5e) ([PR #24737](https://github.com/openwrt/openwrt/pull/24737)) | `rtl960x_gmac` Ethernet (GMAC) ドライバ追加 |
| 2026-10-08 | [`625b7862`](https://github.com/openwrt/openwrt/commit/625b7862) ([PR #24554](https://github.com/openwrt/openwrt/pull/24554)) | `rtl960x_dsa` 内蔵スイッチ DSA ドライバ追加（ブリッジ/STP/VLAN オフロード、FDB 操作等） |
| 2026-10-22 | [`1b857f4d`](https://github.com/openwrt/openwrt/commit/1b857f4d) | **Buffalo WSR-1500AX2S** 対応追加（RTL8198D 搭載、sysupgrade 対応） |
| 2026-11-14 | [`16fc3666`](https://github.com/openwrt/openwrt/commit/16fc3666) | **Eltex RG-5520G** 対応追加（RTL8198D 搭載） |
| 2026-11-17 以降 | 継続中 | DSA ドライバの改善が継続（MDIO バスのスタイル変更、RTL9607C 用タグモジュール追加、bridge port flags・MTU 対応など） |

ほかに PCIe コントローラ/PHY（`779c6d37`, `bb00e9f0` ほか）、RTL9607C テーブルアクセスレジスタ（`07a2f397`）、SPI-NAND ECC なども既にマージ済み。

## 現在 `rtl960x` サブターゲットでサポートされているデバイス

`target/linux/realtek/image/rtl960x.mk` 時点で3機種：

| デバイス | SoC | 系統 | 備考 |
|---|---|---|---|
| BT-PON BT-G711AX | RTL9607C | XPON ONT | 最初の検証機 |
| **Buffalo WSR-1500AX2S** | **RTL8198D** | 無線ルーター | Ethernet 4ポート (3LAN+1WAN) 動作、sysupgrade 対応。無線 (RTL8192FE/RTL8852AE) は未対応 |
| **Eltex RG-5520G** | **RTL8198D** | 無線ルーター (WiFi6, 2.5G WAN) | Ethernet 4ポート (LAN) 動作。無線・2.5G WAN (SERDES)・LED は未対応。デュアルブートスロット対応 |

いずれも Kconfig 上 `CONFIG_RTL960X=y`, `CONFIG_NET_RTL960X_GMAC=y`, `CONFIG_NET_DSA_RTL960X=y` が有効化された状態でビルドされている（GMAC・DSA とも選択可能＝実際に使われている状態）。

## 既知の制約・未対応事項

- 現時点でサポートされている RTL8198D 搭載機種は上記2機種のみで、他メーカー・他モデルのボード対応（デバイスツリー等）は各自で追加する必要がある。
- 無線 (Wi-Fi) ドライバは両機種とも未対応。
- DSA スイッチドライバは継続的に改善中（VLAN・MDIO・タグ処理まわりの修正が直近も続いている）。

## 参考リンク

- [PR #20064 — realtek: add a new subtarget rtl9607c/rtl8198d with basic support](https://github.com/openwrt/openwrt/pull/20064)（マージ済み）
- [PR #24737 — realtek: add rtl960x Ethernet (GMAC) driver](https://github.com/openwrt/openwrt/pull/24737)（マージ済み）
- [PR #24554 — realtek: add rtl960x DSA switch driver](https://github.com/openwrt/openwrt/pull/24554)（マージ済み）
- [PR #25136 — realtek: soc: add support for RTL9607C Tables](https://github.com/openwrt/openwrt/pull/25136)（マージ済み）
- [Support for RTL9607C / RTL8198D Realtek SoC — OpenWrt Forum](https://forum.openwrt.org/t/support-for-rtl9607c-rtl8198d-realtek-soc/240741)
- [Elecom WRC-X1800GS2 — OpenWrt Forum](https://forum.openwrt.org/t/elecom-wrc-x1800gs2/233687)
