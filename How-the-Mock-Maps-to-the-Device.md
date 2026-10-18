# How the Mock Maps to the Device / モックと実機の対応

[English](#english) | [日本語](#日本語)

<a id="english"></a>

## English

### Reproduced from published specs

| Device | In the playground |
|---|---|
| 130.5 × 78.63 × 12 mm body | Drawn to scale in mm (`web/js/device.js`) |
| 4.03" 1080 × 1200 display | Screen area 68.46 × 76.07 mm; the simulator renders in dp at the selected density |
| Smoke / Onyx / Clover bodies with matched default covers (Dune / Onyx / Clover) | Same pairs in `web/js/catalog.js`; the customizer marks the included cover |
| 10 covers on sale | Same lineup and order; colors sampled from official images |
| 3.5 mm jack, USB-C | Drawn at measured positions on the top and bottom edges |
| QWERTY / AZERTY / QWERTZ | Selectable keyboard layouts |

### Measured from product images (about ±0.5–1 mm)

Screen position, punch-hole camera, key grid, side keys, kill switch, Signal LED, back slope and camera bump. Details and methods: [docs/measurements.md](https://github.com/daikiito-dk/communicator-playground/blob/main/docs/measurements.md) (Japanese).

### Estimated or simplified

- Side-key functions (the upper left key is assumed to be voice input)
- Screen density setting (default 420 dpi; the physical panel is about 401 ppi)
- Heights of the raised display and keys, and the exact cover colors
- Mock OS screens (lock screen, Message hub, chats, notes) are illustrations, not the real software

### Not reproduced yet

- Korean and Arabic keyboard layouts
- dbrand MNML case and Prism screen protector (the generic accessory mock-ups are hidden for now)
- Cameras, NFC, Qi2 / MagSafe magnet ring behavior, dual SIM
- Japanese conversion input inside the mock OS

---

<a id="日本語"></a>

## 日本語

### 公開仕様から再現しているもの

| 実機 | モック |
|---|---|
| 本体 130.5 × 78.63 × 12 mm | mm 単位の実寸で描画（`web/js/device.js`） |
| 4.03 インチ 1080 × 1200 の画面 | 表示領域 68.46 × 76.07 mm。シミュレーターは選んだ画面密度の dp で描画 |
| 本体 Smoke / Onyx / Clover と付属カバー（Dune / Onyx / Clover） | `web/js/catalog.js` で同じ組み合わせ。外装カスタマイズで付属のカバーに印を表示 |
| 販売中のカバー 10 色 | 同じラインナップと並び順。色は公式画像から計測 |
| 3.5 mm ジャック、USB-C | 上面と下面の計測した位置に表示 |
| QWERTY / AZERTY / QWERTZ | キーボード配列として選択可能 |

### 製品画像から計測したもの（誤差 ±0.5〜1 mm 程度）

画面の位置、前面カメラのパンチホール、キーの配置、側面キー、キルスイッチ、Signal LED、背面の傾斜、カメラ部の出っ張り。詳細と測り方は [docs/measurements.md](https://github.com/daikiito-dk/communicator-playground/blob/main/docs/measurements.md) にあります。

### 推定・簡略化しているもの

- 側面キーの役割（左側面の上のキーを音声入力と仮定）
- 画面密度の設定値（初期値 420 dpi。パネル自体は約 401 ppi）
- ディスプレイとキーの盛り上がりの高さ、カバーの正確な色
- モック OS の画面（ロック画面、Message hub、会話、メモ）はイメージで、実際のソフトウェアではありません

### まだ再現していないもの

- 韓国語とアラビア語のキーボード配列
- dbrand の MNML ケースと Prism 画面保護フィルム（汎用アクセサリーのモックは現在非表示）
- カメラ、NFC、Qi2 / MagSafe のマグネットリング、デュアル SIM の動作
- モック OS 内での日本語の変換入力
