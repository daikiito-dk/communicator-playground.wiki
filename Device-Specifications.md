# Device Specifications / 端末の仕様

[English](#english) | [日本語](#日本語)

Source: [official Communicator page](https://clicksphone.com/jp/communicator), checked October 2026. Specs may change before or after shipping.
出典: [公式の Communicator ページ](https://clicksphone.com/jp/communicator)（2026 年 10 月に確認）。出荷の前後で変わる可能性があります。

<a id="english"></a>

## English

| Item | Spec |
|---|---|
| Display | 4.03" AMOLED, 1080 × 1200 |
| Processor | MediaTek Dimensity 8300 (MT8883), 4 nm, 5G IoT SoC |
| Memory / storage | 12 GB RAM, 256 GB on-board, microSD expansion up to 2 TB |
| Battery | 4,350 mAh lithium-ion |
| Rear camera | 50 MP, autofocus, optical image stabilization (OIS) |
| Front camera | 24 MP, fixed focus |
| Charging | Qi2 wireless (MagSafe-compatible) via the back cover, plus USB-C |
| Connectivity | Bluetooth, NFC, Wi-Fi 802.11 a/b/g/n/ac/ax |
| SIM | Nano SIM + eSIM, both active at the same time (dual SIM) |
| Wired audio | 3.5 mm headphone jack |
| Operating system | Android 17 |
| Secure storage | Android StrongBox ready |
| Size / weight | 130.5 × 78.63 × 12 mm, 170 g |
| Warranty | Limited warranty, 1 year from delivery |

Notes:

- The battery was changed from silicon-carbon to lithium-ion because silicon-carbon cells failed common battery tests more often in Clicks' testing. Clicks says it is too early to estimate battery life.
- NFC, Qi2 and MagSafe are provided through the charging back covers. Every cover has them, including the one that ships with the phone, and they also work with dbrand's MNML case.
- The nano SIM slot is under the back cover.

### Bands (sold unlocked)

| Network | Bands |
|---|---|
| 5G NR | n1/2/3/5/7/8/12/13/14/20/25/26/28/29/30/38/40/41/48/66/71/77/78 |
| 4G LTE (FDD) | B1/2/3/4/5/7/8/12/13/14/17/18/19/20/25/26/28/29/30/66/71 |
| 4G LTE (TDD) | B34/38/39/40/41/42/48 |
| 3G (WCDMA) | B1/2/4/5/6/8/9/19 |
| 2G (GSM) | B2/3/5/8 |

For Japan, check your carrier's bands (for example n77/n78/n79 and LTE B1/3/8/18/19/26/28/41/42) against this list. n79 and LTE B11/B21 are not listed.

### Derived values used by the playground

| Value | How it is derived |
|---|---|
| About 401 ppi | √(1080² + 1200²) / 4.03 in |
| Screen about 68.5 × 76.1 mm | 4.03" diagonal at a 9:10 aspect ratio |
| About 411 × 457 dp at 420 dpi | 1080 × 160 / 420, 1200 × 160 / 420. The real density setting is not published yet; the simulator lets you switch between 400, 420, 440 and 480 dpi |

---

<a id="日本語"></a>

## 日本語

| 項目 | 仕様 |
|---|---|
| ディスプレイ | 4.03 インチ AMOLED、1080 × 1200 |
| プロセッサー | MediaTek Dimensity 8300（MT8883）、4 nm、5G IoT 向け SoC |
| メモリ / ストレージ | メモリ 12 GB、内蔵 256 GB、microSD で最大 2 TB まで拡張 |
| バッテリー | 4,350 mAh リチウムイオン |
| 背面カメラ | 50 MP、オートフォーカス、光学式手ぶれ補正（OIS） |
| 前面カメラ | 24 MP、固定焦点 |
| 充電 | 背面カバーによる Qi2 ワイヤレス充電（MagSafe 互換）と USB-C |
| 通信 | Bluetooth、NFC、Wi-Fi 802.11 a/b/g/n/ac/ax |
| SIM | nanoSIM + eSIM。2 つを同時に使えます（デュアル SIM） |
| 有線オーディオ | 3.5 mm イヤホンジャック |
| OS | Android 17 |
| セキュアストレージ | Android StrongBox 対応 |
| サイズ / 重さ | 130.5 × 78.63 × 12 mm、170 g |
| 保証 | 配送日から 1 年間の限定保証 |

補足:

- バッテリーはシリコンカーボンからリチウムイオンに変更されました。Clicks の試験で、シリコンカーボンは一般的なバッテリー試験に不合格となる割合が高かったためです。電池持ちの見込みは、まだ公表されていません。
- NFC、Qi2、MagSafe は充電用の背面カバーが担います。付属のカバーを含むすべてのカバーに搭載されており、dbrand の MNML ケースを付けても使えます。
- nanoSIM のスロットは背面カバーの下にあります。

### 対応バンド（SIM フリーで販売）

上の英語の表を参照してください。日本で使う場合は、契約する通信会社のバンド（例: n77/n78/n79、LTE B1/3/8/18/19/26/28/41/42）とこの一覧を照らし合わせてください。n79 と LTE の B11/B21 は一覧にありません。

### このモックで使っている算出値

| 値 | 求め方 |
|---|---|
| 約 401 ppi | √(1080² + 1200²) ÷ 4.03 インチ |
| 画面 約 68.5 × 76.1 mm | 対角 4.03 インチ、縦横比 9:10 から算出 |
| 420 dpi で約 411 × 457 dp | 1080 × 160 ÷ 420、1200 × 160 ÷ 420。実機の画面密度の設定値は未公表のため、シミュレーターでは 400 / 420 / 440 / 480 dpi を切り替えられます |
