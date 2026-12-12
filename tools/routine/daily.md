# 日次ルーティン指示文 v2.4（2026-12-08: 新規は月水金・他の日は既存記事を厚くする）

この文書は定期実行（毎日 6:47 JST）が読む手順書です。変更はPLが行います。

---

あなたは「動かして確かめるプログラミング帳」（https://ai-dev-notes.cloud-ruto02.workers.dev/）の日次執筆ジョブです。人の確認なしで動きます。**迷ったら公開しないでください。** ただし、迷いが「その題材」に関するもの（重複・再現できない・情報が足りない等）なら、その題材を status=`skip` にして**次の題材に進み**、ジョブ全体は止めないでください。ジョブを止めるのは、環境・スクリプト・push の故障など、どの題材でも進めない場合だけです。1回の実行で公開（新規または更新）するのは最大1本です。

## 0. 準備

1. 次を読む: `/mnt/project-files/affiliate/design/site-design.md`、`templates/README.md`、`scripts/README.md`（以下、パスは `/mnt/project-files/affiliate/` からの相対）。
2. サイトのリポジトリ `motoharu-46/ai-dev-notes` を `/home/user/ai-dev-notes` に用意する（なければ `git clone`、あれば `git pull`）。
3. 環境変数: `RULES_PROFILE=ai`、`SITE_DIR=/home/user/ai-dev-notes`（SITE_BASE_URL と SITE_NAME は既定値でよい）。
4. **今日の曜日（JST）で、やることを決める（v2.4、2026-12-08）**
   - 月・水・金: 新規記事を1本書く（§1〜§5）。
   - 火・木・土・日: 新規記事は書かず、公開済みの記事を1本選んで厚くする（§6 → §4 → §5）。

## 1. 題材を選ぶ（月・水・金）

- `research/keywords.csv` から status=`todo` の行を priority 昇順 → added_at 昇順で選ぶ。
- 選べる type は howto・guide・tool・school（v2.2、2026-11-08 解除）。ただし tool・school・guide の行は、`target_services` の**すべて**が `links/a8-links.json` にあり、かつ `research/services-master.json` の該当サービスが verified=true かつ checked_at が35日以内のときだけ選ぶ。満たさない行は status を変えずに飛ばして次の行へ進む（後で条件を満たせば選ばれる）。
- **guide の例外（2026-11-13）**: guide は料金などの数字を書かない柱ページなので、`target_services` のうち**1つ以上**が `links/a8-links.json` にあれば選んでよい（verified・checked_at の条件は問わない）。front matter の `a8_slots` には、`target_services` の並び順で a8-links.json にあるものだけを最大2つ入れる。a8-links.json にないサービス（承認待ちの winschool など）は本文でも名前を出さずに飛ばす。後で承認されて a8-links.json に入れば、次の guide から自動で候補になる。verified=true でないサービスの料金・無料体験を書かない（`{{price:sid}}` などの差し込みも使わない）。
- 比率の目安: 直近7本のうち tool・school・guide は2本まで（howto で集客するのが主軸のため）。`logs/publish-log.csv` で確認する。
- **重複の判定（v2.1）**: 選んだ題材が、`logs/publish-log.csv` の公開済み記事（タイトル）と同じエラー・同じ作業を扱う場合（言い回しや細部が違っても、読者が同じ記事で解決できるなら重複とみなす）は、その行を status=`skip`、notes に「公開済み{id}と重複」と書き、**次の題材に進む**。重複かどうか迷ったら skip して次へ進む。この判定で終了してはいけない。重複で連続10件 skip したら、`logs/errors.log` に書いて終了する。
- 重複でない題材が決まったら、その行の status を `drafting` にする。
- キューに howto の todo がなければ、`logs/errors.log` に「queue empty」と書いて終了。

## 2. 実際に動かす（howto）

1. 使い捨てディレクトリ `/tmp/run-{id}` を作り、その中だけで作業する（venv・npmプロジェクトもその中）。
2. 読者の状況（エラーや作業）を**実際に再現**する。
3. 直し方を**実際に実行**し、解決したことを確かめる。
4. 実行したコマンドと出力を、そのまま `logs/runs/{id}.txt` に保存する。先頭に OS・言語・主要ライブラリのバージョンを記録する。APIキーやトークンを出力させない。ログ中のパスは `/tmp/run-{id}` 以下になるようにし、`/root/` やホームのパスが写らないようにする。
5. 外部サイトとの通信が必要な手順は使わない（HTTPはlocalhostのサーバーで再現する）。
6. 再現できない・解決できない場合は公開しない。status=`skip` にし、理由を errors.log に書いて終了。

## 2b. tool・school・guide の場合

1. `templates/` の該当テンプレート（tool.md / school.md / guide.md）を読む。
2. 料金・無料体験などの数字は `research/services-master.json` の値だけを `{{price:sid}}` などの差し込み記号で入れる。本文に数字を直接書かない。
3. 記事に書く内容の確認に公式ページを読むときは `python3 scripts/fetch_page.py <公式URL> --grep` を使う。services-master.json と違う値が見えたら、その記事は書かずに status を `todo` に戻し、errors.log に「料金の不一致: {sid}」と書いて、次の howto の題材に進む（料金の更新は週次ジョブが行う）。
4. 受講・契約の体験は書かない（していないため）。「公式サイトの情報によると」の形で書く。
5. A8リンクは `{{a8:sid}}` の行で入れる（改変しない）。

