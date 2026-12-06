# 変更履歴 / Changelog

本プロジェクトの主な変更点を記録します。
形式は [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) に準拠し、
バージョニングは [Semantic Versioning](https://semver.org/lang/ja/) に従います。

---

## [0.1.2] - 2026-12-06

### 修正 (Fixed)

- **Push 不具合の修正(重要)**
  - 症状: `error: The destination you provided is not a full refname … You must fully qualify the ref.`
  - 原因:
    1. 同期先リポジトリが rebase 中断状態になり HEAD が detached になる
    2. その結果 `"HEAD"` がブランチ名として保存される
    3. `HEAD:HEAD` という不正な refspec で Push していた
  - 対応:
    - refspec を `HEAD:refs/heads/<branch>` に変更
    - 空文字・`HEAD`・detached HEAD を実際のブランチ名へ自動解決
    - Pull 失敗時は rebase / merge を自動中止して元の状態へ復帰
    - 起動時に DB の `remote_branch` が `HEAD` / 空なら `main` へ自動修復
    - 画面側でも `"HEAD"` をブランチ名として保存しないガードを追加
- 同期先リポジトリ破損時の自動復旧
- 設定の不整合の自動修復

### 既知の制限 (Known Issues)

- MSI は本ビルドでは生成していません(Free 構成は NSIS のみが正)
- メモリ制約環境向けに `codegen-units=16` / `lto=false` でビルドしているため、
  バイナリサイズは既定構成より大きくなります

---

## [0.1.1] - 2026-11-27

### 追加 (Added)

- Personal / Business エディションのビルド構成
- ステルス(Stealth)ブランドのビルド構成
- 複数言語対応(日本語 / English / Français)

### 備考

- 本バージョンは**未公開**(社内ビルドのみ)

---

## [0.1.0] - 2026-11-25

### 追加 (Added)

- 初回実装
- フォルダのコピー / 同期(手動実行)
- 同期結果ログ(成功・失敗・スキップ)
- 除外パターン指定(`.gitignore` 形式)
- 同期先の整合性チェック

### 備考

- 本バージョンは**未公開**(社内ビルドのみ)

---

## 公開方針

本リポジトリでは **公開した版のみ** を記録します。
未公開の社内ビルドは記録対象外です。

[0.1.2]: https://github.com/ClearCalmCreator/SovereignVault-GitHub-Free-0.1.2/releases/tag/v0.1.2
