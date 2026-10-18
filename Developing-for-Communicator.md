# Developing for Communicator / アプリ開発者向けメモ

[English](#english) | [日本語](#日本語)

<a id="english"></a>

## English

The Communicator has a small, nearly square screen and a physical keyboard. Apps built for tall touch-only phones may need adjustments.

### Screen

- 1080 × 1200 px, about 401 ppi. At a 420 dpi density setting that is about **411 × 457 dp**; at 400 dpi about 432 × 480 dp. The actual setting is not published yet.
- Leave room for the status bar (about 44 dp in the mock), rounded corners and the punch-hole camera at the top left. Turn on "Show rounded corners, camera cutout and status bar" in the simulator to see them.
- Check layouts at larger font sizes; the simulator has Default / Large / Largest.

### Keyboard-first design

- Every screen should be usable with the hardware keyboard: focus order, Enter to confirm, Esc / Back to go back, and shortcuts for common actions.
- Do not rely on the on-screen keyboard appearing; the hardware keyboard is the main input.
- The keyboard surface is touch-sensitive and can scroll. Make sure scrollable views respond to it.
- More checks: [Keyboard-first checklist](https://github.com/daikiito-dk/communicator-playground/blob/main/docs/keyboard-first-checklist.md) (Japanese).

### Testing without a device

1. **Web apps:** open the [simulator](https://daikiito-dk.github.io/communicator-playground/#tab=simulate), choose "Show a web page or your app in development" and enter your local dev server URL.
2. **Android apps:** create an emulator from the hardware profile in [`avd/`](https://github.com/daikiito-dk/communicator-playground/tree/main/avd) (`create-avd.sh`). Target Android 17 when the system image is available.
3. **Security:** the device is Android StrongBox ready, so hardware-backed keys can be requested with `setIsStrongBoxBacked(true)`.

### Japanese users

There is no Japanese keyboard layout. Japanese is typed with romaji on the QWERTY layout through an IME. See the [Japanese input guide](https://github.com/daikiito-dk/communicator-playground/blob/main/docs/japanese-input-guide.md).

---

<a id="日本語"></a>

## 日本語

Communicator は画面が小さく正方形に近く、物理キーボードを備えています。縦長のタッチ専用端末向けに作ったアプリは、調整が必要になることがあります。

### 画面

- 1080 × 1200 px、約 401 ppi。画面密度の設定が 420 dpi なら約 **411 × 457 dp**、400 dpi なら約 432 × 480 dp です。実機の設定値はまだ公表されていません。
- ステータスバー（モックでは約 44 dp）、角丸、左上のパンチホールを避けて配置してください。シミュレーターで「角丸、パンチホール、ステータスバーの領域を表示」をオンにすると確認できます。
- 文字サイズを大きくしたときのレイアウトも確認してください。シミュレーターでは標準・大・最大を切り替えられます。

### キーボード優先の設計

- すべての画面を物理キーボードだけで操作できるようにします（フォーカス順、Enter で決定、Esc / 戻るで戻る、よく使う操作のショートカット）。
- 画面上のキーボードが表示される前提にしないでください。主な入力は物理キーボードです。
- キーボード面はタッチ操作に対応していて、スクロールにも使えます。スクロールする画面が反応するか確認してください。
- 詳しい確認項目: [キーボード優先の開発チェックリスト](https://github.com/daikiito-dk/communicator-playground/blob/main/docs/keyboard-first-checklist.md)

### 実機なしで試す方法

1. **Web アプリ:** [シミュレーター](https://daikiito-dk.github.io/communicator-playground/#tab=simulate) で「Web ページ / 開発中のアプリを表示」を選び、ローカルの開発サーバーの URL を入れます。
2. **Android アプリ:** [`avd/`](https://github.com/daikiito-dk/communicator-playground/tree/main/avd) のハードウェアプロファイルからエミュレーターを作ります（`create-avd.sh`）。Android 17 のシステムイメージが使えるようになったら、それを対象にしてください。
3. **セキュリティ:** Android StrongBox に対応しているので、`setIsStrongBoxBacked(true)` でハードウェアに保護された鍵を要求できます。

### 日本語で使う人へ

日本語のキーボード配列はありません。QWERTY 配列でローマ字入力し、IME で変換します。[日本語入力ガイド](https://github.com/daikiito-dk/communicator-playground/blob/main/docs/japanese-input-guide.md) を参照してください。
