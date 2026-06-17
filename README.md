# cget-cset

Windowsの組み込みコマンド `clip` を補完する、軽量なクリップボードツールです。

## 概要

Microsoftの `clip` コマンドはクリップボードへの書き込み（標準入力→クリップボード）にしか対応していません。本ツール群はその不足を補います。

- **cget**: クリップボードからテキストを読み取り標準出力に出力（クリップボード→標準出力）
- **cset**: 標準入力からテキストを読み取りクリップボードに書き込み（標準入力→クリップボード、Unicode対応）

## 特徴

- 🚀 **軽量**: 各約23KB、依存なし
- 🔤 **Unicode対応**: クリップボード内部はUTF-16LEで管理。コンソールではアクティブなコードページ（`chcp`）に従い、パイプ・リダイレクトではシステムのANSIコードページ（`GetACP`）に従って変換
- 🔄 **双方向**: クリップボードの読み書きを完全にカバー
- 🖥️ **Windowsネイティブ**: Windows APIを直接使用
- 📦 **単一実行ファイル**: ランタイム依存なし

## インストール

### 方法1: リリースからダウンロード

[Releases](https://github.com/thrashem/cget-cset/releases) からビルド済み実行ファイルをダウンロードしてください。

### 方法2: ソースからビルド

```cmd
# 必要なもの: GCC (MinGW-w64)
winget install BrechtSanders.WinLibs.POSIX.UCRT

# ビルド
gcc -O2 -s -static src/cget.c -o cget.exe
gcc -O2 -s -static src/cset.c -o cset.exe
```

## 使い方

### 基本的な使用例

```cmd
# クリップボードの内容を表示
cget

# クリップボードに書き込む
echo "Hello World" | cset

# クリップボードの内容をファイルに保存
cget > output.txt

# ファイルをクリップボードに読み込む
type file.txt | cset
```

### 応用例

```cmd
# クリップボードの内容を処理して戻す
cget | findstr "keyword" | cset

# Microsoft の clip コマンドとの組み合わせ
echo "data" | clip     # Microsoftの clip を使用
cget | cset            # 往復処理

# ディレクトリ一覧をクリップボードに
dir | cset
```

### コマンドラインオプション

```cmd
# ヘルプを表示
cget --help
cset -h
cget /?
```

## Microsoft clip との比較

| コマンド | 方向 | 備考 |
|---------|------|------|
| `clip` | 標準入力→クリップボード | Microsoft公式 |
| `cset` | 標準入力→クリップボード | Unicode対応版 |
| `cget` | クリップボード→標準出力 | clip にない機能を提供 |

## 終了コード

### cget

- `0`: 成功（テキスト出力）
- `1`: クリップボードを開けない
- `2`: テキストデータなし

### cset

- `0`: 成功
- `1`: メモリ確保失敗
- `2`: 標準入力なし
- `3`: 文字変換失敗
- `4`: クリップボードを開けない
- `5`〜`7`: クリップボード操作失敗

## 技術情報

- **言語**: C（Windows API）
- **コンパイラ**: GCC（MinGW-w64）
- **サイズ**: 各約23KB
- **依存**: なし（静的リンク）
- **動作環境**: Windows XP以降
- **エンコーディング**: コンソール直接出力時はアクティブなコードページ（`chcp`）に従う。パイプ・リダイレクト時はシステムのANSIコードページ（`GetACP`、日本語環境ではShift_JIS）に従う

## ライセンス

MIT License - [LICENSE](LICENSE) ファイルを参照してください。

## 作者

Copyright (c) 2025 thrashem

## コントリビューション

プルリクエスト歓迎です。以下の点にご注意ください。

- 既存のコードスタイルに従うこと
- Windowsとの互換性を維持すること
- 外部依存を追加しないこと