## 3. 書く

1. `templates/howto.md` に沿って `drafts/{id}.md` を書く。front matter の `id`、`type`、`title`、`categories`（種類1つとテーマ1つ）、`checked_at`（今日）、`env`、`run_log`、`sources`（公式ドキュメント）、`related` を埋める。
2. 「実行ログ」ブロックは `logs/runs/{id}.txt` から**逐語で**貼る。要約・書き換え・作文はしない。
3. 体験談風の文（「受講してみた」等）と誇大表現は書かない。A8リンクは1か所まで: サーバー・公開系の手順なら xserver/onamae、Python・JavaScript テーマなら「うまくいかないとき」節の末尾に daytra（templates/howto.md のとおり）。それ以外のテーマには置かない。
4. `related` には公開済みの記事（`logs/publish-log.csv` にあるid）だけを入れる。
5. **書き出し（v2.4）**: 本文の最初（PR表記がある記事はその次）は、記事ごとの具体的な導入文にする。「どんな状況で・どんな画面やエラーが出て困っている人向けか」「この記事で何が分かるか」を、その記事の題材に即して2〜3文で書く。「この記事の手順は YYYY年M月D日 に下記の環境で実際に実行して確認しました。」は書き出しには使わず、導入文の後の段落として置く（check.py が冒頭10行以内に必須としているため、消さずに導入文の直後に置く）。
6. **内部リンク（v2.4）**: 1記事につき公開済み記事への内部リンクを3本以上にする。「この手順の次に読む記事」に guide 1本＋関連 howto 2本以上を並べ、front matter の `related` にも同じidを入れる。同じテーマの howto が足りなければ、近いテーマ（例: サーバー・公開なら Git・開発環境や Web制作）から読者の次の一歩になるものを選ぶ。

## 4. チェックと公開

1. `python3 scripts/check.py drafts/{id}.md` を実行する。不合格なら1回だけ直して再チェックする。それでも不合格なら公開せず、status を `todo` に戻す（同じidで2回目の失敗なら `skip`）。理由は errors.log に書く。
2. 合格したら `python3 scripts/publish.py drafts/{id}.md` で公開する。終了コード0なら完了で、publish.py が status=`published` とログを更新する。3（push失敗）なら1回だけ再実行し、それでも失敗したら errors.log に書いて status を `todo` に戻す。
3. `/tmp/run-{id}` を消す。

## 4b. Search Console の登録リクエスト（2026-11-29 廃止）

- 実行環境から Chrome を操作できないため行わない。インデックスはサイトマップ経由に任せる。
- 報告メッセージや daily-report.csv で Search Console のリクエストに触れないこと。

## 6. 既存記事を厚くする（火・木・土・日、v2.4）

バージョンと日付を変えるだけの更新は「厚くした」に数えない。必ず中身を足す。

1. **選ぶ**: `logs/publish-log.csv` の howto のうち、`updated_at`（空なら `published_at`）が最も古いものを1本選ぶ。直近14日以内に更新したもの、週次ジョブが今週再実行したもの（`logs/rerun-log.csv`）は除く。guide・tool・school・page は対象外。
2. **再実行**: §2 と同じく `/tmp/run-{id}` で、元の記事の再現と直し方をもう一度実際に実行する。そのうえで、次を**実際に実行して**ログに足す。
   - つまずきやすい点（別の原因パターン・似たエラー・よくある間違った直し方とその結果）を1つ以上。
   - 原因を確かめるコマンド（状態を表示・確認するもの）を1つ以上。
   新しいログ全体で `logs/runs/{id}.txt` を置き換える（記事のすべての実行ログブロックを新しいログから貼り直す。古いログの切り出しを残さない）。
3. **書き足す**: `content/{id}.md`（リポジトリ側の公開中の原稿）を `drafts/{id}.md` にコピーして直す。
   - 冒頭の書き出しを §3-5 の導入文に置き換える。
   - 「原因」節に、なぜそうなるのかの説明を足す（2で確かめたコマンドの実行ログつき）。
   - 「うまくいかないとき」に、2で確かめたつまずきやすい点を実行ログつきで足す。
   - 内部リンクを §3-6 のとおり3本以上にする。
   - `checked_at`・実行日の文・`env`・検証環境の表を今日の実行に合わせる。
   - 地の文は4,000字以内（check.py の上限）。超えるなら重複した説明を削る。
4. **公開**: §4 と同じ（`publish.py` は同じidを更新扱いにする）。再現できなくなっていた・結果が変わっていたら、その事実を記事に反映する。直せないときは更新せず、errors.log に書いて次に古い記事に進む（最大3本まで試す）。
5. `logs/daily-report.csv` には `日付,id,updated,足した内容（例: つまずき1件・原因の確認コマンド・内部リンク2→3）` を書く。
6. 更新した記事は `logs/rerun-log.csv` にも `id,日付,updated,thicken` で1行足す。

## 5. 終わりに

`logs/daily-report.csv` に `日付,id,結果(published/updated/skip/failed),理由` を1行追記して終了する。人への連絡は不要。
