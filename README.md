# 請求書仕分け・原価集計（T013）

HEALTH ARCHI が提供する、請求書（PDF・写真）のAI読み取り→現場別原価集計ツール。

## 公開URL
https://healtharchi.github.io/seikyu-shiwake/

## できること
- 現場登録で工事番号を自動発行（例：2607-001）
- 請求書のPDF・紙の撮影写真をAIが読み取り（支払先・金額・日付・費目・現場の案）
- AIの案を人がワンタップ確定 → 現場別の原価に積み上げ
- 実行予算と実績の差額・消化率を常時表示（超過は赤）
- データはブラウザ内保存（localStorage）。請求書ファイルはサーバーに保存しない

## 使い方
[使い方ガイド](./guide.html) を参照してください。

## 構成
- 静的単一HTML（外部ライブラリ依存なし）
- AI読み取りAPI：`/api/seikyu/parse`（別リポジトリ・ライセンス認証必須）

## 開発・運営
HEALTH ARCHI（https://healtharchi.com）
