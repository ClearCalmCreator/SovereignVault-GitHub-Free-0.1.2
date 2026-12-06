# SovereignVault GitHub — Free

**ローカル完結のファイル・バックアップツール(Windows x64 / 無償版)**

ご家庭や個人利用向けの **無償版** です。指定したフォルダを別の場所(外付けドライブ、USBメモリ、別フォルダなど)へコピー／同期し、必要に応じて履歴を残せます。
**データは外部サーバーへ送信されません。**

![Version](https://img.shields.io/badge/version-0.1.2-blue)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-lightgrey)
![License](https://img.shields.io/badge/license-Proprietary-red)

---

## ⬇️ ダウンロード

**[▶ 最新版 v0.1.2 をダウンロード](../../releases/latest)**

| ファイル | 用途 | サイズ |
|---|---|---|
| `SovereignVault-GitHub-Free_0.1.2_x64-setup.exe` | インストーラー(推奨) | 2.28 MB |
| `sovereignvault-github-free_0.1.2_portable.exe` | インストール不要のポータブル版 | 6.29 MB |

> 各ファイルの SHA256 は `SHA256SUMS.txt` に記載しています。ダウンロード後に照合できます。

---

## 1. 動作環境

| 項目 | 要件 |
|---|---|
| OS | Windows 10 / 11(64bit) |
| ランタイム | Microsoft Edge WebView2 Runtime(Windows 11は標準搭載／10は要インストール) |
| 空き容量 | 約 30 MB(アプリ本体)＋同期先の容量 |
| 管理者権限 | **不要**(ユーザー領域にインストール) |

---

## 2. インストール

1. `SovereignVault-GitHub-Free_0.1.2_x64-setup.exe` を実行します。
2. 画面の指示に従うとインストールが完了します。
3. スタートメニューの **SovereignVault-GitHub-Free** から起動します。

**サイレントインストール**(自動配布向け):

```
SovereignVault-GitHub-Free_0.1.2_x64-setup.exe /S
```

### インストール先

```
%LOCALAPPDATA%\SovereignVault-GitHub-Free\
```

### アンインストール

- 設定 → アプリ → 「SovereignVault-GitHub-Free」→ アンインストール
- または `%LOCALAPPDATA%\SovereignVault-GitHub-Free\uninstall.exe` を実行

> アンインストールしても**設定データベースは残ります**。完全削除する場合は下記データ保存先を手動で削除してください。

### データ保存先

```
%LOCALAPPDATA%\com.clearcalmtechnologies.sovereignvault-github-free\sovereignvault.db
```

---

## 3. できること

- フォルダのコピー／同期(手動実行)
- 同期結果のログ確認(成功・失敗・スキップ)
- 除外パターン指定(`.gitignore` 形式)
- 同期先の整合性チェック(修復機能)

---

## 4. Free 版の制限(Personal／Business 版との違い)

| 機能 | Free |
|---|---|
| プロファイル(設定)数 | **1件まで** |
| GitHub 連携(commit／Push／Pull) | ✕(無効) |
| 暗号化バックアップ | ✕(無効) |
| 世代管理(履歴保持) | ✕ |
| 自動同期・スケジュール実行 | ✕ |
| 自動 Push | ✕ |

> 制限に該当する操作を行うと、案内メッセージが表示されます。

---

## 5. 既知の制限

- 本バージョンは NSIS インストーラーのみ提供(MSI は未提供)
- 同期先のファイル数が多い場合、初回コピーに時間がかかることがあります
- ネットワークドライブ／OneDrive等のクラウド同期フォルダを同期先にした場合の動作は環境依存です

---

## 6. スクリーンショット

![メイン画面](screenshots/01-main.png)

> メイン画面。左側でプロファイル(コピー元・保存先)を設定し、右側に状態が表示されます。

---

## 7. セキュリティについて

- 本ソフトウェアは**データを外部サーバーへ送信しません**。処理はすべてお使いの PC 上で完結します。
- 本リポジトリには**ソースコードは含まれていません**。配布物(実行ファイル)と文書のみです。
- 不審な改変を検知できるよう、各リリースに `SHA256SUMS.txt` を添付しています。

```powershell
Get-FileHash .\SovereignVault-GitHub-Free_0.1.2_x64-setup.exe -Algorithm SHA256
```

---

## 8. サポート・不具合報告

不具合報告時にお知らせいただきたい情報:

1. バージョン(アプリの画面表示)
2. Windows のバージョン
3. 操作手順と表示されたメッセージ
4. 同期元／同期先のパス構成(個人情報は伏せて結構です)

👉 **[Issues](../../issues)** からご報告ください。

---

## 9. ライセンス

**プロプライエタリ(独占的著作権)** です。詳細は [LICENSE](LICENSE) を参照してください。

| できること | できないこと |
|---|---|
| 無償で使用する | 再配布・販売する |
| 社内業務で使う | 改変・逆コンパイルする |
| URL を紹介する | 派生物を作って配布する |

---

## 10. 変更履歴

詳細は [CHANGELOG.md](CHANGELOG.md) を参照してください。

| 版 | 日付 | 内容 |
|---|---|---|
| 0.1.2 | 2026-12-06 | Push 不具合の修正、同期先リポジトリ破損時の自動復旧、設定の不整合自動修復 |

---

## 11. 運営

| 項目 | 内容 |
|---|---|
| 事業者名 | **ClearCalm Technologies** |
| お問い合わせ | info.clearcalm@gmail.com |
| GitHub | [@ClearCalmCreator](https://github.com/ClearCalmCreator) |

---

© 2026 ClearCalm Technologies. All rights reserved.
