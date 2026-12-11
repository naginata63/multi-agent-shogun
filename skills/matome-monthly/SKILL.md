---
name: matome-monthly
description: |
  毎日ドズル社切り抜きの月次総集編(「N月総集編 ドズル社ベストシーン全部見せます！」)を、候補出しから非公開アップ・サムネ・公開一式まで通す。
  前の月に入れた改善(並び・左上の札のルール一行・ファンのコメントの飛び出し・間詰め・自chショートの場面・総尺・サムネの形)を落とさぬよう、並べ替え(matome_order.py)と前月との突き合わせ(matome_check.py)を関門にする。
  「総集編つくって」「N月総集編」「月次総集編」「月のまとめ」「matome」「/matome-monthly」で起動。
  Do NOT use for: テーマもの(名場面集・縦断・ランキング。手順書 yokonaga_cards_quiz_build.md / ranking_video_cards_bgm.md)。総点検そのもの(/yokonaga-qc)。サムネの描き方(/thumbnail)。左上の札の文面(/yokonaga-head-card)。
argument-hint: "[月の略号 例 nov] [YYYY年M月] [前の月の略号 例 oct]"
allowed-tools: Bash, Read, Write, Edit, Agent, Skill
---

# /matome-monthly — 月次総集編

> 掟の正本は memory の索引 `index_ranking_thumb.md`(総集編の段)と下の「改善の台帳」。組立の中身は `projects/dozle_kirinuki/scripts/matome_build2.py` の頭の説明。
> このスキルは回す順と、通すまで先へ進まぬ関門を書く。月ごとに新しい改善を入れたら、**台帳に一行足し、matome_check.py に検査を足す**(足さねば翌月に落ちる)。

## North Star

- その月の本編を見ていない人が、頭から見て飽きずに最後まで見られる、25分前後の「今月のベストシーン集」。
- 前の月より悪くしない。前の月に入れた改善は、言われなくても全部入れる。
- 場面の採否・頭尻は台本(編集アプリの JSON)が正。殿が「任せる」と仰せなら将軍の責任で決める。公開は殿。

## なぜこの作りか(殿の言葉の時系列)

- 2026-10-27「2026年9月の総集編ということがわからない」— サムネに「N月総集編」と年月の帯。
- 2026-10-31「10がつまだおわってねえよ」— 月が終わってから作る。
- 2026-10-31「ダサい」「うざくないか？ドパガキってわかる？」— 予告札・止め札・「このあと」は使わぬ。維持率は中身の密度と並びで上げる。
- 2026-10-31「必ずいれろ」— 自chのショートに採った場面は全部入れる。
- 2026-10-31「みじかくない？」— 16分は短い。20〜30分。
- 2026-10-31「じちゃんねるしかみてない ひとりがいいわけない」「全員だして キーワード並べる形」「ネコおじはないな」— サムネは全員+キーワード。
- 2026-12-05「11月総集編つくって」「場面選定はまかせる」「キーワード微妙」→ ファンのコメントに多い語の札の案で「cで」。
- 2026-12-11「11月総集編さ いままでとおなじつくり？？日付順に見えるけど」「ちゃんと10月で入れた改善ポイントいれろよ あとスキルかしておけ」— 11月を公開日順で組み、ルール一行とコメントの飛び出しも減らしていた。控えには「作りは10月と同じ」と書いていた(器が同じなだけ)。このスキルと matome_check.py はその再発防止。

## 改善の台帳(前の月までに入れた物。全部入れる)

