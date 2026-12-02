# 夜間取り込み

Obsidian に増えたノートを、毎日 0:10 に自動でページ化して push する仕組み。
設計書 §8 の取り込み工程を、人の手を介さずに回す版。
**Q&A に限らない**（手順メモ・調査メモ・早見表も対象。§3 を参照）。

- 対象: `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/yuki_1/` の次の2つの vault 配下の md（**フォルダの中まで再帰的に見る**）

  | vault | アプリ | `source.file` の形 | `docs/` の写し先 |
  |---|---|---|---|
  | `Blender/` | Blender | `Q&A/Q&A_xxx.md`（接頭辞なし） | `docs/Q&A/…` |
  | `AfterEffects/` | After Effects | `AfterEffects/Q&A/Q&A_xxx.md` | `docs/AfterEffects/Q&A/…` |

  アプリは vault で決まり、分類は**そのアプリのラベルの中だけ**で行う。vault を足すときは `scripts/paths.ts` の `VAULTS` に1行足し、
  `<アプリ>/Q&A` / `テクニック` / `知識` の3ラベルを `labels.json` に作る。接頭辞を付けるのは、vault 間で `Q&A/Q&A_xxx.md` が衝突しないようにするため
  （Blender は導入時から接頭辞なしなので、既存の `source.file` を壊さないよう空のまま）
- 除外: `*まとめ.md`（各フォルダの索引）/ `assets/`・`.obsidian/`・`.trash/`
- 原文は取り込み元のフォルダ構成のまま `docs/` に写す（`docs/Q&A/Q&A_xxx.md`）
- 実行: launchd（`com.yuking108.note001.daily-import`）
- ログ: `~/Library/Logs/note001-import.log`

---

## 1. 流れ

```
launchd 0:10
  └ scripts/import-daily.sh
      ├ 前提確認   main ブランチ / 作業ツリーが綺麗 / 必要なコマンドが揃っている
      ├ brctl download   iCloud 上の実体を落とす
      ├ git fetch + ff-only   リモートに追いつく
      ├ npm run pending   ページ化されていない md を洗い出す
      │
      └ md ごとに:
          ├ docs/ に原文をコピー
          ├ claude -p（読むだけ）  tags と本文から title / mainLabel / subLabels /
          │                        noteKind / summary を決める
          │                        決めきれなければ **見送り**
          ├ npm run new            器を作る（ラベルの実在チェックはここ）
          ├ meta.json              summary と source を機械的に書く
          ├ claude -p（書く）      index.html を1枚書く
          ├ 検証                   雛形のまま / 短すぎ / 索引エラー → 巻き戻して失敗扱い
          └ git commit             ここまで全部通ったものだけ
      │
      ├ npm test / typecheck / build   1件でもコミットがあれば全体を検証
      └ git push origin main           検証を通ったときだけ
```

## 2. ページ化済みの判定

`content/pages/<slug>/meta.json` の **`source.file`** が唯一の鍵。**取り込み元からの相対パス**で持つ。

```json
"source": {
  "kind": "claude-code",
  "file": "Q&A/Q&A_レンダリングの時刻予約.md",
  "note": "docs/Q&A/Q&A_レンダリングの時刻予約.md を夜間取り込みでページ化したもの"
}
```

人が読む `note` と違い、`file` は書式を崩さないこと。ここが崩れると同じ md が二重にページ化される。
比較は NFC に正規化してから行うので、濁点の表現（NFC / NFD）の違いは吸収される。

## 3. フォルダ・tags とノートの種類

取り込み元は用途ごとに3つのフォルダに分かれている。これは**本人が書いた時点で決めた分類**なので、
tags と並ぶ強い手掛かりとして扱う。

| フォルダ | 中身 | 対応するサブラベル | noteKind の目安 |
|---|---|---|---|
| `Q&A/` | 疑問とその答え（`Q&A_`） | `<アプリ>/Q&A`（`Blender/Q&A` など） | `qa` |
| `テクニック/` | 手順・ワークフロー・効率化（`TIPS_`） | `<アプリ>/テクニック` | `howto` |
| `知識/` | 仕組み・概念・用語など「理解」（`KNOW_`） | `<アプリ>/知識` | `research` / `reference` |

この3つのサブラベルは**互いに排他**（1ページに1つだけ）。メインラベルは従来通り**題材**で決める
（テクニックだから、知識だから、で変わらない）。フォルダが増えても取り込みは動くが、
対応するラベルは自動では作らない（新規ラベルの追加は本人の判断）。

残りの判断材料は **frontmatter の `tags` と本文**。ファイル名の接頭辞だけでは判断しない。

**tags は「本人が書いた時点で付けた分類の意図」**として、最も強い手掛かりに使う。
レジストリ側が `aliases` と大文字小文字を吸収するので、`modeling` → `Blender/モデリング`、
`QandA` → `Blender/Q&A`、`AE` → `After Effects` のように素直に当たる。

| tags の状況 | 扱い |
|---|---|
| レジストリに当たる | そのままラベルに採用 |
| 近い既存ラベルがある（`geometry-nodes` など） | 意味の近いラベルに寄せる |
| 寄せ先が無い（`shortcut` など） | **落とす**（新規ラベルは作らない） |
| tags と本文が食い違う | **本文を優先**（付け忘れ・使い回しがあるため） |
| tags が無い | 本文だけで判断 |
| 未登録のアプリ（`Photoshop` など） | mainLabel を決められないので**見送り** |

