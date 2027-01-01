# Never Die in Vain (NDIV) 日本語化ファイル（本体用 / MOD不要）

戦術機アクションファンゲーム **『Never Die in Vain (NDIV)』**（© 2026 Cigar-Frog Games）の**ゲーム本体向け非公式日本語翻訳ファイル（`ja.po`）**です。  
公式 Modding Kit 同梱の翻訳テンプレート（`mods/MODDING_KIT/ndiv.pot`）に基づいて作成しており、ゲーム本体やスクリプトの改変・MOD導入は不要です。

> Unofficial Japanese translation (`ja.po`) for **Never Die in Vain (NDIV)** (`0.7.11-alpha` – `0.8.1-alpha`), built from the official `ndiv.pot` template. No game files or code mods included.

- **対応バージョン**：`Never Die in Vain (NDIV) 0.7.11-alpha` / `0.7.12-alpha (test)` / `0.7.13-alpha (test)` / `0.8.0-alpha` / **`0.8.1-alpha`**
  - `main` ブランチの `user-dropbox/ja.po` は最新の `0.8.1-alpha`（標準統合された Xinba 4.1.7 研究ツリー・機体・兵装も翻訳済み）向けです。
  - 各バージョン別の `ja.po` および展開用 ZIP は **[Releases ページ](https://github.com/rakutuki/never-die-in-vain-jp-patch/releases)** から直接ダウンロードできます。
- **翻訳状況**：`0.8.1-alpha` 全 17,655 エントリ / `0.8.0-alpha` 全 17,486 エントリ / `0.7.13-alpha` 全 16,310 エントリ / `0.7.12-alpha` 全 16,308 エントリ / `0.7.11-alpha` 全 15,321 エントリ翻訳済み（マブラヴ原作準拠の用語・文体）
- **マルチプレイ対応**：`ja.po` はローカル表示専用のため、相手が未導入でもそのまま Co-op 可能です

> ※ゲーム内表記の通り、これは「**和風**」であって正確な日本語化ではありません。節々に違和感があるかもしれませんが、大和魂で受け流してください。

---

## 導入手順

1. **[Releases ページ](https://github.com/rakutuki/never-die-in-vain-jp-patch/releases)** から、お使いのゲームバージョン（`v0.8.1-alpha` / `v0.8.0-alpha` / `v0.7.13-alpha` / `v0.7.12-alpha` / `v0.7.11-alpha`）の `ja.po` または `NDIV_0.x.x-alpha_JA_Patch.zip` をダウンロードします。
2. `ja.po` をダウンロードした場合は `NDIV.exe` と同じ階層にある `user-dropbox` フォルダの中へ配置します（ZIP の場合は `NDIV.exe` と同じフォルダへそのまま展開してください）。
   ```text
   neverdieinvain-windows/
   ├── NDIV.exe
   └── user-dropbox/
       └── ja.po   <-- ここに配置
   ```
3. ゲームを起動し、メインメニューの **`SETTINGS` → `GAMEPLAY` → `LANGUAGE`** から **`ja`（選択すると「和風」と表示されます）** を選択します。
4. **`0.8.0-alpha` 以降で F8 研究ツリー画面が中国語になっている場合**：格納庫で **`F8`** を開き、画面右上の **`Japanese`** ボタンをクリックしてください（研究ツリー側だけ別途切り替えが必要です。一度切り替えれば次回以降も保持されます）。
5. （お好みで）**`SETTINGS` → `AUDIO`** からボイス字幕言語を日本語に設定してください。

---

## 既知の仕様・注意事項

- `0.7.11`–`0.7.13` ではゲーム本体側の書式チェッカー仕様により、英文中に `% f` / `% s` の並びを含む 2 文（`"Try 20% fewer BETA"` および `"100% suits most monitors..."`）のみ英語表示へフォールバックされます（`0.8.0-alpha` では解消済み）。動作への影響はありません。
- 誤訳・訳語の揺れ・UI枠からのはみ出しなどがあれば、Issue や Pull Request でお知らせいただけると助かります。

---

## クレジット・ライセンス・免責事項

- 本プロジェクトは **『Never Die in Vain』**（© 2026 Cigar-Frog Games）の公式 Modding Kit の仕組みを利用した、**非公式・非商用の日本語翻訳ファイル**です。
- 『マブラヴ』および関連する知的財産権は各権利者に帰属します。
- ゲーム本体のプログラム・アセット・および第三者製MODファイルは一切含まれていません。
- 公式の [MODDING_KIT/CREDITS.txt] および [LICENSE.txt] の方針に従い、**本翻訳ファイルの販売・有償配布・寄付の募集等の商用利用は一切禁止**します。
- 権利者またはゲーム開発者様からの要請があった場合は、速やかに公開を停止・削除いたします。