| # | 改善 | いつから | どこで入る | 検め |
|---|------|---------|-----------|------|
| 1 | 導入カード・予告・止め札なし。0秒から本編 | 10月 | matome_build2.py | matome_check「煽りの言葉」+ 目で頭を見る |
| 2 | 左上の札(見出し / 企画のルール一行 / 日付と元題)を頭6秒 | 10月 | scene_meta の rule・編集 JSON の label | matome_check「ルール一行」「見出し」= 全場面 |
| 3 | 並び: 1本目は文脈なしで分かる短い場面。点の高い場面を前半に厚く。同じ回を隣り合わせぬ。同じ回の中は話の順。最後は締めの場面 | 10月 | `matome_order.py --write` | matome_check「同じ回が隣り合う所」= 0。上位8の位置は order の表で見る(10月は 2,4,7,10,12,14,15,22 番目) |
| 4 | ファンの時刻つきコメントの飛び出し(👍20以上・70字以内・メンバー本人のコメントは除く) | 10月 | scene_meta の comment/likes/ts/pos | matome_check「コメントの飛び出し」= 前月の率-10pt か 75% 以上(10月 34/38・11月 34/42) |
| 5 | 場面の中のだれた間を詰める(pieces) | 10月 | scene_meta の pieces | matome_check「間詰め」+ 総点検 |
| 6 | 場面ごとに -16 LUFS、仕上げ -14 LUFS・真のピーク -2.5 dBTP 以下 | 10月 | matome_build2.py | qc_machine.py |
| 7 | 締めの絵20秒(終了画面の置き場) | 10月 | matome_build2.py | 尻のコマ |
| 8 | 自chのショートに採った場面は全部(区間は殿が通した書き出しのまま) | 10月 | must_shorts.json | matome_check「自chのショート」 |
| 9 | 総尺 20〜30分 | 10月 | 候補の数 | matome_check「総尺の見積もり」 |
| 10 | 物差しは コメント👍+リプレイの山+チャットの山。月が終わってから全件取り直す | 9〜10月 | harvest_<月>.sh・matome_candidates.py --chat | 控えに件数を書く |
| 11 | 概要欄は場面ごとのチャプター+元動画リンク。「投稿順」とは書かぬ | 10月 | matome_build2.py | matome_check --out |
| 12 | サムネ: 全員(胸から上・場面ごとの顔)+その月のキーワードの札+大見出し「N月総集編」+年月の帯。主役にネコおじを置かぬ。キーワードはファンのコメントに多い語 | 10〜11月 | /thumbnail・`<月>_matome_thumbnail_group_*` | 殿が選ぶ |
| 13 | 公開一式(固定コメント・コミュニティ投稿・終了画面)を release_kit.md に | 10月 | work/<月>_matome/release_kit.md | 殿に渡す |

## 手順(例は 11月 = nov・前月 oct。作業は `projects/dozle_kirinuki/` で)

### 0. 始める前
- 暦を見る。その月の最後の本編が公開され、コメントが溜まってからにする(末日の回は翌日)。
- **前の月の控え `work/<前月>_matome/NOTES.md` と、この台帳を読む。** 前の月の台本(`work/editor/<前月>_matome.json` の header1)に並びの方針が書いてある。
- 作業フォルダは新しく切る(`work/<月>_matome/`)。前の月の物を上書きせぬ。

### 1. 対象の回と物差し
- 対象 = その月の本編(`work/comment_db/<月>_pool.json`)。外す回(狩猟祭・大会・感想配信・抽選配信など)は `pool_excluded.json` に訳つきで。
- コメントを全件取り直す(`work/comment_db/harvest_<月>.sh`。直列・6秒間隔。並列で叩くと IP BAN)。リプレイの山とチャットも採る。
- `python3 scripts/matome_candidates.py <月> --raw-dir raw_<月> --chat --per-video 6 --max 110` → `<月>_selected_v1.json`。

### 2. 台本(編集アプリの JSON が正)
- 必ず入れる枠: その月の自chショートの場面を `must_shorts.json` に(区間は殿が通した書き出しのまま)。
- 前の月の `make_editor.py` を新フォルダへ写し、RULE(回ごとの企画のルール一行)と PICK(場面・見出し・選んだ訳)を書き換える。場面は文字起こしを読み、前フリからオチまで(窓の外も読む)。
- コメントの札は、👍が一番多い物が70字を超えたら**次点を見る**(11月はここで18場面が札なしになった)。見出しと同じ文のコメント・区間の外の台詞を指すコメント・締めの場面には付けぬ。
- 出す物: `work/editor/<月>_matome.json`・`scene_meta.json`・`cuts_dl_list.txt`。編集アプリは `scripts/clip_editor_server.py --project <月>_matome --port <空き>`(URL は中身を取り寄せて確かめてから殿へ)。
- 殿が JSON を触った後は、丸ごと差し替えぬ(id 一致で継ぎ足す・書き換え前に控え)。

