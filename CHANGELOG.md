# 📜 更新履歴

更新履歴はこのファイルに記録します。

## v2.0.1（2026-12-09）

コード整形とディレクトリ構造の見直し。機能・URL・文言・挙動は不変。

### 変更

- 整形基準として `.prettierrc.json`（printWidth 100、インデント2、ダブルクォート、セミコロンあり、末尾カンマ）と `.editorconfig`（UTF-8 / LF / インデント2）を追加し、densha 等の姉妹サイトと基準を統一
- Prettier で Web 資産を一括整形（index.html / style.css / app.js / js/mozaya-core.js / sw.js / tests/mozaya-core.test.js / manifest.webmanifest / package.json）。1行に圧縮されていた manifest.webmanifest と package.json も展開表記に統一
- ディレクトリ構造は点検の結果、姉妹サイトの慣行（ルートに index.html / style.css / sw.js / manifest.webmanifest、画面配線はルートの app.js、純粋ロジックは js/、アイコンは icons/、テストは tests/）と既に一致しているため、公開 URL と資産パスは変更しない
- Service Worker のキャッシュ名を `mozaya-v3` へ更新（整形で資産の内容が変わるため）

### 継続（既知の注意点）

- 画像端のぼかし透けは未修正のまま引き継ぎ、画面の赤字の注意事項（一時対処）をそのまま維持。恒久対応は検討送り・未決定

## v2.0.0（2026-12-09）

HTML / CSS / JS の基礎からの再設計（sabasute v3.1.0 方式）。機能・URL・文言の意味は不変。

### 変更

- HTML をセマンティック構造へ書き直し（header / nav / main / section / footer、見出し階層、スキップリンク、各セクションへの aria-labelledby）
- CSS を style.css の層構成（デザイントークン → ベース → レイアウト → コンポーネント）へ書き直し。配色・雰囲気は維持
- テーマ切り替えボタンの絵文字を SVG アイコンへ変更（表示切替は CSS が data-theme で担当し、JS は aria-label の更新のみ）
- フッターをブランド＋説明＋ナビ構成へ統一
- コントラスト比 4.5:1 未満だった箇所を修正（ライトテーマの eyebrow 文字色に濃いティールを採用、主要ボタンの地色を白文字と 4.5:1 以上を満たす濃色グラデーションへ変更）
- Service Worker のキャッシュ名を `mozaya-v2` へ更新

### 継続（既知の注意点）

- 画像端のぼかし透けは未修正のまま引き継ぎ、画面の赤字の注意事項（一時対処）をそのまま維持。恒久対応は検討送り・未決定

## v1.0.0（2026-11-28）

全リポジトリ再作成の一環として、旧実装（バージョンは日付管理）をパリティ基準にゼロから再実装した初版。機能・挙動・文言は旧実装と同一で、バージョンを 1.0.0 にリセットした。

### 追加

- 純粋ロジックの単体テスト（Web 25件、Windows ロジック 35件）。旧リポジトリにはテストがなかった
- ルートの一括ビルドスクリプト（`build.sh` / `build.bat`）
- DESIGN.md（パリティ棚卸しと判断記録）

### 変更

- 純粋ロジックを `js/mozaya-core.js`（Web）と `windows/MozayaLogic.cs`（Windows）に分離（挙動は不変）
- Service Worker のキャッシュ名を `mozaya-v4` から `mozaya-v1` にリセット
- CI に `workflow_dispatch` と単体テストのステップを追加
- Windows 版 exe を GitHub Release に添付しない運用に変更（全リポジトリ統一の「Release はノートのみ」方針）

### 継続（既知の注意点）

- 画像端のぼかし透けは未修正のまま引き継ぎ、画面の赤字の注意事項（一時対処）を維持。恒久対応の方法案は DESIGN.md に記録（検討送り・未決定）
