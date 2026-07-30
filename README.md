# nodemidi

Node.js で MIDI 入力を受け取る動作確認用の小さなスクリプト。

[node-midi](https://www.npmjs.com/package/midi) を使って、接続されている MIDI 入力ポートを一覧表示し、先頭のポート（インデックス 0）を開いて、受信したメッセージをそのままコンソールに出力する。

## 必要なもの

- Node.js 10 以上（`midi` パッケージの要件）
- MIDI 入力デバイス（1 台以上接続されていること）
- `midi` はネイティブアドオンなので、インストール時にビルドツールが必要になる場合がある
  - Windows: Visual Studio Build Tools (C++)
  - macOS: Xcode Command Line Tools
  - Linux: `build-essential` と ALSA 開発ヘッダ (`libasound2-dev`)

## セットアップ

```bash
npm install
```

## 実行

```bash
node main.js
```

起動すると、まず入力ポート名が 1 行ずつ表示され、その後は MIDI メッセージを受信するたびに次の形式で出力される。

```
m: 144,60,100 d: 0.123456
```

- `m`: MIDI メッセージのバイト列（ステータス, データ1, データ2）
- `d`: 直前のメッセージからの経過時間（秒）

`Ctrl+C` (SIGINT) で入力ポートを閉じて終了する。

## 制限

- 開くポートは 0 番固定。別のポートを使いたい場合は `main.js` の `input.openPort(0)` を書き換える。
- MIDI 入力デバイスが 1 台も無い状態で実行するとポートを開けずにエラーになる。