### 3. 並び(関門)
```bash
python3 scripts/matome_order.py nov --opener s04 --closer p24            # 表を見る
python3 scripts/matome_order.py nov --opener s04 --closer p24 --write    # 並べ替えて書く(控えを取る・ルール一行を全場面に戻す)
```
- opener = 文脈なしで分かる短い場面(15〜60秒)。closer = その月の締めにふさわしい場面(決着・挨拶)。
- 表の「点の上位8の位置」が前半に寄っているか見る。話がつながる場面(前の場面を受ける台詞)は、同じ回の中の順が守られているか目で見る。
- **公開日順・回ごとに固める並びにせぬ。**

### 4. 前の月との突き合わせ(関門)
```bash
python3 scripts/matome_check.py nov --prev oct
```
- NG が0になるまで先へ進まぬ。コメントの札を付けなかった場面は、訳を `apply_fixN.py` か NOTES.md に書く。
- 前の月と違う作りにする所があれば、**殿に伺ってから**。黙って変えぬ。

### 5. 素材・下組み
```bash
bash work/nov_matome/dl_cuts.sh                                     # 1080p の区間。取った後、絵と音の長さを比べる
bash scripts/heavy.sh env MATOME_OUT=work/nov_matome/out_draft1 python3 scripts/matome_build2.py nov 2026年11月
```
- 版は新しいフォルダ名で(out_draftN)。前の版を消さぬ。

### 6. 総点検と直し
- `/yokonaga-qc`(機械の測り・頭尻・目付け)。直しは `work/<月>_matome/apply_fixN.py` に訳つきで書き、新しい out_draftN で組み直す。
- コメントの札は、出る秒のコマを全部見る(顔・本家のテロップ・デバッグ表示に乗らぬか。左上の札が消えた後か。尻の2秒だけにならぬか。オチを先に言わぬか)。
- 並べ替えた後は、場面の境目(前の場面の尻→次の頭)を全部聞き直す。
- 仕上げに `python3 scripts/matome_check.py nov --prev oct --out work/nov_matome/out_draftN`。

### 7. 非公開アップ・サムネ・公開一式
- `scripts/youtube_uploader.py upload ... --privacy private`。予約は付けぬ。題・概要欄・タグを読み戻す。
- サムネは /thumbnail(台帳12の形)。殿が選んだ1枚を付け、maxres を取り直して目で見る。
- `release_kit.md`(固定コメント・コミュニティ投稿・終了画面: A=前の月の総集編・B=その時の長編・登録ボタン)を書く。
- 完成の知らせは高優先の ntfy で URL つき。公開は殿。

### 8. 控え
- `work/<月>_matome/NOTES.md` に、台帳の番号ごとに「前の月と同じ / 違う(訳)」を書く。**「作りは前の月と同じ」の一行で済ませぬ。**
- その月に殿から新しい指摘を受けたら、memory に残し、この台帳と matome_check.py に足す。

## 通ったと言える条件

- matome_check.py が NG 0(台本)と NG 0(--out つき)。
- /yokonaga-qc の重い指摘が0で、直した所を将軍がコマと音で確かめてある。
- 非公開で上がり、題・概要欄・サムネを YouTube から読み戻してある。
- NOTES.md に台帳の番号ごとの控えがある。

## してはならぬこと

- 前の月の台本・控え・この台帳を読まずに組み始める。
- 公開日順・回ごとに固めた並びのまま出す。
- 「器(matome_build2.py)が同じ」を「作りが同じ」と書く。
- 予告札・止め札・「このあと」の煽り。
- 月の途中で作り始める。
- 殿の指示なしの公開・予約。視聴者のコメントへの返信。

## 使う物

| 物 | 場所(projects/dozle_kirinuki/) |
|----|------|
| 候補出し | `scripts/matome_candidates.py`・`work/comment_db/harvest_<月>.sh` |
| 台本づくり(月ごとに写して直す) | `work/<月>_matome/make_editor.py` |
| 並び | `scripts/matome_order.py` |
| 前月との突き合わせ | `scripts/matome_check.py` |
| 組立 | `scripts/matome_build2.py`(重い処理は `scripts/heavy.sh` で1本ずつ) |
| 直しの記録 | `work/<月>_matome/apply_fixN.py`・`NOTES.md` |
| サムネ | `scripts/<月>_matome_thumbnail_group_codex.sh` / `_compose.py` |
| 手本 | 10月 `work/oct_matome/`(release_kit.md・select_notes.md)・11月 `work/nov_matome/`(NOTES.md・apply_fix3.py) |