`Blender/Q&A` は「疑問とその答え」の形のノートにだけ付く。手順メモや早見表には付けない。

あわせて **noteKind**（`qa` / `howto` / `research` / `reference` / `other`）を判定し、本文の構成に反映する。

| noteKind | 本文の組み立て |
|---|---|
| `qa` | 結論 → 切り分けの順に原因 → 操作手順 |
| `howto` | 何ができるか → 前提 → 番号付きの手順 → つまずく点 |
| `research` | 結論 → 比較表 → 判断の根拠 → 保留した選択肢 |
| `reference` | 引く対象を前に（表・定義リスト中心）。読み物にしない |
| `other` | 原文の構造を尊重しつつ結論を先頭に |

noteKind は `meta.json` には残さない（ページの見た目に効くだけで、分類の軸ではないため）。

## 4. 見送り（skip）

無人実行では **メインラベルの確定に自信が持てないものを作らない**。次のときは見送る。

- mainLabel の候補が複数あって、公式ドキュメントの構成から決めきれない
- 原文が短すぎる・書きかけ
- どのアプリ（第一階層）にも属さない
- レジストリに無いラベルを返してきた（`npm run new` が弾く）

見送った md は `.import-state.json`（git 管理外）に理由とその時点の更新時刻を記録し、翌晩以降は候補から外れる。
**md に手を入れれば更新時刻が変わり、自動で候補に戻る。** 台帳を無視して全部やり直すなら `--all`。

```bash
npx tsx scripts/import-state.ts list          # 見送り中の一覧と理由
npx tsx scripts/import-state.ts clear "Q&A/Q&A_xxx.md"   # 個別に解除
```

サブラベルは**既存レジストリから選ぶだけ**で、新規ラベルは作らせていない。
3段目のラベルを増やすのは本人の判断（設計書 §8.1 の手順4）なので、そこは自動化の対象外。

## 5. 失敗したとき何が残るか

| 状況 | リポジトリの状態 | 通知 |
|---|---|---|
| 見送り | 何も残らない（docs のコピーも消す） | 見送り件数 |
| 執筆や検証に失敗 | 何も残らない（丸ごと巻き戻す） | 失敗件数 |
| テスト・ビルドに落ちた | コミットは残る。**push しない** | 中止した旨 |
| push に失敗 | コミットは残る。翌晩の実行で一緒に push される | 中止した旨 |

通知は macOS の通知センター。詳細はログを見る。

```bash
tail -50 ~/Library/Logs/note001-import.log
```

## 6. 手で動かす

```bash
npm run pending                  # 取り込み対象を確認するだけ
npm run import -- --dry-run      # 前提確認 + 対象の表示
npm run import -- --no-push      # コミットまで（push しない）
npm run import                   # 本番と同じ
npm run import -- --all          # 見送り台帳を無視
```

## 7. 設定

環境変数で差し替えられる。既定値は `scripts/import-daily.sh` の先頭。

| 変数 | 既定 | 用途 |
|---|---|---|
| `NOTE001_VAULT_DIR` | iCloud の Blender フォルダ | Blender の取り込み元 |
| `NOTE001_VAULT_AE_DIR` | iCloud の AfterEffects フォルダ | After Effects の取り込み元 |
| `NOTE001_MODEL` | `opus` | 分類と執筆に使うモデル |
| `NOTE001_MAX_USD` | `4` | 1回の claude 呼び出しの上限 |
| `NOTE001_CLASSIFY_TIMEOUT` | `600` | 分類の制限時間（秒） |
| `NOTE001_WRITE_TIMEOUT` | `1800` | 執筆の制限時間（秒） |
| `NOTE001_BRANCH` | `main` | 対象ブランチ（検証用） |

## 8. launchd

```bash
# 登録
cp scripts/launchd/com.yuking108.note001.daily-import.plist ~/Library/LaunchAgents/
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.yuking108.note001.daily-import.plist

# 今すぐ1回走らせる（動作確認）
launchctl kickstart -p gui/$(id -u)/com.yuking108.note001.daily-import

# 状態
launchctl print gui/$(id -u)/com.yuking108.note001.daily-import | head -20

# 停止
launchctl bootout gui/$(id -u)/com.yuking108.note001.daily-import
```

## 9. 前提と限界

- **Mac が動いていること。** スリープ中に 0:10 を迎えた場合は起床時に走る。電源が落ちていた間は走らない。
  毎晩必ず走らせたいなら `sudo pmset repeat wake MTWRFSU 00:05:00` で起こす。
- **キーチェーンが開いていること。** git push（osxkeychain）と claude の認証の両方がキーチェーンを読む。
- **iCloud の同期が済んでいること。** `brctl download` を先に叩くが、同期が追いついていない md は次の晩に回る。
- **画像は取り込まない。** Obsidian 側の `assets/` は対象外で、原文がスクリーンショットを参照していても
  本文では文章に置き換える。図が要る箇所はインライン SVG で描かせる。
- 1件あたりの費用はモデルと原文の長さ次第（Opus で概ね数百円規模）。抑えるなら `NOTE001_MODEL=sonnet`。
