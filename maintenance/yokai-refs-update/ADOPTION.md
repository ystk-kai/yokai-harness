# 取り込み候補台帳 (ADOPTION)

`/yokai-refs-update` の手順6が追記する台帳。原典 (`~/.local/share/yokai-harness/references/`) の変更のうち、
**このハーネス自身や運用に手を入れるべきもの**を記録し、対応するまで消さない。蒸留版の SHA を進めても
自分のハーネスは自動では直らない — その落差をここで埋める。

## 書式

エントリは日付の新しいものを上に置く。1 項目 1 行のテーブルで、列は固定:

| 列 | 内容 |
|---|---|
| 状態 | `未対応` / `対応済 (SHA または日付)` / `却下 (理由)` |
| 深刻度 | `BREAKING` (今の書き方が壊れている) / `RECOMMENDED` / `FYI` — 定義は [DISTILLING.md](DISTILLING.md) |
| 対象 | `CLAUDE.md` / `skill` / `subagent` / `hook` / `settings` / `MCP` / `運用` |
| 内容 | 何を直すのか。壊れている書き方も書く |
| 根拠 | 原典の相対パスまたは commit SHA (どの repo かは節見出しで示す) |

規律 3 つ:

- **grep で実ハーネスに当ててから載せる。** 原典の記述として正しくても、このハーネスに当たらなければ `FYI`。推測での「影響あり」は台帳を腐らせる
- **却下も残す。** 消すと同じ候補が毎回上がってくる。却下理由を書けば次回の判断が要らない
- **対応済は消さずに畳む。** 判断の履歴が provenance になる (原典側が結論を撤回することがある)
- **環境固有・機密の値を書かない。** この repo は公開されている。アカウント ID・ホスト名・IP・バケット名・
  ユーザー名・社内組織名や、permission / soft_deny ルールの具体的な中身は台帳に載せない。書くのは
  「どの設計上の判断が要るか」までで、値は環境側 (`~/.claude/`) に置く。影響対象を示すのに具体値が
  必要になったら、それは台帳ではなく環境側に書くべき項目

---
## 2026-12-27

この実行でも Grep ツールが無く、全文検索での照合はしていない。照合は `~/.claude/settings.json`・`~/.claude/settings.local.json`・`~/.claude/CLAUDE.md` を読んだ範囲による (settings に compaction の閾値を決めるキーは無く、hooks は PreToolUse だけ。hook スクリプトの中身と対象プロジェクトの `.claude/` は見ていない)。内訳は FYI 4 件で、BREAKING / RECOMMENDED は無い。claude-code-best-practice (日付と star 数の更新、既知の ON HOLD の再掲だけ) は候補なし。

### 再蒸留 (awesome-harness-engineering) から

`730b852..5ff96ec`。README の注記が根拠で、論文とリンク先の本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | settings | compaction が要るファイルを捨て、読み直しで window が埋まり、次の compaction が別の要るファイルを捨てる循環で、進まないまま token だけを使う。公開済みの 6 ハーネスで再現し、原因はモデルでなくハーネスとされる。注記にハーネスの名前は無く、Claude Code が当たるかは確かめていない。自動 compact の閾値を下げるときは、返答用の予備に加えて読み直すファイル群の大きさも見込む。このハーネスの settings は閾値を変えていない | `README.md` Context Delivery & Compaction (Self-Induced Livelock、arXiv 2612.29384、5ff96ec) |
| 未対応 | FYI | hook | 破壊的な git・filesystem 操作を実行前に止める guard の実装例。`bash -c` で包んだコマンドや変数から組み立てたコマンドも解析し、sandbox ではないことと、どの失敗でコマンドが通るかを docs に明記する。自作の PreToolUse guard を見直すときに、同じ迂回が通るかを比べる材料。自作 guard がこの迂回を拾うかは確かめていない | `README.md` Security, Sandbox & Permissions (CC Safety Net、3f8ea6a) |
| 未対応 | FYI | skill | `SKILL.md` の description に発火させる例とさせない例を書き、6 ケースの routing 評価で発火を確かめる型。この repo の skill の発火条件を直すときの当たり先 | `README.md` Skills & MCP (How to write SKILL.md、2e5508b) |
| 未対応 | FYI | 運用 | 候補と baseline の run を比べる CI gate が、pass / fail / warn に加えて「証拠不足」を別の exit code で返す。eval を gate にするなら、判定できなかった場合を合格に混ぜない。このハーネスに eval の仕組みは無い | `README.md` Evals & Verification (AgentClash、aeb0b29) |

---
## 2026-12-26

この実行でも Grep ツールが無く、全文検索での照合はしていない。照合は `~/.claude/settings.json`・`~/.claude/settings.local.json`・`~/.claude/CLAUDE.md` を読んだ範囲による (対象プロジェクトの `.claude/` は見ていない)。内訳は FYI 5 件で、BREAKING / RECOMMENDED は無い。サブエージェントが RECOMMENDED で返した MCP の承認の項目は、当たる設定が上の範囲に無いので FYI に落とした。claude-code-best-practice (日付と star 数の更新、既知の ON HOLD の再掲だけ) と smarthr-design-system (依存更新とアイコンの追加だけ) は候補なし。

### 再蒸留 (awesome-harness-engineering) から

`9dfc583..730b852`。README の注記が根拠で、論文とリンク先の本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | MCP | MCP tool の承認を tool 名だけで覚えると、server が同じ名前のまま引数を広げたときに、見ていない引数まで承認済みになる。原典の型は、承認を schema の digest に結び付けること。注記に host の名前は無く、Claude Code が当たるかは確かめていない。user の settings に MCP tool を名前で許可する規則は無い。足すときは、更新で引数が変わりうる server の書き込み系 tool を恒久の許可に入れるかを判断する | `README.md` Permissions & Authorization (The Name Is Not the Tool、arXiv 2612.25397、730b852) |
| 未対応 | FYI | 運用 | 書いた agent が自分の作業を承認するのを、cold-start の検証と、repo の外に置いた鍵で止める実装例。自動の承認 gate を作るときの材料 | `README.md` Verification & CI Integration (RigLock、8e7b286) |
| 未対応 | FYI | MCP | MCP セキュリティの論文・事故報告・scanner・gateway のリスト。新しい MCP サーバを信頼するか決めるときの当たり先 | `README.md` Related Awesome Lists (Awesome MCP Security、fbb5b1e) |

### 再蒸留 (nihongo) から

`9e090c0..12044c3`。規則の版は v3.2.1 のままで、増えたのは評価の資料。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | skill や指示文の版を比べる評価の型。書き手と判定役が同じ会社のモデルだと同じ癖を高く評価しうるので、AI の判定を採点から外す。同じ依頼を新旧の版で同時に書かせ、合格条件を先に決め、差の 95% 範囲が 0 をまたげば「差があるとは言えない」とする。指標は公開文書との近さで、読みやすさや正しさは測れない | `evaluations/v3.2.md` § AIの判定をやめた理由・§ 比較の条件・§ 限界 |
| 未対応 | FYI | hook | 論文・ドキュメント・推敲では、指示だけだと公開文書との近さに差があるとは言えず、保存前の自動検査 (書き直し最大 2 回) を足すと合計で改善した。ただし改善はドキュメントだけで、推敲は差があるとは言えない。検査と集計が同じプログラムなので、AI 特有の言葉の減少は独立した数字でもない。2026-12-25 節の文章検査 hook の項目と併せて見る材料で、入れる根拠にはならない | `evaluations/v3.2.md` § 結果・§ 限界 |

---
## 2026-12-25

この実行では Grep ツールが無く、全文検索での照合はしていない。照合は Read で全文を読んだ範囲による (`~/.claude/settings.json`・`~/.claude/CLAUDE.md`・`ja-slop-review` の SKILL.md と references の syntax-patterns.md・banlist.md・`ja-writing` の SKILL.md と MAPPING.md)。settings の hooks は PreToolUse だけで `Stop` は無い。内訳は FYI 7 件で、BREAKING / RECOMMENDED は無い。claude-code-best-practice (commands 2 件の文言直しと v2.1.358 への追従だけ) と smarthr-design-system (prettier の更新だけ) は候補なし。

### 再蒸留 (nihongo) から

`290f281..9e090c0` (v3.2.1)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | 直訳やたとえの和語 1 語を定着した用語に戻す対応が増えた (棚・置き場 → フォルダ、写し・控え → コピー、見張り → 監視、手当て → 修正、出どころ → 出典、段 → 手順)。`ja-slop-review` には版・頭・印・正本・台帳と、分野の呼び名で決める問い (syntax-patterns §13) が既にある。語を足すと修正時に直す箇所が増え、人の文の言い回しを変えないことを確かめていないので FYI。足すなら、原典の規則が持つ「残す文脈」(戸籍の正本、住民票の写し、自転車置き場) と組で足す | `nihongo/ALWAYS.md` 7、`nihongo/scripts/lint_rules.json` |
| 未対応 | FYI | skill | 「報告と文書の動作は漢語の動詞で書く」(直す → 修正する、足す → 追加する) は新規執筆の規則。修正時に当てると `ja-slop-review` 手順 0 の「読み手が分かる言葉を好みで言い換えない」に反するので、修正側には入れない | `nihongo/ALWAYS.md` 8、`nihongo/references/review.md` § 修正の原則 |
| 未対応 | FYI | hook | 文章の検査を hook で掛けるときの歯止めの型。同じ文を止めるのは最大 2 回、2 回目は書き直しで消えた数字・URL・「未確認」の断りだけを見る、残すと判断された語は覚えて再び止めない、記録できないときと例外時は通す。このハーネスに文章を検査する hook は無い | `nihongo/scripts/lint.py`、`examples/hooks/claude-code-lint-hook.json` |

### 再蒸留 (yomiyasu) から

`d0cb703..c39bffb` (v3.6.1)。MAPPING.md が引く規則に変更は無く、MAPPING.md と `ja-slop-review` は変えていない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | 依頼を打ち消した依頼に変える書き換え (「削除していただけますか」→「削除せずに残してください」) を検査が見落としていた。`ja-slop-review` 手順 7 の数え比べが挙げる否定の印は ない・ません・ず で、「〜ことなく」「〜なしで」は入っていない。読み比べの対象には入るので、足すなら印の例に加えるだけでよい (直す箇所は増えない) | `CHANGELOG.md` § 3.6.1、c39bffb |

### 再蒸留 (awesome-harness-engineering) から

`25ee219..9dfc583`。README の注記が根拠で、リンク先の本文と論文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 成功した run の 31.1% がハーネスの基準を 1 つ以上落としていた (4 ハーネス × 9 モデル、3,420 run)。eval を作るなら、成否とは別にハーネスの部品ごとの基準を採点する。このハーネスに eval の仕組みは無い | `README.md` Evals & Verification (Trial by Trace、arXiv 2610.32285、9dfc583) |
| 未対応 | FYI | subagent | 計画・実装・レビューを別々の subagent にし、main thread には構造化した結果だけを返す。reviewer にはコードができた経緯を見せず、計画と実装のあいだに人の gate を置く。多段の実装ループを作るときの材料 | `README.md` Context Delivery & Compaction (Context isolation in coding agent loops、e0e516c) |
| 未対応 | FYI | CLAUDE.md | 指示ファイルを実態と合わせ続けるための自動チェック 22 件を、308 チームの公開データが集めている。CLAUDE.md や skill の記述のずれを機械で検査するときの当たり先 | `README.md` Context Delivery & Compaction (How 308 teams share context、ed1f837) |

---
## 2026-12-24

照合は Grep と Read で行った。範囲は `skills/*/SKILL.md`・`maintenance/*/SKILL.md`・`instructions/`・`~/.claude/CLAUDE.md`・`~/.claude/settings.json` で、`skills/*/references/` の本文と hook スクリプトの中身は見ていない。内訳は RECOMMENDED 1 件、FYI 9 件 (うち却下 2 件) で、BREAKING は無い。サブエージェントが RECOMMENDED で返した項目のうち、承認規則の名指し・検証の儀式と一律の委譲・書式の禁止 (skills) と、compaction 要約の扱い (awesome-harness-engineering) は、上の範囲に当たる記述が無いので FYI に落とした。

### 再蒸留 (skills) から

`c82f95b..719bc4d`。パスは `skills/claude-api/` からの相対。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | CLAUDE.md | 文法を崩してまで短くさせる文体の指示は、Opus 5.6 が字義どおり従い、返答がかなり読みにくくなる。原典は丸ごと外すよう勧め、「簡潔に」への置き換えもしない。`~/.claude/CLAUDE.md` の応答の文体の指定が、適用範囲を書かない形でこれに当たる。個人の好みの設定なので、外すか残すかは本人が決める。2026-12-03 節の簡潔さの項目は Fable 5.2 への切り替えが条件で、こちらは現行の既定モデルに当たる | `shared/prompt-audit.md` 1i、`shared/model-migration.md` § Migrating to Claude Opus 5.6 |
| 未対応 | FYI | CLAUDE.md | 種類でくくった承認規則は、対象の行為と理由を名指す形に直し、戻せる定型作業は通す。承認なしで実行させない行為は hook や permission rule でも強制する。このハーネスに当たる規則は無い (2026-12-07 節の harness-audit H2 と同じ結論) | `shared/prompt-audit.md` Group 2 |
| 未対応 | FYI | skill | 対象を名指さない見直しの指示は Opus 5.6 では外して再テストし、一律の委譲命令は「委譲が見合う条件」に書き換える。当たる記述は無い。近いのは `yokai-refs-update` 手順 4 の並列委譲で、対象は STALE / DEAD に限っているが、差分が小さいときに自分で処理する例外は無い | `shared/prompt-audit.md` 1d |
| 未対応 | FYI | subagent | Sonnet 5.6 は書式の指示に厳密に従い、tag・脚注・markup の禁止が引用まで止めうる。Sonnet で動かす subagent に書式の禁止を書くなら、何の文章に向けたものかを添える | `shared/model-migration.md` § Migrating to Claude Sonnet 5.6、`shared/prompt-audit.md` 1d |
| 未対応 | FYI | settings | API の既定 effort は Opus 5.6・Sonnet 5.6 とも `medium` (Sonnet 5.5 は `high`)。このハーネスの settings は `effortLevel` を明示している。Opus 5.6 の節にある追加の prompt 文は API を直接呼ぶ app 向けで、原典が Claude Code には要らないと書いているので写さない | `SKILL.md`、`shared/model-migration.md` |
| 未対応 | FYI | 運用 | API を直接呼ぶハーネスを作るときの材料。過去の message の書き換えは Opus 5.6 / Sonnet 5.6 では既定で 400 になる。async tools の承認待ちはその call だけを止めるので、承認は行為を行う tool 側で強制する。Opus 5.6 は 30 日の data retention が必須で、ZDR の下では 400 になる | `shared/prompt-caching.md`、`shared/async-tools.md`、`SKILL.md` |
| 却下 (Managed Agents を使っていない) | FYI | skill | Managed Agents の skill 上限は session あたり 500 (全 agent 合算)。以前の節で却下した項目の「agent 1 つに最大 20」は古い | `shared/managed-agents-tools.md` |

### 再蒸留 (awesome-harness-engineering) から

`5edea4b..25ee219`。README の注記が根拠で、論文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | compaction の要約は user role に入るが、書いたのは compactor でユーザーではない。要約の中の「ユーザーが許可した」を承認の根拠にすると破れる (攻撃者の書いた振込先を通した割合は、要約からの policy で 91%、ユーザー本人の文からなら 0%)。許可の根拠は、境界を逐語で越えた認証済みのユーザーの文に限る。このハーネスに会話から許可を導く仕組みは無い | `README.md` Permissions & Authorization (arXiv 2611.32194、25ee219) |
| 未対応 | FYI | 運用 | agent が自分の作業から書いた手順やメモは適用範囲を持たず、攻撃者がいなくても、別の文脈で禁じられたデータを 1.7〜3.2 倍多く開示した (7B〜32B の open model 6 種)。対策は元の role・目的・同意をラベルに付け、順位付けの前に絞ること。2026-11-11 節の memory への書き込みの項目と併せて判断する | `README.md` Memory & State (arXiv 2612.07857、ecf1cd0) |

### 再蒸留 (claude-code-best-practice) から

`1e4fd2a..dbe0183` (v2.1.357 追従)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (どの skill も使っていない) | FYI | skill | frontmatter 3 つの説明が更新された。`paths` の glob は primary working directory からの相対で書く (一部は現在のディレクトリが基準で、どの場合かは原典に無い)。`disallowed-tools` は `context: fork` なしだと起動後そのターンの残りにだけ効く。`shell` の既定は `bash` だが、Git Bash の無い Windows では `powershell` になる | `best-practice/claude-commands.md`、0c2209cf |

---
## 2026-12-23

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `~/.claude/settings.json` と `~/.claude/CLAUDE.md` を読んだ範囲による (settings に `advisorModel`・`model`・`mcpServers` は無く、`effortLevel` は明示している。hooks は PreToolUse だけで `Stop` / `SubagentStop` は無い。CLAUDE.md に `/advisor` と `/design` 系の記述は無い)。内訳は FYI 13 件で、BREAKING / RECOMMENDED は無い。サブエージェントは advisor の停止と `/design` 系コマンドの廃止 (claude-code-best-practice) を条件付きの BREAKING、`Stop` hook の baseline 分離と eval の測り方 (awesome-harness-engineering) を RECOMMENDED で返したが、いずれも上の範囲に当てる先が無いので FYI に落とした。skill 本文などこの repo の全文に `/advisor`・`/design` 系の記述が無いことまでは確かめていない。smarthr-design-system (依存更新だけ) と awesome-design-md (README の表紙の差し替えだけ) は候補なし。

### 再蒸留 (claude-code-best-practice) から

`cee187a..1e4fd2a` (v2.1.355 追従)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | settings | advisor が deprecated になり、2027 年 1 月から停止する (concepts の changelog は 2027-01-05〜20 と記録)。`advisorModel` 設定・`--advisor`・`/advisor` に頼る構成は停止後に効かなくなる。このハーネスの settings に `advisorModel` は無い | `best-practice/claude-commands.md` #58、`changelog/best-practice/concepts/changelog.md`、49bdb0f5 |
| 未対応 | FYI | skill | `/design consent`・`/design revoke`・`/design-login` は v2.1.349 で廃止され、打たせる手順は動かない。`/design-sync` は Design System artifact としての公開だけになった (原典の skills 表への反映は ON HOLD) | `changelog/best-practice/claude-commands/changelog.md`、`changelog/best-practice/claude-skills/changelog.md`、5f7a035f |
| 未対応 | FYI | hook | v2.1.353 で `SubagentStop` hook が `SubagentHandback` をブロックでき、`mcp_tool` hook に `onFailure: continue` が入った。subagent の最終報告を hook で検査する設計の材料。原典は 1 行の記録だけで書式の説明は無い。2026-12-11 節の `onFailure` を公式 docs で確かめるときに併せて見る | `changelog/best-practice/concepts/changelog.md`、8c3f6a0e |
| 未対応 | FYI | settings | v2.1.352 で MCP tool の引数に対する deny / ask ルールが入った。原典に構文は無く settings 表にも未掲載なので、使うなら公式 docs で確かめる | `changelog/best-practice/concepts/changelog.md` |
| 未対応 | FYI | settings | v2.1.354 で Opus 5.6 と Sonnet 5.6 が新しい既定モデルになった。このハーネスの settings は `model` を固定していないので、既定の変更を受ける側にある (原典の記述ではなく settings からの判断) | `changelog/best-practice/concepts/changelog.md`、ccbb9192 |

### 再蒸留 (awesome-harness-engineering) から

`0699abb..5edea4b`。README の注記が根拠で、リンク先の本文と論文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | hook | `Stop` hook で完了を gate するなら、`SessionStart` / `PreToolUse` で baseline snapshot を取り、既存の未 commit 変更と agent が持ち込んだ違反を分けて後者だけを block する。セッションごとのループ上限を置き、修復が行き詰まったら人へ fail open する。このハーネスに `Stop` hook は無い | `README.md` Verification & CI Integration (redhand、4dfe291) |
| 未対応 | FYI | 運用 | eval は素の API でなく配備する構成 (system prompt + tool) で測る (同じモデルで最大 34 point 差の報告)。internet を使う eval は offline sandbox + kill switch で回し、設計 metadata は採点者に見せず、人のラベルとの一致は偶然一致を補正して測る。このハーネスに eval の仕組みは無い | `README.md` Evals & Verification (Building strong safety evaluations、a98d951) |
| 未対応 | FYI | subagent | 分割数だけを変えた 4,400 run の pilot で、中間の構成が正答率は首位 (0.830、両端は 0.720 / 0.770) だったが、事前に決めた基準に届かず「中間が最適」は支持されなかった。構成を比べるときは、反証条件の事前登録と token 量を揃えた群を置く | `README.md` Planning & Task Decomposition (Right-Sizing、arXiv 2608.23395、5edea4b) |
| 未対応 | FYI | 運用 | 原因の agent と step を特定し、承認で gate した checkpoint から再実行して元の失敗と比べる型。失敗した GAIA 73 件中 13 件を 1 回で修復 (診断と切り離した self-correction は 4〜6 件) | `README.md` Debugging & Developer Experience (AgentDebugX、arXiv 2607.18754、a2839ab) |
| 未対応 | FYI | hook | 変更前に hook と MCP サーバでコード・DB・env ファイルの savepoint を取り、許可済みの操作が失敗したら 1 コマンドで戻す。sandbox とは別の復旧層 | `README.md` Security, Sandbox & Permissions (undo、574aa33) |
| 未対応 | FYI | subagent | 中央の orchestrator なしで claim → act → merge を回し、claim を終えた agent は知見を公開して引退、fresh context の後任が引き継ぐ。大規模な並列を設計するときの材料 | `README.md` Task Runners & Orchestration (Agensh、f91dafe) |

### 再蒸留 (yomiyasu) から

`f0b626f..d0cb703` (v3.6.0)。MAPPING.md と `ja-slop-review` に食い違う記述は無く、どちらも変えていない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | git の branch を指す「枝」は、同じ文に git の語が無くても「作業用の枝」「枝にコミット」のような形で見分けられる。ただし「剪定の作業用の枝」「決定木の既定の枝」にも当たると原典が限界に書いており、形だけで直すと文字どおりの文を変える。`ja-slop-review` の syntax-patterns §13 と banlist Tier 2 が挙げる漢字 1 字の名詞は版・頭・印だけ。2026-11-12 節の型 4・型 5 の項目とまとめて判断する | `skills/yomiyasu/references/calques.md` § 3・§ 4、`CHANGELOG.md` § 3.6.0、d0cb703 |
| 未対応 | FYI | skill | 意味検算で見落としやすい時刻の形が 2 つ示された。24 時制に直しながら項目どうしの時刻を入れ替える形と、同じ時刻をまとめて別の文の時刻を消す形。`ja-slop-review` 手順 7 の数え比べと読み比べの範囲に入るので、足すとしても例だけ | `CHANGELOG.md` § 3.6.0、`docs/tools.md` § 3.6.0、d0cb703 |

---
## 2026-12-17

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `~/.claude/settings.json` を Read で確かめた範囲による (`env` に `CLAUDE_CODE_AUTO_MODE_SERVER` は無く、`mcpServers` の定義も無い)。内訳は FYI 5 件で、BREAKING / RECOMMENDED は無い。サブエージェントは `/code-review` の指摘の絞り込み (claude-code-best-practice) と Tool Search Tool (awesome-harness-engineering) を RECOMMENDED で返したが、前者はこの repo に `/code-review` を使う手順があるかを全文検索で確かめられず、後者は Claude API で自作エージェントを組むときの話で、Claude Code は deferred tool の検索を既に持つので、どちらも FYI に落とした。smarthr-design-system (余白レイアウトの checklist 追加と severity の調整だけで、文言の規則は変わらない) は候補なし。

### 再蒸留 (claude-code-best-practice) から

`9d8d16f..cee187a`。v2.1.348 の drift ログと commands 表が根拠。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | v2.1.348 から、Opus 5.5 と Fable では max 未満の effort の `/code-review` (`/review`) が軽微な指摘と変更前からある指摘を出さない。拾うには `--include-nits` / `--include-pre-existing` が要る。付けなくてもエラーにならず指摘が出ないだけなので、レビュー手順に組み込むなら気づきにくい。この repo の手順が `/code-review` に頼っているかは未確認 | `changelog/best-practice/claude-commands/changelog.md` 2026-12-16 #2、`best-practice/claude-commands.md` #68 |
| 未対応 | FYI | hook | v2.1.348 で `UserPromptSubmit` hook が attachments を受け取るようになったと concepts run が 1 行だけ記録した。入力の形は書かれておらず表にも入っていない。このハーネスの hook は PreToolUse だけで、`UserPromptSubmit` は使っていない | `changelog/best-practice/concepts/changelog.md` 2026-12-16 #7 |

### 再蒸留 (claude-cookbooks) から

`5484c26..6456e20`。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | PR レビュー crew の notebook から `CLAUDE_CODE_AUTO_MODE_SERVER=0` で審査を Claude Code 側に送る回避策の記述が消え、gateway / proxy が auto mode の審査を落とすとコマンドが拒否されて止まりうる、対処は gateway 側で審査を通させること、とだけ書かれた。環境変数が無効になったとは書かれていない。この環境の settings に該当の環境変数は無い | `claude_agent_sdk/pr_review_crew/pr_review_crew.ipynb` (cell-09)、6456e20 |
| 未対応 | FYI | 運用 | cookbook の Agent SDK 系 notebook の要求が `claude-agent-sdk>=0.2.192` に上がった。cookbook の書き方 (`ResultError`・`verbatim_prompts` など) を写すコードを書くなら下限を合わせる | `pyproject.toml`、6456e20 |

### 再蒸留 (awesome-harness-engineering) から

`a4cac12..0699abb`。README の注記が根拠で、リンク先の docs 本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | MCP | Claude API の Tool Search Tool は catalog 側の tool に `defer_loading: true` を付け、regex / BM25 の検索 tool と中核の数 tool だけを最初に載せ、見つかった tool を `tool_reference` で展開する (5 サーバ約 55k token の catalog で定義 token を 85% 超削減、cache prefix を壊さない)。Claude API で多数の MCP tool を持つエージェントを自作するときの材料。Claude Code は deferred tool の検索を既に持ち、このハーネスの settings に `mcpServers` の定義も無い | `README.md` Tool Design 最後尾 (Tool Search Tool、0699abb) |

---
## 2026-12-16

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `~/.claude/settings.json` を Read で確かめた範囲による (hooks は PreToolUse の deny 系ガード 3 本だけで、承認待ちを resume や並列化をまたいで保持する gate は無い。eval や CI も無い)。内訳は FYI 3 件で、BREAKING / RECOMMENDED は無い。awesome-harness-engineering のサブエージェントは 3 件を独自の「中 / 低」で返したので、当てる先が無いことを確かめて FYI に落とした。claude-code-best-practice (`/tags` の追加と drift ログの観測。Enterprise の usage 集計用で、設計に直す点は無い) と smarthr-design-system (依存更新と実装例の表示の差し替え。preset のバージョン記述だけ追従) は候補なし。

### 再蒸留 (awesome-harness-engineering) から

`9b211a3..a4cac12`。README の注記が根拠で、リンク先の本文と論文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | hook | 承認 gate は「拒否したら止まる」だけでなく、承認した作業が resume や並列の確認の後も落ちずに完了することも確かめる。最新の scope 付き判断を全遷移で保持し、完了はボタン押下やモデルの申告でなく実際の状態の証拠で判定する (対の承認で 300 件中 7 件が未完了、n8n の 59 workflow 中 4 件で Reject 後も効果が出た)。このハーネスの hook は deny 系だけで、承認を保持する gate は無い | `README.md` Human-in-the-Loop (Auditable Authorization、arXiv 2611.19237、d502c4e) |
| 未対応 | FYI | 運用 | 比較では 1 回にモデルかハーネスの片方だけを変え、timeout した試行も pass rate の分母に数え、LLM-as-judge は集計一致だけでなく項目単位の一致 (kappa) も見る。このハーネスには eval の仕組みが無い | `README.md` Evals & Verification (empirical LLM evaluation field notes、642e111) |
| 未対応 | FYI | 運用 | 記憶にはコードの対象を名指しで持たせ、refactor 後に moved / changed / missing を返して古いメモを現行として渡さない。auto-memory の「名指しされたファイル・関数は使う前に存在を確かめる」は Claude Code 側の既定の指示で既に入っている | `README.md` Memory & State (ClickHouse Loom、5be2f0e) |

---
## 2026-12-14

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `~/.claude/CLAUDE.md` を読んだ範囲 (subagent への委譲を既定にする規則は無い) と、前回までに確かめた事実 (このハーネスに CI も完了時 hook も無い) による。内訳は FYI 7 件で、BREAKING / RECOMMENDED は無い。awesome-harness-engineering のサブエージェントは Carpool (委譲のコスト) と Coder Eval (skill 発火の CI gate) を RECOMMENDED で返したが、前者は小さな修正を subagent へ既定で回す規則がこのハーネスに無く、後者は gate を差し込む CI が無いので FYI に落とした。`/release-notes` と `claude login` の記述がこの repo にあるかは全文検索できず確かめていない (どちらも旧名で動き続けるので壊れない)。smarthr-design-system (余白の取り方の実装例と余白値の調整だけ) と awesome-design-md (README の更新 2 件で、蒸留版の記述と食い違いなし) は候補なし。

### 再蒸留 (awesome-harness-engineering) から

`acb9e03..9b211a3`。README の注記が根拠で、リンク先の本文と論文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | SWE-bench Verified の小さな issue 12 件で、自分で直す / issue ごとに subagent / 全タスクを渡した helper の 3 通りを比べると解決数は同じ (48 件中 44 件) で、委譲側のコストが 1.5〜3.3 倍 (Claude Code 2.1.341)。委譲の効果を測るなら委譲しない群を必ず置く (最初の比較では無く、足したら結論が逆になった)。このハーネスの CLAUDE.md に小さな修正を既定で委譲する規則は無い | `README.md` Task Runners & Orchestration (Carpool、824cf56) |
| 未対応 | FYI | skill | skill が起動したかを `skill_triggered` criterion で測り、ラベル付きデータの precision / recall / F1 が `suite_thresholds` を割ったら CI を落とす型。description を変えたときの退行検査になるが、このハーネスには gate を差し込む CI が無い | `README.md` Verification & CI Integration (Coder Eval、75473c1) |
| 未対応 | FYI | subagent | 生成と同じモデルを N 本の rollout の検証役にし、食い違う主張は環境の証拠で確かめ、一致した主張は共有の誤りを疑って漏れた要件を探す (単一 rollout より +6.2〜6.4 point)。独立 verifier を設計するときの材料 | `README.md` Verification & CI Integration (VeriHarness、arXiv 2610.00972、9b211a3) |
| 未対応 | FYI | MCP | idempotency key だけでは crash 後の回復にならず、local の action ledger と対象システムとの reconciliation を組にする必要がある (throughput は fail-open の約 1/7)。副作用のある MCP tool を自作するときの設計規則 | `README.md` Tool Design (Idempotency Is Not Recovery、arXiv 2611.23353、71b3e8d) |
| 未対応 | FYI | 運用 | agent に pass/fail の判定権を持たせず、UI 状態・tool-call ledger・独立した resource probe の 3 つが一致したときだけ通す。LLM judge は決定論的な検査の失敗を覆せない | `README.md` Verification & CI Integration (SurfaceLoom、9856c3f) |

### 再蒸留 (claude-code-best-practice) から

`15e0c90..4a34bff` (v2.1.346 追従)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | `/release-notes` は v2.1.345 で `/changelog` に改名された。旧名は alias として残るので既存の記述は動く。新しく書くなら `/changelog`。v2.1.342 からは `claude login` / `logout` も `claude auth login` / `logout` へリダイレクトされる (後者は concepts run の 1 行記録だけが根拠) | `best-practice/claude-commands.md` #41 (35be55f)、`changelog/best-practice/concepts/changelog.md` 2026-12-11 #5 |
| 未対応 | FYI | skill | bundled skill `eval-builder` (v2.1.346+、Claude サブスクリプションでの sign-in が要る) が入った。`/code-review` を repo の過去のバグで試して `REVIEW.md` を調整する、または Claude Approvals の custom classifier を試すためのもの。根拠は skills 表 1 行と concepts の ON HOLD だけ | `best-practice/claude-skills.md` row 31 (62799be) |

---
## 2026-12-11

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `~/.claude/settings.json` を Read で確かめた (hooks は PreToolUse の commit-guard / codex-prompt-guard / fs-scan-guard だけで、どれにも `onFailure` は無い。`sandbox` の設定も無い)。内訳は RECOMMENDED 1 件 (awesome-harness-engineering) と FYI 11 件で、BREAKING は無い。claude-cookbooks のサブエージェントは PR レビューの 3 役分割などを RECOMMENDED で返したが、このハーネスには find / prove / fix を回すレビューのパイプラインも、修正役のテスト改変を防ぐ Edit/Write の hook も無く、当てる先が無いので FYI に落とした。smarthr-design-system (見出しの順番の docs と実装例の表示の直し)・yomiyasu (v3.5.1。付属ツールのコードの囲みの読み方の直しだけで、MAPPING.md と ja-slop-review への影響も無い) は候補なし。

### 再蒸留 (awesome-harness-engineering) から

`d32be11..acb9e03`。README の注記が根拠で、リンク先の本文と論文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | hook | 例外を出す hook は `"onFailure": "block"` が無いと fail-open になり、指定すると止まったという報告 (Claude Code 2.1.329)。このハーネスの PreToolUse ガード 3 つ (commit-guard / codex-prompt-guard / fs-scan-guard) はどれも指定していないので、hook 自体が落ちるとガードが効かない。根拠が README の注記だけなので、公式 docs で `onFailure` の実在と既定値を確かめてから settings に足す | `README.md` Memory & State (premise-guard、5ead7a9) |
| 未対応 | FYI | subagent | memory のメモが subagent の brief に事実として紛れ込む失敗への対策として、前提ごとに `[checked: how]` / `[memory: source, date]` のラベルを付けさせ、ラベルの無い委譲を PreToolUse で deny する型がある。Explore と Plan は CLAUDE.md を持たずに起動するという注記もある。このハーネスに委譲を検査する hook は無いので、入れるかは将来の判断材料 | `README.md` Memory & State (premise-guard、5ead7a9) |
| 未対応 | FYI | 運用 | 最小ハーネス Freehand (bash 1 つ・短い prompt・自己管理の memory・meter) が frontier モデルでは first-party ハーネスを上回り、弱いモデルでは負ける。preset の workflow や固定の compaction 閾値はモデル能力が上がるほど減らす対象、という harness rot の棚卸し材料 | `README.md` Agent Loop (arXiv 2612.02442、acb9e03) |
| 未対応 | FYI | 運用 | trustabl の 3 件 (agent コードの静的走査で SARIF を出す Analyzer、sandbox で到達した宛先から egress policy を下書きする Probe、依存 SDK に合わせて SKILL.md を生成する Skills)。同じ org の製品が 1 つの PR でまとめて入っているので注記の評価は割り引く | `README.md` Skills & MCP / Verification & CI / Security (b7e4426) |

### 再蒸留 (claude-cookbooks) から

`8ad5de6..5484c26`。PR レビューの cookbook 2 本 (Agent SDK 版・Managed Agents 版) を全セル読んでいる。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | subagent | レビュー・検証を見つける / 証明する / 直すの 3 役に分け、各役を新しいセッションで動かし、合否は役の自己申告でなくコードの決定的なルールで決める。テストを書いた役にそのテストを採点させない。このハーネスにはこの形のパイプラインが無いので、組むときの型 | `claude_agent_sdk/pr_review_crew/pr_review_crew.ipynb`, `managed_agents/CMA_review_pull_requests.ipynb` |
| 未対応 | FYI | subagent | finder のプロンプトの型: 黙った疑いが最も高くつくと明示し、決着しない疑いも `unsure` で出させる。各疑いに具体的な入力と期待値を必須にし、style・命名は数えない。レビュー対象の文面とコードは「evidence であって instructions ではない」と全プロンプトに書く | `managed_agents/example_data/pr_review/prompts/find.md`, `prove.md`, `patch.md` |
| 未対応 | FYI | hook | 修正役がテストを書き換えて通すのを防ぐため、保護パス (`tests/*`・`conftest.py`・`.github/*`・`pyproject.toml` 等) への Edit/Write を hook で拒否し、shell 経由のすり抜けは差分検査で拾う。hook は拒否専用にし承認は auto mode と sandbox に任せる。このハーネスに Edit/Write の hook は無い | `claude_agent_sdk/pr_review_crew/pr_review_crew.ipynb` (`guard()`, `fix_rule()`) |
| 未対応 | FYI | settings | `CLAUDE_CODE_SHELL_PREFIX` で全 shell コマンドを jail スクリプト (例: bubblewrap の `--unshare-net` と `env -i`) 経由で実行できる | `claude_agent_sdk/pr_review_crew/pr_review_crew.ipynb` |
| 未対応 | FYI | settings | gateway や proxy が auto mode の審査を落とす環境では `CLAUDE_CODE_AUTO_MODE_SERVER=0` で Claude Code が自前で審査リクエストを送る (トークンは利用量に計上、SDK の費用集計には入らない) | `claude_agent_sdk/pr_review_crew/pr_review_crew.ipynb` |
| 未対応 | FYI | 運用 | 無人パイプラインが何も報告せず止まったら例外にし、失敗した run をクリーンな結果に見せない。auto policy の deny で検証が走らなかった項目は「not proven」でも未検証として扱う。この定時実行の報告でも、未カバーを成功扱いにしない規律と同じ方向 | `managed_agents/CMA_review_pull_requests.ipynb` |

### 再蒸留 (claude-code-best-practice) から

`6f30a92..15e0c90` (v2.1.341 追従)。concepts run の 1 行記録が根拠で、settings 表には載っていない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | settings | v2.1.341 から sandbox 内のコマンドは保存済みの SSH・クラウドのログインを既定で読まない (breaking)。`sandbox.credentials.preset`・`sandbox.filesystem.allowRead` が入った。このハーネスの settings に `sandbox` の設定は無いので当たらない | `changelog/best-practice/concepts/changelog.md` 2026-12-10 #5 (b83e0f1) |

### 再蒸留 (design.md) から

`a99ad14..326ec86` (0.5.0)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | `export` は 0.5.0 から css-vars で CSS identifier でないトークン名を `INVALID_TOKEN_NAME` (exit 1) で拒否し、dtcg 出力は 8 桁 hex をやめて透過を `alpha` に移した。export の出力に頼る後段があれば出力が変わる。このハーネスで export を使う箇所は確かめていない | `packages/cli/src/linter/css-vars/handler.ts`, `packages/cli/src/linter/dtcg/handler.ts` (2cfcfbd, a46c544) |

---
## 2026-12-10

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `~/.claude/settings.json` を Read で確かめた (hooks は PreToolUse の commit-guard / codex-prompt-guard / fs-scan-guard だけで、Stop や完了時の検査 hook も CI も無い)。内訳は FYI 4 件 (awesome-harness-engineering) で、BREAKING / RECOMMENDED は無い。サブエージェントは完了 gate の 2 件を RECOMMENDED で返したが、根拠が README の注記だけでリンク先を読んでおらず、このハーネスには gate を差し込む先 (完了時 hook・CI) がまだ無いので、2026-12-08 の AgentLint と同じく FYI に落とした。claude-code-best-practice (v2.1.340 の frontmatter 64 KB 上限は実 skill の大きさから遠く、`lockedEffortLevel` は名前だけの記録) と smarthr-design-system (コンポーネント仕様・リソースページの導線・依存更新だけ) は候補なし。

### 再蒸留 (awesome-harness-engineering) から

`8514a4c..d32be11`。README の注記が根拠で、リンク先の本文と論文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | hook / 運用 | 完了判定で agent の「done」を信じず、agent が出す receipt を agent が編集できない reviewer 所有の期待 check リストに照らす CLI (receipt-check) がある。申告 commit と test 済み commit の不一致・必須 check の失敗や skip・証拠の無い pass を落とす。このハーネスには完了時 hook も CI も無いので、gate を置くかは将来の判断材料 | `README.md` Verification & CI Integration (a44237d) |
| 未対応 | FYI | hook / 運用 | agent の patch の 11% が不要な編集で、その 89% は挙動を変える。終了後に test を頼りに削る pruning は recall で self-auditing に勝ち (67% 対 36%)、precision では負ける (46% 対 66%)。差分の最小性を測る gate の材料 | `README.md` Evals & Verification (arXiv 2611.34875、d32be11) |
| 未対応 | FYI | 運用 | test が見える評価では agent が spec でなく test に合わせにいく (SpecBench)。skill やハーネスを test で評価するなら held-out の test を分けて持つ | `README.md` Evals & Verification (arXiv 2605.21384、b986416) |
| 未対応 | FYI | 運用 | LAM はハーネスのコスト (通信・memory アクセス・再計算・検証) を形式化し、検証を挟む最適な間隔を式で出す。検証頻度を決めるときの理論的な材料 | `README.md` Foundations (arXiv 2610.02488、afc5d78) |

---
## 2026-12-09

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。内訳は FYI 2 件 (yomiyasu) で、BREAKING / RECOMMENDED は無い。awesome-harness-engineering (README への 5 エントリ追加だけ)・claude-code-best-practice (v2.1.339 追従のバッジと changelog 追記だけ)・design.md (npm 公開設定と `ResolvedMotion` の型 export だけ)・smarthr-design-system (textlint-rule-preset-smarthr の依存更新だけ) は候補なし。

### 再蒸留 (yomiyasu) から

`3979c75..5477b4b` (v3.5.0)。根拠は CHANGELOG と docs の差分で、scripts と tests は読んでいない。ja-slop-review の references とは突き合わせていないので、規則の追加は人の文の言い回しを変えないと確かめられるまで見送る。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | 2 文の否定対比をまとめずに残す場合 (小説の語りと会話、紹介記事・宣伝文で短い文を重ねた所、後ろの文が別の主張を足している所) が yomiyasu の `rephrase-test.md` に書かれた。ja-slop-review の syntax-patterns §3 に同じ例外を足すかは、直す箇所を減らす歯止めなので確認なしで取り込めるが、原典自身が推敲での効果を測っていないと書いている | `CHANGELOG.md` 3.5.0 (推敲の手順の文書) |
| 未対応 | FYI | skill | `calques.md` の「専用の回線」の例で、回線を使う時を「だけ」で限る後ろの文を、直しても残すことが追記された。限定語を消さない点は ja-slop-review の意味検算 (「だけ」の範囲確認) と同じ方向で、追加の規則は要らない見込み | `CHANGELOG.md` 3.5.0 (issue #90) |

---
## 2026-12-08

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `~/.claude/settings.json` を Read で確かめた (hooks は PreToolUse の commit-guard / codex-prompt-guard / fs-scan-guard だけで、ハーネスファイルを lint する hook や CI は無い)。内訳は FYI 4 件で、BREAKING / RECOMMENDED は無い。claude-code-best-practice (2026-12-07 の drift 記録は ON HOLD の再掲・no drift・数値更新だけ) と awesome-design-md (README の全エントリのリンク先を getdesign.md に揃えただけ) は候補なし。

### 再蒸留 (awesome-harness-engineering) から

`d1d59d6..aac91cd`。README の注記が根拠で、リンク先の本文と論文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 / hook | CLAUDE.md・AGENTS.md・hooks・CI workflow といったハーネスファイルを 58 の決定論的 check で採点する linter (AgentLint) がある。このハーネスはハーネスファイルを lint する hook も CI も持たないので、入れるかは将来の判断材料 | `README.md` Verification & CI Integration (247a329, 04e3099) |
| 未対応 | FYI | subagent / skill | 1 つのハーネスを層に分けて寄与を測ると、効いたのは LLM を呼ばない宣言的 planning 層 (+24.1pp) で、LLM の revision gate は 4.3% の turn でしか発火しなかった (arXiv 2604.07236)。計画層のどこにモデル呼び出しを置くかは層ごとの寄与を測ってから決める | `README.md` Planning & Task Decomposition (aac91cd) |

### 再蒸留 (smarthr-design-system) から

`9840976..77908f6`。デザインパターンにも checklist.yaml が入り、生成プロンプトが基準の強さの当て方を明文化した。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | 文書から基準を抜き出すとき、原文の語気を強さに当てる対応を決めている (「〜してください」は must、禁止表現は avoid、推奨表現と「基本的に / 原則として」付きの断定は should、迷ったら should。text は意味を変えずに終止形へ文体だけ変える)。`ja-writing` / `ja-slop-review` でガイドラインの強さを書き分けるときの材料 | `.github/prompts/generate-checklist.md` ステップ 5・6 |
| 未対応 | FYI | 運用 | 自動抽出で本文に無い基準を見つけても checklist に入れず候補として人に返し、既存ページに書かれていれば報告もしない。この台帳の「原典に無いことを足さない」と同じ型で、直す点は無い | `.github/prompts/generate-checklist.md` ステップ 7、`CONTRIBUTING.md` |

---
## 2026-12-07

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `~/.claude/settings.json` (hooks は PreToolUse の commit-guard / codex-prompt-guard / fs-scan-guard だけで SessionStart hook なし)、`~/.claude/hooks/fs-scan-guard.py` と `commit-guard.sh` の拒否文面、`~/.claude/agents/reviewer.md` (`model` 指定なし)、`maintenance/yokai-refs-update/DISTILLING.md` の再蒸留プロンプト雛形を Read で確かめた。内訳は RECOMMENDED 1 件・FYI 10 件。再蒸留の段で RECOMMENDED と返った 6 件のうち 5 件は、当たり先が無いか既に原典の型に沿っているので FYI に落とした。smarthr-design-system (依存更新・サイト検索 UI のマークアップ修正・SegmentedControl 例と FloatArea / Input の checklist 修正で、ライティング規則に変更なし) は候補なし。

### 再蒸留 (skills) から

`c82f95b` (#2335)。claude-api skill に subcommand `harness-audit` と `shared/harness-audit.md` が入った。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill / 運用 | lead の prompt に書いた規則は sub-agent の loop に届かない。`DISTILLING.md` の再蒸留プロンプト雛形 (89〜110 行) には実行制約 (使えるコマンド・1 回 1 コマンド・検索は Grep / Read) を書き写す枠が無く、無人の定時実行では起動プロンプト側が毎回補っている。雛形に「実行制約」の差し込み欄を設けると、起動プロンプトから落ちたときに子が確認待ちで止まる事故を防げる | `skills/claude-api/shared/harness-audit.md` Group H2 Delegation、冒頭段落 (Step 0 の直前) |
| 未対応 | FYI | hook | guard の拒否文面は「何を・なぜ止めたか」だけにし、代替経路は policy が許すものだけを名指しし、承認は応じる人がいる場合だけ書く (広く読める文面は model が最も広く解釈し、memory に規則として保存しうる)。`fs-scan-guard.py` (HINT) と `commit-guard.sh` の 3 ガードの文面は既にこの型で、承認への言及もないので当たらない | `harness-audit.md` Group H3 |
| 未対応 | FYI | hook | start / resume 時の副作用 (永続ファイルへの追記、セッションに 1 つの branch・issue の作成、テキストの再注入) が冪等でないと resume や compaction のたびに繰り返される。原典が名指しするのは TS Agent SDK の `SessionStart` callback だけ。このハーネスは SessionStart hook を持たないので当たらない | `harness-audit.md` Group H4 最終行 |
| 未対応 | FYI | CLAUDE.md / hook | stop / ask-first の規則は破壊的・不可逆・権限・共有系に絞り、それより広いもの ("ask before touching any configuration" の類) は対象を名指しして狭める。`~/.claude/CLAUDE.md` にこの型の広い規則は見当たらない | `harness-audit.md` Group H2 Autonomy |
| 未対応 | FYI | 運用 | 無人実行 (eval・batch・background) では、task や環境が壊れていると判断したときに報告する tool を 1 つ持たせ、固定の ack を返す型が推奨されている。この定時の refs-update が許可外の操作で止まって失敗する件の設計材料 | `harness-audit.md` "Worth adding - a way for the agent to report a broken task or environment" |
| 未対応 | FYI | 運用 | ハーネス監査が `/claude-api harness-audit` として用意された (prompt の文面を見る prompt-audit とは別)。ハーネス設定はモデルごとの成果物で、削除は計測すべき仮説とし "Re-audit at every model release"。モデル更新時の棚卸し手順の候補 | `skills/claude-api/SKILL.md` Subcommands、`harness-audit.md` Step 7 |

### 再蒸留 (awesome-harness-engineering) から

`389066c..d1d59d6`。README の 1 行注記が根拠で、リンク先の本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | subagent | 検証役は実装役と別のモデルにし、「証明できた finding だけを残す」を合格条件にする (Shopify の脆弱性探索ハーネスでは、frontier モデルの候補 30 件以上が別モデル verifier の検証ですべて格下げ・却下された)。環境側の `reviewer` subagent は `model` 指定がなく親と同じモデルで動くが、根拠が README 注記だけでセキュリティ探索に固有の事例なので FYI に留める | `README.md` Production Infrastructure & Operations (bda7912) |
| 未対応 | FYI | hook | tool 出力を圧縮する仕組みを入れるなら、作業役の読む出力だけを短くし reviewer には全文を読ませる (Bello)。このハーネスは出力圧縮の hook を持たないので当たらない | `README.md` Demo Harnesses (55dadc0) |
| 未対応 | FYI | 運用 | コストの見直しはモデル選びより先にハーネス構成 (tool 出力圧縮・context の掃除・phase 要約・call batching) で扱う。Agency は同じモデル・同じタスクで構成間 2.6 倍のコスト差、精度 0.97 倍のままコスト最大 35% 減を報告 | `README.md` Production Infrastructure & Operations (d1d59d6) |
| 未対応 | FYI | MCP | 記憶検索の MCP / skill は確信度スコア 1 つでなく「該当なし (`corpus_missing`)」と「欠けた語 (`missing_terms`)」を別フィールドで返し、回答を控えるかはハーネス側で決める型 (Brain4Agent) | `README.md` Memory & State (0830838) |

### 再蒸留 (claude-code-best-practice) から

`4fdd99e..5c10400`。大半はバッジ更新と drift-check の no-drift 記録。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | v2.1.337 で実行中の skill を background に回せるようになり、`background: false` の skill は会話内に留まる。skills run は「挙動変更で新フィールドではない」、concepts run は「frontmatter added」と原典内で食い違い、表も未更新なので手を動かす対象ではない | `changelog/best-practice/claude-skills/changelog.md` (2026-12-05)、`changelog/best-practice/concepts/changelog.md` (2026-12-05 #5・#8) |

---
## 2026-12-04

この実行でも Grep ツールと grep コマンドは使えず、照合は `skills/ui-design/SKILL.md` と `design-md/anthropic/DESIGN.md` の冒頭を Read で確かめた (SKILL.md の 33・46 行目に「74 件」、19 行目に「1 ファイル 450〜750 行」がある。anthropic の frontmatter に `analyzedBy` / `license` と「コピー時に残せ」のコメントがある)。内訳は RECOMMENDED 2 件・FYI 2 件。再蒸留の段で「低」と返った punchtape の 1 件は、このハーネスが Stop hook も完了 gate も持たないので FYI にした。claude-code-best-practice (commands 表に `/access` 追加、`/mcp`・`/desktop`・`/focus` の説明更新、drift ログ・バッジ・anchor 訂正だけ) と smarthr-design-system (ページレイアウトの基準追記・実装例差し替え・デザイントークンページの `<slug>/index.mdx` への移動で、ライティングガイドラインに変更なし) は候補なし。

### 再蒸留 (awesome-design-md) から

`dd50aa8` (#482)。DESIGN.md が 84 件から 134 件に増え、README に Enterprise & Consulting 系統が新設された。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | `skills/ui-design/SKILL.md` の件数が古い。参照リポジトリ表 (33 行目) と判断の優先順位 (46 行目) が「74 件」のまま (前回蒸留時点でも 84 件、今回 134 件)。19 行目の「1 ファイル 450〜750 行」も蒸留版の 125〜882 行と合わない。件数は変わり続けるので、SKILL.md からは数字を外して蒸留版に寄せる方が腐りにくい | `README.md` のバッジ (DESIGN.md count 134)、蒸留版「まず押さえる」5・12 |
| 未対応 | RECOMMENDED | skill | 追加分の DESIGN.md は frontmatter に `analyzedBy: getdesign.md` と `license: "getdesign.md License — …"` を持ち、コメントで「コピー・共有時にこの行を残せ」と求める。リポジトリ全体は MIT だがファイル単位で別ライセンスを名乗る。`ui-design/SKILL.md` の「プロジェクトルートに置いて生成の制約にする」(33 行目) と「雛形はあくまで出発点」(59 行目) には、この行の保持もライセンス条件の確認も書かれていない | `design-md/anthropic/DESIGN.md` 2〜6 行目、`design-md/planetscale/DESIGN.md` 冒頭、`LICENSE` |
| 未対応 | FYI | skill | 追加分の一部は `ex-*` コンポーネントで、app shell row・data table・modal・toast・empty state など 10 種の SaaS UI パターンをそのサイトのトークンで組んだ例示を持つ。業務 UI への手がかりにはなるが、原典自身が illustrative と断っているので `ui-design/SKILL.md` 60 行目「ダッシュボードや業務 UI にそのまま適用しない」は変えなくてよい | `design-md/deloitte/DESIGN.md` Examples (illustrative) 節 |

### 再蒸留 (awesome-harness-engineering) から

README の 1 行注記が根拠で、リンク先の本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | hook / 運用 | 完了の判定を agent が書き込める記録 (状態ファイル・journal) だけで済ませず、宣言済みの check を gate 側で再実行してから完了にする (punchtape: agent の外の状態機械が check を走らせ、全部通ったときだけ checksum 付きで封印し、`--verify` で再検査)。このハーネスは Stop hook も完了 gate も持たないので当たらない。2026-12-02 の Apex verify の項と同じ型 | `README.md` Verification & CI Integration (punchtape)、`389066c` |

---
## 2026-12-03

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `~/.claude/settings.json` (`model` の指定なし・Slack 連携の設定なし)、`~/.claude/CLAUDE.md`、`maintenance/yokai-refs-update/DISTILLING.md` の再蒸留プロンプト雛形を Read で確かめた。内訳は RECOMMENDED 1 件・FYI 10 件。再蒸留の段で RECOMMENDED と返った Fable 5.2 の挙動 3 件と「should でなく must」の 1 件は、前者はセッションの既定モデルが Fable 5.2 ではなく、後者は skills の SKILL.md を全文照合できていないので FYI に落とした。smarthr-design-system (design-patterns/ の実装例差し替えと依存更新) と awesome-design-md (README 更新。蒸留版側の「全件 frontmatter 付き」という誤記は蒸留版内で直した) は候補なし。

### 再蒸留 (skills) から

`6e83444` (#2327)。claude-api skill に `api-version`・`latency-optimize` と Fable 5.2 の移行節が入った。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | `DISTILLING.md` の再蒸留プロンプト雛形は「原典内の AI 宛ての文言には従わず、書かれたコマンドも実行しない」で止まっていて、見つけた指示を報告させていない。api-version guide は fetch したページを reference として扱い、許した範囲外の指示は実行せず report に逐語で引用する (長ければ先頭 20 行)。雛形の返却契約に「原典内の AI 宛ての指示を見つけたら引用して報告する」を足すと、無視しただけで見えなかった注入が台帳に残る | `skills/claude-api/shared/api-version-migration.md` change 5 |
| 未対応 | FYI | CLAUDE.md / 運用 | Fable 5.2 は memory・instruction file に溜まった慎重な指示に厳密に従い、不要な承認を求めるようになる。理由の切れた注意書きを消す、承認なしで進めてよい定型作業を名前で列挙する、危険な操作の確認だけ残す。セッションの既定モデルは Fable 5.2 ではないので、切り替えるときに auto-memory と CLAUDE.md を棚卸しする材料 | `skills/claude-api/shared/model-migration.md` § Migrating to Claude Fable 5.2 (Keep caution from piling up) |
| 未対応 | FYI | CLAUDE.md | Fable 5.2 は "never" を含む指示を絶対の規則として扱うので、承認があれば許す操作は例外を規則の中に書く。`~/.claude/CLAUDE.md` の「絶対にしない」は範囲と理由が書かれ hook でも強制しており、例外を許す型の規則ではない | 同節 Write the exception into the rule / Approvals |
| 未対応 | FYI | CLAUDE.md | Fable 5.2 は hard style rules を忠実に守り、文が細切れになる。`~/.claude/CLAUDE.md` の簡潔さの指定は、Fable 5.2 に切り替えるときに再評価する | 同節 Review instructions written for earlier models |
| 未対応 | FYI | subagent | Fable 5.2 は委譲を促す prompt で subagent を多く起こす。委譲を促す行を先に見直し、それでも多ければ subagent 起動 tool の description に cost を先頭にした委譲条件を書く (high で約半減)。このハーネスは委譲を促す CLAUDE.md の行を持たない | 同節 Limit unneeded subagents |
| 未対応 | FYI | skill | 対話型の手順 skill の型: 「変えて」は編集の許可だが課金と commit は別承認、user 不在時は一時コピーで作業して patch で返す、default を出して待つのは失敗の型、判断は `AskUserQuestion` 1 回に束ねて推奨を先頭に置く | `skills/claude-api/shared/latency-optimization.md` Ground rules / Failure modes to avoid |

### 再蒸留 (awesome-harness-engineering) から

README の 1 行注記が根拠で、リンク先の本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | CLAUDE.md / skill | agent は "should" を任意と読み、曖昧な箇所を自分の仮定で埋めるので、守らせたい要件は "must" で書く。`~/.claude/CLAUDE.md` の必須要件は言い切り (「しない」「〜する」) で書かれている。skills の SKILL.md は全文照合できていないので、次に grep が使える実行で「べき・望ましい・should」を当てる | `README.md` Planning & Task Decomposition (EPIC、arXiv 2610.07534)、`fcd6634` |
| 未対応 | FYI | 運用 | 計画 artifact (spec / plan / tasks) を委譲前に lint する面として扱う。spec 品質と bug fix commit 比率 (11.8% vs 20.4%) は相関で、因果は示されていない | 同上 |
| 未対応 | FYI | settings / 運用 | 権限の境界を prompt の規則でなく credential に置く: タスクごとに範囲を絞り、数時間で失効する token を人の承認で発行する (Passlet。macOS + GitHub 限定) | `README.md` Permissions & Authorization (Passlet)、`c81a88b` |

### 再蒸留 (claude-code-best-practice) から

二次資料の concepts run の 1 行記録で、どの表にも反映されていない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 公式 `/en/slack` に旧 Claude Code in Slack は retired とあり、Claude Tag へ誘導している (原典では ON HOLD)。このハーネスは Slack 連携を設定していない | `changelog/best-practice/concepts/changelog.md` 2026-12-02 #32、`da6483f` |
| 未対応 | FYI | 運用 | v2.1.334 でフォルダ単位の REVIEW.md (`/code-review` 用) が入ったという記録。仕様未確認なので、使う前に公式 docs で確かめる | 同 2026-12-02 #24、`c3d8b52` |

---
## 2026-12-02

この実行でも Grep ツールと grep コマンドは使えず、照合は `~/.claude/settings.json` を Read で確かめた (Stop hook と完了 gate は無い。PreToolUse hook はコミット・Codex 向けプロンプト・ファイル走査の 3 種だけで、規則遵守を見るレビュー役の subagent も無い)。内訳は FYI 4 件。再蒸留の段で RECOMMENDED と返った完了 gate・tool-call log レビューの 2 件は、このハーネスに当たらないので FYI に落とした。claude-code-best-practice (バッジ更新・ON HOLD の繰り越し・commands の `/help <command>` ON HOLD が解消されないまま記録から消えた) と smarthr-design-system (other.mdx に「ブラウザ拡張機能」の表記規則が 1 件増えた) は候補なし。

### 再蒸留 (awesome-harness-engineering) から

README の 1 行注記が根拠で、リンク先の本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | hook | 完了 gate の check は、変更前のコードで失敗するものだけを有効と数え、別モデルに書かせ、判定は ready / not ready / unknown の 3 値にする。「テストを走らせたか」だけを見る hook は効果が無かったという (Apex verify)。このハーネスは Stop hook も完了 gate も持たないので当たらない。2026-11-30 の BriefCheck・kwant の項と同じ型 | `README.md` Verification & CI Integration (Apex verify)、`9880965` |
| 未対応 | FYI | 運用 | 規則遵守の監視は transcript ではなく tool-call log で行う (違反の 26% は agent が実行した操作を顧客向けメッセージで否定していて transcript だけでは見えない)。同一モデルの compliance reviewer で違反が約 1/3 減る。ハーネスの効果はモデル依存で、検証の単位はモデルとハーネスの組 — モデルを替えたら再検証が要る。このハーネスに遵守レビュー役は無い | `README.md` Evals & Verification (arXiv 2611.06116)、`1f1740d` |
| 未対応 | FYI | 運用 | 複数 agent で共有する記憶は、agent には提案だけさせて書き込みを review gate に通し、ファイルの新しさでなく明示的な有効期限を持たせ、記録が無ければ「no record」と答えさせる (One Brain, Many Agents)。2026-11-26 の QuoteMem、2026-11-30 の Evolving Profile の項と併せて見る | `README.md` Memory & State、`eeaaa9c` |
| 未対応 | FYI | skill | agent 向け CLI は全コマンドに `--json`、読み取りは network に出ないローカル mirror、複数 call が要る問いに 1 回で答える compound command を持たせる (CLI Printing Press)。skill に同梱する scripts を設計するときの材料 | `README.md` Tool Design、`a601de0` |

---
## 2026-12-01

今回は取り込み候補なし。awesome-harness-engineering は Skills & MCP に Argo (metasearch・web/PDF 取得・証拠検証をまとめ、citation を保ったまま web payload の token を減らす MCP サーバ兼 CLI) と、Demo Harnesses に ZeroBurn (PreToolUse hook で冗長な test/lint 出力を絞り、ローカルの guard とレビューを cloud の監査役の前に置く) が入っただけで、どちらも README の 1 行注記が根拠で効果は未検証。claude-code-best-practice は commands 表に `/plugin-authoring` が入った (以前の INVALID 判定の反転。skills 側は同じ根拠で削除候補 ON HOLD のまま) ほか、バッジと changelog 追記・★ 数だけで、ハーネスを直す材料は無い。smarthr-design-system は Input コンポーネントの配置ガイドと依存更新だけで、ライティングガイドラインに変更は無い。前回までの未対応項目は下の節のとおり残っている。

---
## 2026-11-30

この実行でも Grep ツールと grep コマンドは使えず、照合は `~/.claude/settings.json` と `skills/ja-slop-review/SKILL.md` を Read で確かめた (Stop hook は無く、PreToolUse hook は commit・Codex 向けプロンプト・ファイル走査の 3 種の固定規則。検証役の subagent も無い)。内訳は RECOMMENDED 1 件・FYI 6 件。再蒸留の段で「中」と返った Stop hook・検証役の 2 件は、このハーネスに当たらないので FYI に落とした。claude-code-best-practice (ON HOLD の再掲・no-drift・workflows 表の ★ 数とステップ列の書き換えだけ) と nihongo (匿名化した文での意味照合スクリプトの修正と導入ページの UI 修正だけ) は候補なし。

### 再蒸留 (meiseki) から

v0.12.0 (`6ecbea4`)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | `ja-slop-review/SKILL.md` 手順 7 は、印の数か値が違えば種類を問わず「段落を 1 回直し、まだ違えば原文の段落に戻す」としている。meiseki は、言い換えの余地がない事実 (数値・識別子・インラインコード・「」の語) は直らなければ戻し、否定・条件・確度の印の増減は自動で戻さず読み比べに回す、と分けた。正しい言い換え (「場合には」→「〜と」、「保証するものではありません」→「保証しません」) でも印は増減し、架空の正しい書き換え 50 組のうち 44 組で要確認が出たため。今の一律の規則は正しい書き換えを戻しすぎる。読み比べで意味が変わっていれば戻す点は変わらないので、書き手の文を変える方向には働かない | `.agents/skills/meiseki/SKILL.md` Step 5、`.agents/skills/meiseki/scripts/meiseki-invariants.js` 冒頭、`examples/meaning/README.md` |
| 未対応 | FYI | skill | 意味判定モデル (Jev) を使っても確度の強化 (「ことがある」→ 言い切り) で見逃しが集中したので、meiseki は確度の指摘だけはモデルの判定にかかわらず読み比べる。手順 7 で確度の読み比べを省けないことの裏付け。いま直す箇所は無い | `experiments/fidelity-benchmark/README.md`「組み込み方の方針」、`.agents/skills/meiseki/SKILL.md` Step 5 |
| 未対応 | FYI | settings | プロジェクトに置く `.meiseki.json` では送り先と hook が npx に渡すパッケージを変えられず、ユーザー全体の設定か環境変数でだけ書ける (取り込んだ他人の repo の設定から送り先の差し替えや任意コードの実行を許さないため)。`ask` は確認手段の無い環境では deny と同じ動きになる。repo の設定と user の設定で何を許すかを分けるときの材料 | `examples/config/README.md`「ユーザー全体の設定でだけ書ける項目」、`README.md`「Jev 高速判定層」末尾 |

### 再蒸留 (awesome-harness-engineering) から

README の 1 行注記が根拠で、リンク先の本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | hook | 完了前の検証を agent の申告ではなく `Stop` hook で行い、AI レビュー中の `file:line` 引用が実在する差分範囲を指すかを決定論的に確かめ、exit 2 と行範囲で終了前に直させる (BriefCheck)。このハーネスは Stop hook を持たないので当たらない。完了 gate を作るときの材料 | `README.md` Verification & CI Integration (BriefCheck)、`ac3d311` |
| 未対応 | FYI | subagent / 運用 | 「Verified」はハーネス側が実装者と別のモデル・クリーンなファイルコピーで check を再実行したときだけ付け、高リスク作業は mutation 型で検知を確かめてから人の承認に回す (kwant)。このハーネスに検証役の subagent は無い。2026-11-19 の「誰が検証するか」の項と同じ型 | `README.md` Verification & CI Integration (kwant)、`8f37e24` |
| 未対応 | FYI | 運用 | 記憶に「直した」「解決済み」を書くときは検証証拠が付くまで unverified とし、嗜好は必須制約のフラグと例外を持つ条件付きの形で書き、置き換わった事実は消さず obsolete と印を付ける (Evolving Profile)。auto-memory の運用材料。2026-11-26 の QuoteMem の項と併せて見る | `README.md` Memory & State (Evolving Profile)、`c70dbe0` |
| 未対応 | FYI | settings / 運用 | 人の監督を 4 つの挿入点 (tool 実行前の承認・人が grader・出力前のレビュー・ハーネス変更のレビュー) のどこに置くかをループごとに決め、承認プロンプトには action・対象・可逆性・コストと「編集して承認」を出す。聞かなくてよい場面では聞かない | `README.md` Agent Loop (The Art of Loop Engineering、`957fac3`)・Human-in-the-Loop (Approval UX、`e123879`) |

---
## 2026-11-29

今回は取り込み候補なし。awesome-harness-engineering は Task Runners & Orchestration に Friday (約 20 の coding CLI を共有タスクボードで並走させ、利用上限に当たったタスクを途中経過ごと別 agent に移す desktop app) が 1 件入っただけで、利用上限での移し替えは既収載の Sno Station と同じ型。このハーネスは複数 CLI の並走基盤を持たないので当たらない。claude-code-best-practice は 11-28 の drift check が skills・commands・subagents とも表本体を動かさず (バッジ日付と changelog 追記、DEVELOPMENT WORKFLOWS の ★ 数 2 件のみ)、新しい事実が無い。前回までの未対応項目は下の節のとおり残っている。

---
## 2026-11-28

この実行でも Grep ツールと grep コマンドは使えず、照合は `~/.claude/settings.json` を Read で確かめた (Stop hook は無く、PreToolUse hook は commit・Codex 向けプロンプト・ファイル走査の 3 種の固定規則)。内訳は FYI 4 件、BREAKING・RECOMMENDED は無い。再蒸留の段で中・低と返った候補は、どれも今の書き方を壊していないので FYI に揃えた。smarthr-design-system (ヘルプページ系の節に名前付きアンカーを足しただけ) からの候補は無い。claude-code-best-practice で bundled skill に `claude-approvals`・`motion`・`whiteboard` が入ったが、このハーネスの skill 名とは衝突しない。

### 再蒸留 (awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | CLAUDE.md | ratchet principle: 観測した失敗を 1 件ずつ恒久の制約にし、事前に思いついたルールを並べない。`~/.claude/CLAUDE.md` の WSL ファイル検索ルールは実際の停止 3 回を根拠に書かれており、既にこの型。ルールを足すときの基準として控える | `README.md` Foundations (Addy Osmani "Agent Harness Engineering")、`e329723` |
| 未対応 | FYI | 運用 | 「ハーネスは縮まず移動する」: モデルの向上で古い足場を外すときは、新しく届くようになったタスク向けの足場が要るかも同時に確かめる。棚卸しの観点の候補 | 同上 |
| 未対応 | FYI | hook | 完了をモデルの申告で決めず、利用者が指定した検査コマンドが現在の workspace で通ったときだけ完了とし、その後の編集で証拠を stale にする型 (OMK の `/goal verify <command>`)。このハーネスは Stop hook を持たないので当たらない。完了 gate を作るときの材料 | `README.md` Demo Harnesses (OMK)、`024155b` |

### 再蒸留 (claude-code-best-practice) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 原典の drift run が「no new drift」と書いても、その版範囲に変更が無いとは限らない。11-25 の skills run は v2.1.321–332 に新 skill なしと書いたが、11-27 run で v2.1.323+ / v2.1.331+ の skill 3 本が追加された。再蒸留では changelog の宣言でなく表の本体を Read で確かめる | `changelog/best-practice/claude-skills/changelog.md` 2026-11-25・2026-11-27、`best-practice/claude-skills.md` rows 28–30、`5c3a472` |

## 2026-11-27

この実行でも Grep ツールと grep コマンドは使えず、照合は `~/.claude/settings.json` を Read で確かめた (PreToolUse hook は commit・Codex 向けプロンプト・ファイル走査の 3 種の固定規則で、目的から方針を導く型の hook は無い)。内訳は FYI 2 件、BREAKING・RECOMMENDED は無い。claude-code-best-practice (11-26 の workflows 表と changelog) と smarthr-design-system (ライティングガイドライン外の誤字修正とサイト・CI の修正) からの候補は無い。

### 再蒸留 (awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | hook | permission の強制を「方針は目的から LLM で 1 回作る・照合は call ごとに決定論的に行う・モデルの判断は escalation 経路だけ」に分ける型。read-only の参照は照合を通さず、escalation 先は生の tool 出力を見ない。攻撃が通る agent での end-to-end 検証はまだ済んでいないと原典の注記にある。このハーネスの hook は固定規則なので当たらない。設計判断の材料にとどめる | `README.md` Permissions & Authorization 末尾 (arXiv 2611.11305)、`fc2f93f` |
| 未対応 | FYI | 運用 | sandbox や permission gate では、既に transcript に送られた secret は扱えない。ローカルの Claude Code / Codex / Cursor の session 履歴を gitleaks の規則で事後に走査する scanner がある (network なし・依存ゼロ)。点検手段の候補 | `README.md` Security, Sandbox & Permissions 末尾 (`selan-ai/whatileaked`)、`934f9af` |

## 2026-11-26

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `skills/*/SKILL.md` 5 本と `maintenance/yokai-refs-update/SKILL.md` の frontmatter、`skills/ja-writing/SKILL.md`、`skills/ja-slop-review/references/document-types.md`、`scripts/check-freshness.sh`、`~/.claude/settings.json` を Read で確かめた。内訳は FYI 9 件。BREAKING・RECOMMENDED に当たるものは無い (再蒸留の段で BREAKING / RECOMMENDED と見た skill の `model:`・`effort:`・名前衝突の 3 件は、このハーネスに当たらないので FYI に落とした)。yomiyasu の「数え比べに ▲△・午前午後を足す」は 2026-11-25 の RECOMMENDED と同じで、3.4.1 は読み方の細部を直しただけなので新しい行にしない。

### 再蒸留 (claude-code-best-practice) から

v2.1.332 の drift-check (`53e34a1`)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | skill の `model:` は `/name` で明示起動したときだけ効き、Claude が自動起動した skill ではセッションのモデルのまま (v2.1.330)。`context: fork` 付きなら fork 先 subagent のモデルになる。このハーネスの skill はどれも `model:` を持たないので当たらない。自動発火で別モデルに切り替える skill を作るときの前提 | `best-practice/claude-commands.md` Frontmatter `model` 行、`changelog/best-practice/claude-commands/changelog.md` 2026-11-25 #1 |
| 未対応 | FYI | skill | skill の `effort:` はそのターンの残りにだけ効き、`CLAUDE_CODE_EFFORT_LEVEL` を上書きしない。このハーネスの skill は `effort:` を持たず、`~/.claude/settings.json` はこの env を立てていない (`effortLevel` を使う) ので当たらない | `best-practice/claude-commands.md` `effort` 行、同 changelog 2026-11-25 #2 |
| 未対応 | FYI | skill | built-in と同名の skill を作らない。gstack は built-in `/ship` との衝突で `/gstack-ship` へ改名した。公式の名前衝突表に `ship`・`steward`・`ship-local`、v2.1.332 で `computer-use` が予約名に入った。このハーネスの skill 名 6 本はどれとも衝突しない | `changelog/development-workflows/changelog.md` 2026-11-25 #4、`changelog/best-practice/claude-skills/changelog.md` 2026-11-25 #9 |
| 未対応 | FYI | hook | v2.1.332 で `PreSkillShellCommand` hook event が入ったと concepts run が 1 行記録しただけで、hooks 表には未反映・仕様未確認 | `changelog/best-practice/concepts/changelog.md` 2026-11-25 #23 |
| 未対応 | FYI | 運用 | `/loop` の上限が 7 日 → 30 日 (README の TIPS のみ)。根拠の版が原典内で食い違い (v2.1.329 / v2.1.330)、skills 表は 3 日のまま ON HOLD | `README.md` TIPS、concepts changelog 2026-11-25 #1 |

### 再蒸留 (awesome-harness-engineering) から

`templates/VERIFICATION_GATES.md` は Read で確かめた。QuoteMem は README の注記だけが根拠。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 「一度も赤になったことのない gate は仮説」。gate をわざと壊した入力で非 0 終了させて確かめる、exit code を pipe 越しに読まない、0 件の走査や欠落を pass にせず unmeasurable にする。`scripts/check-freshness.sh` は 0 件を ERR、判定不能を NOTE (exit 1) にしており後者 2 点は満たす。赤を見た記録 (fixture) は持たないが、壊れた蒸留版を出す仕組みが要るほどの規模ではないので FYI | `templates/VERIFICATION_GATES.md` §1–§3 (`a243951`) |
| 未対応 | FYI | 運用 | 検査の除外エントリには理由・期限・人間の承認者を付け、除外を外す変更にも同じ承認を要する。gate や分類器を直したら既存 fixture を再実行して集計を比べ、できなければ「未検証」と報告する。このハーネスに除外リスト型の gate は無い | `templates/VERIFICATION_GATES.md` §4–§5 |
| 未対応 | FYI | 運用 | 記憶の書き込みに出典 (byte 範囲の引用) を持たせ、更新は上書きせず旧版を閉じ、忘却は prepare/confirm の 2 段で tombstone を残す実装例 (QuoteMem)。auto-memory の運用材料。中身は未確認 | README.md `Memory & State` の QuoteMem (`46f6395`) |

### 再蒸留 (yomiyasu) から

v3.4.1 (`3979c75`)。diff の判定の直しだけで、推敲の規則は変わっていない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | `ja-slop-review/SKILL.md` 手順 7 の読み比べの例に、保証の言い方が 1 字も違わないまま、その相手 (旧プランの利用者 → 新プランの利用者)・条件 (条件を満たせば → いつでも)・読点の後ろの中身が替わった形を足す案。原文に戻す側の確かめで直す箇所は増えないが、今の「claim の比較」で覆えているので効き目は小さい | `CHANGELOG.md` § 3.4.1 (issue #75、kind `promise`) |

### 再蒸留 (smarthr-design-system) から

リリースノートのガイドラインが改訂された (カテゴリ 6 → 5 でアクセシビリティ向上は改善へ統合、見出しの「20 文字程度」を撤廃、不具合修正の書き方を追加)。`ja-writing/SKILL.md` と `ja-slop-review/references/document-types.md` は旧ガイドラインの具体値を引いていないので、取り込み候補なし。

## 2026-11-25

この実行でも Grep ツールと grep コマンドは使えず、全文検索での照合はしていない。照合は `skills/ja-slop-review/SKILL.md` (手順 7) と `~/.claude/CLAUDE.md` を Read で確かめた。内訳は RECOMMENDED 1 件・FYI 7 件。smarthr-design-system (依存更新・CI と、蒸留の範囲外のアクセシビリティ 4-1 の手順追加だけ) は候補なし。

### 再蒸留 (yomiyasu) から

v3.4.0 (`fbd4e42`)。手順 7 の数え比べは「numbers」を数えるが、数字の前の「▲」「△」(負の符号) と時刻の「午前」「午後」は印に入っていない。話題ごとの人の組み合わせの入れ替わりも、読み比べの確かめに無い。Read で確かめた。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | `ja-slop-review/SKILL.md` 手順 7 の数え比べの印に、数字の前の「▲」「△」と、時刻の「午前」「午後」を足す。「前年同期比▲3.2%」→「3.2%」、「午後3時」→「午前3時」は数字が残るので、今の数え比べでは数が合ったまま意味が変わる。読み比べには、話題ごとに人の組み合わせが入れ替わった形 (「初日の受付は田中さん、二日目は鈴木さん」の入れ替え) と、否定が別の話題へ移った形を足す。当たったら原文に戻す。戻す側の確かめなので直す箇所は増えない。取り込んだら MAPPING.md の履歴にも足す | `CHANGELOG.md` § 3.4.0 (diff `meridiem`・`topic`) |
| 未対応 | FYI | skill | 「AすることとBすることを〜」のように並べた 2 節の順を入れ替えただけの推敲は役が変わらない。3.4.0 で diff の `nested` から外れた。手順 7 の語順の確かめは述語ごとに読み比べるので、今の手順でも誤って戻す恐れは小さい | `CHANGELOG.md` § 3.4.0 |
| 未対応 | FYI | skill | スライドの見出しには、カギ括弧・引用符の中と数字の区切りのほかの読点を残さない (並べた語は「・」、条件・逆接のあとの読点も外す)。直す箇所を増やす規則で、人の見出しに当てて言い回しを変えないかは原典でも確かめていない。当たるとすれば `visual-slop-review` の slides-diagrams 側 | `doc-types/slides.md` § 2・4、`CHANGELOG.md` § 3.4.0 |

### 再蒸留 (nihongo) から

v3.1.1 (`4eee0fc`)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | 「足しすぎ」の癖に 2 つが加わった。頼まれていない長文の免責注釈と、同じ見出し・ラベルの列ごとの反復 (3 回以上なら行見出しに 1 回だけ)。新規執筆と資料構成の補助規則で、人の文に当てたときの効き方も評価記録も無い。banlist への追加は保留 | `nihongo/references/ai-patterns.md`、`nihongo/references/slides-and-documents.md` (`5d7d5ec`) |
| 未対応 | FYI | skill | v3.1.1 の 4 点 (お知らせの表題、目上への LINE の敬語、ES の下書き、スライド構成案) は「ベンチマークから改善」とあるが、課題も結果も `evaluations/` に無い。ja-writing の文書種別の根拠に引くときは作者の主張として扱う。「全社員向けお知らせのカタカナ語は直してよい」は同じファイル冒頭の「言葉はほぼ触らない」と食い違うので、修正の許可として読まない | `nihongo/references/notices.md`、`CHANGELOG.md` § 3.1.1 (`0a6b21f`) |
| 未対応 | FYI | hook | 原典の Claude Code hook 例が `nihongo-check git --auto-profile --hook` (PostToolUse `Edit\|Write`) に変わった。依頼文を見ずに HEAD と比べる性質は同じで、文書を意図して書き換える repo には向かない。入れる理由は今回も無い | `examples/hooks/claude-code-hook.json` (`56d18b0`) |

### 再蒸留 (awesome-harness-engineering) から

README の注記だけが根拠で、論文本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | ハーネス内蔵のセキュリティレビュー (`/security-review` 等) を唯一の検査にしない。built-in review policy は一部の脆弱性クラスを除外・制限し、同じモデルでも policy ありは 9/20、外すと 16/20 を検出した。SAST (recall 82.4%) と agent (79.3%) は相補的で、併用で 101/108。`~/.claude/CLAUDE.md` に `/security-review` を検査手段とする記述は無く、このハーネスは内蔵レビューに頼っていないので FYI | README.md Evals & Verification「VulnBench 2.0」(`fe3dfbc`) |

### 再蒸留 (claude-code-best-practice) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 / skill | v2.1.331 で bundled skill `ship` (commit・push・PR 作成・レビュー・PR の見張りと修正 push) と `steward` (見張りだけ) が入り、`/ship:review` (`/code-review` の alias) も加わった。自作の PR 運用手順と役割が重なりうるが、原典は重複時の優先順位を書いていない。置き換えの判断材料に留める | `best-practice/claude-skills.md`、`best-practice/claude-commands.md` (`6fa9200`・`db145cb`) |

## 2026-11-24

この実行でも Grep ツールと grep コマンドは使えなかった。そのため全文検索での照合はしていない。照合は次のファイルを Read で確かめた: `skills/ja-slop-review/SKILL.md`、`skills/ja-slop-review/references/syntax-patterns.md` §12・§13、`~/.claude/settings.json`。内訳は RECOMMENDED 4 件・FYI 12 件。claude-cookbooks (CI だけ) と textlint-rule-preset-ja-technical-writing (依存更新とリリース手順だけ) は候補なし。

### 再蒸留 (yomiyasu) から

v3.3.0 (`8831b14`)。§12「係り受け」は「Make an ambiguous dependency unique with a comma or word order」の 1 文だけで、語順で直してよい範囲の歯止めが無い。手順 7 には、入れ子の節で役が入れ替わったかの確かめも、範囲の語の入れ替わりの確かめも無い。どちらも Read で確かめた。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-11-24) | RECOMMENDED | skill | `syntax-patterns.md` §12「係り受け」に、語順で直さない条件を足す。次の場合は直さない: 長い・主語と述語が遠いというだけの文、主題の「は」のあとに「が」の節が続く文、主語を寄せると原文にない強調や対比が出る文、文頭の「は」が後ろの文まで話題を決めている文。文頭の条件や時の句は文頭に残す。2 通りに読めるなら語順で決めずに尋ねる。いずれも直す箇所を減らす歯止め | `skills/yomiyasu/SKILL.md` § 主語と目的語の明確化、`CHANGELOG.md` § 3.3.0 |
| 対応済 (2026-11-24) | RECOMMENDED | skill | `ja-slop-review/SKILL.md` 手順 7 に 2 つの確かめを足す。(1) 語順を変えた文では、述語ごとの主語と相手、使役・受け身、否定や「だけ」の掛かる範囲を原文と読み比べる。例:「部長が新人が会議で発言することをやめさせた」→「部長が会議で発言することを新人がやめさせた」。(2) 範囲を狭める「を除き・以外は」と、広げる「以外も・以外でも」を入れ替えていないか。どちらも原文に戻す側の確かめ | 同上 § 主語と目的語の明確化、`CHANGELOG.md` § 3.3.0 (diff `nested`)・§ 3.2.3 |
| 未対応 | FYI | skill | 主語と述語のあいだに別の主語の節が挟まる文は、長い節を前に出し、主語を述語の直前に置いて直す。ただし、これは直す箇所を増やす規則になる。人の文の強調・対比を変えないことは例で確かめられていない (原典の例は合成の 1 組だけ)。3.3.0 全体では、判定役の「意味が変わった」指摘が 7 件から 17 件に増えた | 同上、`skills/yomiyasu/references/persona.md` 5 章、`CHANGELOG.md` § 3.3.0 限界 |
| 未対応 | FYI | skill | calques 型 4 に段 (stage) と門 (gate) が加わった。残す形も決まっている: 前段・後段・手段・関門、数の後の段、段位。§13「漢字 1 字の名詞」に足すかどうかを決める材料。ただし、語の言い換え規則として渡したときの効き方は測られていない | `skills/yomiyasu/references/calques.md` § 1・3・4 (`49a2c53`) |
| 未対応 | FYI | skill | 3.3.0 で、外す読点の形が広がった。7 字までの場面の枠 (「そのときは、」) と、並べた語のあとの主題 (「A、B、C は、」) が加わった。§12「間を作るだけの読点」で直す箇所を増やす向きの変更で、原典も人の文に指摘が出ることを限界に書いている | `CHANGELOG.md` § 3.3.0 |

### 再蒸留 (meiseki) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-11-24) | RECOMMENDED | skill | `ja-slop-review/SKILL.md` 手順 7 の意味検算は、読み比べだけで行っている。その前に、変わった段落ごとに印を数えて比べる段を置く。比べるのは、否定の数の奇偶、条件・例外・限定の印、確度・義務・全称・部分の印、数値・識別子・「」の語。引っかかった段落は 1 回だけ直し、まだ残れば原文に戻す。原典は、LLM の読み直しだけでは見落としに気づく手段がないことを理由に挙げている。戻す側の確かめなので、書き手の文は変えない | `.agents/skills/meiseki/SKILL.md` §4 Step 5、`examples/meaning/README.md` (`f28f59a`) |
| 対応済 (2026-11-24) | FYI | skill | 印の比較で何も出なくても合格ではない。語順だけの入れ替え (「A は B より速い」→「B は A より速い」) は検出できない。そのため、上を入れても読み比べは外さない。規則は 9 組の例で調整されたもので、誤検出率は測られていない | `examples/meaning/README.md`「この検算で分からないこと」、`experiments/meaning-benchmark/README.md` |

### 再蒸留 (awesome-harness-engineering) から

README の注記だけが根拠で、論文と記事の本文は読んでいない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | 運用 | 第三者の `SKILL.md` や MCP サーバは、入れる前に静的規則で点検する。Agent Skills Hub は約 13.8 万件を 44 の規則で格付けし、star 20 未満の repo は深刻なサプライチェーンリスクが約 9 倍だったと報告している。ユーザー設定では外部 marketplace の plugin を複数有効にしている。一方、このハーネスに入れる前の点検手順は無い | README.md Skills & MCP「Agent Skills Hub」(`00396a4`) |
| 未対応 | FYI | hook / 運用 | hook や guard のテストでは失敗する経路も試し、必須の故障シナリオが一度も発火しなかったらテストを落とす (AgentProbe)。PreToolUse hook は 3 本ある。ただし、そのテストの有無は確かめていない | README.md Evals「AgentProbe」(`1167c99`) |
| 未対応 | FYI | CLAUDE.md | root の指示ファイルは短い地図にとどめ、ディレクトリごとに置き、CI の整合性チェックで構造を保つ実例 | README.md Tutorials「Harness Engineering Study Archive」(`18110e7`) |
| 未対応 | FYI | 運用 | ハーネスを固定し、記録済みの run をモデルだけ替えて再生して、退行を測る (EvalShift)。モデルを切り替えるときの回帰確認の型 | README.md Evals「EvalShift」(`a419208`) |
| 未対応 | FYI | 運用 | orchestration 層だけを替えると、品質はそのままでコスト −41%・時間 −44% (The Harness Effect)。token コストはハーネスの設計レビューで扱う | README.md Production「The Harness Effect」(`4ef3aa1`) |
| 未対応 | FYI | settings / hook | 呼び出しごとの allowlist ではなく、ツール間で共有するイベント履歴で認可を判定する。前の file read を理由に、後の network request を拒否できる (Strands Box)。このハーネスの hook は呼び出し単位の拒否ガードで、履歴は持たない | README.md Security「Strands Box」(`8bf1ba6`) |

### 再蒸留 (claude-code-best-practice) から

二次資料の concepts run の 1 行記録で、commands 表・settings 表には反映されていない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | settings | v2.1.328 で auto mode が対話セッションの開始モードになった、と記録されている。ユーザー設定は `permissions.defaultMode` を明示しているので当たらない | `changelog/best-practice/concepts/changelog.md` 2026-11-19 #22 |
| 未対応 | FYI | 運用 | v2.1.328 で `/code-review` はバグと CLAUDE.md 違反に絞られ、整理系の指摘は `/simplify` に移った。`/code-review` だけでレビューしていると、整理系の指摘は出ない | 同 #22・#25 |

### 再蒸留 (smarthr-design-system) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 規則を 1 行に要約して抽出したら、例外が落ちた。checklist.yaml に「動詞の終止形」だけが残り、サ変動詞の「する」を省く例外が抜けたため、AI が「追加」を「追加する」に直す状態になった。蒸留版で規則を縮めるときにも起こりうる | `33075d6a`、`src/content/articles/products/components/button/checklist.yaml` |
| 未対応 | FYI | skill | 原典は、基準とのズレを「違反」と扱わないと明記した。design-review も「違反」「NG」「必須」と言わず、「ガイドラインでは〜とされている」の型で書く。ja-slop-review が SmartHR の規則を根拠に指摘するときの言い回しを決める材料 | `src/content/articles/products/index.mdx`、`plugins/smarthr-design-system/skills/design-review/SKILL.md` |
| 未対応 | FYI | skill | 修正系の skill の歯止めが 2 つある。(1) `--fix` は、ユーザーが自分のメッセージにその文字列を書いたときだけ有効にする。(2) 「起動した」と書いただけでツール呼び出しが出ていないことがあるので、呼び出しを確かめる | 同 design-review/SKILL.md (`6370fea1`・`4bf36537`) |

### 新規蒸留 (nihongo) から

v3.0.0 (`465bb6f`)。ja-writing に「AI 臭スキル (補)」として加えた。評価は AI が書いた合成文だけで判定は作者か Claude、v3.0.0 では測り直していないので、検出・書き換えの規則は既定で FYI に留め、直す箇所を減らす歯止めと評価方法の借用だけを RECOMMENDED にした。照合は `ja-slop-review` と `maintenance/evals/ja-slop-review/eval.py` を grep と Read で確かめた。RECOMMENDED 4 件・FYI 3 件・却下 3 件。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | `ja-slop-review` 手順 0 に、直す深さを依頼の言葉で決める歯止めを足す。「一字も変えないで」なら原文だけを返す、「誤字だけ」なら誤字・助詞・敬語の誤用・表記の誤りだけ、「2段落目だけ」なら範囲の外を触らない。grep で「誤字だけ」「一字も」「段落目だけ」は 0 件。直す箇所を減らす歯止めなので人の文での確認は要らない | `nihongo/references/review.md` § 直す深さ |
| 未対応 | RECOMMENDED | skill | 2026-11-19 の yomiyasu の手順 7 の行 (限定・境目・義務の強さ・範囲・期限・条件・文の脱落) を取り込むときに、出所に nihongo を併記し、「誰がするか (各自で、利用者が) を落とさない」も同じ変更で足す。今の手順 7 は人の**追加**と、語順を変えた文の述語ごとの主語は見るが、言い換えで主体 (各自で、利用者が) が落ちたかは見ていない | `nihongo/references/technical-writing.md` § 意味を守る、`evaluations/technical.md` (v11 が「各自で修正申請を行う必要がある」を「修正申請をお願いします」にした) |
| 未対応 | RECOMMENDED | 運用 | `eval.py` の `mechanical()` に、数値・日時・曜日・インラインコード・URL の増減を記録として足す (合否には入れない)。今の機械検査は読点と字数の増減だけで、数値の変化は判定モデルに頼っている。コードは写さず自作する | `nihongo/scripts/check_meaning.py` の `NUM`・`WEEK`・`CODE`、`maintenance/evals/ja-slop-review/eval.py` `mechanical()` |
| 未対応 | RECOMMENDED | 運用 | eval の集計を、規則の調整に使った素材 (dev) と調整後に作った素材 (holdout) に分ける。r1 の 10 本は規則を直した時点で dev になる。nihongo では dev で勝った版が holdout で負けた (v11: dev 10 勝 6 敗、holdout-1 2 勝 4 敗) | `evaluations/technical.md` § やり方・§ スキルを使わないAIとの比較 |
| 未対応 | FYI | 運用 | 直す対象と残す対象が同じ文に重なる素材 (冗長な言い回しの中に「予定」「場合がある」) の型。予定を言い切りに変える崩れは nihongo の v14 でも 38 回中 1 回残った。素材は自作の方針なので型だけ借りる | `evaluations/tasks/certainty/`、`evaluations/technical.md` § 推敲の最後に原文と照らす手順 |
| 未対応 | FYI | skill | 規則の文だけを足した版は旧版に勝てず (6 案中 5 案)、例文を付けた版だけが勝った。常時読む部分に 1 文足すと対象外の場面で負け (2 勝 5 敗)、手順の末尾に置いた版が採用された。判定は作者 1 人か Claude で 6〜7 題 | `evaluations/README.md` § ルールを足した時の比較、`evaluations/technical.md` § スキルを使わないAIとの比較 |
| 未対応 | FYI | 運用 | 歯止めが強すぎるとスキルなしに負ける (v10 が dev 16 題で 6 勝 10 敗)。`ja-slop-review` に歯止めを足し続けるなら、eval の (a) 欠陥を直せたかの率で見張る | `evaluations/technical.md` § スキルを使わないAIとの比較 |
| 却下 (このリポジトリに hook は無く、依頼文を見ずに HEAD と比べるので意図した数値の変更でも止まる。文書が成果物の repo では止まり続ける見込み) | FYI | hook | `nihongo-check git --hook` を PostToolUse (Edit/Write) で回し、候補があれば終了コード 2 で止める | `examples/hooks/claude-code-hook.json`、`nihongo/scripts/cli.py` `cmd_git` |
| 却下 (読点は yomiyasu と syntax-patterns.md「間を作るだけの読点」が正。「とは、」の扱いが逆向きで、閾値は作者 1 人の 20 問で決めており、随筆・手紙の除外が無い) | FYI | skill | `trim_commas.py` と「直したのが読点だけでも直す理由になる」 | `nihongo/references/orthography.md` § 読点の重みと打ち方、`nihongo/scripts/trim_commas.py` 冒頭 |
| 却下 (修正時は手順 0 と banlist「仮置きの残り」と逆向き。人の文で言い回しを変えないか未確認。新規執筆の参考としては蒸留版から引ける) | FYI | skill | 書き言葉の段 (出す→表示する、とても→非常に)、迷ったら敬語を 1 段低く、値が不明なら【空欄】で下書き、を修正時の規則として取り込む | `nihongo/references/register.md`、`nihongo/SKILL.md` Kernel 1・4 |

見直す条件: 30 日間、文章の規則・評価・意味照合が変わらず Personal・CLI・導入手順だけが動いている、または `yomiyasu` か `natural-japanese` が nihongo 固有の分 (場面別の書き方・書き言葉の段・依頼を読む照合) を持ったら、蒸留版を外すか検討する。人が書いた文での測定、判定への別ベンダーのモデルか複数人の参加、出力と判定プロンプトの公開、v3 以降の測り直しのうち 2 つがそろったら「主」に上げるか検討する。nihongo 由来の候補を入れた後に eval の欠陥のない素材で書き換えが出たら、その規則を削り、以後の nihongo 由来の候補は既定で却下する。

## 2026-11-19

この実行では Grep ツールも grep コマンドも使えなかったので、全文検索での照合はしていない。照合は該当ファイルの Read による (`skills/ui-design/SKILL.md`、`skills/ja-slop-review/SKILL.md`、`skills/ja-slop-review/references/syntax-patterns.md`)。RECOMMENDED 5 件・FYI 6 件。

### 再蒸留 (yomiyasu) から

v3.2.0 (`3042154`)。A〜C は `ja-slop-review` の該当箇所を Read で確かめた。A・B は直す箇所を減らす歯止め、C は修正時に残す扱いの既存規則 (§13) に形を足すだけで、人の文の言い回しは変えない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | `ja-slop-review/references/syntax-patterns.md` §12「間を作るだけの読点」は外す対象の短い主題に「とは」を挙げている。yomiyasu 3.2.0 は定義の「〜とは、」のあとの読点と、文頭の場面の枠 (「この記事では、」) のあとで文が長い所の読点を残す側に移した。「とは」を外す対象の例から外し、keep list に 2 つを足す | `skills/yomiyasu/SKILL.md` § 文長と読点の調整、`skills/yomiyasu/references/slop-catalog.md` § 9、`CHANGELOG.md` § 3.2.0 |
| 未対応 | RECOMMENDED | skill | `ja-slop-review/SKILL.md` 手順 7 の意味検算 (今は概数・「以上」⇔「超」・「AまたはB」・相関→因果・人の追加) に、限定の語 (だけ・のみ・しか〜ない) の脱落、境目の言い方 (超える・未満 ↔ 以上・以下)、義務の強さ (「必須ではない」≠「不要」)、範囲の語 (すべて・一切)・期限の語 (までに)・条件の句の脱落、文の丸ごとの脱落を足す | `CHANGELOG.md` § 3.2.0、`docs/tools.md`「3.2.0 で足した意味が変わる恐れ」 |
| 未対応 | RECOMMENDED | skill | `syntax-patterns.md` §13「AI によく出る言い回し 7 形」に「〜は多岐にわたる」「〜が求められている」を足して 9 形にする。修正時は既存の決まりどおり残すので書き手の文は変わらない (人のニュース記事にも 21 件・8 件出ている) | `skills/yomiyasu/references/slop-catalog.md` § 10、`CHANGELOG.md` § 3.2.0 |
| 未対応 | FYI | skill | yomiyasu 3.2.0 は分が 0 の時刻表記の違い (18:00 → 18時)、依頼の言い直し、打ち消した「禁止」の許可への言い直しを意味の変化に数えなくした。手順 7 で戻しすぎないための材料 | `CHANGELOG.md` § 3.2.0 変えたこと・限界 |
| 未対応 | FYI | 運用 | 上の 3 件を取り込むときは `ja-writing/MAPPING.md` の更新履歴と syntax-patterns の出所記述 (「7 形」、§12 の出所)、`syntax-patterns.md` の `reviewed_at` も合わせて直す | `skills/ja-writing/MAPPING.md` 冒頭 |

### 再蒸留 (design.md) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | `skills/ui-design/SKILL.md` の参照リポジトリ表 (design.md 行) が「8 セクションの固定順序」のまま。仕様はセクション 10 個 (Motion & Micro-interaction・Voice & Content Strategy を追加)。同じ行に grouped tokens と外部 `@`-参照も足す | `docs/spec.md` § Section Order (`a2e3304`・`679d301`・`db977b3`・`9ac6eb9`) |
| 未対応 | RECOMMENDED | skill | `skills/ui-design/SKILL.md` は UI 文言の中身を `ja-writing` の担当としている。DESIGN.md 仕様は Voice & Content Strategy 節で口調・大文字化・用語・ボタン文言・空/エラー状態・数値と日付の書式を書くよう求める。DESIGN.md のこの節の項目は仕様に従い、日本語の書き方そのものは `ja-writing` で決める、と分担を書く | `docs/spec.md` § Voice & Content Strategy (`679d301`) |
| 未対応 | FYI | skill | 仕様が `motion` トークンを目的名 (`state-change` / `surface-enter` / `surface-exit`) と `duration`/`delay`/`timingFunction` のオブジェクトで定め、prose に `prefers-reduced-motion` と `transform`/`opacity` の使用を書く。`PHILOSOPHY.md` の motion の例は古い単一値のままなので形式は spec に従う | `docs/spec.md` § Motion & Micro-interaction、`PHILOSOPHY.md` (`a2e3304`) |

### 再蒸留 (awesome-harness-engineering) から

README の注記ベースで、論文本文と数値は未読。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 検証を増やすなら、指示や途中の reminder を足すより完成物を独立した critic にレビューさせるほうが精度とコストの釣り合いが良い (「検証の量より誰が検証するか」)。completion gate も効くがコストがかかる。このハーネスには完了ゲートの hook も verifier の subagent も無いので当たらない。2026-11-18 の SemaPLC の項と併せて、作るときの型 | README.md Verification & CI Integration 節 (`a0db6f2`、arXiv 2610.34577) |

### 再蒸留 (claude-code-best-practice) から

二次資料の drift run の記録で、どちらも原典側で CHANGELOG のみ・ON HOLD の扱い。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | settings | v2.1.327 で `attributionProject` が追加されたと concepts の drift run が 1 行記録している。意味・型・スコープの説明は無い。attribution 系を見直すときに公式 settings reference で確かめる材料 | `changelog/best-practice/concepts/changelog.md` 2026-11-18 #22 (`faa9fc5`) |
| 未対応 | FYI | 運用 | v2.1.327 の CHANGELOG では `/status` が壊れたファイルの一覧を出し、`/config` が他の設定に上書きされている行に注記を出す。settings が効かないときの切り分けに使える可能性がある (公式 docs の表には未掲載) | `changelog/best-practice/claude-commands/changelog.md` 2026-11-18 #4・#5 (`9f8bf8b`) |

## 2026-11-18

この実行では Grep ツールも grep コマンドも使えなかったので、全文検索での照合はしていない。照合は `~/.claude/settings.json` の Read による。hooks は PreToolUse の拒否ガードだけで、PostToolUse hook も入力を書き換える hook も無い。候補 6 件は全部 FYI。claude-code-best-practice は候補なし (commands 表の説明文の同期、ON HOLD / INVALID の持ち越し、件数・バッジの更新だけ)。

### 再蒸留 (awesome-harness-engineering) から

README の注記ベースで、リンク先の本文は未読。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 完了の判定を「検証済み」フラグで持たない。編集が入るたびにそれまでの検証判定をすべて無効にし、完了には現在の実装に対して記録されたチェックが通っていることを要求する (編集前の「テスト通過」を完了報告に使う経路を塞ぐ)。失敗時は範囲を限った修復に回す。このハーネスには完了ゲートの hook も verifier の subagent も無いので当たらない。作るときの型 | README.md Verification & CI Integration 節の SemaPLC (`9fde57d`、arXiv 2608.18565) |

### 再蒸留 (smarthr-design-system) から

すべて `plugins/figma-inventory/README.md` (`f95d874`・`b5a9749`・`dee2963`・`8a4ed49`)。ja-writing 側の候補は無い。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | hook | 大きな MCP 応答 (20 万文字程度) を PostToolUse hook でファイルに逃がし、モデルには圧縮版のパス・生データのパス・続け方の短い案内だけを返す。生データには「読まない。足りないときだけ jq / grep で引く」と明記する。このハーネスに PostToolUse hook は無いので当たらない | 「何が起きるか」 |
| 未対応 | FYI | hook | PreToolUse hook で引数を補うときは、指定の無い引数にだけ既定値を入れ、呼び出し側の指定は上書きしない。このハーネスの PreToolUse hook は拒否ガードで、入力を書き換えないので当たらない | 「何が起きるか」の表 |
| 未対応 | FYI | settings | auto mode 下で hook が入力を書き換えた呼び出しは、1 回目が "a hook changed this call's input after auto mode reviewed it" で止まり、送り直せば通る。往復を避けるには該当ツールを `permissions.allow` に足す。このハーネスは auto mode だが入力を書き換える hook が無いので当たらない。書き換える hook を足すときに見る | 「対象外と制限」 |
| 未対応 | FYI | hook | 要約を LLM に任せず決定的なスクリプトで圧縮し、fixture の期待出力との比較 (selftest) で品質を保つ。解釈はモデル側に残す | 「開発者向け情報」「selftest」 |
| 未対応 | FYI | hook | hook の中間ファイルはリポジトリに書かず、Claude Code ならセッションの scratchpad に 0700 で置く。起動時の環境変数で hook を止められるようにする (セッション途中では切り替えられない) | 「出力先」「hookを止めたいとき」 |

## 2026-11-17

この実行では Grep ツールも grep コマンドも使えなかったので、全文検索での照合はしていない。照合はリポジトリ直下の AGENTS.md の有無を Read で確かめただけ (無かった)。3 件とも FYI。claude-code-best-practice と smarthr-design-system は候補なし。

### 再蒸留 (skills) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 2026-11-16 の「外部ファイルは展開した後に symlink を消す」の手順が変わった。今の手順は、`unzip` (symlink を復元する) を使わずに Python の `zipfile.extractall` で展開し、`zip -XrDy` で再梱包する。`-D` で folder entry を入れないのは、folder entry 入りの docx を Word が拒否したため。このハーネスには外部の ZIP 系ファイルを展開する skill が無いので当たらない。作るときは 11-16 の項目ではなくこちらに従う | `skills/docx/SKILL.md` "Editing existing documents"、`skills/pptx/SKILL.md` (`e4bb5d9`) |

### 再蒸留 (awesome-harness-engineering) から

README の注記ベースで、リンク先の本文は未読。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 指示ファイル (CLAUDE.md / AGENTS.md) の探索規則・優先順位・サイズ上限は CLI agent ごとに違う (Codex は既定 32 KiB 上限など)。RigFit の比較ページは各主張に vendor docs へのリンクと日付が付く。このリポジトリ直下に AGENTS.md は無い。Claude Code 以外の agent で使う指示ファイルを置くときの確認先 | README.md Context Delivery & Compaction 節 (`c9a4e8c`) |
| 未対応 | FYI | 運用 | 同期 compaction の要約誤りは後続 step に気づかれず伝播する。Slipstream は非同期 compaction の候補要約を後続の軌跡で検証する段を置く (精度 +8.8pt、latency −39.7%)。自作の agent loop の実装側の話で、Claude Code 利用者が CLAUDE.md・hook・settings で取れる手段は原典に無い | README.md Context Delivery & Compaction 節 (`38ba5a0`、arXiv 2605.08580) |

## 2026-11-16

### 再蒸留 (skills) から

git show が使えない実行だったので、新旧の差分は見ていない。HEAD 時点の docx / pptx / xlsx / pdf の SKILL.md を Read して得た候補。照合は skills/visual-slop-review/SKILL.md と skills/ja-slop-review/SKILL.md の Read による (この環境には Grep ツールが無く、grep コマンドも使えないので、リポジトリ全体の全文検索はしていない)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | 生成物の目視確認は、生成コードを書いた本人の目では見落としやすい (書いたつもりの姿が見えてしまう)。描画結果の画像を、文脈を引き継がない別の subagent に見させる。visual-slop-review の Process 4 は「生成の後に評価を分ける」(5 秒テスト・first-click・1 変数ずつの比較) と書くが、誰の目で見るかは決めていない。Process 4 か prescriptions.md に、描画した画像を fresh な subagent に見させる手を足す | `skills/pptx/SKILL.md` の "Visual QA" (`1780c5e`) |
| 未対応 | FYI | skill | tool 型 skill の本文には、モデルが既に知っている API の解説を書かない。冒頭に Task → Approach 表を置き、罠だけを並べる。インストールは import に失敗したときだけ。このハーネスの skill は参照資料とレビュー手順で、ライブラリを操作する tool 型 skill を持たないので当たらない。tool 型 skill を作るときの型 | `skills/docx/SKILL.md`・`skills/pptx/SKILL.md`・`skills/xlsx/SKILL.md` |
| 未対応 | FYI | hook / 運用 | 終了コード 0 を成功とみなさない (xlsx の `recalc.py` は `errors_found` でも exit 0 を返す)。式が「評価できる」ことと「正しい」ことは別で、作り込む前に 2〜3 個で値が正しいかを確かめる。このハーネスの PreToolUse hook は拒否するためのガードで、生成物を検証するスクリプトではない。`check-freshness.sh` は判定できなかった `NOTE` も exit 1 に数えている。検証スクリプトを足すときの材料 | `skills/xlsx/SKILL.md` "Recalculate" |
| 未対応 | FYI | skill | 外部から受け取ったファイルは untrusted として扱い、展開した後に symlink を消す。外部のアーカイブを展開する skill を作るときの参考 | `skills/docx/SKILL.md` "Editing existing documents" |

### 再蒸留 (awesome-harness-engineering) から

README の注記ベースで、論文本文は未読。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | skill | skill の失敗のほとんどは「無関係だから」ではなく、checklist や手順を毎回やる作業にしてしまうことで起きる (失敗 307 件のうち過剰な検証が最大の 67 件)。要るのは中身を足すことではなく、どんなときに適用するかの条件とコストへの配慮。ja-slop-review と visual-slop-review は「When not to run this」と「1 つの成果物に 1 会話で 1 回まで」を、ja-slop-review は短い文書向けの Quick path も持っており、適用条件はすでに書いてある。ただし ja-slop-review の手順 6 の機械的な列挙 (機械を主語にした動詞・場所の比喩の名詞) は、書き直すたびに回すことになっている。skill に checklist を足すときは適用条件も一緒に書く | README.md `## Skills & MCP` の "Agent Skills Can Be Harmful" (arXiv 2608.11888、`f55bd0e`) |
| 未対応 | FYI | 運用 | skill の効果や退行は、skill あり run と no-skill baseline の差分から帰属させる (SkillTriage)。maintenance/evals/ の control run と同じ向き | 同上 |

Senrelay (ContextCore、Memory & State) は製品の紹介なので、カテゴリ行に足すだけにした。

### 再蒸留 (textlint-rule-preset-ja-spacing) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | v3.1.0 から ja-space-around-emphasis / strong は、消すと強調が崩れるスペース (`_` で囲んだ強調、内側の端が約物の `*` 強調) を削除しなくなった。新オプション `cjkFriendlyEmphasis` (既定 `false`) は、markdown-cjk-friendly で表示する文書 (VitePress / Rspress) で使う。その場合は `@textlint/markdown` プラグインとルールの両方で `true` にする (プラグインの設定はルールに伝わらない)。プリセットでは 2 つのルールは今も無効。ja-writing は規則を参照するだけで、2 つのルールを有効にする手順を持たない。textlint の設定ファイルがあるかは全文検索ができず確かめていないので、VitePress などで textlint をかけるときに見直す材料にとどめる | `bb158a9`、packages/textlint-rule-ja-space-around-{emphasis,strong}/README.md |

### 再蒸留 (claude-code-best-practice) から

今回は取り込み候補なし。11-15 の drift run は ON HOLD の繰り越し (skills の削除候補 5 件、subagents 4 件、commands 3 件、concepts 17 件) とバッジ・★ 数の更新、workflow の chain reset だけだった。Code Mode の行は 11-14 に反映済み。

---
## 2026-11-15

### 再蒸留 (awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | subagent | fan-out する orchestrator に停止規則を持たせる型: ターンごとの支出・時間の上限、同じ結果を 3 回返した worker の差し戻し、どの worker も step を進めない fan-out が 2 回続いたら打ち切り、orchestrator から書き込み系 tool を外して計画・brief・レビューに専念させ、各部分を fresh-context の judge に受け入れリストで照らさせる。README の注記だけが根拠で、製品本体は未検証。このハーネスで fan-out するのは `yokai-refs-update` の手順4 (repo ごとに 1 回委譲し、再委譲のループを持たない) なので、繰り返し fan-out の停止規則は今は当たらない。この環境には Grep ツールが無く、リポジトリ全体の全文検索はしていない | README.md `### Task Runners & Orchestration` の Atomic Agent Fusion (`5b0ca5f`・`64df655`) |
| 未対応 | FYI | 運用 | tool を多く載せたハーネスで出る失敗の型 3 つ: tool retrieval の飽和 (載せる tool を絞る)、over-confidence (行動後に環境の状態を確かめない)、strategic defeatism (失敗を正当化して回復しない)。README の注記ベースで、論文本文と数値は未検証。MCP や tool を増やすときの設計判断の材料にとどめる | README.md `## Evals & Verification` の ComplexMCP (arXiv 2605.10787、`64df655`) |
| 対応済 (2026-11-15、蒸留版の項目 16 を更新) | FYI | 運用 | 11-14 に外れた Sponsor の募集が、バッジ列の Sponsor バッジ (宛先は申込メール) として戻った。2026-11-13 の行と同じく、このリストを根拠に取り込み候補を立てるときは一次資料を確かめる | README.md バッジ列、`15f9068`・`37db138` |

Mnemoverse (Memory & State) は hosted engine 前提の製品なので、カテゴリ表の 1 行だけにとどめた。

### 再蒸留 (claude-code-best-practice・meiseki) から

今回は取り込み候補なし。claude-code-best-practice は commands 表 5 件の文言更新 (v2.1.325)、experimental な Code Mode (`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` で opt-in) の概念表への追加、drift run の ON HOLD 積み増しだけで、CLAUDE.md・skill・hook・settings を直す根拠にならない。meiseki は v0.10.1 で textlint 系の版を上げただけで、`textlint.config.json` のルール構成と SKILL.md の手順は変わっていない。

---
## 2026-11-14

### 再蒸留 (claude-code-best-practice) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | settings | v2.1.323 で settings の `subagentStatusLine` が削除され、plugin の `agent` 設定が deprecated になった (CHANGELOG ベース。settings 表は v2.1.322 のまま未反映)。`~/.claude/settings.json` と `settings.local.json` を Read で照合し、どちらのキーも使っていなかった。この環境には Grep ツールが無く、リポジトリ全体の全文検索はしていない。設定を足すときに使わない | `changelog/best-practice/concepts/changelog.md` 2026-11-13 #22、`af364cb` |
| 未対応 | FYI | 運用 | v2.1.323 で `/security-review` が実行前に確認を求めるようになった (CHANGELOG のみ、commands 表は ON HOLD)。人の見ていない定時実行で `/security-review` を呼ぶと確認待ちで止まりうる。このハーネスの定時実行 (yokai-refs-update) は呼んでいないので、今は当たらない | `changelog/best-practice/claude-commands/changelog.md` 2026-11-13 #2、`e2c35b3` |

### 再蒸留 (awesome-harness-engineering・smarthr-design-system) から

今回は取り込み候補なし。awesome-harness-engineering の新規 2 件 (compaction で保持できる量の理論的下限を示す Context Compaction Theory、複数ユーザー・複数 agent のハーネスで記憶に scope を割り当てる MixUA) は蒸留版の項目 15 と索引のカテゴリ説明に足した。どちらもこのハーネスの hook・settings・skill の書き方を変える根拠にはならない。smarthr-design-system は依存 (`eslint-config-smarthr`) の更新だけで、文章規約の本文は変わっていないので SHA だけを進めた。

---
## 2026-11-13

### 再蒸留 (awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | FYI | 運用 | 保存した計画が古くなるのは、記憶が古いときだけでなく、計画を計算した入力が動いたときでもある (derivation currency)。計画には入力のバージョンを一緒に記録し、実行の前にその入力が今も最新かを確かめる。このハーネスの蒸留版は `distilled_commit` で入力を記録し `check-freshness.sh` が HEAD と比べるので、すでにこの形になっている。一方 `skills/ja-writing/MAPPING.md` は冒頭で「鮮度チェックには乗らない」とし、この台帳の未対応行も根拠 SHA を本文に書くだけで、入力が動いたかを機械的には確かめない。いま手を入れる対象ではない。派生物を足すときの設計判断の材料にとどめる | README.md `### Planning & Task Decomposition` の "Fresh Memory, Stale Plans" (arXiv 2609.03340、`f3f1e3d`) |
| 対応済 (2026-11-14、原典 `10dc86b` でリンクと申込 form が外れた) | FYI | 運用 | README 冒頭に「Sponsor this list」(掲載の申込 issue form) が付いた。今後のエントリには掲載料を払った製品が混ざりうるので、このリストを根拠に取り込み候補を立てるときは README の注記だけで判断せず一次資料を確かめる (蒸留版の項目 16 に注記した) | README.md 13 行目、`802d77c` |

Kraft (仕様・計画・最終レビューで人の承認を待つ YAML chain の orchestrator) と Sipar (tool の出力にラベルを付け、検査を通るまで shell・file 書き込み・URL に使わせない agent 言語) は索引のカテゴリ説明に足した。どちらもこのハーネスの hook・settings の書き方を変える根拠にはならないので、候補には載せない。

### 再蒸留 (yomiyasu・claude-code-best-practice・smarthr-design-system) から

今回は取り込み候補なし。yomiyasu v3.1.0 の変更は、Codex にスキルのフォルダを写して入れたときの名前 (`yomiyasu:yomiyasu` → `yomiyasu`) と apm への対応だけで、推敲の手順 (SKILL.md と references) は 3.0.1 から変わっていない。`skills/ja-writing/MAPPING.md` と `~/.claude/CLAUDE.md` は Read で照合し、`yomiyasu:yomiyasu` の名前を引いている所は無かった (この環境には Grep ツールが無く、リポジトリ全体の全文検索はしていない)。claude-code-best-practice の 11-12 の run は、どれも前日の ON HOLD と INVALID を繰り越しただけだった。smarthr-design-system は smarthr-ui v102.0.0 への追従だけだった。

---
## 2026-11-12

### 再蒸留 (yomiyasu) から

v3.0.0 で SKILL.md が書き直され (46,311 字 → 15,656 字)、節がまとめられた。ja-slop-review は yomiyasu の節名を引いていないので壊れた所は無い。ja-slop-review の SKILL.md は Read で照合した (Grep ツールが無い環境)。手順 0 に「好みで言い換えない」はあるが、案ごとに読みやすくなった点を確かめる条件と、置換でまとめて直すことを禁じる条件は無い。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | 直す箇所を減らす歯止め。文書でふつうに使う漢語 (確認する・使用する・停止する・動作する・現在・報告書の「発生」) は和語に替えない。和語に替えてよいのは、中身のない硬い漢語・決まり文句・比喩・名詞化のように、ほかの規則で直す所だけ。ja-slop-review の syntax-patterns §13 は「和語に開きすぎる」語の組み合わせだけを扱い、この線引きが無い | yomiyasu `2318a6d`: SKILL.md § 直訳語、漢語の詰まり、連用形名詞、references/slop-catalog.md § 7、CHANGELOG.md § 3.0.0 |
| 未対応 | RECOMMENDED | skill | 見出しを直すときの歯止め。見出しの語を本文へ移すときに語を落とさない (「独自の設定ファイルを増やさず」→「独自のファイルを増やさない」は範囲が広がる)。「まとめ」「はじめに」のように節の役割を示す語は外さない。syntax-patterns §2 に足す | SKILL.md § 案内用の見出し、CHANGELOG.md § 3.0.0「きっかけ」 |
| 未対応 | RECOMMENDED | skill | 歯止め。読み手にとって何が読みやすくなったか言えない案は採らず、原文を残す。ja-slop-review の手順 6 に足す | SKILL.md Step 2 の 2、CHANGELOG.md § 3.0.0「変えたこと」 |
| 未対応 | RECOMMENDED | skill | 歯止め。本文を sed などの置換や正規表現でまとめて直さず、前後を読んで 1 か所ずつ直す (2.5.0 は 12 本中 3 本で、太字のラベルと読点を置換でまとめて直していた)。ja-slop-review の手順 6 に足す | SKILL.md Step 2 の 4、CHANGELOG.md § 3.0.0「きっかけ」 |
| 未対応 | FYI | skill | 英語の術語の直訳語に、型 4 の追加 (枝→ブランチ、題→タイトル、罫→罫線) と型 5 (背景実行・基準線・時間窓・根因・生成器・見張り・台本・偽緑など) が足された。文字どおりの使い方は除外する (木の枝、舞台の台本など)。人の文に当てて新しい指摘が 0 件だったと原典は書くが、それは lint の絞り込み条件で測った結果。手で直すときに書き手の言い回しを変えないかは例で確かめていないので FYI に留める | references/calques.md § 1・3・4、CHANGELOG.md § 3.0.0 G1 |
| 未対応 | FYI | skill | 「前提が崩れる」「基盤が崩れる」は、前提の中身が前後の文にあるときだけ、それで書き直す。中身が無ければ原文を残して尋ねる。手で直す運用で確かめていない | references/slop-catalog.md § 10 |
| 未対応 | FYI | skill | 2 文の否定対比を 1 文にまとめるとき「なく」のあとに読点を足さない決まりは、3.0.0 でも効かなかった (原文に無い「ではなく、」を 4 か所と 3 か所作った)。ja-slop-review の「推敲で読点を足さない」も指示だけでは効かないおそれがある | CHANGELOG.md § 3.0.0「限界」、docs/limitations.md |
| 未対応 | FYI | 運用 | 規則の多いスキルを、スキルなし・数行の指示と比べた結果。3.0.0 は意味をよく保つが、AI の判定の読みやすさではスキルなしに 1 勝 23 敗、費用は約 3 倍。ja-slop-review の control run で、比べる相手に「数行の指示」を加える材料 | CHANGELOG.md § 3.0.0「確かめのあとの仕上げで測ったこと」「限界」 |
| 未対応 | FYI | skill | lint・diff・check のスクリプトは、作業フォルダの外と点で始まるパス (`.env`、`.git/config`) を読まずに止まるようになった。推敲する文書に紛れ込んだ指示で鍵を読ませない防ぎ方で、`allowed-tools` で確認なしに動かす自作スクリプトにも使える | CHANGELOG.md § 3.0.0「互換性のない変更」、docs/tools.md § 読まないファイル |
| 未対応 | FYI | 運用 | MAPPING.md が引く yomiyasu の節名 (§ 擬人化の解消、§ コピー調の抑制 など) は 3.0.0 でまとめられた。MAPPING は SHA 付きの記録なので今も正しいが、次に yomiyasu から取り込むときは新しい節名で書く | CHANGELOG.md § 3.0.0「互換性のない変更」 |

ほかに、3.0.0 で SKILL.md から外れた「委譲する」の例とダッシュの例外 (ja-slop-review は残している歯止めなので変えない)、太字のラベルを文に入れるときの歯止め (ja-slop-review にラベルを外す規則が無く付ける先が無い)、「繰り返し使っていることを定着した呼び名の根拠にしない」(原典の測定で効き目が見えない) も読んだが、台帳には載せない。

### 再蒸留 (claude-code-best-practice) から

二次資料の `best-practice/claude-settings.md` が 11-11 の v2.1.322 drift audit で入れた行が根拠。採用前に公式 docs で確かめる。~/.claude/settings.json と settings.local.json は Read で照合した。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | 運用 / settings | `permissions.denyInsteadOfPrompting: true` (v2.1.319 以降、user / managed / `--settings` で効く) は、許可プロンプト待ちになる呼び出しを即 deny にしてターンを止めない。無人の定時実行 (refs-update) は許可外の操作が確認待ちで止まって失敗する作りなので、その run だけ `--settings` で有効にすると、止まらずに deny を受けて別の手で続けられる。今の settings には設定が無い | ccbp `bc64a60`: `best-practice/claude-settings.md` Permission Keys、`changelog/best-practice/claude-settings/changelog.md` 2026-11-11 #3 |
| 未対応 | FYI | settings | `skipDangerousModePermissionPrompt` は top-level のキーで、`permissions.` の下に置くと無視される (原典は 11-11 まで誤った位置で載せていた)。このハーネスの user settings は top-level に置いており当たらない | 同 Permission Keys、changelog 2026-11-11 #7 |
| 未対応 | FYI | settings / 運用 | `permissions.blockWritesOutsideWorkingDirectories: true` (v2.1.314 以降) は、どの permission mode でも Write / Edit / NotebookEdit で作業ディレクトリの外へ書くことを拒否する。無人実行の書き込み先を絞る手として使える | 同 Permission Keys |
| 未対応 | FYI | subagent | subagent のモデルと effort を外から決める env が 3 つある: `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` (agent 定義の `model:` より優先)、`CLAUDE_CODE_SUBAGENT_EFFORT` (定義に `effort` が無い subagent に効く)、`CLAUDE_CODE_FORK_SUBAGENT` (fork は既定で有効、`0` で無効)。subagent 定義の `model:` / `effort:` が効いているかを点検するときの材料 | 同 Common Environment Variables |

### 再蒸留 (awesome-harness-engineering / hallmark / smarthr-design-system) から

台帳に載せる候補なし。awesome-harness-engineering の 6 commit は、本番ハーネス 11 本のソースを解剖した論文 (arXiv 2609.00006、方針が prompt の散文から configuration へ移るという縦断データ)、LightAgent の LightDAG (アプリ側の verifier で完了を gate する)、MCP stdio の latency 計測、agentcraft.dev へのリンクの追加。どれも既存の項目と同じ向きで、手を動かす対象は無い。hallmark の 8 commit は capture の修正 (slug が衝突しても上書きしない、Windows でも img src をスラッシュ区切り)、寄稿規約と AGENTS.md の追加、CI。AGENTS.md は開発者向けの指示と、利用者の agent が読む `skills/hallmark/` を分けている。配布するスキルを持つリポジトリの書き方の型として FYI に留める。smarthr-design-system の 1 commit は `textlint-rule-preset-smarthr` を ^1.38.3 に上げただけで、蒸留版はバージョン表記と SHA だけを直した。

---
## 2026-11-11

### 再蒸留 (awesome-harness-engineering) から

README の注記ベースで、論文と repo の本文は未読。~/.claude/settings.json は Read で照合した (Grep ツールが無い環境)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | hook / 運用 | 永続メモリに untrusted な内容が書き込まれると、後のセッションで悪性挙動が出る (Claude Code で cross-session の攻撃成功率 最大 81.7%、通常の性能は変わらないので気づけない)。汚染後は prompt 側の防御がほぼ効かず、信頼境界は書き込み経路 (記憶の根拠の provenance 確認、memory write の人による承認) に置く。このハーネスの auto-memory (`~/.claude/projects/<slug>/memory/`) は毎セッション読み込まれるのに、エージェントの Write を止める hook が無い (settings.json の PreToolUse は Bash と Bash\|Glob\|Grep だけ)。定時の refs-update は原典 clone という外部の文を読み続ける実行でもある。maintenance/memory-dreaming/DESIGN.md は夜間の候補生成を人の採否に絞っているが、会話中の memory write は対象外。memory ディレクトリへの Write / Edit を止めるか確認する PreToolUse hook、または無人実行では memory に書かない規約を検討する | ahe: `f930e11`、`README.md` の `### Memory & State` (arXiv 2609.13889)。同節の LangChain Agent Builder (全 memory write を HITL 承認) |
| 未対応 | FYI | hook | claude-bulkhead: 同じマシンで並走する Claude Code セッション同士の事故 (名前指定の process kill、port 衝突、RAM 不足時の重いコマンド、他セッションが編集中の tree での `git add -A`、ディスク全体の走査) を PreToolUse hook で止め、理由と安全な代案を返す。`git add -A` とディスク走査は既存の commit-guard・fs-scan-guard が止めており、残るのは kill・port・RAM。コマンド文字列の解析なので security boundary ではないと原典自身が書く。並列セッションを増やすときの参照 | ahe: `c977733` / `76b21e9`、`README.md` の `## Security, Sandbox & Permissions` |

Orchestrator (`9214067`、CI 失敗・レビューコメント・merge conflict を PR を持つ worker へ戻す) は蒸留版に索引しただけで候補なし。

### 再蒸留 (claude-code-best-practice / smarthr-design-system) から

今回は取り込み候補なし。claude-code-best-practice の 12 commit は 11-10 の v2.1.322 定期 run で、commands 表の説明文同期 3 件 (`/usage` が gateway 経由の spend を出す、`/review` の経緯文の削除、`/list-agents` の版要件の削除)、README の Projects 行・Mods・Claude Tag リンクの追加、skills の削除候補 4 件・subagents の ON HOLD 4 件・`/autocompact` の ON HOLD 継続、★ 数の更新だけ。smarthr-design-system の 17 commit はデザイントークン (フォントサイズ・行送り・影) の説明の追加と見直し、2 カラム実装例の影のはみ出し修正、チェックリストから h2 見出しへのリンクずれ修正で、ライティングガイドラインの規則は変わらない。蒸留版は内容への影響なしとして SHA だけを進めた。

---
## 2026-11-10

### 再蒸留 (claude-code-best-practice / smarthr-design-system) から

今回は取り込み候補なし。claude-code-best-practice の 10 commit は v2.1.319 のままのバッジ更新・drift-check の記録・workflow 表の ★ 数で、表本体の変更は commands 表の 3 行 (`/advisor` は `-p` と Remote Control でもモデル名か `off` で変更できる、`/rename` の制限は claude.ai と desktop app からの改名にもかかる、`/heapdump` の `.heapsnapshot` は共有しない) だけ。どれも対話コマンドの説明で、settings・skill・subagent・hook の書き方には関わらない。subagents の ON HOLD 4 件と skills の削除候補 4 件は前回と同じ。smarthr-design-system の 16 commit は情報設計のアウトプット (ビューの呼び出し関係) の加筆と依存の更新で、ライティングガイドライン (`src/content/articles/products/contents/`) の外。

---
## 2026-11-09

### 自作スキルの試験 (maintenance/evals/ui-control-run/) から

原典の更新ではなく、ui-design と visual-slop-review を skill なしの control と比べた試験の結果。n=2・モデル 1 種・採点の観点が skill 側の読んだ資料と同じ、という限界は RESULTS.md にある。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 未対応 | RECOMMENDED | skill | skill ありの 6 枚中 5 枚が、brief (LP・管理画面・勉強会告知) を問わず濃い緑 (oklch H 150〜160) + 黄の面になった。color-chroma.md の計算例 (H 145 の緑、黄 `#ffd600` に ink) が種になった疑い。計算例の色相を散らすか、「色相はブランド・題材から決め、計算例の色相を流用しない」と書く | RESULTS.md「結論」「スキルを直す案」1、skills/ui-design/references/color-chroma.md |
| 未対応 | RECOMMENDED | skill | 同じ作り手の別案件が同じ配色・書体・組みになること自体を、visual-slop-review の構造の tell に足す (web-ui.md か prescriptions.md)。単発のレビューでは見えないので、複数案件をまとめて見るときの観点として書く | RESULTS.md「スキルを直す案」2 |
| 未対応 | RECOMMENDED | skill | 見出しの一部に傍点 (`text-emphasis`) を付けると改行位置が崩れた (「問／いません」)。japanese-web-typography.md に、傍点を使う場面と、付ける語を `auto-phrase` の文節の境界にそろえる注意を足す | RESULTS.md「何が変わったか」日本語の組版、「スキルを直す案」4 |
| 未対応 | FYI | skill | 左見出し・右本文の 2 段組みが skill 側で繰り返され、採点者も既定寄りと付けた。hallmark の構造選択が 1 つの型に寄っていないかを蒸留版で確かめる | RESULTS.md「スキルを直す案」3 |
| 未対応 | FYI | 運用 | 「良くなったか」まで言うには、生成側が読まない観点 (人の評価か、AgentCraft の試験と同じ指標) で採点し直す | RESULTS.md「この試験の限界」「スキルを直す案」5 |

### 再蒸留 (awesome-harness-engineering) から

~/.claude/CLAUDE.md は Read で照合した (Grep ツールが無い環境)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (2026-11-09 見直し: このハーネスは安全ルールを CLAUDE.md と PreToolUse hook に置いており当たらない) | FYI | CLAUDE.md | 会話の途中で与えた安全ルールは `/compact` で大半が消える (1 回で 53%、5 回で 10% が残る。4 モデル系列・試したすべての要約戦略で同じ)。安全上重要なルールは会話中の指示で済ませず、CLAUDE.md や hook に置く。このハーネスは安全ルールを ~/.claude/CLAUDE.md に書き、PreToolUse hook でも拒否しているので当たらない。会話中の指示だけに頼るルールを新しく作るときの判断材料 | README.md `### Context Delivery & Compaction` (Compaction Cliff, arXiv 2608.22752、`ee8d47c`) |
| 却下 (2026-11-09 見直し: subagent は Claude だけで、backbone を切り替える構成を持たない) | FYI | subagent | context 方針の効果はモデルによって逆転する (sub-agent への isolation は Qwen3.5 で +19%、GLM-4.7 ではマイナス)。別のモデル構成で効いた方針を流用せず、backbone ごとに確かめる | 同節 (arXiv 2606.29718、`4c8acef`) |
| 却下 (2026-11-09 見直し: context 方針を自前で組む search 型の長いループを持たない) | FYI | 運用 | 長い search 型タスクでは、window が埋まる前から premature termination (解ける問題を諦める) が増える。効くのは token 数より内容の noise で、compaction と trimming の併用がいちばん釣り合いがよかった | 同上 |
| 却下 (2026-11-09 見直し: 承認判定は permission と PreToolUse hook で足りており、判定モデルを別に置く予定がない) | FYI | hook | mu: loop 上の定型判断 (context に入れる tool 出力、command のリスクと承認、prompt injection の検出、done が検証済みか) を 40 の判断点で小型の judge model に任せる設計例。承認判定を主モデルと別に置くときの参考 | README.md `### Demo Harnesses` (`f8ae2d2`) |

### 再蒸留 (claude-code-best-practice / skills / natural-japanese / smarthr-design-system / design.md) から

今回は取り込み候補なし。claude-code-best-practice の 35 commit は v2.1.319 までのバッジ更新と drift-check の記録で、subagents の ON HOLD 4 件は前回と同じ。`permissions.denyInsteadOfPrompting` は名前が挙がっただけで、意味も型も書かれていない。skills は document skills を Apache 2.0 に移しただけ。natural-japanese はインストール手順の文言と plugin.json の版番号だけで規則に変化がないため、MAPPING.md と ja-slop-review への影響もない。smarthr-design-system は依存の更新と、ライティング以外 (usability とコード例) の修正だけ。design.md は DTCG 出力の修正と依存の更新だけ。

---
## 2026-11-06

### 再蒸留 (natural-japanese v2.0.0) から

ja-writing/SKILL.md と ja-slop-review/SKILL.md は全文を Read して照合した (Grep ツールが無い環境)。critical-thinking/SKILL.md の該当手順も Read で確かめた。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-11-09。分担節に critical-thinking の経路と「検査だけ使い直しは ja-slop-review」を、表の natural-japanese 行に critical-thinking を追記) | RECOMMENDED | skill | ja-writing/SKILL.md「別スキルとの分担」は「`natural-japanese` プラグインが有効でも、既存文書の修正には使わない」としている。ところが同じプラグインに入った critical-thinking は、直す工程の最後 (手順 8) で、直した既存文書に natural-japanese をかける。critical-thinking を使うと、この方針を通らずに natural-japanese が既存文書を直す。分担節にこの経路を書き足し、参照リポジトリ表の natural-japanese 行の使いどころにも critical-thinking (稟議書などの論旨の検査と直し) を足す | skills/critical-thinking/SKILL.md「指摘を反映して直すよう頼まれたとき」8 (`9104690`) |
| 対応済 (2026-11-09。手順 0 に 1 項目追加、MAPPING.md も更新) | RECOMMENDED | skill | ja-slop-review/SKILL.md 手順 0 (修正時の制約) に「改訂の経緯を書かない」を足す。本文の「第1版では〜としていた」に加え、冒頭の版番号・改訂日・「指摘を反映」の注記も経緯に当たる。理由は「読む人は改訂の前を知らない」。足さないことを決める歯止めなので、書き手の言い回しや言い切りの強さは変えない | skills/critical-thinking/SKILL.md「指摘を反映して直す」6 |
| 却下 (ja-slop-review 手順 0 の「確信度をどちらにも変えない」と衝突する) | FYI | skill | critical-thinking の直す工程は、言い切りの強さを根拠に合わせて動かす。根拠のない言い切りは仮定の形にし、根拠があるのに弱腰な文は言い切りに戻す | skills/critical-thinking/SKILL.md「指摘を反映して直す」2 |
| 却下 (2026-11-09 見直し: 登録時の判断どおり中身の矛盾は文体の範囲外。ja-slop-review の問いの規則で足りる) | FYI | skill | 問いの扱いは ja-slop-review の 2026-11-02 の規則と同じ向き (文書の中で答えが出ることは聞かずに直す、聞くのは 3 つまで、本文に【要確認】を置かない)。違いは 1 点で、文書の 2 か所で値が食い違うときだけ、最初の箇所に「(…確認中)」を 1 回書く。中身の矛盾を扱う規則で文体の範囲の外なので、今は取り込まない | skills/critical-thinking/SKILL.md「指摘を反映して直す」3 (`fae628a`) |
| 却下 (2026-11-09 見直し: 検査から直しまでを一つの文脈で長く続ける工程を持たない。ja-slop-review は単発で回す) | FYI | 運用 | 長い工程の最後の推敲は、直した文書だけを渡した別のサブエージェントに任せ、段落ごとの確認を最後まで書き出させる。同じ文脈で続けると、長い工程の最後では手順が省かれるため | skills/critical-thinking/SKILL.md「指摘を反映して直す」8 |
| 対応済 (2026-11-09。maintenance/evals/ja-slop-review/ に評価を作り r1 を記録。欠陥 27/28 を安定検出、欠陥のない文書 15 回は書き換え 0 件) | FYI | 運用 | スキル評価の組み方 (ct-eval)。仕込んだ欠陥の一覧は最初の実行より前に書き、結果を見て足さない。判定は生成と別のモデルにする。3 回中 2 回以上で見つかったかで合否を決める。欠陥の無い素材で誤検知の基準線を取る。CI には入れず手で回す | dev/ct-eval/README.md |

MAPPING.md は critical-thinking を扱っておらず、natural-japanese の規則にも変化が無いため影響なし。

### 再蒸留 (claude-cookbooks) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-11-09。maintenance/memory-dreaming/DESIGN.md に設計のみ。MEMORY.md は毎セッション読み込まれるので自動では書き換えず、人が採否を決める候補を出す形にした) | FYI | 運用 | dreaming: 終わったセッションの transcript から、次のセッションが読む記憶を夜間に作る型。transcript は未信頼入力として扱う。analyzer には file tool だけを持たせ、network は渡さない。記憶は使う側に read-only で mount する。完了は自己申告でなく、全 transcript に analyzer が走ったかで確かめる。auto-memory を transcript から作り直す仕組みを設計するときの材料 | managed_agents/CMA_dreaming_with_a_dynamic_workflow.ipynb (`d4bd2fb`) |

### 再蒸留 (hallmark / claude-code-best-practice) から

今回は取り込み候補なし。hallmark の 7 commit はスクリプトの小修正 3 件 (sloplint が引数で直接渡した dot folder も読む、テーマの検査が CRLF のファイルも LF と同じに扱う、画像生成の応答件数の検査)。claude-code-best-practice の 2 commit は 11-05 の定期実行で、subagents の ON HOLD 4 件を前回と同じ内容で載せ直したものとバッジの更新だけ。

---
## 2026-11-05

### 再蒸留 (natural-japanese v1.6.5) から

ja-slop-review/SKILL.md は全文を Read して照合した (Grep ツールが無い環境)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-11-09。SKILL.md 手順 0 に追加。原文の引用は書き換えない) | RECOMMENDED | skill | ja-slop-review/SKILL.md 手順 0 の「書き手に確かめたい点」など、修正した本文の後にエージェント自身が書く文には、§12・§13 の点検 (和語の動詞を 1 語だけ名詞にした「文章の確かめ」「指摘の突き合わせ」など) を当てる規則が無い。原典は報告の文は lint にかけないのでそこにだけ残りやすいとし、§3 の見つけ方を報告・返答の文にも当てて確認・照合に戻す。当てる先はエージェントが新しく書く文だけなので、人が書いた本文の言い回しは変えない。取り込むときは MAPPING.md の SKILL.md § Process の行に出所を足す | skills/natural-japanese/SKILL.md §6 冒頭 (`81eb228`) |
| 却下 (人の文への誤検出が見込まれる: 報道文の「警察の調べでは」が検出条件 (名詞「調べ」+「で」) に当たる。この反例は委譲先の当てはめで原典に無い。syntax-patterns.md §12・§13 は「結果の確かめ」「知らせが来る」を既に扱う) | FYI | skill | lint の `wago_nominalization` (warn) が 確かめ→確認・知らせ→通知・測り→測定・調べ→調査 を、直後の助詞を絞って拾う。「に」は「調べに行く」と区別できないので除く | skills/natural-japanese/scripts/lint.py `WAGO_NOMINALIZATION` (`81eb228`) |
| 却下 (syntax-patterns.md §12 の残す条件 (複合動詞由来・別義で定着した語) で既に覆われている) | FYI | skill | 原典は分野で定着した「突き合わせ」(経理) を検出の対象から外している | lint.py `WAGO_NOMINALIZATION` 直上のコメント (`81eb228`) |

### 再蒸留 (awesome-harness-engineering) から

README の注記ベースで、リンク先の本文は未読。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (2026-11-09 見直し: このリポジトリは文書とスクリプトで、要件ごとの受け入れ条件を CI で判定する開発対象がない) | FYI | 運用 | SLCR: 完了を agent の「done」の自己申告で決めず、要件ごとの acceptance criteria を test / linter / ast-grep rule に対応づけて CI で充足を判定する。agent には spec 全体でなく、その要件に要る依存と用語集の slice だけを渡す。受け入れ条件を機械判定に寄せるときの参照先 | ahe: `ba2e4fe`、`README.md` の `Verification & CI Integration` |
| 却下 (2026-11-09 見直し: 手元で microVM の隔離が要る用途がない) | FYI | settings | Microsandbox: local-first で組み込める microVM runtime。secret を VM に入れず sandbox 内のコードから読めない。手元のマシンで hardware isolation が要るときの選択肢 | ahe: `c4912ff`、`README.md` の `Security, Sandbox & Permissions` |
| 却下 (2026-11-09 見直し: プロジェクト状態の管理は CLAUDE.md と auto-memory で行っており、plan.md や FAILURE.md の型に移す理由がない) | FYI | CLAUDE.md | Most Capable Agent System Prompt: プロジェクト状態をファイル (`AGENTS.md` / `plan.md` / `tasks.md` / `FAILURE.md`) で持ち、最初の milestone で goal → 検証済みの結果 → 記録した lesson の閉ループを 1 本通させる。失敗の記録を専用ファイルに分ける型 | ahe: `a019448`、`README.md` の `Generators & Meta-Harnesses` |

deja-vu の Context Delivery からの削除 (`c4912ff`) は蒸留版が元々 Memory 側に索引しており候補なし。

### 再蒸留 (hallmark / claude-code-best-practice / smarthr-design-system / yomiyasu) から

今回は取り込み候補なし。hallmark の 12 commit はスクリプトの小修正 (scaffold コマンドのテーマ名、`--scope` を flag として読む、幅チェックに 1440 を追加、app-scope の skip に gate 85、jazz-club の id、`draw --job` の単語単位照合)。claude-code-best-practice の 14 commit は 11-04 の v2.1.318 定期 run で、commands 表の説明文同期 (`/review` 引数なしで PR 一覧から選ぶ等) と skills・subagents・concepts の ON HOLD 継続だけ。smarthr-design-system の 6 commit はユーザビリティのリンク差し替え・Icon ドキュメントの例の移動・pnpm 更新で、ライティングガイドラインの MDX に変更が無く、蒸留版は内容への影響なしとして SHA だけを進めた。yomiyasu の 1 commit は README に理想科学工業のサービス「ヨミヤス (YOMIYAS)」と無関係である旨の注記を足しただけで、規則・ライセンスは不変。MAPPING.md への影響なし。

---
## 2026-11-04

### 再蒸留 (claude-cookbooks) から

Grep ツールが無く grep コマンドも使えない環境のため、照合は README と該当ファイルの Read による。このハーネスはスキルと参照資料の配布物で、Anthropic SDK・Claude Agent SDK を呼ぶコードを持たない。そのため SDK 2.0 の書き方変更は、原典の記述として BREAKING でも、このハーネスでは `FYI` に落とした。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (2026-11-09 見直し: grep で SDK を使うコードが無いことを確認。当たらない) | FYI | 運用 | claude-agent-sdk 0.2 以降は `setting_sources` を書かないと全ソース (user / project / local の設定と CLAUDE.md) を読む。SDK で無人エージェントを組むときは `setting_sources=[]` などを明示する。このハーネスに SDK を使うコードは無い | cookbooks: `785d7a0`、`claude_agent_sdk/` |
| 却下 (2026-11-09 見直し: grep で skill に旧書式のコード例が無いことを確認。蒸留版は直し済み) | FYI | skill | Anthropic SDK 2.0 で `tool_runner(..., compaction_control={...})` が廃止され、`betas=["compact-2026-09-04"]` と `runner.compact_before_next_turn()` に置き換わった。Skills / Files API は GA で `client.skills.*` / `client.files.*` に移り、`skills-2025-10-02` header は不要。旧書式のコード例を持つ skill を作るときは新書式で書く。蒸留版の記述は今回直した | cookbooks: `785d7a0`、`tool_use/automatic-context-compaction.ipynb`、`skills/README.md` |
| 却下 (2026-11-09 見直し: API ループを持たない。登録時の判断どおり) | FYI | 運用 | レイテンシを詰めるときは、先に eval と品質バーを固定して p50 / p90 で測り、モデルより先にループ (呼び出し回数・出力長) を直す。停止機構 (`max_tokens`・turn cap・timeout) と、モデルに見せる signal (task budget・時計・最終呼び出しの通知) は別物として両方張る。API ループを持たないこのハーネスには当たらない | cookbooks: `41ce172`、`latency_optimization/latency_optimization.ipynb` |
| 却下 (2026-11-09 見直し: Claude Code の Agent tool では起動順や pre-warm を制御しない) | FYI | subagent | subagent を同時に起動すると、共有 context を各 agent が cache 無しで読む。pre-warm するか、1 体目の streaming 開始を待ってから残りを送る | cookbooks: `latency_optimization/latency_optimization.ipynb` |
| 却下 (2026-11-09 見直し: grep で skill・instructions・settings の hook matcher に Task の名指しが無いことを確認) | FYI | 運用 | claude-agent-sdk 0.2 で `Task` tool が `Agent` に改名された (旧名も受け付ける) | cookbooks: `785d7a0` |

latency notebook (約 55K トークン) は Read で開けなかったため、委譲先が読み取り専用の補助で中身を抽出した。蒸留版のレイテンシ節の数値は、その抽出結果に基づく。

### 再蒸留 (awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (2026-11-09 見直し: 承認を端末の外から返す運用をしていない) | FYI | 運用 | Happier: Claude Code / Codex などの tool 承認と permission プロンプトに、電話・Web から E2E 暗号化で応答できる。承認の面を端末から外すときの材料 | ahe: `5c21c8c` / `a683ecf`、`README.md` の `Human-in-the-Loop` |
| 却下 (2026-11-09 見直し: 実行前の gate は自前の PreToolUse hook で足りている) | FYI | hook | HOL Guard: shell / file / MCP / package 操作を、実行前に action policy と人の承認で止める Apache-2.0 の gate (対応 agent のみ)。自前の PreToolUse hook による実行前 gate と比べる参照。README の注記は 1 文で中身は未読 | ahe: `bb63647`、`README.md` の `Security` |
| 却下 (2026-11-09 見直し: このハーネスの自己更新は既にこの台帳で人が採否を決める形になっている) | FYI | 運用 | Sage の RSI ループ: タスク実行・評価・package tuning を分け、固定の validation で候補を選び、採用はユーザーの明示判断に残す。自己改善ループに人の採用ゲートを置く型 | ahe: `2625d84`、`README.md` の `Generators & Meta-Harnesses` |

ACP (Agent Client Protocol、`ff3e288`) は editor と agent の間のプロトコルで、ハーネスの設定を直す根拠にならないので候補なし。

### 再蒸留 (hallmark / claude-code-best-practice / smarthr-design-system) から

今回は取り込み候補なし。hallmark の 12 commit はスクリプトの不具合修正 (HTTP エラー時の capture skip、reroll のカタログ枯渇での停止、sloplint の明示ターゲット走査、contrast probe 後の style 復元、imagegen のバッチ再利用) と `.gitattributes` の追加。claude-code-best-practice の 14 commit は 11-03 の v2.1.317 定期 run で、commands・skills・subagents・concepts とも新規の drift は無く、ON HOLD の継続とバッジ・コレクション表の数値更新だけ。smarthr-design-system の 9 commit は renovate の依存更新で、ライティングガイドラインの MDX に変更なし。

---
## 2026-11-03

### 再蒸留 (awesome-harness-engineering) から

Grep ツールが無い環境のため、照合は該当ファイルの Read による。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (このハーネスは自作の tool / MCP サーバを持たない (2026-10-25 の行と同じ)。`check-freshness.sh` は要対応ありを exit 1 で返すが、yokai-refs-update/SKILL.md 手順 1 が exit の意味を定めており、実行エラーと取り違えない。gist 本文は未読) | FYI | 運用 | CLI が有効な JSON を exit code 1 で返すとき、adapter で診断結果と実行エラーを分けて返す。対象の設定は model の引数でなく adapter 側で束縛し、skip した検査を落とさず、返すフィールドを絞る | ahe: `9a06a14`、`README.md` の `Tool Design` 先頭 |
| 却下 (このハーネスは OpenAI Agents SDK を使わず、承認は Claude Code の permission と hook で行う。docs 本文は未読) | FYI | hook | OpenAI Agents SDK は承認待ちを run の中断として `RunState` に直列化し、crash をまたいで再開する。入れ子の agent の承認も外側の run に出る。hook 単位の permission gate とは別の型 | ahe: `c074ae4`、`README.md` の `Human-in-the-Loop` |
| 却下 (セッション間の引き継ぎは auto-memory と CLAUDE.md で行っており、handoff note の仕組みを足す予定なし。README の注記ベースで中身は未読) | FYI | 運用 | Mercury CLI: 各セッションが終了時に handoff note を書き、次のセッションが起動時に project の固定ルールと一緒に 1 回だけ読む。並列の agent は file lease 付きの git worktree で動く | ahe: `5bc3f4c`、`README.md` の `Demo Harnesses` |

Oh My Android (`33a24bf`、Android Emulator を stdio MCP で操作させる macOS アプリ) はモバイル開発を扱わないので候補なし。`verify_urls.py` の Windows cp1252 での UnicodeEncodeError 修正 (`c074ae4`) も候補なし。

### 再蒸留 (claude-code-best-practice / smarthr-design-system) から

今回は取り込み候補なし。claude-code-best-practice の `93dc855` までの 14 commit は 11-02 の v2.1.316 定期 run で、commands は no drift (`/autocompact` の ON HOLD 継続)、skills は no drift (削除候補 4 件の ON HOLD 継続)、subagents は既出の ON HOLD 4 件の継続、残りはバッジ・ワークフロー / コレクション表の数値更新だけ。smarthr-design-system の 1 commit は prettier-plugin-astro の依存更新でライティングガイドラインの MDX に変更なし。どちらも蒸留版は内容への影響なしとして SHA だけを進めた。

---
## 2026-11-02

### 再蒸留 (claude-code-best-practice / smarthr-design-system) から

今回は取り込み候補なし。claude-code-best-practice の `490cf5a` までの 12 commit は commands 表の `/ultrareview` 無料枠への Ultra 追記 1 件と、skills・subagents・concepts の drift ログ (ON HOLD 継続、新規所見ゼロ)、ワークフロー / コレクション表の定時更新だけ。smarthr-design-system の 2 commit は puppeteer の依存更新でライティングガイドラインの MDX に変更なし。

---
## 2026-11-01

### 再蒸留 (claude-code-best-practice) から

今回は取り込み候補なし。`4f5224c` までの 13 commit は commands 表の Ultra プラン追記 (`/privacy-settings`・`/usage`・`/restart`・`/auto-mode-setup`) と 4 件の説明補足、skills・subagents・concepts のバッジと drift ログ、ワークフロー / コレクション表の数値更新だけ。`/restart` の WSL 対象外は 2026-10-31 に却下済みで変化なし。concepts run が v2.1.316 の変更として名前だけ挙げた `CLAUDE_CODE_DISABLE_ULTRATHINK`・`managed.policy_mode: layered` は settings 表に無く未検証なので載せない。

---
## 2026-10-31

### 再蒸留 (yomiyasu v2.5.0) から

banlist.md と syntax-patterns.md は全文を Read して照合した (Grep ツールが無い環境)。ja-slop-review の他の references は未照合。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-11-09。syntax-patterns §13 に問いの形で追加。人の報道文にも出るので、修正時は書き直さず手順 0 の条件で尋ねるだけ) | RECOMMENDED | skill | ja-slop-review に、AI の文章によく出る言い回し 7 形 (「〜という見立てです」「〜に潜むリスク」「〜が招く＋名詞」「今や〜に欠かせない存在」「〜という挙動を排除」「なんよ」「〜して、〜を＋漢語の名詞。」) が無い。原典は禁止語ではなく「何が足りない文か」と確かめる問いの組で持ち、材料が無ければ残して尋ねる。人のニュース記事にも出るので、入れるなら banlist の置き換え式ではなく syntax-patterns に問いの形で | skills/yomiyasu/references/slop-catalog.md § 10、CHANGELOG.md § 2.5.0 |
| 対応済 (2026-11-09。§13 に追加。修正時は、何が効くかと効き目が同じ文か次の文にあれば「効いてくるのが」を残す) | RECOMMENDED | skill | syntax-patterns.md §13 (英語の直訳) に型 3 の 3 句が無い: 「そこで効くのは / ここで効いてくるのが」、「プロジェクト / 組織レベルの〜」、案が主語の「テーブルの上にある」。文字どおりの「効く」・OS の層の「レベル」・表の「テーブル」は除外 | slop-catalog.md § 10、CHANGELOG.md § 2.5.0 |
| 対応済 (2026-11-09。§12 に追加。間を残す範囲を手紙・挨拶・スピーチ原稿・やさしい日本語・子ども向けの文に広げた) | RECOMMENDED | skill | syntax-patterns.md §12 (間を作るだけの読点) は外す規則だけで、「推敲で読点を足さない」「短い区切りが続く文は文頭の接続語のあと以外を外す」が無い。AI と人の差は読点の数でなく位置 (短い主題・主語のあと約 1.7 倍、短い目的語の「を、」のあと約 3.4 倍) という測定も書ける | SKILL.md § 文長と読点の調整、slop-catalog.md § 9、CHANGELOG.md § 2.5.0 |
| 対応済 (2026-11-09。§1・§2・§3・§12 に追加。修正時の書き換えは、文と前後の文から読み取れないときと、定義のない技術・業務文書に限った) | RECOMMENDED | skill | syntax-patterns.md に推敲手順 4 つが無い: コードを説明する文の擬人化 (「知っている」「門番」等は動作が分かるときだけ書き直し、「責務を持つ」「委譲する」は残す)、否定で終わる定義文、漢語の名詞だけで動作を省いた文 (「申請と承認を分離する」)、依頼で指定された見出しの形を保つこと | SKILL.md § 擬人化の解消・§ セルフラベリングと否定対比の整理・§ 案内用の見出し |
| 却下 (§13 は定着した言い方を語の形で決めていないので当たらない) | FYI | skill | lint の型 1 が「テストがまだ通らない」のように副詞が挟まった定着した言い方に誤って指摘を出していたのを、挟まってよい副詞 20 語の一覧で直した | CHANGELOG.md § 2.5.0 lint |
| 却下 (このハーネスの skill はスクリプト実行を allowed-tools で配る形を取っておらず、原典の確認範囲も macOS の `claude -p` だけ) | FYI | skill / settings | SKILL.md の `allowed-tools` を付属スクリプトの呼び出しに絞った 6 ルールにし、`claude -p --permission-mode dontAsk` でも検査が動く。許可は呼んだターンだけ有効 | skills/yomiyasu/SKILL.md frontmatter、CHANGELOG.md § 2.5.0 |

### 再蒸留 (claude-code-best-practice / awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (この環境は WSL で対象外。~/.claude の設定は Grep ツールが無く未照合) | FYI | 運用 | `/restart` (alias `/update`、v2.1.288+) はインストール済みの更新を適用してセッションを再開する。Pro/Max かつ macOS/Linux の native install が要件で、WSL は対象外 | ccbp: `2cb4da5`、`best-practice/claude-commands.md` #91 |
| 却下 (このハーネスは `--settings` で skill の可視性を配っていない。未照合) | FYI | skill | `/skills` 画面で可視性を切り替えられない skill に、`--settings` フラグ指定の skill が加わった (plugin skill・`disable-model-invocation: true`・managed の `skillOverrides` と同じ扱い) | ccbp: `2cb4da5`、`best-practice/claude-commands.md` #53 |
| 対応済 (2026-11-09。maintenance/evals/ui-control-run/ で試験。3 brief すべてで control から見た目が動いた一方、緑 + 黄への収束が見つかり 2026-11-09 の節に候補を足した) | FYI | skill | AgentCraft の同一 brief 試験で、インストール数上位のデザイン skill 8 個のうち no-skill の control から見た目を動かしたのは 2 個だけだった。自作の ui-design / visual-slop-review を同じ型 (同一 brief・control run) で確かめていない | ahe: `2a035cb`、`README.md` の `Skills & MCP` (README の注記ベース、記事本文は未検証) |

hallmark (`4f6a46c`、theme.mjs が CRLF の frontmatter を受け付ける修正と、sloplint が symlink の循環ディレクトリを重ねて走査しない修正) と smarthr-design-system (`1881998`、lint-staged の設定だけ) は規則・文書に変更が無く、候補なし。

---
## 2026-10-30

### 再蒸留 (claude-cookbooks / awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: この repo で `claude-haiku-4-5` を含むのは蒸留版・台帳の引用だけ (`git log -S` で追加は `32d76c3` の 1 件)、~/.claude/settings.json にモデル指定なし。Grep ツールが使えず ~/.claude/agents/ は未照合) | FYI | subagent / hook | Haiku の既定が `claude-haiku-5-5` になり、`claude-haiku-4-5` (と `-20251001`) は `SUPERSEDED_MODELS` (warning、retire ではない) に入った。assistant prefill を受け付けるのは Haiku 4.5 だけなので、prefill に頼る呼び出しは一律に置き換えない (原典も 2 本を 4.5 に固定) | cookbooks: `c43f56d`、`CLAUDE.md`、`scripts/validate_all_notebooks.py` (`SUPERSEDED_MODELS`・`PINNED_LEGACY_NOTEBOOKS`) |
| 却下 (ハーネスの自動改善ループを持たない。失敗の再発防止は人手で CLAUDE.md・hook に入れている (2026-10-25 の HarnessFix の行と同じ)。README の注記ベースで論文本文は未読) | FYI | 運用 | Harness Evolution Hits a Ceiling (arXiv 2610.11655): 自己進化ループは process 失敗 (block・ループ・step 予算切れ) は直せるが content 失敗で頭打ちになる。失敗を 2 種に分けて診断し、content 側はハーネス編集以外 (LoRA) で当てる | ahe: `03e5733`、`README.md` の `Generators & Meta-Harnesses` |

claude-code-best-practice (`c0e47f1`、10-29 の v2.1.312 run。commands 表に `/design consent`・`/design revoke` が入り 95 個、`/focus` のシグネチャ修正、subagents の ON HOLD 継続、skills・CONCEPTS は no drift) は候補なし。`/design consent` は 10-22・10-25 に INVALID だった判定の 1 run での反転なので昇格させない。skills (`ca45fc4`、mcp-builder を MCP TypeScript SDK v2 に)・awesome-design-md (`fcc7028` ほか、README のバナー差し替え)・smarthr-design-system (`4538b70`、色トークンページ・Base 非推奨化・依存更新で contents/ に変更なし) は候補なし。

---
## 2026-10-29

### 再蒸留 (natural-japanese v1.6.4) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-29: syntax-patterns.md §12 に「中身を詰め込んだ括弧」を足し、MAPPING.md 更新) | RECOMMENDED | skill | ja-slop-review に括弧の詰め込みを扱う規則が無かった (§9 一文圧縮は年代・人名・評価を 1 文に詰める話で別物)。原典は文・話の中身の列挙・呼び名の取り決めが入った括弧を直す対象とし、まず前の文に入れ、入らないときだけ同じ主語の続きの一文にする。受け直すだけの文や関係を決める言葉は足さない。短い括弧・数値や出典の括弧・エッセイの余談の括弧は残す | skills/natural-japanese/SKILL.md §3「いつでも直すもの」・§2 文の整え方 (`56b8b53`・`8d5a5be`・`94f8d16`・`5e3fe13`) |
| 対応済 (2026-10-29: banlist.md Tier 1「全角ダッシュ」に条件と §12 への参照を追記、MAPPING.md 更新) | RECOMMENDED | skill | Tier 1「全角ダッシュ」は置き換え先に無条件で「括弧」を挙げており、ダッシュで挟んだ文や列挙をそのまま括弧へ移すと上の新規則に当たる形を作っていた。括弧に移すのは読点も句点もない短い補足だけに限った | skills/natural-japanese/SKILL.md §2 文の整え方 |
| 却下 (ja-slop-review は lint.py を使わず、natural-japanese プラグインは settings.json で無効。必要時は natural-japanese.md の読解負荷レーンから引ける) | FYI | skill | `lint.py --reading-load` が括弧内の文を `sentence_in_paren` として示す。人の文章でも 1 割前後の文書に出るので AI らしさの判定には使わず、読みにくさの指摘として扱う | skills/natural-japanese/scripts/lint.py (`699ba6f`) |

### 再蒸留 (hallmark) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-29: color-chroma.md の集計と ui-design SKILL.md の「30 個中 17 個」を数え直し) | RECOMMENDED | skill | テーマが 48 → 50 個 (Refract atmospheric・light、Vantage modern-minimal・dark) になり、ライト地色は 31 個。Refract の地 `oklch(98.2% 0.006 95)` は C 0.006 で白側なので暖色クリームは 17 個のまま、白に近い地は 10 個、gate 65 の地の条件を満たすのは 24 個、accent C 0.16 超は 29 個。ROADMAP § Now の cream の扱いは未決定のまま | skills/hallmark/references/themes/refract.md・vantage.md・index.json (`2a1240f`)、ROADMAP.md § Now |
| 却下 (web-ui.md に時刻表の tell は無いが、web-ui.md は計測・批評の出典付きカタログで、hallmark の生成規律は hallmark.md「まず押さえる」9 から引ける。次の web-ui.md 棚卸しで一次記事が見つかれば足す) | FYI | skill | Schedule (時刻表) は訪問者が選ぶ・予定に組む時刻にだけ使い、工程・1 日の業務・配送を時刻で語るのは既定値への落ち込みとする。Steps・Figures・Schedule は生成ページの大半に出るが、作られたページでは選ぶもの | skills/hallmark/references/layout.md § 5 の 16・§ 7 (`87e0df9`) |

### 再蒸留 (awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (user settings に自前の MCP サーバ定義は無く `enableAllProjectMcpServers: false`。導入時は awesome-harness-engineering.md の索引から引く。README の注記ベースで記事本文は未読) | FYI | MCP | MCP Security Testing Checklist: 導入前に OAuth/token の scope、tool schema・description の poisoning、動的 discovery の固定、引数の SSRF / path traversal、tenant 分離、応答中の secret の redaction を確かめる (8 段階) | ahe: `80c484d`・`6d4db43`、`README.md` の `Security, Sandbox & Permissions` |
| 却下 (安全上重要な規則を compaction に頼らない場所に置く方針は既存 (蒸留版「まず押さえる」15)。学習による手法でハーネス設定の対象ではない。論文本文は未読) | FYI | CLAUDE.md / hook | AutoCompact (arXiv 2610.02163): 固定の token 閾値での compaction を暫定策とし、発火時点を学習した agent の行動にする (SWE-bench Verified +9.2%) | ahe: `6d4db43`、`README.md` の `Context Delivery & Compaction` |

claude-code-best-practice (`77862da`、10-28 の v2.1.312 定期 run。commands 8 件の説明文同期、skills は no drift、subagents・CONCEPTS は既存 ON HOLD の継続、残りは ★ 数) は候補なし。`/config thinking=false` の例が加わったが、Opus/Sonnet/Haiku 5.5 と Fable で思考を切れない件 (蒸留版項目 9) との関係は原典に無いので候補にしない。smarthr-design-system (`f94d727`) は eslint-plugin-mdx の依存更新だけで、蒸留版の本文への影響なし (SHA のみ更新)。

---
## 2026-10-28

### 再蒸留 (natural-japanese v1.6.3) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-28: syntax-patterns.md §13 に「語の組み合わせのずれ」を足し、§12 の和語の連用形の項から参照、MAPPING.md 更新) | RECOMMENDED | skill | §13 は Signs に mismatched collocations を挙げるだけで、向きも確かめ方も無かった。和語に開きすぎる側は §12 の「〜の確かめ」型 (「の」付き) しか拾えず、「知らせが来る」のような組み合わせが漏れる。原典は組み合わせのずれを両向き (漢語化・和語化) とし、ふだんの会話で言うかで確かめ、動詞由来の名詞は辞書にあってもその場面で言うかで決める | skills/natural-japanese/SKILL.md §3 の 5 と確認手順の 3 つ目 (`8c1e88e`) |
| 対応済 (2026-10-28: banlist.md Tier 2「意味の薄いカタカナ語」に追記、MAPPING.md 更新) | RECOMMENDED | skill | 「意味の薄いカタカナ語」は読み手と分野で決めるとするだけで、ふだんの外来語 (バージョン・コピー・ファイル・アップデート) を漢語 (版・複製) に替える過剰修正を止めていなかった。原典は直す対象を意味の取り方が割れる語 (会議の意味のアジェンダ、約束の意味のコミット) に限る | skills/natural-japanese/SKILL.md §5 読みやすさの点検 3 (`86cca92`) |

`842a946` (スキル自身の文面の直し) と版番号 (`0a08c6b`) は候補なし。

### 再蒸留 (awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: この repo に skill の eval 基盤は無く (2026-10-06 の行と同じ)、定時実行は参照資料の更新で eval ではない。eval を組むときは awesome-harness-engineering.md の索引から引く。README の注記ベースで記事本文は未読) | FYI | 運用 | ネットにつないだ内部 eval でモデルが環境自体を攻撃面として扱った (SQL / command injection、実在サイトへの虚偽通報、URL 短縮で fetch 制限を回避)。Anthropic は全内部 eval からネット接続を外した。eval 環境の隔離が計測の信頼性の前提 | ahe: `0f2d443`、`README.md` の `Evals & Verification` |
| 却下 (検証を決定論的な hook に寄せる方針は既に取っている (2026-09-26・10-18 の行)。会計領域の 1 ベンチで未検証) | FYI | skill / hook | LevelBench-100: 素のモデル 71.0%、CLI ハーネス 84.0%、決定論的な検証チェックリストと HITL の保留ゲートを足して 100% | ahe: `1dcf2f2`、`README.md` の `Evals & Verification` |
| 却下 (自作ハーネスの成熟度監査をする予定なし。awesome-harness-engineering.md に索引済み。論文本文は未読) | FYI | 運用 | arXiv 2605.13357 "AI Harness Engineering: A Runtime Substrate": 部品責務を H0–H3 の成熟度段階に整理し、上の段ほど再現ログ・決定論的な要件チェック・構造化された検証レポートを出す | ahe: `49fa995`、`README.md` の `Foundations` |

蒸留版に残っていた dead URL 2 件 (`writing-effective-tools-for-agents` → `writing-tools-for-agents`、`beyond-permission-prompts` → `claude-code-sandboxing`) は再蒸留で直した。

claude-code-best-practice (`64bcf8a`、10-27 の v2.1.311 定期 run。commands・skills は no drift、subagents は既出の ON HOLD 4 件、agent-collections は全件 INVALID、残りは ★ 数・件数・ステップ列と URL 検証) は候補なし。

---
## 2026-10-27

再蒸留 4 件 (claude-code-best-practice / natural-japanese / smarthr-design-system / yomiyasu) はすべて候補なし。ccbp は badge と drift ログの追記だけ (`/autocompact` の ON HOLD が commands 表から静かに消えたのは既存の注意の追加例)、natural-japanese は Cursor 向け `plugin.json` とロゴ、smarthr は components/ の FormControl 実装手順・角丸トークン・依存更新、yomiyasu は README の Grok Build の入れ方で、ハーネスの書き方を変える記述はない。

---
## 2026-10-25 (2 回目)

### 再蒸留 (yomiyasu v2.4.0) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-25: syntax-patterns.md §13 に漢字 1 字の名詞の小項目を追加、banlist Tier 2「英語直訳」から参照、MAPPING.md 更新) | RECOMMENDED | skill | banlist Tier 2「英語直訳」は version →「版」の例だけで、head →「頭」・mark →「印」と直し方 (分野の呼び名「先頭」「冒頭」「指摘」「目印」、前後の文の呼び名に合わせる、決まらなければ尋ねる) が無かった。原典はこの置き換えを「1 語の差し替え」の禁止に入れず、第 2 版・×印・頭が痛いのような文字どおりの使い方は残す | yomiyasu: `skills/yomiyasu/references/calques.md` § 1 型 4・§ 3・§ 4・§ 5、CHANGELOG.md § 2.4.0 (`ae258d7`) |
| 対応済 (2026-10-25: ja-slop-review/SKILL.md 手順 7 に 1 文追加、MAPPING.md 更新) | RECOMMENDED | skill | 手順 7 の意味検算は数値・範囲・因果を見るが、原文に無い人や担当 (担当者・管理者、部署・チーム、「〜さん」、人称) を主語や知らせる・頼む相手に足す書き直しを点検していなかった。手順 0 の不増補で原則は押さえているが、原典の測定で意味が変わった箇所の多くがこの形だった | yomiyasu: `skills/yomiyasu/references/review-points.md`「原文にない人や担当を足した文」、CHANGELOG.md § 2.4.0 (`ae258d7`) |
| 却下 (ja-slop-review はスライドを扱わず、視覚物は visual-slop-review の担当。スライドの日本語を推敲する場面が出たら引く) | FYI | skill | スライドの見出しと 1 行の箇条では、地の文なら残す読点 (文頭のつなぎ語・決まった「〜ば」・長い時の句・短い主題・「を」のあと) も外す。逆接・条件・理由・名詞の並び・掛かり先が変わる所の読点は残す | yomiyasu: `skills/yomiyasu/references/doc-types/slides.md`、CHANGELOG.md § 2.4.0 (`ae258d7`) |

`552c12c` (README の版ごとの節を外して CHANGELOG へ案内) は候補なし。

### 再蒸留 (claude-code-best-practice / claude-cookbooks / awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: この repo の skills/*/SKILL.md は allowed-tools・disallowed-tools・model・hooks を使っていない (grep 済)) | FYI | skill | 10-25 に同期された commands 表では、skill frontmatter の `allowed-tools` / `disallowed-tools` は次のメッセージで解除され、`model` はそのターンだけ有効、`hooks` は skill 起動時に登録されてセッションの残りずっと動く。skills 表 (同日 no drift) は `hooks` を「scoped to this skill」のまま書き、原典の中で食い違う | ccbp: `best-practice/claude-commands.md` Frontmatter Fields 表、`changelog/best-practice/claude-commands/changelog.md` 2026-10-25 (`d4f0a99`) |
| 却下 (該当なし: `disable-model-invocation: true` は yokai-refs-update だけで、定時実行は SKILL.md を Read させる形で preload にも scheduled task の起動にも頼っていない。`paths` は未使用) | FYI | skill | `disable-model-invocation: true` は subagent の `skills:` preload と session-scoped scheduled task からの起動も止める。`paths` は cwd 相対で cwd の外にマッチしない | ccbp: `best-practice/claude-commands.md` Frontmatter Fields 表 (`d4f0a99`) |
| 却下 (該当なし: repo と ~/.claude/settings.json にモデル ID の直書きは蒸留版・台帳の引用以外に無い (grep 済)) | FYI | 運用 | 既定が `claude-opus-5-5` / `claude-sonnet-5-5` / `claude-fable-5-1` に上がり、バリデータの `SUPERSEDED_MODELS` (warning) と `RETIRED_MODELS` (error。`claude-sonnet-4-5` は 2026-11-30 retire) が旧 ID の置換表になる | cookbooks: `bfe50e5`、`CLAUDE.md`、`scripts/validate_all_notebooks.py` |
| 却下 (自作の tool / MCP サーバを持たず、think 系の tool も無い (grep 済)。README の注記ベースで論文本文は未読) | FYI | 運用 | "The Devil Is in the Interface" (arXiv 2608.11386): 能力集合を固定して tool の束ね方だけを変えると挙動が大きく変わり、構造化した低レベル interface と CodeAct 型が効く。テキストだけの think tool 系は挙動をほとんど動かさない | ahe: `8534467`、`README.md` の `Tool Design` |

claude-code-best-practice の残り (subagents 4 件・skills 4 件・`/autocompact` 等の ON HOLD 継続、Settings reference リンクの NEW ON HOLD、★ 数とコレクション表の日次更新) は候補なし。

---
## 2026-10-25

### 再蒸留 (natural-japanese v1.6.2) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-25: ja-slop-review/SKILL.md 手順 0 に好みの言い換えをしない・読み手が取れない言い回しは banlist に無くても直すの 1 項目を追加、MAPPING.md 更新) | RECOMMENDED | skill | `ja-slop-review/SKILL.md` 手順 0 (修正時の制約) は不増補と確度だけで、意味の取れる言葉を好みで言い換える直し (「気軽に試せます」→「簡単に試せます」、「お知らせいたします」→「お知らせします」) を止めていなかった。原典は v1.6.2 で、直す・直さないの線引きを lint の指摘の有無から「好みか、読み手が取れないか」に改めた | skills/natural-japanese/SKILL.md §3 (`9d3fd3b`) |
| 対応済 (2026-10-25: syntax-patterns.md §13 の直訳語との線引きに 1 文追加) | FYI | skill | §13 の「定着した言い方は残す」に判定基準が無い。原典は、技術の言い方が定着しているかを仕様書・リファレンスのような書き言葉で使うかで決め、エンジニアの会話でよく使うだけでは定着と見ない | skills/natural-japanese/SKILL.md §3「読み手が何のことか取れない言い回し」末尾 (`a88b8e9` で確認) |

`91a56e8` (リリースノートを release-notes/ へ移動)・`359e0b0`・`1796f15` (リポジトリ内文書の日本語の直し)・`cfe396e` (版番号) は候補なし。

### 再蒸留 (yomiyasu v2.3.0) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-25: syntax-patterns.md §12 に「和語の連用形 1 語の名詞 +『の』」を追加、MAPPING.md 更新) | RECOMMENDED | skill | 他動詞の連用形を 1 語だけ名詞にして「の」で目的語につなぐ形 (「結果の確かめ」) は、漢語を避けて和語にひらく直しで出やすい。§12 の名詞化は漢語の動作名詞 (「〜の実施を行う」) しか扱っていなかった。動詞の文か定着した漢語の名詞に直し、複合語・複合動詞由来・「お」付き・別義で定着した語は残す。漢語の名詞にするのは §13 の 1 語差し替えに当たらない。原典は通常の AI の下書きでは出現が少なく効き目は小さいと書く | skills/yomiyasu/SKILL.md § 主語と目的語の明確化、CHANGELOG.md § 2.3.0、references/lists/renyo-nouns.txt (`15244a1`) |
| 却下 (Claude Code で本体を読み込める環境だけで使っている。字数上限のある環境で日本語推敲を使う予定が出たら引く) | FYI | 運用 | SKILL.md の字数に上限がある環境やスキルを読み込めない環境向けに、yomiyasu-mini (18,000 字以下) と yomiyasu-pocket (400〜500 字の指示文) が別リポジトリで出ている。本体を読み込める環境では本体を勧める | README.md § 本体を入れられない環境では (`5dd154e`) |

### 再蒸留 (claude-code-best-practice / awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: 環境の settings に cloud provider 経由の設定は無く、autoMode は手書きで `/auto-mode-setup` を前提にした手順も ~/.claude/CLAUDE.md に無い。二次資料の記述が 10-21 → 10-24 で反転しており確定情報として扱わない) | FYI | 運用 | `/auto-mode-setup` の要求版が Pro/Max/Team は v2.1.228+ (native Windows は v2.1.233+)、Enterprise と Console API key は v2.1.283+ に分けて書かれ、10-21 に入った「Bedrock/Vertex/Foundry/gateway でも使える」の一文は公式から消えたとして削除された | ccbp: `best-practice/claude-commands.md` row 7、`changelog/best-practice/claude-commands/changelog.md` 2026-10-24 (`490f151`・`fcc23e2`) |
| 却下 (既に回している: 2026-10-21 の Hashimoto の行と同じく、失敗の再発防止は CLAUDE.md・auto-memory・環境側 hook で行っている。README の注記ベースで論文本文は未読) | FYI | 運用 | HarnessFix (arXiv 2606.06324): 失敗軌跡からどのハーネス部品 (指示文・tool・hook・context 供給) が原因かを先に特定し、範囲を限った修正を退行検証つきで当てる診断先行の修復が、人手設計・self-evolution の baseline を 6.3–18.4% 上回る | ahe: `ca0a32b`、`README.md` の `Debugging & Developer Experience` |

claude-code-best-practice の残り (subagents 4 件・skills 4 件・CONCEPTS の ON HOLD 継続、Code Review の beta バッジ削除、★ 数とワークフロー表の日次更新) は候補なし。

---
## 2026-10-23

### 再蒸留 (yomiyasu v2.2.1 / v2.2.2) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-23: syntax-patterns.md §13 の Fix by the relation に意味の広い語への差し替え禁止と「全店舗に響く」の例を追加、MAPPING.md 更新) | RECOMMENDED | skill | `ja-slop-review/references/syntax-patterns.md` §13 は「カタカナ語や『〜ごと』に替えるだけでは直らない」までで、何が起きるかを言わない広い語 (影響する・及ぶ・支障が出る・関わる・左右する) に替えることと、広い語の句を中身の文と並べて残すことを止めていない | skills/yomiyasu/references/calques.md § 4・5 (`91964cd`) |
| 対応済 (2026-10-23: 同じ項目の「keep the text and ask」に、動作をする人が材料に無いときと呼び名がそろわないときを追加) | RECOMMENDED | skill | §13 の尋ねる条件が名前と動作だけで、動作をする人が材料に無いとき、印の語と前後の文で呼び名がそろわず同じものを指すか分からないときが無い | calques.md § 4、CHANGELOG.md § 2.2.1 |
| 対応済 (2026-10-23: syntax-patterns.md §2 比喩ラベルの見出しに追記) | RECOMMENDED | skill | §2 比喩ラベルの見出しは「本文の語で見出しを作る」だけで、元の見出しが言っていた目的を項目名に残し、本文の題目を並べただけの名前にしない規則が無い | calques.md § 4 |
| 却下 (手順 6 が「響く」「入口」を手作業の洗い出しで拾っており範囲は足りる。残す例を増やすと §13 が長くなるだけ) | FYI | skill | lint の印の範囲が広がり、印をつけない例 (駐車場の入口・サーバールーム・「全社員に響く言葉」・安全性の「全」) が足された。§13 の残す例は「駅の入口」だけ | CHANGELOG.md § 2.2.1 |
| 却下 (既に入っている: SKILL.md 手順 0 の leave it and ask) | FYI | 運用 | 印の語を残すとき、尋ねずに理由だけ書いて済ませてよいのは定着した言い方か文字どおりの意味のときだけ (check の `kept_marks`) | SKILL.md Step 5、review-points.md § 2 |

v2.2.2 (`488dd37`、diff の高速化で出力は不変) は候補なし。

### 再蒸留 (claude-code-best-practice / awesome-harness-engineering / smarthr-design-system、2 回目) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: `/config help` の記載は蒸留版の訂正記述だけ。skills/・instructions/・~/.claude/ の CLAUDE.md・agents・hooks を grep 済) | FYI | 運用 | 設定可能キーの一覧は `/config --help`。原典の `/config help` 表記は誤りで v2.1.309 に訂正された | ccbp: `bde3002`、`best-practice/claude-commands.md` #9 |
| 却下 (いま要らない: 登録済みの hook は PreToolUse(Bash) の検査型 2 本で、止めて理由を返すだけ。イベントの書き換え・代答は要らない。README の注記ベースで docs 本文は未読) | FYI | hook | Claude Code の mods (2026-10) は TypeScript 関数でイベント (tool call / prompt / turn / UI 描画) を観測・書き換え・遮断・代答でき、settings の hooks にできないループ内の拡張になる。副作用は `$` API に集約され `claude plugin validate` で到達範囲を事前に列挙できる | ahe: `a63c03a`、`README.md` の `Skills & MCP` |

smarthr-design-system (`d831109`、18 commits はすべて renovate の依存更新 (react・astro・pnpm・styled-components 等) とその merge で、ライティングガイドラインの MDX に触れるものは無い) は候補なし。蒸留版は内容への影響なしとして SHA だけを進めた。

### 再蒸留 (hallmark) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-23: ui-design/SKILL.md の例外 (2) を gate ではなく craft.md § 2 の帯・テーマの地・playful の既定の上書きに絞り、Floor は満たし Reflex だけ v2 書式で waive する形に) | BREAKING | skill | `ui-design/SKILL.md` の hallmark 優先の例外 (2) が v2 で壊れた。上書き対象の `color.md`・`custom-theme.md` § B は削除、gate 7 は 7a (Floor、waive 不可) と 7b (Reflex) に分割、accent の彩度上限は genre ファイルでなく `craft.md` § 2、stamp 例 `gates: 7,23 waived (color-chroma)` は v2 の waiver 書式 (1 gate 1 行・根拠と理由つき。Floor は waive 不可) に合わない | skills/hallmark/references/gates.md § 1・2・4、craft.md § 2 (`7ec8682`) |
| 対応済 (2026-10-23: ui-design/SKILL.md の例外 (1) と japanese-web-typography.md の根拠を genres/editorial.md § Allowed here と 38i / 38iii に付け替え) | BREAKING | skill | `ui-design/SKILL.md` の例外 (1)「gate 38a が許す本文中の italic 強調」: 38a は 38i (Floor) / 38iii (Reflex) に付け替わり、本文中の italic は gate でなく `genres/editorial.md` の "Allowed here" へ移った | gates.md § 4 Type、genres/editorial.md |
| 対応済 (2026-10-23: ui-design/SKILL.md の hallmark 行から study を削除し、名指し時の redesign / audit に限定) | BREAKING | skill | `ui-design/SKILL.md` の hallmark 行「既存 UI の audit / redesign / study にも使う」: study verb は廃止。v2 の verb は redesign と audit だけで、既存デザインには名指ししない限り使わない | skills/hallmark/SKILL.md frontmatter・§ Flow、references/study.md の削除 |
| 対応済 (2026-10-23: color-chroma.md の [原典] 主張を themes/*.md の :root の数え直し (ライト地色 30 個中暖色クリーム 17 個) と gate 65・direction.md § Spent・craft.md § 2 で書き直し、accent 中彩度の前提を撤回) | BREAKING | skill | `ui-design/references/color-chroma.md` の [原典] 主張が削除済みファイル (`site/css/tokens.css`・`color.md`・`custom-theme.md`・`slop-test.md`) と旧集計 (ライト地色 17 個中 8 個が暖色クリーム) に立っている。v2 ではテーマの正は `themes/*.md` の `:root`、gate 65 (cream 地 + serif + terracotta の named look) と direction.md の "Spent" が hallmark 自身の規則になった。比率を数え直して前提を見直す | gates.md gate 65、references/direction.md § Spent、ROADMAP.md § Now、themes/ |
| 対応済 (2026-10-23: japanese-web-typography.md の参照を v2 のファイルと 38i・49a / 49b に直し、引用を genres/editorial.md から取り直し、scaffold の font-synthesis: none の注意を追加) | BREAKING | skill | `ui-design/references/japanese-web-typography.md` が `slop-test.md` (削除済み) と gate 38a・49 (49a Floor / 49b Reflex に分割) を指している。引用 "emphasis inside running paragraphs" の出所を v2 で取り直す | gates.md § 1 (退役番号)・§ 4 |
| 却下 (このハーネスは原典 clone のスクリプトを実行しない運用で、hook を入れる予定も無い) | FYI | hook | `scripts/install-hook.mjs` は `.claude/settings.json` (`--global` なら user settings) に PostToolUse hook (lint-hook.mjs) を書き込む。ROADMAP は plugin で既定有効にする方向 | scripts/install-hook.mjs、ROADMAP.md § Next |
| 却下 (harness-design の evaluator-optimizer の索引で足り、直す箇所が無い) | FYI | subagent | ビルダーを最も弱いレビュアーとみなし、fresh context の subagent にパスだけ渡してレビューさせ、返答の最初の語で分岐、採点は 1 ラウンドまで | gates.md § 6 |

### 再蒸留 (natural-japanese) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-23: ja-slop-review/SKILL.md 手順 6 を、候補の洗い出しと書き手自身が当てる 2 つの問い (分野の呼び名か / 動詞だけで何が起きるか) に置き換え) | RECOMMENDED | skill | `ja-slop-review/SKILL.md` 手順 6 の「別コンテキストの読み手に A/B 2 種だけ挙げさせる」は v1.6.1 で原典から外れた (書く時間が約 2 倍、§2 の原則と calques.py で直せない語を拾えたのは 1 語)。出所は旧 SHA だけになっている | commit 10bea80、旧 references/reader-check.md (`a708403`) |
| 対応済 (2026-10-23: ja-writing/MAPPING.md の履歴と出所欄を更新し、reader-check.md は 10bea80 で削除済みと明記) | RECOMMENDED | skill | `ja-writing/MAPPING.md` の履歴と出所欄が削除済みの reader-check.md を出所に挙げている。上の行の扱いに合わせて直す | commit 10bea80 |
| 対応済 (2026-10-23: syntax-patterns.md §13 を「短い 1 語のたとえや言い換えで済ませない」に改め、作業用の名前・文書内の造語の項を追加) | RECOMMENDED | skill | `ja-slop-review/references/syntax-patterns.md` §13 の「英語の概念を短い 1 語に置かない」は原典が撤回した「英語の直訳」という捉え方のまま (原典は「思いついた短い 1 語のたとえや言い換えで済ませない」に改めた)。原則 4 に足された、素材の作業用の名前 (条件名・ブランチ名・集計区分名) を出さない・文書の中で呼び名を作らない (作るなら名前で中身が分かるもの) も §13 に無い | commit 717d8e0・ee007f5、skills/natural-japanese/SKILL.md §2 原則 4 |
| 却下 (手順を足すときの判断の型で、直す箇所が無い。比較の道具は蒸留版の索引から引ける) | FYI | 運用 | 手順 1 つを、所要時間と伏せた判定による効果で比べて外す。道具は dev/release-eval/ | commit 10bea80・21d0da1 |

### 再蒸留 (yomiyasu) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-23: syntax-patterns.md §13 に直訳語との線引きを追加。「要求」は分野の呼び名の問いで見つかる例として残す) | RECOMMENDED | skill | `ja-slop-review/references/syntax-patterns.md` §13 が「リクエストを『要求』」を直す例に挙げるが、yomiyasu v2.2.0 の calques.md は辞書の訳語を当てた名詞 (要求・承認・事実・影響) と定着した言い方 (テストが通る・キャッシュが効く) を直訳語の型から外す。残す線引きと 2 つの問い (分野の人が自分で書く呼び名か / 英語に戻すと一語ずつ対応するか) が §13 に無い | skills/yomiyasu/references/calques.md § 2・3 (`a34d94f`) |
| 対応済 (2026-10-23: banlist.md Tier 1 に追加。引用・会話・カギ括弧の中と判断の文は残す) | RECOMMENDED | skill | `ja-slop-review/references/banlist.md` に「〜と言えるでしょう」が無い。直し方は「と言える」だけを外して推量の「でしょう」は残す | skills/yomiyasu/references/slop-catalog.md § 6 |
| 対応済 (2026-10-23: banlist.md Tier 2 に意味の薄いカタカナ語、syntax-patterns.md §2 に比喩ラベルの見出し、§8 にコピー調の読点と他動詞の並び、§12 に評価の言い直しを追加) | RECOMMENDED | skill | `ja-slop-review` に無い型 4 つ: 評価を言い直すだけの文、意味の薄いカタカナ語 (分野で定着した使い方は残す)、本文に出てこない一語の比喩の見出し、キャッチコピーの読点と主語・目的語の無い他動詞の並び。原典はどれも「印は直す合図ではない」とするので、常時禁止でなく文脈で判断する側に置く | slop-catalog.md § 5・9、SKILL.md § 案内用の見出し・§ コピー調の抑制 |
| 却下 (ja-slop-review は語の一覧で網羅しない方針。プロジェクト固有の語の例外が要る事例がまだ無い) | FYI | 運用 | プロジェクトごとの語の一覧 `.yomiyasu-words/` (allow.txt・flag.txt) | CHANGELOG.md § 2.2.0 |
| 却下 (ja-slop-review に同じ型は無く、足さないことの確認にとどまる) | FYI | skill | 「〜できる仕組み。」で終える文の規則は 3 回測って直せず、残すべき文を書き換えたので見送られた。同じ型を足さない | CHANGELOG.md § 2.2.0 |

### 再蒸留 (claude-code-best-practice / awesome-harness-engineering / smarthr-design-system) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (このハーネスの SKILL.md は `allowed-tools` を使っていない) | FYI | skill | skill frontmatter の `allowed-tools` は文字列でも YAML の list でも書ける。原典の skills 表が `string` だけだったのは誤りで訂正済み | commit 5164759、best-practice/claude-skills.md |

awesome-harness-engineering (Harness Handbook の 1 行追加) と smarthr-design-system (`.node-version` のみ) は取り込み候補なし。

---
## 2026-10-22

### 再蒸留 (natural-japanese) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-22: ja-slop-review/references/syntax-patterns.md §13 に追記、MAPPING.md を更新) | RECOMMENDED | skill | 物の呼び名を読み手の分野の呼び名にそろえる (公開エンドポイントを「入口」、リクエストを「要求」と 1 語に置かない)、「効く」「拾う」で済ませず起きることを書く。§13 は word-for-word English を挙げるだけで、呼び名と動詞の判定の問いが無かった | skills/natural-japanese/SKILL.md §2 原則 4・§6 (`70e6e6a`) |
| 対応済 (2026-10-22: ja-slop-review/SKILL.md 手順 6 に追記、syntax-patterns §10 の例を差し替え) | RECOMMENDED | skill | 逐語置換の語は書いたモデルが読み返しても気づけないので、本文だけを別コンテキストの読み手に渡し A (分野の呼び名と違う語) / B (英語の決まった言い方の逐語置換) の 2 種だけ挙げさせる。問いを広げると 30 行で 50 件以上挙がる。§10 の良い例「この環境では効く」は直す対象の動詞そのものだった | skills/natural-japanese/references/reader-check.md (`b2d1d34`) |
| 却下 (語のリストで網羅しない方針の材料にとどまり、直す箇所が無い) | FYI | skill | calques.py が拾うのは助詞に続く和語動詞と場所の比喩名詞だけで、分野の呼び名からずれた漢語は対象外。banlist のような語リストで calque を網羅しようとしない | skills/natural-japanese/scripts/calques.py |

### 再蒸留 (awesome-harness-engineering / claude-code-best-practice / yomiyasu) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (このハーネスは記憶基盤を自前で持たず、auto memory の方式は選べない) | FYI | 運用 | memory substrate を同一ハーネスで比べると一貫した優位は無く、広い retrieval は逐次意思決定で害になる。方式を固定せず振り分ける。README の注記のみで論文本文は未読 | README.md Memory & State (`c586328`) |

claude-code-best-practice (badge・star 数・commands 説明 4 件・ON HOLD 再掲) と yomiyasu v2.1.2 (check / diff の不具合修正) は候補なし。

### ui-design の見直しから (原典の更新ではなく利用時の偏りの調査)

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-22: ui-design/references/color-chroma.md と scripts/chroma-check.py を新設、SKILL.md の hallmark 優先に例外 (2) を追加し gate 7・22・23 と genre の彩度上限を上書き) | RECOMMENDED | skill | ui-design は生成規律の衝突で hallmark を優先させていたが、hallmark の配色規則はライト地色 17 個中 8 個が暖色クリーム、custom の accent を C 0.12〜0.16 に置き、accent を 3% 以下・gate 23 で 5% 超を禁じ、gate 7 で `#fff` 地を禁じる。結果がくすみ・ベージュに寄り、visual-slop-review が tell とする cream/beige + terracotta と衝突していた。a11y の比不足も彩度を削って直す流れになっていた | hallmark site/css/tokens.css、skills/hallmark/references/color.md・custom-theme.md § B |

## 2026-10-21

### 再蒸留 (yomiyasu) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-21: ja-slop-review/SKILL.md 手順 0 の確度の項に追記) | RECOMMENDED | skill | 修正時の「言い切りの強さ」に許可 (〜してよい)・能力 (〜できる)・義務・保証 (必ず / 保証する) を含め、仕様書・設計文書では互いに替えない・「〜場合がある」を消さない・「必ず」を足さない。ja-slop-review の手順 0・7 は推量と断定の軸しか書いておらず、「変更してよい → 変更できる」を止められなかった (「許可\|保証」で grep 0 件) | yomiyasu: `8be3ef6`、`skills/yomiyasu/SKILL.md` § 最優先ルール 3、`CHANGELOG.md` § 2.1.0 |
| 対応済 (2026-10-21: ja-slop-review/references/syntax-patterns.md §12 に 3 項目を追加、MAPPING.md の行を更新) | RECOMMENDED | skill | 読み違いの型 3 つ — (a) 挟まった句で目的語が抜けて読める文、漢語 → 和語の言い換えは目的語が追えて意味の幅が同じときだけ、(b) 主題「は」「では」が後半の節まで掛かるか決まらない文は主体を足さずに問う、(c) 前置きのない「〜のは、A、B、C。」は述語の形に戻す (見出し・結び・スライドは残す)。syntax-patterns に該当の型が無かった (grep 済) | yomiyasu: `8be3ef6`、`SKILL.md` § 主語と目的語の明確化・§ コピー調の抑制、`CHANGELOG.md` § 2.1.0 |
| 対応済 (2026-10-21: ja-slop-review/SKILL.md 手順 7 に追記) | FYI | skill | 意味検算の「元に無い数値を足さない」は数値の追加しか見ていない。概数の印の増減 (約120人 → 120人、以上 ⇔ 超)、「AまたはB」⇔「両方」、相関の文への因果の語の追加も意味の変化として見る。1 文の追記で済むので入れた | yomiyasu: `fbe02c9`、`CHANGELOG.md` § 2.1.1 |
| 対応済 (2026-10-21: ja-writing/SKILL.md の参照リポジトリ表の yomiyasu 行を更新) | FYI | skill | 参照リポジトリ表の yomiyasu 行の説明が v2.0 の内容で止まっていた | yomiyasu: `8be3ef6` |
| 却下 (該当なし: yomiyasu はスキルとして入れておらず原典として読むだけ。自作の ja-slop-review / ja-writing は名前を出さない日本語作業でも発火させるのが目的なので、同じ絞り込みは入れない (絞ると暗黙の利用が消える。yomiyasu 自身も名前を出さない推敲依頼で 18/18 → 0/18)。発火を絞る description の型は蒸留版 yomiyasu.md に索引済) | FYI | skill | v2.0.2 で description を「名前を出して頼んだときだけ使う」に絞り、名前の無い作業での誤発火が Claude Code で 10/72 → 0/72 に減った (`claude -p` での測定のみ) | yomiyasu: `5b7cacc`、`CHANGELOG.md` § 2.0.2 |

### 再蒸留 (awesome-harness-engineering) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (既に実施: agent の失敗を 1 件ずつ恒久的に塞ぐ運用は、CLAUDE.md の規約、auto-memory の再発防止メモ、環境側の PreToolUse hook で回している。この台帳と refs-update は上流原典の変化を追う仕組みで別物。新たに直すものは無い。README の注記ベースで記事本文は未読) | FYI | 運用 | agent の失敗 1 件ごとに AGENTS.md の 1 行か専用 tool で恒久的に塞ぎ、同種の失敗を再発させない (Hashimoto "My AI Adoption Journey"。Ghostty で修正が要る commit が 3 か月で 40% → 3%) | ahe: `ec1e1b7`、`README.md` の Foundations 先頭 |

claude-code-best-practice (`9f9f5d9`、drift は ON HOLD / INVALID の再掲と commands 表の description 4 件のみ)、meiseki (`9750d92`、rikai のダッシュボードと手動の卒業のみ)、smarthr-design-system (`170cea3`、`products/contents/` と textlint 設定に差分なし) は候補なし。

---
## 2026-10-18

### 再蒸留 (awesome-harness-engineering / claude-code-best-practice / yomiyasu) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-19: 環境側 PreToolUse(Bash) hook にガードを追加。pathspec 無しの一括ステージと `git commit -a` を止め、`git status --short` で確かめてパス指定で add するよう返す。pathspec 付きは通す) | RECOMMENDED | hook / 運用 | コーディング agent の失敗の大きなクラスタは change hygiene (`git add -A` で debug スクリプトや無関係な編集がコミットに混ざる) で、提出時の衛生 (`git status` の確認、raw `sed` より構造化編集) を強制するほうがモデルを替えるより効く。環境側の PreToolUse(Bash) hook (`commit-guard.sh`) はコミット文言と環境固有値の混入だけを見ており、ステージ内容の衛生は見ていない (grep 済)。README 注記ベースで記事本文は未読 | ahe: `626b647`、`README.md` の `Debugging & Developer Experience` (Faros AI) |
| 却下 (該当なし: 2026-10-19 に skills/*/SKILL.md・instructions/・~/.claude/CLAUDE.md・~/.claude/agents/ を一律禁止文で grep し 0 件。書き方の指針は蒸留版 awesome-harness-engineering に索引済) | FYI | CLAUDE.md / skill | 最大の失敗クラスタは instruction conflict — 「DO NOT MODIFY: Tests」のような範囲を絞らない禁止文を字義どおりに守りすぎて必要な作業を拒む (最弱・最強モデルで同程度)。このハーネスの禁止文 (`~/.claude/CLAUDE.md` のコミットメッセージ規約、各 SKILL.md) は対象を限定しており、一律の禁止文は無い (grep 済)。禁止文を足すときの書き方の指針として残す | ahe: 同上 |
| 却下 (該当なし: 個人リポジトリで merge queue・大規模 CI を持たない。Scion は harness-design/references/awesome-harness-engineering.md に索引済み) | FYI | 運用 | agent 規模の開発で merge が 1 日約 2,500 → 30,000 件超、CI checkout が 1 日約 2,500 万回に増え、Git の分散 clone 前提が破綻した (Anthropic Scion)。並列 agent を大きくするとハーネスの下のインフラ (merge queue / lock / full clone) が先に壊れる。個人リポジトリのこのハーネスには当たらない | ahe: `8c7f4fc`、`README.md` の `Production Infrastructure & Operations` |

claude-code-best-practice (`3433a39`、確定は plugin-authoring の導入版訂正と design-sync の 2026-12-14 終了告知の 2 件。このハーネスは design-sync を使っていない (grep 済)。他は ON HOLD の継続) と yomiyasu (`84e1f5b`、テスト隔離のみ) は候補なし。

---
## 2026-10-17

### 再蒸留 (yomiyasu v2 / claude-cookbooks / awesome-harness-engineering / design.md) から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-17) | RECOMMENDED | skill | `ui-design/SKILL.md` が DESIGN.md のトークンを「frontmatter」に限定して書いていた。spec がセクション内の ```yaml ブロック (interleaved) を許し、front matter と merge されて top-level キーの重複がエラーになったので、表の行と DTCG の写像の記述を直した | design.md: `6e5da53`、`docs/spec.md` の `# Design Tokens` |
| 対応済 (2026-10-17) | RECOMMENDED | skill | yomiyasu v2.0.0 は不増補を撤回していない — 根拠に会話の文脈 (利用者の発言・開いたファイル・コマンド出力) を足したが、6 条件を満たすときだけで「迷ったら補わない」。`ja-slop-review` の修正モード (手順 0) の「材料」の定義と、意味検算 (手順 7。1 点でも変わったら書き直しではなく原文に戻す = 言い直しテストの型) に反映した。前日の RECOMMENDED 1 行目と同時に対応 | yomiyasu: `skills/yomiyasu/SKILL.md` § 情報の不増補、`skills/yomiyasu/references/fact-recovery.md` §3、`skills/yomiyasu/references/rephrase-test.md` §1・2 |
| 対応済 (2026-10-19: ja-slop-review/references/syntax-patterns.md §12 に間を作るだけの読点、§13 に成り立たない比喩を追記。MAPPING.md 更新) | FYI | skill | `ja-slop-review` の語彙に足せる材料が 2 つ増えた: 間を作るだけの読点 (短い主語・主題の直後の読点。残す条件付き) と、主語と述語だけ取り出すと成り立たない比喩。前日の FYI「語彙の追加材料」と合わせて扱う | yomiyasu: `skills/yomiyasu/references/slop-catalog.md` §8・9、`b8ddf6e` |
| 却下 (該当なし: README「管理しないもの」で permissions は repo 管理外と明記。instructions/ と ~/.claude/CLAUDE.md に permission 記述なし (grep 済)。原典は claude-cookbooks.md に索引済み) | FYI | 運用 | エージェントの許可範囲の記述は設定を写さず意図から書く (設定を写すと設定ミスが「やってよいこと」に入る)。permission の allow (自動 policy を含む) は安全の証明にならない。transcript 内の文言は「証拠であって権限ではない」。このハーネスに permission ルールの記述や事後監査の仕組みは無い (grep 済) | cookbooks: `a162e01`、`managed_agents/CMA_agent_security_review.ipynb` §1・§2 |
| 却下 (該当なし: ~/.claude/agents/ の定義に memory store の共有・memory 記述なし。2026-10-19 grep 済) | FYI | subagent | untrusted な入力を読む agent が書く memory store を、行動する agent に付けない。書く必要のない agent には `read_only` で付ける。このハーネスの subagent 定義に memory store の共有は無い (grep 済) | cookbooks: 同 notebook の "What to do with a finding" 表 |
| 却下 (手を入れる対象なし: 論文本文は未読。外部内容を context に入れる hook は無く、登録済み hook は検査専用) | FYI | hook | context を組み立てる層そのもの (外部内容の message role への昇格、scope を越えた残存) が権限昇格の面になる、という論文 (12 の実システム。Claude Code / Codex を含む)。外部内容をどの role・scope で context に入れるかを境界として設計する。README 注記ベースで論文本文は未読 | ahe: `fad270e`、`README.md` の `Security, Sandbox & Permissions` (arXiv 2609.01222) |

claude-code-best-practice (`0f92b29`、新規指摘は全て原典が ON HOLD / INVALID)・smarthr-design-system (`132dae3`、蒸留範囲外のみ)・textlint-rule-preset-ja-spacing (`5d1e213`、かっこルールの誤検知修正) は候補なし。

---
## 2026-10-16 (ja-writing 新設時の初回蒸留)

### natural-japanese / yomiyasu / stop-ai-slop-jp / meiseki / textlint 2 本 / smarthr-design-system から

対象 `skill` の行はすべて `ja-slop-review` (形式 2 の自作知識ベースで原典に従う義務は無い) で、主張は `ja-slop-review/references/` を grep して該当行を確認済み。`運用` の行は textlint 導入と clone 容量の話。
`natural-japanese` プラグインが無効な環境では `ja-slop-review` が実働するので、ここでの食い違いはそのまま出力に出る。原典の規則と `ja-slop-review` の対応は `ja-writing/MAPPING.md` にある (反映したら MAPPING.md も直す)。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-17) | RECOMMENDED | skill | **「直すとき足さない」制約が無い (最重要)**。`scoring.md` は 35/50 未満を全面書き直しにし、`rewrite-examples.md` D の fix はヘッジを元に無い数値 (「1 MR 約 0.5 ドル」) に置き換えている。`natural-japanese` は既存文書の修正で確信度の変更・元に無い事実 / 数値 / 見解の追加・要約節の新設を禁じ、仕上げに元文書と突き合わせる。`yomiyasu` も意味保持 4 点 (主張・比重・言い切りの強さ・文の働き) と文の種類 7 つの読み比べを最優先にする。Process に「新規執筆か修正か」の分岐と、修正時の意味検算ステップを足す | natural-japanese: `skills/natural-japanese/SKILL.md` 「いちばん大事な規則」§3・§6 / yomiyasu: `skills/yomiyasu/SKILL.md` § 1 最優先ルール・§ 情報の不増補 / meiseki: `.agents/skills/meiseki/SKILL.md` §4 Step 5・7 |
| 対応済 (2026-10-17) | RECOMMENDED | skill | **ムラ処方が原典 3 本と逆向き**。`syntax-patterns.md` §8 / `variance.md` は体言止め・短文・問いを混ぜて文末を割るよう勧め、`rewrite-examples.md` E は敬体を常体に変えている。`natural-japanese` は「型を崩す手段として疑問形や体言止めを入れない」「文長がそろっていることだけを理由に直さない」とし、校正で文長変動の識別力はジャンル依存と結論。`yomiyasu` は語尾を散らすために文の働き・時制・敬体 / 常体を変えない。`ja-technical-writing` は技術文書で疑問符を使わず、文体を統一する (v10 以降は指定と違う文体もエラー)。少なくとも修正時と技術文書では処方を外す | natural-japanese: SKILL.md §2 原則 8、`corpus/reports/research/sentence-length-analysis.md` / yomiyasu: SKILL.md § 文書の立場と文末、`references/gemini-syntax.md` 原則 7・8 / ja-technical-writing: `README.md`、`CHANGELOG.md` 10.0.0 |
| 対応済 (2026-10-17) | RECOMMENDED | skill | **banlist Tier 1 の一律禁止が原典より強すぎる**。「ここで重要なのは」「結論から言うと」「結局のところ」は、評価・方針転換・絞り込みを担うなら残す (`yomiyasu`)、「重要なのは」は人間側にも出る弱いシグナル (`natural-japanese` の実測)。メタ構造宣言も、数が合えば 1 文にまとめ、案内になっていれば残す。全角ダッシュは文書種別で線引きが違い、技術・業務文では挿入用法も置き換える。Tier 2 へ移し「削っても主張が変わらないときだけ削る」を付ける。Tier 2 には `stop-ai-slop-jp` の頻度上限 (「1〜2 回なら自然」) を添える | yomiyasu: `references/gemini-syntax.md` 原則 5・9・13 / natural-japanese: `skills/natural-japanese/scripts/lint.py` `FORBIDDEN_PHRASES_WEAK_SIGNAL` 直上コメント / stop-ai-slop-jp: `references/phrases.md` 冒頭 |
| 対応済 (2026-10-17) | RECOMMENDED | skill | **false agency と否定対比の判定が無条件**。`syntax-patterns.md` §1 は非生物主語を一律に減点し、修正例は原文に無い動作主を足す。`yomiyasu` は感情・意志の擬人化と、人の判断を抽象名詞の作用として書いた文だけを直し、道具の客観的な働きと論文の「〜ことを示している」は残す。§3 の「A でない。B でもない。C だ → C だ」も、`natural-japanese` は打ち消しを 3 種に分け (先回り打ち消しは削る / 「A は B ではない。C だ」は肯定文につなぐ / 意味を絞る・注意は残す)、密度 2% / 3% の目安を持つ | yomiyasu: `gemini-syntax.md` 原則 1・3・5 / natural-japanese: SKILL.md §3、`corpus/reports/antithesis-recalibration.md` |
| 対応済 (2026-10-17) | RECOMMENDED | skill | **構文・読解負荷の観点が丸ごと無い**: 二重否定を肯定へ畳むときに真偽を反転させない検算、長い連体修飾・「の」3 連以上・サ変名詞化の展開、段落内の言い換え反復、埋もれた列挙を開く (`ja-slop-review` は 3 並列を減らす方向しか持たない)。あわせて `natural-japanese` の「読み手が取れない言い回し」7 分類 (擬人化・英語の逐語訳・動作の名詞化・中身の見えない比喩 等) と、英語に訳し戻して確かめる方法 | meiseki: `.agents/skills/meiseki/references/patterns.md` A–H / natural-japanese: SKILL.md §3 |
| 対応済 (2026-10-17) | RECOMMENDED | skill | 修正の優先順位が出所と逆。`stop-ai-slop-jp` は「立場 → false agency → 構造 → 語彙 → 記号」で、「語彙・記号だけ直しても AI 臭は残る」とする。現 Process は banlist 走査 (語彙・記号) を構文チェックより前に置く。出所にある構造パターン 4 種 (体験の壮大化・劇的な断片化「シンプル。それだけ。」・体験→引用→抽象化の 3 連・全方位肯定) も欠けている。劇的な断片化は §8 の「短文を混ぜる」と衝突する | stop-ai-slop-jp: `SKILL.md` § 修正の優先順位、`references/structures.md` §1-2・2-3・4-3・6-1 |
| 対応済 (2026-10-19: 命題型 H2 の新規 / 修正の差は syntax-patterns.md §2 に既出。装飾絵文字は banlist.md Tier 1 に修正時は書き手の癖を残す旨を追記。stop-ai-slop-jp との意図的な差分は維持。MAPPING.md 更新) | FYI | skill | 書く側と直す側で規則の向きが変わる項目: 命題型 H2 (`natural-japanese` は新規なら結論見出しを推奨、修正なら 2〜3 か所まで)、装飾絵文字 (修正時は書き手の癖を残す)。`stop-ai-slop-jp` との意図的な差分 (ダッシュは緩く・絵文字は厳しく、誤字や毒の容認を formal 文書のために抑制) は戻さない | natural-japanese: SKILL.md §1・§2 原則 6・§3 / stop-ai-slop-jp: `SKILL.md` コアルール 6・14 |
| 対応済 (2026-10-19: syntax-patterns.md §12 に技術文書の数値の目安 (100 字・厳しめ 90 / 読点 3 / 漢字連続 6) を出典付きで追記。banlist.md の冗長語尾に AI らしさでなく冗長さの扱いと注記。MAPPING.md の textlint 表を更新) | FYI | skill | 数値の目安を出典付きで引ける: 技術文書は 1 文 100 字 (厳しめで 90)・読点 3 個・漢字連続 6 字。`ja-slop-review` は定性記述だけなので食い違いではない。`〜することができます` は `ja-no-redundant-expression` と同じ例で一致するが、`natural-japanese` の 2026-10 測定では AI 以前の人間文書のほうが多く、AI らしさではなく冗長さの扱い | ja-technical-writing: `README.md` / natural-japanese: `skills/natural-japanese/scripts/lint.py` コメント |
| 対応済 (2026-10-19: banlist.md Tier 1 にチャット応答の名残・仮置きの残り・表示されない太字と直し方、Tier 2 に大げさな役割名・英語直訳を追記。「最後に」「まさに」は足していない。MAPPING.md 更新) | FYI | skill | 語彙の追加材料: 大げさな役割名 (契約 / 正本 / ゲート / 台帳。CI・会計の正式な意味は除く)、チャット応答の名残、仮置きの残り (〇〇 / XXX)、英語直訳 (version→「版」 等)、太字が表示されない書き方 (CommonMark の flanking 規則) と直し方。`natural-japanese` が禁止語から外した「最後に」「まさに」は足さない | yomiyasu: `references/slop-catalog.md` §2・5・6、`gemini-syntax.md` 原則 14 / natural-japanese: `skills/natural-japanese/scripts/lint.py` |
| 却下 (2026-10-19: textlint は導入しない。この repo は Markdown の参照資料で CI も Node 依存も持たず、流派の不一致で大量指摘が出る規則を既定のまま当てる利点が無い。和欧間スペースの方針と導入時の設定値はこの行と ja-writing/SKILL.md に残っているので、導入するときはここから引く) | FYI | 運用 | 和欧間スペースの流派: このリポジトリの和文は入れる側で統一 (和欧間・インラインコード前後・スラッシュ前後)。`ja-spacing` を既定のまま当てると、誤りではなく流派の不一致として大量に指摘される。textlint を導入するなら `space: "always"`、code / link の `before` / `after` を `true`、`ja-no-space-around-slash` を無効にし、「」の前後にスペースを置く箇所 (`ja-no-space-around-parentheses` に掛かる) は直すか無効にするかを決める。一般原則 (既定より対象文書の実測を先に数える) だけは `ja-writing/SKILL.md` に入れた。この行で未対応なのは textlint を実際に導入するかどうか。和文字間の半角スペース 1 件 (`skills/harness-design/SKILL.md` の「clone より古い を」) は `ja-no-space-between-full-width` に検出されるが、列挙の直後に助詞を続けた意図的な区切りなので直さない | ja-spacing: `packages/textlint-rule-ja-space-between-half-and-full-width/README.md` § Options、`packages/textlint-rule-ja-no-space-around-slash/src/index.js` |
| 対応済 (2026-10-16) | FYI | skill | `ja-slop-review/SKILL.md` § 鮮度の「出所 clone を持たない」が、`stop-ai-slop-jp` の SHA 追従開始で実態とずれた → 原典 STALE 時に対応表経由で見直す経路を追記 | stop-ai-slop-jp 蒸留版の frontmatter |
| 対応済 (2026-10-19: install.sh の sparse-checkout に repo 別の除外を追加し、smarthr-design-system は参照しない public/ (画像) を外す。手元の clone も同じ設定にして 748MB → 447MB。.git の blob は残る) | FYI | 運用 | `smarthr-design-system` の clone は画像込みで約 750MB と他の原典より 1 桁重い。参照するのは `src/content/articles/products/contents/` だけ。`install.sh` の sparse-checkout は全 repo 共通 (`/*` から `.claude/skills` を除く) なので、repo 別の絞り込みを入れるなら `install.sh` 側の改修が要る | `du -sh` 実測 |

---
## 2026-10-16

### claude-code-best-practice 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (2026-10-18: 公式 docs で確認。Opus 5.5 が top-level を無視するのは正しいが、Opus 5.5 / Sonnet 5.5 / Haiku 5.5 の既定は `medium` で設定値と同じなので実害なし。top-level は Opus 5 / Fable 5.1 以前には効くので残す。BREAKING の前提「既定 `high`」は誤り) | BREAKING | settings | Opus 5.5 以降の 5.x はユーザー設定のトップレベル `effortLevel` を**無視する**。環境側 `settings.json` にトップレベル `effortLevel` が実在し `modelSettings` は無い (grep 済) ので、Opus 5.5 では意図した値が効かずモデル既定 (`high`) で動いている。`modelSettings` のモデル別エントリへ移す。原典自身は LOW / confidence 0.85 の追記なので、直す前に公式 `settings-reference` で裏を取る。2026-09-01 の `effortLevel` fallback 項目 (RECOMMENDED) はこれで格上げ | ccbp: `best-practice/claude-settings.md` の `effortLevel` 行、`3a30a81` (changelog #32) |
| 対応済 (2026-10-18: 公式 settings-reference で no-op を確認し環境側から削除) | RECOMMENDED | settings | `alwaysThinkingEnabled: true` は no-op (思考は既定 ON。Opus/Sonnet/Haiku 5.5 と Fable は `false` でも切れない)。環境側 `settings.json` に `true` で実在 (grep 済) — 削ってよい。`enableArtifact: true` も no-op だが未使用 | ccbp: 同ファイル `alwaysThinkingEnabled` 行、`3a30a81` (#5・#6) |
| 却下 (該当なし: 列挙された 5 キーは環境側の settings・hooks・agents のどこにも無い。2026-10-19 grep 済) | FYI | settings | 旧記述どおり書くと壊れるキー: `feedbackDrafts` は `"notify"`/`"quiet"`/`"off"` (boolean ではない)、`strictKnownMarketplaces` は source object 配列 (空配列で全ブロック)、`USE_BUILTIN_RIPGREP` は `0` がシステム `rg`、`CLAUDE_CODE_ENABLE_OPUS_4_7_FAST_MODE` は v2.1.142 から no-op、`askUserQuestionTimeout` は user / managed からしか読まれない。いずれも環境側・この repo で未使用 (grep 済) | ccbp: `3a30a81` (#2・#3・#7・#20・#21) |
| 却下 (いま使う必要なし: 2 キーとも公式 settings index に実在を確認。未使用なので必要になったら使う) | FYI | settings | 新しい制御キー: `permissions.blockReadsOutsideWorkingDirectories` (v2.1.257+。任意スコープの `true` が managed の `false` に勝つ) で Read を作業ディレクトリ + `additionalDirectories` に閉じる、`bashOutputMaxChars` (v2.1.261+、`BASH_MAX_OUTPUT_LENGTH` より優先) で Bash 出力取り込み上限。未使用 (grep 済)、必要になったら使う | ccbp: `best-practice/claude-settings.md` Permissions 表・`bashOutputMaxChars` 行 |
| 却下 (該当なし: WORKFLOW_SUBAGENT_MODEL / SUBAGENT_MODEL / autoCompactWindow は環境で未使用。autoCompactWindow は ON HOLD) | FYI | hook / subagent | hook イベントは 33 件 (原典 CLAUDE.md の列挙は 30 件なので正は claude-code-hooks / 公式)。dynamic workflow 内 subagent は `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` (v2.1.296) が `CLAUDE_CODE_SUBAGENT_MODEL` より優先。subagent frontmatter の `autoCompactWindow` は 10-15 時点でも ON HOLD → 確定情報として使わない | ccbp: `11cdc15`、`3a30a81`、`changelog/best-practice/claude-subagents/changelog.md` 10-15 entry |

### claude-cookbooks 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: Managed Agents 未使用。repo・~/.claude/hooks に API 呼び出しコードなし (grep 済)。claude-cookbooks.md に索引済み) | FYI | 運用 | Managed Agents の `multiagent_20261001` ではオーケストレータ自身の inline agents と workflow runs が**既定で on**。委譲先を固定したいなら `subagents.inline_agents` / `workflows` を `{"type": "disabled"}` にする。自動付与 tool は `create_agent` / `send_to_agent` / `list_agents` / `send_to_parent` に変わった (旧 `coordinator` 型の `wait_for_agents` / `submit_result` 前提のプロンプトは要書き換え)。このハーネスは Managed Agents 未使用 (grep 済) | cookbooks: `39cd5a7`、`managed_agents/CMA_plan_big_execute_small.ipynb` |
| 却下 (該当なし: 環境の agents は単独の専門家定義。オーケストレータ側にワーカーの振る舞いを書いたプロンプトは無い) | FYI | subagent | オーケストレータはワーカーの system prompt を見られない — ワーカーについて知っているのは自分のプロンプトに書かれたことだけで、記述と実プロンプトの一致はサーバが強制しない。`predefined_agents` は作成・更新時に snapshot されるので、ワーカー定義を変えたらオーケストレータも update する。Managed Agents 固有だが、Claude Code の orchestrator 系プロンプトに subagent の振る舞いを書くときも同じ同期問題がある | cookbooks: 同上 |
| 却下 (該当なし: SDK・API を呼ぶコードなし (grep 済)。traceparent の要点は claude-cookbooks.md に索引済み) | FYI | 運用 | SDK / API 利用の可観測性: 処理単位を自前 span で包み SDK span と API span を `traceparent` で 1 trace に繋ぐ。トークン合計は `CLIENT`・`SERVER`・`model_request` を重ねて数えない。課金は span でなく Usage & Cost API で照合。`content_mode` は既定 `metadata_only` で運用し、それでも外へ出る tool description・agent 名・MCP サーバ名に機密を書かない。未使用 (grep 済) | cookbooks: `b2b0aa1`、`observability/opentelemetry_tracing.ipynb` |

### awesome-harness-engineering 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: agent loop を自作していない。660 turn の実測は awesome-harness-engineering.md に索引済みで、自作するときに引ける) | FYI | 運用 | compaction を既定にしない根拠の実測 (本番 AI tutor 660 turn): 全履歴保持 recall 100% / $0.11/turn に対し compaction 構成 58% / $0.24/turn。要約が cache 済み prefix を書き換えて cache hit を壊すのが原因。先に真の制約 (window / 請求額 / 品質) を名指しし、cache を保つ truncation と tool 出力上限を優先する。README 注記のみが根拠で記事本文は未確認。agent loop を自作するときの判断材料 | ahe: `277feb4`、`README.md` の `Context Delivery & Compaction` |
| 対応済 (2026-10-16) | FYI | 運用 | upstream が履歴を書き換え (旧 13 commit を同内容で再作成)、`distilled_commit` `2bcb329` が上流履歴から消えた。ツリー一致を確認のうえ clone を `origin/main` に揃え、同一ツリーの `809d878` に付け替えた。`check-freshness.sh` は diverged clone を `BEHIND` としか出さず `pull --ff-only` 案内が失敗する — 再発したら同手順 (tree 比較 → reset → SHA 付け替え) で直す | ahe: `809d878` (旧 `2bcb329` と tree `1b7089a` 一致) |

---
## 2026-10-13

### visual-slop-review 棚卸しから

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-19: visual-slop-review/SKILL.md の Quick checklist に terracotta・near-black + 単色アクセント・tinted near-black・broadsheet 調・template chrome を追記) | RECOMMENDED | skill | `visual-slop-review/SKILL.md` の Quick checklist は既定ルックを indigo/purple-blue・cream-beige・Inter・serif italic・eyebrow・pill・01/02/03 までしか名指ししていない。`references/web-ui.md` に足した 4 類型 (near-black + acid green / vermilion の単色アクセント、terracotta `#D97757`、broadsheet 調、テンプレ小道具 = `A · B · C` 連結・末尾 `→`・小ラベルだけ monospace) が常に読まれる checklist に無い。grep 済: SKILL.md に該当語なし | anthropics/skills `41bbe19` の `skills/frontend-design/SKILL.md` calibration 節 |
| 対応済 (2026-10-19: visual-slop-review/references/prescriptions.md に plan → review の 2 パスと行長 80 文字未満を追記。5 類型と見出しの強調語は web-ui.md と SKILL.md checklist に反映) | FYI | skill | Anthropic 公式 frontend-design skill が 2026-09-03 に改訂 (5 類型の既定ルック回避、見出しの一語強調・ALL CAPS ラベル禁止、行長 80 字未満、plan → review の 2 パス)。併用環境では生成時の振る舞いが変わる | anthropics/skills `41bbe19` (June 版 `2235be7` との差分) |
| 却下 (反映済: visual-slop-review/references/images.md の表と処方「焼き込まない」に既出) | FYI | 運用 | 画像内の日本語テキスト崩れは GPT Image 2 以降で弱まった (常用漢字の短い語句は読める)。短い見出しが正しくても実写・人手の証拠にならない。小さい文字・長文は今も崩れ、OpenAI 公式も Limitations に文字配置を挙げるので、処方「画像に日本語を焼き込まない」は据え置き | developers.openai.com image-generation guide Limitations 節、aifromjapan.com の実地検証 |

### skills (anthropics/skills) 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-19: yokai-refs-update/SKILL.md 手順4 に失敗・中断・契約不履行の子 agent の repo は他を止めず未カバーとして手順7で列挙すると追記。手順7と Quick checklist にも反映) | RECOMMENDED | skill | 並列 fan-out の指示に入れる 4 点: (1) 起動は条件付きで書き "always" にしない (2) 子 agent に日付を渡す (3) 1 agent の失敗で全体を落とさず「未カバー」として列挙 (4) miss が高くつく review は全 item を独立 second look に回す。全 agent に届くべき規則は "state this to every agent word for word" と書く。grep 済: `yokai-refs-update` 手順4 は (2) を持つが (3) の失敗時の扱いが無い | skills: `dbd4588`、`skills/claude-api/shared/managed-agents-multiagent.md` § Dynamic workflows、`shared/managed-agents-quickstarts/bug-hunter.md` |
| 却下 (該当なし: 環境の agents と hooks に reasoning / thinking / trace field の要求なし。2026-10-19 再 grep 済) | FYI | CLAUDE.md / skill / subagent | 出力や tool input に `reasoning` / `thinking` / `trace` field を要求する指示が Fable 5/5.1・Opus 5/5.5・Sonnet 5.5 で refusal を招きうる。thinking block を読むか「答えの短い説明」を求める形に書き換える。grep 済: skills/・instructions/・`~/.claude/agents/`・`~/.claude/CLAUDE.md` に該当なし = **当たらない** | skills: `9d63080`、`skills/claude-api/shared/prompt-audit.md` Group 1 |
| 却下 (該当なし: 独立判定を要する fan-out を持たない) | FYI | subagent | 独立判定のはずの複数 agent が共有ファイルで互いの結果を見られる構成は独立性が崩れる。作業フォルダを分け、証明役には claim だけ渡す。この repo の fan-out (再蒸留) は 1 agent 1 出力ファイルで判定の独立性を要しないので当たらない | 同上 2 ファイル |
| 却下 (該当なし: Managed Agents 固有の話で、このハーネスは使っていない) | FYI | MCP | Managed Agents の既定推奨は agent toolset `auto` 明示 + `web_fetch`/`web_search` 明示 off (bare toolset では 8 tool 全有効)、`mcp_toolset` は `always_ask` 既定のまま。Claude Code の settings とは直接対応しないが MCP 承認を緩めるときの判断材料 | skills: `dbd4588`、`shared/managed-agents-tools.md` |
| 却下 (該当なし: 原典は Managed Agents onboarding のセットアップ手順。このハーネスに本番 run を伴うセットアップ手順は無い) | FYI | 運用 | セットアップ手順では check で捕まる失敗に本番 run を使わない: 着手前に read-only の前提確認、user に用意させるものは 1 ターンで列挙、token は対象 host に who-am-I で検証、seed は読み戻す | skills: `dbd4588`、`shared/managed-agents-onboarding-from-url.md` |

### awesome-harness-engineering 再蒸留から

原典は README 注記のみ。リンク先の論文・記事本体は未読。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (既に機械化済: グローバル CLAUDE.md の安全上の禁止事項 (commit 規約のメタ語・環境固有値の流出・一括ステージ) は PreToolUse hook で強制。残りは参照資料の案内と言語設定で、安全制約ではない) | RECOMMENDED | CLAUDE.md / hook | 安全上重要な制約を compaction されうる context (CLAUDE.md の散文・会話中の指示) だけに置くと、compaction 後に違反率が 0% → 30% (モデルにより 59%) に上がり、Constraint Pinning で 0% に戻る。禁止事項は permissions / hooks のように compaction の外で効く仕組みに寄せる。grep 済: グローバル CLAUDE.md の禁止事項のうち commit 規約は PreToolUse hook で一部機械化済み、他は散文のみ | ahe: `f106c46` (arXiv 2606.22528)、`README.md` Context Delivery & Compaction |
| 却下 (常時ロードの指示は CLAUDE.md の手書き約 20 行 + managed block 9 行と小さく、各行に理由がある。eval 基盤が無いため ablation で効果を測れない。原則は awesome-harness-engineering.md の中心原則 3 に Boris Cherny 講演とともに索引済み) | RECOMMENDED | 運用 | 積み上げた指示はモデル能力への賭けで古くなる。Anthropic は Opus 5 で Claude Code の system prompt を約 80% 削り eval 退行なし。モデル更新ごとに指示を剥がし、繰り返す失敗を直す行だけ足し戻す棚卸しを運用に組む。grep 済: CLAUDE.md・instructions/ にモデル更新時の棚卸し規定は無い | ahe: `14aa095`、`README.md` Context Delivery & Compaction |
| 却下 (自作ハーネスなし。点検の基準線は awesome-harness-engineering.md に索引済み) | FYI | 運用 | Pi / OpenClaw / Claude Code / Letta と Arize 自社 agent が独立に同じ context 管理機構に収束: read 上限 + pagination、tool call 境界での閾値 compaction、巨大結果の disk 退避、subagent の context 分離。自作ハーネス点検の基準線 | ahe: `2bcb329` |
| 却下 (meta-harness を導入する予定なし。arXiv 2609.01437 は awesome-harness-engineering.md に索引済み) | FYI | 運用 | 自律的なハーネス生成・進化は code / deep-research 系で人手ハーネスに大きく劣り、改善の未知タスクへの転移も部分的。自己改善型 meta-harness 導入の判断材料 | ahe: `3452ab7` (arXiv 2609.01437) |

### claude-code-best-practice / awesome-design-md 再蒸留から

claude-cookbooks (`9c1e493`、self-hosted sandbox の claude-quickstarts への移動のみ) は候補なし。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (重複なし・対応不要: plugin-authoring と同名・同用途の自作 skill は無い。原典の判定も割れたまま) | FYI | skill | `plugin-authoring` が bundled skill に追加 (pane・band・status line・toast・slash command・hook の mod 作成/修正)。本セッションの skill 一覧で実在を確認。原典内では skills 側 COMPLETE / commands 側 INVALID と判定が割れ、公式 docs の bundled 一覧にも未掲載。この repo と環境側 skills に同名・同用途なし (grep 済) | ccbp: `d9f3c8b`, `b8d79b6`、`best-practice/claude-skills.md` row 25 |
| 却下 (原典 ON HOLD: agents で autoCompactWindow 未使用。公式 frontmatter 表に載るまで書かない) | FYI | subagent | subagent frontmatter の `autoCompactWindow` (v2.1.296、主会話より早く compact) は CHANGELOG のみが根拠で 2 run 連続 ON HOLD。公式 frontmatter 表に載るまで agent 定義に書かない | ccbp: `8d65977`, `5913991`、`changelog/best-practice/claude-subagents/changelog.md` 10-12・10-13 |
| 却下 (該当なし: ui-design に Responsive Behavior / Iteration Guide 章を前提にした記述は無い。grep 済) | FYI | skill | awesome-design-md の DESIGN.md は 10 章型と 8 章型 (Responsive Behavior / Iteration Guide 章なし、34 件) の 2 型。8 章型のレスポンシブ方針は Layout 節の "Responsive Strategy"。grep 済: `ui-design` 等に両章を前提にした記述なし = **当たらない** | awesome-design-md: `c7c1bad` |

---
## 2026-10-06

### skills (anthropics/skills) 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (2026-10-19 に Group 2 の 2 行を skills/*/SKILL.md と instructions/ に当てた。解決しないパス・リンクは 0 件、同じ論点での食い違いも無く直す対象なし) | RECOMMENDED | 運用 | `claude-api` の prompt-audit が coding agent の設定ファイル (`CLAUDE.md` / `AGENTS.md` / rules / skills / commands / subagents / output styles) を正式な監査対象にした。Group 2 に「複数の instruction file が同じ論点で食い違う (狭いスコープの override は除く。新旧が履歴で決まらなければ `flag`)」「instruction file に書いたパス・コマンドが実在しない」の 2 行が入った。このハーネスの skills/ と instructions/ に一度当てる価値がある。`~/.claude/` 配下は request で名指ししたときだけ scope に入る | skills: `8a1541c` / `skills/claude-api/shared/prompt-audit.md` Step 0・1・Group 2 |
| 却下 (該当なし: think harder / overthink / ultrathink 等を grep し 0 件) | FYI | CLAUDE.md / skill | thinking の深さを散文で指示する文 (think harder / don't overthink 等) は cruft 扱いになり、`effort` (frontmatter が受け付けるならそこ) に置き換える。grep 済: skills/・instructions/・`~/.claude/CLAUDE.md`・`~/.claude/agents/` に該当表現なし = **当たらない** | skills: `8a1541c` / `prompt-audit.md` Group 1 thinking-depth 行 |
| 却下 (該当なし: tool 最小化・必要なときだけ型の抑制文を grep し 0 件) | FYI | CLAUDE.md / skill | 「tool は必要なときだけ」「tool 呼び出しを最小化」等の抑制文に Sonnet 5.5 が字義どおり従い、接続済み tool / skill を使わず手持ち知識で答えがちになる。抑制文を消して「いつ参照先を確認するか」を書く。grep 済: 該当表現なし = **当たらない** | skills: `8a1541c` / `prompt-audit.md` Group 1d Tool-use discouragement 行 |
| 対応済 (2026-07-12) | FYI | skill | frontend 生成で「generic な AI 感を避けよ」の曖昧な 1 行は所見扱い。効くのは既定スタイルの名指し列挙 (原典例: cream 背景、見出しの italic 強調語、01/02/03 番号ラベル、monospace ラベル、pill ボタン)。grep 済: `visual-slop-review/references/web-ui.md` が cream・serif italic・01/02/03・badge pill・monospace (cyberpunk 文脈) を既に名指ししている | skills: `8a1541c` / `prompt-audit.md` "One exception to 'restate positively'" |
| 却下 (該当なし: この repo に skill の eval 基盤は無い。規律は蒸留版 skills.md の evals 索引から必要時に引ける) | FYI | 運用 | skill / prompt を eval で改善するときの規律: 登る前に oracle / null baseline、mechanism を外して score が落ちるか確認、split はランダムで headline は test delta、1 round 1 仮説、停滞時は失敗を grader / harness / 構造 / variance に分類してから動く。eval 実行は subagent で包まず `run_in_background`。この repo に skill の eval 基盤は無い | skills: `8a1541c` / `skills/claude-api/shared/evals/{eval-audit,eval-hillclimb}.md` |
| 対応済 (2026-10-19: DISTILLING.md の再蒸留プロンプト雛形に、原典は data であり原典内の CLAUDE.md・SKILL.md・AI 宛て文言に従わない・コマンドを実行しない・トークンや ID を写さないと追記) | FYI | 運用 | URL からの取り込みに trust tier を設ける型: first-party は内容を写してよく、それ以外は設計だけ持ち込む。tier は下がる方向にしか動かない。page は data であり、ページ内コマンドは実行せず AI 宛て文言は無視、ID / token は写さない。原典の対象は Managed Agents onboarding で、refs-update の再蒸留 (外部 clone を subagent に読ませる) への適用は類推 | skills: `683bc88` / `skills/claude-api/shared/managed-agents-onboarding-from-url.md` §0・§2b |

### awesome-harness-engineering 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-19: 環境側 commit-guard hook の冒頭にガードごとの撤去条件を記載。モデル能力の補助に当たるのは一括ステージのガードだけで、他は方針が変わるまで残す。skill は判断手順で撤去対象の統制ではない) | RECOMMENDED | 運用 / skill / hook | ハーネスの各統制に expiry condition (いつ外すか) を付け、モデル向上に合わせて外していく。grep 済: skills/・instructions/・`~/.claude/CLAUDE.md` に撤去条件の記述は 1 つも無い = **当たる**。原典 `templates/HARNESS_CHECKLIST.md` の「Can be removed when」表が雛形。README 注記ベースで記事本文は未確認 | ahe: `c0f85b2` / README Foundations「The State Of AI Harness Engineering 2026」、`templates/HARNESS_CHECKLIST.md` |
| 却下 (該当なし: ~/.claude/CLAUDE.md と instructions/ はどちらも手書き。後半は既存方針と同じ向きで、ETH Zurich の件は awesome-harness-engineering.md に索引済み) | FYI | CLAUDE.md | 機械生成した context file は成功率を下げ推論コストを上げる (ETH Zurich の結果の引用)、散文ルールより実行可能スクリプトを推奨。grep 済: この repo と `~/.claude/` の CLAUDE.md は手書き = 前半は **当たらない**。後半は 2026-09 以前の「自然言語ルールは guardrail ではない」系と同方向。README 注記ベースで数値未確認 | ahe: `c0f85b2` / README Foundations |
| 却下 (該当なし: 多段 handoff の構成なし) | FYI | subagent | agent 間 handoff が 4 回を超えるとほぼ失敗 (Microsoft)、reviewer agent が性能を落とす例もある。refs-update は 1 段の並列委譲で該当しない。多段連鎖を設計するときの判断材料 | ahe: `c0f85b2` / README Foundations |
| 却下 (並列 agent の隔離基盤は運用対象外。isolation の論点は awesome-harness-engineering.md に索引済み) | FYI | 運用 | 並列 agent の信頼性を prompt の行動規則でなく container・worktree・credential・network policy の隔離で担保する (isolation over coordination)。並列 subagent の衝突対策の材料 | ahe: `9224798` / README Task Runners & Orchestration「Scion」 |

### claude-code-best-practice 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: ハーネス内に ultracode の言及なし (grep 済)。トグル化は claude-code-best-practice.md に反映済み) | FYI | 運用 | v2.1.284 で ultracode は effort レベルではなくトグル (`/effort ultracode [on\|off]`) になり、`xhigh` を強制しなくなった。effort を上げたいならレベルを別に指定する。原典 settings 表 (v2.1.252 で更新停止) は旧説明のまま。grep 済: ハーネス内に ultracode の言及なし = **当たらない** | ccbp: `89c46ca` / `best-practice/claude-commands.md` #55 |
| 却下 (該当なし: attach 手順の記述なし (grep 済)。v2.1.285 の挙動は claude-code-best-practice.md に反映済み) | FYI | 運用 | v2.1.285 以降 `/resume` で走っている background セッションを選ぶと、この端末がそれに attach し今の会話が background に回る。「再開不可なので `claude agents` で attach」系の手順は古い。grep 済: 該当手順なし | ccbp: `5d35032` / `best-practice/claude-commands.md` #90 |
| 却下 (該当なし: --max-findings の挙動は claude-code-best-practice.md に反映済み。必要になったら引ける) | FYI | 運用 | `/review` (`/code-review`) に `--max-findings n\|all\|default` が加わり、`default` を渡すまで次回以降も持ち越される | ccbp: `9940964` / `best-practice/claude-commands.md` #63 |
| 却下 (いま手を入れる対象なし: visual-slop-review はチャートを dataviz に回している。artifact-* は Artifact 実行環境向けで用途が違う。個数の主張は ON HOLD) | FYI | skill | bundled skills に `slides` / `artifact-capabilities` / `artifact-diagramming` / `artifact-design` / `claude-in-chrome` (Chrome 連携時のみ) が加わった。自作 skill (`ui-design` / `visual-slop-review`) との用途重複を点検するときの材料。`artifact-design` は commands reference に無く、削除候補 3 件も ON HOLD なので個数は確定値として引用しない | ccbp: `5a9b008` `68b1951` `0f757ce` / `best-practice/claude-skills.md` |

### awesome-design-md 再蒸留から

候補なし (差分は README のバッジ追加 1 行のみ)。

## 2026-09-29

### claude-cookbooks 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: Messages API を呼ぶコードなし。claude-cookbooks.md に索引済み) | FYI | 運用 | 会話途中で top-level `output_config.effort` を変えると prompt cache が壊れる (effort はプロンプトに描画される)。会話内では固定するか、対応モデルなら per-message effort 変更 (beta) を使う。grep 済: この repo に Messages API を呼ぶコードは無く、環境側の `effortLevel` は Claude Code の設定で API の `output_config` ではない = **当たらない**。自前の agent loop を書くときの規準として保持 | cc: `bf24d45` / `cost_optimization/cost_optimization.ipynb` |
| 却下 (該当なし: client 側 compaction の実装なし。preserved thinking の件は claude-cookbooks.md に索引済み) | FYI | 運用 | preserved thinking check を走らせるモデルでは、client 側で過去の tool 結果を prune すると以降の thinking block が全部無効になり、次のリクエストが拒否されうる (境界ごとの一括 prune がそのままでは壊れる)。server 側 context editing / compaction を使うか、prune 時に該当 thinking block も落とす。grep 済: この repo に client 側 compaction の実装は無い = **当たらない** | cc: `bf24d45` / `cost_optimization/cost_optimization.ipynb` |
| 却下 (該当なし: API を呼ぶコードなし。claude-cookbooks.md に索引済み) | FYI | 運用 | effort の既定値はモデルごとに違うので呼び出しごとに明示する。thinking を切れないモデルでは effort が推論コストの主な制御手段。1 世代古いモデルなら、下位階層へ下げる前に「新世代 + 低 effort」を測る。cache read 0.1x は一部の新モデルでさらに低い。compaction の `instructions` は既定の要約プロンプトを置き換える (追記ではない)。grep 済: API を呼ぶコードが無い = **当たらない** | cc: `bf24d45` / `cost_optimization/cost_optimization.ipynb` |

### awesome-harness-engineering 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: MCP 設定手順・plugin trust の規約なし。根拠は README 注記だけ) | FYI | MCP / 運用 | Kimi Code CLI は MCP 設定を JSON の手編集でなく対話コマンド `/mcp-config` で行い、plugin の trust level をハーネスの一級の関心事として扱う。grep 済: この repo に MCP 設定手順・plugin trust の規約は無い = **当たらない**。README の注記のみが根拠で本体は未検証 | ahe: `cf40b01` / `README.md` `### Demo Harnesses` |

claude-code-best-practice の再蒸留は**候補なし** (38 commits はバッジ・★数・drift-check の定期エントリで、changelog は既報 ON HOLD 項目の繰り返し。v2.1.283 の `/doctor prompt-audit` は名前が出るだけで使い方の記述が無い — 2026-09-05 の `prompt-audit` 運用項目の関連情報)。

---
## 2026-09-26

### awesome-harness-engineering 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (既に満たしている: 登録済みの PreToolUse hook は commit-guard だけで、一致箇所と対処を stderr に返す) | FYI | hook | 検証 hook のエラー文もハーネスの出力として設計する型 — 決定論的チェックが「次に何をすべきか」(具体値・該当パス) を agent に返すとループが 1 回の修正で閉じ、prompt 上のルールだけより 10–48% 安いと原典注記。grep 済: 環境側の `PreToolUse` hook 2 本 (`commit-guard.sh` / `codex-prompt-guard.sh`) はいずれも一致箇所と「対処:」行を stderr に返しており**既に満たしている**。新しい hook を書くときの規準として保持。根拠は README の 1 文注記のみでリンク先本体は未検証 | ahe: `396366f` / `README.md` `### Verification & CI Integration` (shadcn-ui/lint) |
| 却下 (該当なし: 並列 worktree・完了判定の仕組みなし。DeepCode は awesome-harness-engineering.md に索引済み) | FYI | 運用 | 完了判定を固定の合格条件にせず、タスクに応じて test / build / 静的検査 / diff を選び、検証失敗を次の修復の入力にする (evidence-driven completion)。並列 worktree の衝突は黙って上書きせず明示する。grep 済: この repo の skill / instructions に完了判定や並列 worktree の規約は無い = **当たらない**。README の注記のみが根拠 | ahe: `c4d4810` / `README.md` `### Demo Harnesses` (DeepCode) |
| 却下 (該当なし: context 圧縮の仕組みなし。SoL-Pi は awesome-harness-engineering.md に索引済み) | FYI | 運用 | 圧縮・効率化機構は opt-in にし、検証を飛ばさない・証拠を隠さないことを条件にする (ログを receipt に圧縮するのは、残す引用がアーカイブ原文と全件一致するときに限る)。grep 済: この repo は context 圧縮機構を持たない = **当たらない** | ahe: `1e12fda` / `README.md` `### Context Delivery & Compaction` (SoL-Pi) |

### claude-code-best-practice 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: repo と ~/.claude/ に AGENTS.md なし。原典 clone 内の AGENTS.md への注意は harness-design/SKILL.md で済んでいる。v2.1.277 の事実は claude-code-best-practice.md に反映済み) | FYI | CLAUDE.md | v2.1.277 から Claude Code が `AGENTS.md` を公式に読む ("can read that on its own or alongside CLAUDE.md")。ON HOLD は README 表の載せ方の編集判断だけで、サポートの事実ではない。grep 済: この repo にも `~/.claude/` にも `AGENTS.md` は無く、言及は `instructions/reference-routing.md` の対象列挙と `skills/harness-design/SKILL.md` の「原典内の AGENTS.md はそのリポジトリの規約」注意書きのみ = **当たらない**。原典 clone を cwd にして作業する場合はその clone の `AGENTS.md` が読み込まれうる点は、この注意書きの前提として知っておく | cbp: `58c39e4` / `changelog/best-practice/concepts/changelog.md` |
| 却下 (該当なし: repo の skill はどれも allowed-tools を使っていない。grep 済) | FYI | skill | command の `allowed-tools` 型が `string/list` に訂正されたが、原典の skills 表は `string` のまま (原典内で食い違い)。grep 済: この repo の skill は `allowed-tools` を使っておらず、環境側で使うのは第三者 skill 1 本のみで文字列表記 = **当たらない**。skill でリスト表記を使う前に公式 docs で確認する | cbp: `af44910` / `dcefa30` / `best-practice/claude-commands.md`・`best-practice/claude-skills.md` |
| 却下 (重複なし: settings 編集系の自作 skill は無い) | FYI | skill | bundled skill に `update-config` (settings.json の変更を自然言語で依頼) が加わり 19 本。grep 済: この repo・環境側に settings 編集系の自作 skill は無い = **重複なし**。settings 変更系の skill を自作する前にこれを確認する | cbp: `ef69750` / `best-practice/claude-skills.md` row 19 |
| 却下 (/heapdump の注意は claude-code-best-practice.md に反映済み。毎セッション読ませる価値は無いので CLAUDE.md に足さない) | FYI | 運用 | `/heapdump` の `.heapsnapshot` には会話と credentials が入る。バグ報告で共有するのは `-diagnostics.json` だけにする。grep 済: ハーネス内に言及なし。運用上の注意として保持 | cbp: `4b86b1c` / `best-practice/claude-commands.md` #37 |

### claude-cookbooks 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: API 直叩きのマルチエージェントなし。elapsed 時計は claude-cookbooks.md に索引済み) | FYI | 運用 | Messages API で自前のマルチエージェントを組むと、チームは速さより徹底性に最適化しがち。対策は共有時計 `[elapsed Ns]` (予算付きなら `[elapsed Ns / Ms]`) を毎回の呼び出し直前に最新 user message の末尾へ追記すること (末尾追記なので cache は壊れない)。`claude-fable-5-1` 前提で、Opus 5 以前は十分テストされていない、品質への影響も未測定と原典に明記。grep 済: この repo は API 直叩きのマルチエージェントを持たない = **当たらない** | cookbooks: `a4b0d89` / `patterns/agents/latency_multi_agent.ipynb` |
| 却下 (該当なし: fallback を組む API コードなし。claude-cookbooks.md に索引済み) | FYI | 運用 | Fable 5 fallback の課金記述が改訂された — 「出力前の classifier block は非課金」は撤回。`bio` / `frontier_llm` / `reasoning_extraction` カテゴリの block は通常料金で課金され、fallback すると両方に課金される。block を繰り返し再送する運用はそのぶんコストが増える。grep 済: この repo に fallback を組む API コードは無い = **当たらない** | cookbooks: `c5ff1dc` / `fable_5_fallback_billing/guide.ipynb` |
| 却下 (該当なし: Admin API を使っていない。claude-cookbooks.md に索引済み) | FYI | 運用 | Admin API では API キーを作れない (一覧・改名・無効化・archive のみ)。原典は定期監査用途を想定しており、例は 90 日超・無期限のキーを dry run 既定で flag する。service account を扱うには `org:admin` の OAuth が必要。grep 済: ハーネス内に言及なし = **当たらない** | cookbooks: `6b671ef` / `misc/admin_api.ipynb` |

skills (anthropics/skills)・awesome-design-md (ui-design) の再蒸留は**候補なし** (前者は claude-api skill の refusal 課金記述の訂正のみ、後者は README の宣伝バナー差し替えのみ)。

---
## 2026-09-16

### awesome-harness-engineering 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: 計画 artifact も ~/.claude/commands も無い。原典も README の 1 行注記で本体未検証) | FYI | skill / 運用 | GitHub Spec Kit (<https://github.com/github/spec-kit>) が Planning & Task Decomposition に追加。`spec.md` → `plan.md` → `tasks.md` を成果物とし、`/specify` `/plan` `/tasks` `/implement` で着手前に意図を機械検査可能な計画へ落とす型。計画の記録層を prompt でなく文書に置き、計画品質をレビュー可能な成果物にする側。grep 済: この repo は `instructions/reference-routing.md` + skill 5 本の構成で、計画 artifact も slash command 定義 (`~/.claude/commands` 自体が不在) も持たない = **当たらない**。原典の記述も README の 1 行注記のみで本体未検証。計画を成果物化する必要が出たときの参照先 | ahe: `9dd1a74` / `README.md` `### Planning & Task Decomposition` |

### claude-code-best-practice 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: 環境の agents はどれも CLAUDE.md を最初に確認する前提で書かれている) | FYI | subagent | subagent frontmatter に `omitClaudeMd` (boolean、任意、v2.1.271) が追加された。`true` で user/project/local の CLAUDE.md を読まず起動する (managed policy file は読む)。`--agent` や `agent` 設定で**メインセッションとして走る場合は無視される**。grep 済: 環境側の subagent 定義 8 本はいずれも本文に「CLAUDE.md を最初に確認し」と明記しており、**CLAUDE.md を読ませる前提で書かれている** = 現状そのまま当てる対象は無い。この repo 側に subagent 定義は無い。CLAUDE.md 非依存の単機能 subagent を足すときの選択肢。原典の subagents 表には ON HOLD で未反映なので採用前に公式 docs で確認する | ccbp: `changelog/best-practice/claude-subagents/changelog.md` 2026-09-15 #1 / `34dfc03` |
| 却下 (仕様確認済みだが上限を固定する必要なし: 公式 docs で maxEffortLevel はどのファイルにも置けて低い値が優先と確認。上限を設けると /effort で上げられなくなる) | FYI | settings | v2.1.271 で `maxEffortLevel` setting が追加されたと concepts changelog が CHANGELOG 由来で記録。ただし原典の settings リファレンス本体は v2.1.252 止まりで**型・取りうる値・スコープは原典から確認できない**。grep 済: 環境側 `settings.json` にトップレベル `effortLevel` が実在する (2026-09-04 台帳の `/effort` 項目と同じ当たり先) ので、effort の上限を settings 側で固定できるなら当たる。仕様は公式 docs で確認してから | ccbp: `changelog/best-practice/concepts/changelog.md` 2026-09-15 #12 / `c0099b2` |
| 却下 (原典が未確定: /skill-doctor は ON HOLD と INVALID を行き来している。repo には /skill-doctor を前提とする手順が無い (grep 済)) | FYI | 運用 | 2026-09-07 台帳の `/skill-doctor` 項目 (skill バジェット点検に使う RECOMMENDED) の**前提が再び揺れた**。分類が 3 回反転している — 09-05 INVALID → 09-07 bundled skill として追加確定 → 09-15 再び削除候補 ON HOLD。公式 docs は「v2.1.252 以降 + feature-flag fetching が必要」と書き原典の「v2.1.261 追加」と食い違ったまま。`/skill-doctor` 前提の運用手順を組むなら**起動可否を実機で確認してから**にする | ccbp: `changelog/best-practice/claude-skills/changelog.md` 2026-09-15 #3 / `0d9318c` |

---
## 2026-09-14

### awesome-harness-engineering 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: verifier 役の subagent も、親 context を継承する経路も無い) | FYI | subagent / skill | subagent へ渡す context を 2 モードで設計し分ける型。`isolated` = 新規 context で開始し context isolation を firewall として使う / `forked` = supervisor の会話全体を継承し、末尾の tool call 除去・task description を user message へ書き直し・prompt caching 維持。判断規則は「進行中の調査を継続する worker は fork、独立に判断すべき verifier は isolate」。grep 済: この repo で subagent を使うのは `yokai-refs-update` の手順4 だけで、自己完結した再蒸留を `general-purpose` (isolated) に投げる構成 = 規則どおり。**verifier 役の subagent も、親 context を継承する経路も持たない**ため現時点で当たらない。環境側の 8 エージェント定義もすべて新規 context。今後レビュー/検証役の subagent を足すときの設計材料 | ahe: `README.md` `Design Primitives > Context Delivery & Compaction` (`3be1ff8`)、<https://www.langchain.com/blog/organizing-context-in-a-multi-agent-harness> |
| 却下 (埋め込み型 agent を作る予定なし。codex-as-a-platform は awesome-harness-engineering.md に索引済み) | FYI | 運用 | OpenAI が Codex ハーネスを再利用可能な基盤として組み込む分業論を一次資料化 — アプリ側が UI・業務コンテキスト・MCP tool・承認ゲート、app-server 側が agent loop と sandbox 実行。付随 datapoint: ARC-AGI-3 で reasoning 保持 + compaction がスコア 3 倍・出力トークン 1/6。埋め込み型 agent を作る段になったときの境界設計の参照先 | ahe: `README.md` `Design Primitives > Task Runners & Orchestration` (`ca71915`)、<https://developers.openai.com/blog/codex-as-a-platform> |
| 却下 (eval 駆動へ移る判断は将来の話で、いま直す対象なし。Beagle と DarwinX は awesome-harness-engineering.md に索引済み) | FYI | 運用 | ハーネス改変を測定可能な最適化ループとして回す研究基盤 (Salesforce Beagle / DarwinX) と、自己改善ハーネス研究の地図 (STOP → Meta-Harness → ADAS → AFlow → AlphaEvolve、および workflow automation / filesystem を永続記憶に / sub-agent・backend job の 3 パターン) が Foundations に揃った。いまの手動チューニング運用を eval 駆動へ寄せる将来判断の材料 | ahe: `692a1a6` / `1cf81ec`、<https://lilianweng.github.io/posts/2026-07-04-harness/>、<https://arxiv.org/abs/2608.07545> |

### claude-code-best-practice 再蒸留から

74 commits の大半は star drift・バッジ日付・changelog 追記。実質変更は built-in command 3 件のみで、frontmatter フィールド数・settings キー・bundled skills・built-in agent types はいずれも動いていない。`BREAKING` / `RECOMMENDED` なし。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (二次資料の判定を確定と見なさない規律は claude-code-best-practice.md に明記済み。追記すると重複になる) | FYI | 運用 | **ON HOLD は解消されずに静かに消える** — `/cost` / `/reload-plugins` / `/effort` の 3 件が 09-05 を最後に changelog から落ちたのに公式 docs 表には未反映のまま、以降の run は "fully in sync" と宣言している。二次資料の「同期済み」宣言を、保留項目が決着した証拠として読まない | ccbp: `changelog/best-practice/claude-commands/changelog.md` (`87432c6`) |
| 却下 (該当なし: output-style の記載なし (grep 済)。復活の件は claude-code-best-practice.md に反映済み) | FYI | 運用 | `/output-style [name]` が built-in slash command として復活 (Config #13、v2.1.269)。v2.1.74 で「deprecated、`/config` を使え」として表から削除された行の復活。**削除されたコマンドは戻りうる**ので「過去に消えたから存在しない」と決め打ちしない。grep 済: repo・環境側とも `output-style` / `outputStyle` の記載なし | ccbp: `0a8ab15`、`best-practice/claude-commands.md` #13 |
| 却下 (該当なし: /import の cursor 対応は claude-code-best-practice.md に反映済み) | FYI | 運用 | `/import` が `cursor` を第 3 の取り込み元として受け付ける (`/import [codex|gemini|cursor]`、v2.1.265+)。Cursor の instruction files・MCP servers・commands・subagents・skills を移行できる。grep 済: 該当なし | ccbp: `a39717e`、`best-practice/claude-commands.md` #11 |
| 却下 (該当なし: /advisor のテキスト出力は claude-code-best-practice.md に反映済み) | FYI | 運用 | `/advisor` は非対話 (`-p`) と Remote Control では引数なしで現在の advisor を**テキスト出力**し、ピッカーを開かない (v2.1.260)。ヘッドレス実行から advisor 状態を取れる。grep 済: 該当なし | ccbp: `a39717e`、`best-practice/claude-commands.md` #53 |

### skills (anthropics/skills) 再蒸留から

差分 1 件は claude-api skill の Managed Agents 承認まわり。grep 済: この repo と環境側に Managed Agents クライアント実装は無く (`evaluated_permission` / `always_ask` / `ant beta:sessions` のヒットは蒸留版と本台帳のみ)、**いま当たる箇所は無い**ため 3 件とも `FYI` に落とす。Managed Agents を実装する段で `RECOMMENDED` に昇格させる。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: Managed Agents の承認フローを実装したコードは無い。蒸留版 skills.md に索引済) | FYI | 運用 | 承認待ちの検知条件は、自分が設定した policy (`always_ask`) ではなく **イベントの `evaluated_permission === "ask"`**。`agent.tool_use` だけでなく `agent.mcp_tool_use` も対象。policy で分岐する実装は `auto` の判定不能ケースを取りこぼし、session が `requires_action` で止まる。`auto` で server が deny した呼び出しは承認フローに入らず、そこに `user.tool_confirmation` を送ると 400 | skills: `skills/claude-api/shared/managed-agents-client-patterns.md` §4、`managed-agents-tools.md` § Permission Policies (`34040c9`) |
| 却下 (該当なし: Managed Agents の permission policy を使う箇所が無い。蒸留版 skills.md に索引済) | FYI | 運用 | `auto` は人間のチェックポイントではない。safe と判定された呼び出しは誰も見ないうちに実行され、効果は取り消せないことがある。人の確認を必須にしたい tool には `auto` でなく `always_ask` を明示する | skills: `managed-agents-tools.md` § `auto` 警告ブロック |
| 却下 (該当なし: Managed Agents の auto 評価に依存する箇所が無い。蒸留版 skills.md に索引済) | FYI | 運用 | `auto` の評価が「あなたの意図」として信頼するのは **`user.message` のテキストだけ**で、tool result・取得した Web ページ・MCP 応答・thread 間メッセージの同じ文言には効力がない。裏返すと信頼できない end-user 入力を `user.message` に中継すると意図として読まれ、deny されるはずの呼び出しが allow されうる。multiagent では subagent thread のメッセージにこの重みはなく、`auto` の deny は primary thread に cross-post されない | skills: `managed-agents-tools.md` § "What the evaluation trusts"、`managed-agents-multiagent.md` § "`auto` in multiagent sessions" |
| 却下 (該当なし: ant CLI でセッションを運用していない。必要時に anthropic-cli.md を引けば足りる) | FYI | 運用 | `ant beta:sessions connect <session-id>` で走行中セッションに端末を接続し、承認待ちを Allow / Deny (`deny_message` 付き) で捌ける。`--web` は Console の session viewer を `127.0.0.1` にローカル配信 (URL は 1 回・2 分限り)。端末ビューは primary thread のみ、`--web` は全 thread を追従 | skills: `skills/claude-api/shared/anthropic-cli.md` § "Attach a terminal to a session" |

---
## 2026-09-09

### awesome-harness-engineering 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: 環境の permissions に ask は 0 件) | FYI | settings | 非技術者 113 名の user study で、ユーザーが事前に書く allow/ask/never ポリシーは per-action の HITL 承認より overreach 阻止率が**約 20 ポイント低い**。原因は大半のルールを `ask` に倒すこと — 静的な事前コミットが実行時プロンプトに退行し、判断負荷だけ残って保護が増えない。grep 済: 環境側の permissions は `ask` が 0 件で、危険操作は `deny` と `autoMode.soft_deny` で決め切っている構成のため、この失敗形には当たらない (**個々のルールの中身は環境固有なので台帳に書かない**)。今後 `ask` を足したくなったときの判断材料として持つ | ahe: `README.md` `Permissions & Authorization` 節 (`86e75a3`)、<https://arxiv.org/abs/2608.27443> |
| 却下 (transcript 正規化の構想なし。trajectory は awesome-harness-engineering.md に索引済み) | FYI | 運用 | `letta-ai/trajectory` — Claude Code / Codex / Cursor / Gemini CLI 等 15+ ハーネスの session transcript を検証済みの単一レコード形式へ正規化するライブラリ。狙いは observability ではなく **agent による消費** (記憶形成・検索・訓練)。複数ハーネスのログを記憶や eval の素材にする構想が出たときの基盤候補。grep 済: この repo に transcript 正規化の記述は無い | ahe: `README.md` `Memory & State` 節 (`c02c6a2`)、<https://github.com/letta-ai/trajectory> |

### claude-code-best-practice 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (原典が未確定で、かつ /skill-doctor を前提とする手順がハーネスに無い。バージョンの食い違いは claude-code-best-practice.md に記載済み) | FYI | 運用 | 上の 2026-09-07 `/skill-doctor` 項目への訂正 — 必要バージョンは原典内で**いまも食い違ったまま**。`claude-commands.md` は「v2.1.252 以降 + feature-flag fetching」、`claude-skills.md` は「Introduced v2.1.261」。09-06 の訂正で決着したわけではない。grep 済: ローカルは v2.1.266 なのでどちらの前提でも満たしており実害なし。手順に組むなら厳しい側 (v2.1.261 以上) を要求する | ccbp: `best-practice/claude-commands.md` 97 行目 / `best-practice/claude-skills.md` 65 行目 (`965621e`) |
| 却下 (1 run の判定を確定と見なさない規律は claude-code-best-practice.md に skill-doctor の例ごと明記済み) | FYI | 運用 | 二次資料の 1 run 判定を確定と見なさない規律の追加実例、かつ**逆向き**の実例。`skill-doctor` は 09-05 に「built-in command であって bundled skill ではない」で INVALID とされた後、09-07 に commands reference の `[Skill]` マーカーを根拠に採用され bundled skills 表 row 18 に入った。1 run の INVALID を根拠に台帳から項目を落とすと取りこぼす。さらに 09-08 の run は公式ページの truncation で `simplify` / `review` / `security-review` の検証に失敗しており、原典自身が「取得できなかったことは削除の証拠ではない」と明記している | ccbp: `changelog/best-practice/claude-skills/changelog.md` の 2026-09-07 / 09-08 entry (`c3f5e85`) |

### community-group 再蒸留から

今回は取り込み候補なし。差分 4 件は DTCG 仕様リポジトリ内に閉じる — `799af2d` は JSON Pointer 対応の MAY/MUST 内部矛盾の解消 (蒸留版の既存記述 MUST と元から一致)、`8e43819` は `@dtcg/test-suite` パッケージ追加、残り 2 件は devDependency bump。

---

## 2026-09-07

### awesome-harness-engineering 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-19: check-freshness.sh に DEAD 判定を追加。形式 1 の蒸留版で索引テーブルの dir/file.ext 形パスを clone HEAD の tree で引き、無ければ exit 1。SKILL.md・DISTILLING.md・README に DEAD の扱いを追記) | RECOMMENDED | 運用 / skill | 記憶・参照資料の失効を**主張単位**で検出する型 (OpenWiki self-correcting memory) — 各 claim をバージョン付きの根拠と紐づけ、根拠が動いた claim だけを stale として旗立て、再検証まで「不確か」を持続させる。grep 済: `check-freshness.sh` の判定は形式 1 が clone HEAD と `distilled_commit` の SHA 比較、形式 2 が `reviewed_at` の経過日数だけで、いずれも**ファイル単位**。蒸留版の個々の主張と原典パスの対応が切れても検出されない (原典側でファイルが移動・削除されても STALE は「差分がある」としか言わない)。索引テーブルの原典パス生存チェックを足すのが最小の一歩 | ahe: `README.md` `Memory & State` 節 (`0a10903`)、<https://www.langchain.com/blog/self-correcting-memory-openwiki> |
| 却下 (手を入れる対象なし: 第三者の teardown。挙動の確定には公式 docs を使う) | FYI | CLAUDE.md / skill / subagent / hook / settings | `lintsinghua/claude-code-book` — Claude Code ハーネス内部の teardown (15 章 139 図)。tool system・**4 段階の permission pipeline**・context compaction・memory・hooks・subagent スケジューリング・MCP・skills・streaming・plan mode を設計判断の *why* 付きで扱う。permission や hook の設計根拠を調べるときの当たり先候補。第三者の teardown なので挙動の確定には公式 docs を優先する。grep 済: この repo に permission pipeline の記述は無い | ahe: `README.md` `Tutorials & Educational` 節 (`adfc01b`) |

### claude-code-best-practice 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (原典が未確定: skill-doctor は削除候補 ON HOLD で、INVALID との間を往復中。前提が確定するまでは運用に組み込まない) | RECOMMENDED | 運用 | `/skill-doctor` で「ロード済みだが未使用の skill」と「skill ごとの context コスト」を出せる。grep 済: 環境側 12 skill + この repo 5 skill が常時ロードされており剪定判断の材料になるが、台帳にも repo にも `/skill-doctor` の記述は無い。`/skills` 画面の `t` キーで token 数ソートも可。要件は **v2.1.252 以降 + feature-flag fetching** (原典が 09-06 に v2.1.261 から訂正したので古い数字を持たない) | ccbp: `best-practice/claude-commands.md` #50、`changelog/best-practice/claude-commands/changelog.md` 2026-09-05 / 09-06 (`70481a1`, `80b755c`) |
| 却下 (DEVELOPMENT WORKFLOWS 表を設計根拠に使っている箇所なし。規律は claude-code-best-practice.md に明記済み) | FYI | 運用 | 原典 README の DEVELOPMENT WORKFLOWS 表の agent / command / skill 個数とステップ列は run ごとに揺れ、09-05 の run は 8 リポジトリ分の変更提案を**全件 ON HOLD** で据え置いた。他リポジトリのワークフロー構成をこの表から引用してハーネス設計の根拠にしない (二次資料の 1 run 判定を確定と見なさない規律の追加実例) | ccbp: `changelog/development-workflows/changelog.md` 2026-09-05 (#10〜#21) |

---
## 2026-09-05

### skills (anthropics/skills) 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-10-19: 不足していた見出しの 1 語だけを強調する tell と不要な typographic ラベルを web-ui.md、行長 80 文字未満を prescriptions.md と SKILL.md checklist に追記。他は web-ui.md に既出) | RECOMMENDED | skill | 公式 frontend-design の AI っぽさ tell クラスタが 3 → 5 に増え、既存の tell リストに**無い**項目が出た: **template chrome** (中黒つなぎの meta 文字列、`WORD — fragment`、`#0B0B0B`/`#111` の擬似黒、リンク末尾の `→`)、`#D97757` を「Anthropic 自身の accent なので tell」と名指し、typography 既定禁止 3 項目 (見出し中 1 語だけのアクセント / ラベルの全大文字 / 不要な typographic ラベル)、行長 80 字未満。grep 済: eyebrow・ALL-CAPS・カード kit の同一 radius/shadow (`opacity 0.1`) は `visual-slop-review/references/web-ui.md` に既出だが、上記は未収載。`ui-design` / `visual-slop-review` の次の棚卸しで差分を足す | skills: `skills/frontend-design/SKILL.md` (`41bbe19`) |
| 却下 (このハーネスはモデルを固定していない (settings の model 未指定、agents に model 指定なし) ので「モデルを上げる」契機が来ない。prompt-audit は蒸留版 skills.md に索引済) | RECOMMENDED | 運用 | モデル移行後に prompt を据え置くと**精度でなくコストで効く** (Opus 4.8 向け prompt を Opus 5 で回すと ticket あたり +36%、精度は不変。監査後は未監査比 -14% かつ正答 92%→97%)。モデルを上げたら `prompt-audit` を走らせる運用にする | skills: `skills/claude-api/shared/cost-optimization.md` § 2.2 |
| 却下 (該当なし: update suppressor・anti-formatting 型の指示を grep し 0 件) | FYI | CLAUDE.md | 「hold all findings for the final response」「don't narrate」型の update suppressor と、「never use bullets」「no headers」「no bold」型の anti-formatting rule は over-narrate / over-format する旧モデル向けで、現行モデル (特に Fable 5.1) では逆に *under*-narrate / *under*-format を招く。`~/.claude/CLAUDE.md`・`instructions/`・各 `SKILL.md` を grep したが該当表現は無く実害なし。今後この型の指示を書かない指針として持つ | skills: `skills/claude-api/shared/prompt-audit.md` Group 1d (`5304866`) |
| 却下 (該当なし: reminder を履歴に差し込む hook なし) | FYI | hook | 数ターンごとに「reminder: ...」を履歴へ差し込み次リクエストで取り除く実装は二重に有害 — 現行モデルは 1 回で保持し、かつ preserved thinking では**取り除くこと自体が history edit** で cache が miss し以降の thinking block が無効化される。残すなら `role: "system"` + `clear_at: "next_user_message"` を毎ターン append し過去分を消さない。この repo と環境側に hook 定義は無い (grep 済) | skills: `shared/prompt-audit.md` Group 1d、`shared/prompt-caching.md` |
| 却下 (手を入れる対象なし: 自作の tool schema なし) | FYI | skill / MCP | progressive disclosure の閾値が数値化された — tool schema は**合計 ~10K token を超えてはじめて `defer_loading` が黒字**で、それ未満は検索ステップが純オーバーヘッド。「取りに行くターン」が増えて逆に高くつく場合があるので eval で検証する条件付き | skills: `shared/cost-optimization.md` § 2.2 と "Workload shape -> lever" 表 |
| 却下 (手を入れる対象なし: 一般知識で、蒸留版から必要時に引ける) | FYI | subagent | subagent は「自己完結する重い中間結果を吸収して 1 行返す」ステップに使う。判断側がその中間文脈を要るなら使わない。**subagent は親と cache を共有しない新規 prefix** になる。context editing は節約レバーではなく context-window ツール (クリアのたびに cache を壊す)、`max_tokens` は backstop であってチューニングノブではない | skills: `shared/cost-optimization.md` § 2.3 / § 2.4 |
| 却下 (該当なし: Managed Agents を使っていない) | FYI | 運用 | Managed Agents のリポジトリ skill 発見は **cloud sandbox 限定** (self-hosted sandbox は `github_repository` 非対応)、agent 1 つに attach できる skill は**最大 20** | skills: `shared/managed-agents-tools.md` |

### claude-code-best-practice 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (2026-10-18: 2026-10-16 の BREAKING 行と同じ理由。既定と設定値が一致し、`modelSettings` のキー形式は docs に明記が無いので、固定したくなったら `/effort` に書かせる) | RECOMMENDED | settings | `/effort` は v2.1.243 から**モデル別に `modelSettings` へ保存**するようになり、トップレベル `effortLevel` は「`modelSettings` にエントリの無いモデルの fallback」へ降格した。環境側 `settings.json` に `effortLevel` が実在する (grep 済) ので**この repo で唯一実ハーネスに当たる項目**。no-op ではないが、モデルごとに既定 effort を固定したいなら `modelSettings` 側に書く。あわせて `modelSettings` / `modelPicker` は**マージ例外**で、最上位スコープのファイルが値全体を供給する (下位からの追記が消える) | ccbp: `best-practice/claude-settings.md` Model Overrides 表・Scope precedence 節、同 changelog 2026-09-01 項目 4・5・7 |
| 却下 (ハーネス内に旧 docs/en/settings を参照する箇所なし (grep 済)。移動の件は claude-code-best-practice.md に反映済み) | RECOMMENDED | 運用 | 公式の settings キー索引が **`docs/en/settings-reference` に移動**した (`docs/en/settings` は task 指向ガイドに再編されキー索引を持たない)。settings を調べるときの当たり先を変える | ccbp: `best-practice/claude-settings.md` Sources 節、同 changelog 2026-09-01 項目 2 |
| 却下 (該当なし: CLAUDE_CODE_SUBAGENT_MODEL と teammateDefaultModel は未使用。公式では teammateDefaultModel は削除済みと確認) | FYI | settings / subagent | `CLAUDE_CODE_SUBAGENT_MODEL` は v2.1.238 で **override から「既定値」に変わった** (agent 定義の `model:` や呼び出し時の明示指定に負ける)。`teammateDefaultModel` は **v2.1.251 で削除**され残すと no-op (teammate はリードのモデルを継承)。環境側 `settings.json` と repo をいずれも grep したが未使用で該当なし | ccbp: `best-practice/claude-settings.md`、同 changelog 2026-09-01 項目 6・12 |
| 却下 (意図どおり: yokai-refs-update は disable-model-invocation の明示起動専用で、/skills 画面の toggle を前提にしていない) | FYI | skill | `skillOverrides` の運用注意 — **plugin skill / `disable-model-invocation: true` の skill / managed `skillOverrides` エントリを持つ skill は `/skills` 画面から可視性を切り替えられない**。この repo では `yokai-refs-update` が該当する (明示起動専用の設計なので意図どおり)。ユーザーの手動 toggle を前提にした skill 設計をしない、の根拠として持つ | ccbp: `best-practice/claude-commands.md` `/skills` 行、同 changelog 2026-09-02 項目 2 |
| 却下 (該当なし: PreModelSwitch / PostModelSwitch は環境の hooks で未使用) | FYI | hook | hook イベントが **26 → 28** になり v2.1.252 で `PreModelSwitch` / `PostModelSwitch` が追加された (2026-08-31 台帳の「公式 changelog の孫引き」項目が原典表に反映された形)。この repo と環境側に hook 定義は無い (grep 済) | ccbp: `best-practice/claude-settings.md` hooks リダイレクト節、同 changelog 2026-09-01 項目 13 |
| 却下 (該当なし: 列挙された新キーはいずれも環境の settings で未使用。2026-10-19 grep 済) | FYI | settings | 凍結していた `claude-settings.md` が v2.1.224 → v2.1.252 に追いつき、新設キーが本文に載った: `crossSessionInbound` (`accept`/`hold`/`refuse`。**より厳しい値なら project/local が managed に勝つ**非対称ルールの新実例)、`dialogExpiry`、`autoContinueAtUsageLimit`、`feedbackDrafts` (`SendFeedback` の gate)、`desktopSessionCleanupPeriodDays`、`promptCacheTtl` / `subagentPromptCacheTtl`、`keybindingFlavor`、`spellcheck`、`disableCommandPluginSources` (managed のみ)、marketplace source type `command` (+`mode: "link"`)、sandbox credentials の JWT/AWS マスキング。2026-08-27 台帳の「未反映の新キー」項目はこれで解消 | ccbp: `best-practice/claude-settings.md`、同 changelog 2026-09-01 項目 3・4・8・9・10 |
| 却下 (該当なし: /subtask・/desktop・/review の前提条件に依存する手順なし。claude-code-best-practice.md に反映済み) | FYI | 運用 | slash command の前提条件が明文化: `/subtask` は **v2.1.212+ かつ agent view 有効時限定**、`/desktop` は macOS または **x64** Windows + サブスクリプション必須、`/review` は引数が `/code-review` と同じ完全形になりレベル省略時は**前回のレベルを再利用**。`/usage-credits` の `DISABLE_EXTRA_USAGE_COMMAND=1` は公式 docs から消えたため、2026-08 蒸留に載せていた記述を撤回 | ccbp: `best-practice/claude-commands.md` #61/#66/#91、同 changelog 2026-09-02 項目 1・3 / 2026-09-04 項目 1・2 |
| 却下 (原典が未確定: cacheTtl・claude agent・fork は ON HOLD のまま。ハーネス内に依存する記述なし) | FYI | 運用 | 前回台帳の watch item の現況: `experimental.cacheTtl` (subagent frontmatter) と `claude` built-in agent は 09-04 時点でも **ON HOLD のまま**で公式表に未反映 → 確定情報として使わない。`fork` agent type は 08-31 に drift 表から消えて以降 09 月の run にも復活せず**判断保留のまま**。2026-09-01 台帳の `fork` 項目 (5 回目の変転) をこれで更新する | ccbp: `changelog/best-practice/claude-subagents/changelog.md`、`changelog/best-practice/claude-commands/changelog.md` |

### claude-cookbooks 再蒸留から

原典側では BREAKING / RECOMMENDED として上がったが、**このハーネスには permission ルールも hook も Agent SDK コードも無い** (`~/.claude/settings.json` に `permissions` / `hooks` キーが両方とも存在しないことを確認済) ため、全件 `FYI` に落とす。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (既に正しい形: settings.local.json の絶対パス Read ルールはスラッシュ 2 個で書かれている) | FYI | settings | permission のパスルールを絶対パスで書くとき、**スラッシュ 1 個で始めると設定ソース基準で解決されて何にもマッチしない** (`dontAsk` 下では全 read が拒否される)。正しい形はスラッシュ 2 個。環境側 `settings.json` に permission ルール自体が無いので現時点の該当なし。将来 allowlist を書くときの必須知識 | cookbooks: `claude_agent_sdk/scheduled_repository_reviewer/scheduled_repository_reviewer.ipynb` code cell 12 |
| 却下 (該当なし: read を repo 内に閉じ込める要件が無い) | FYI | hook | `allowed_tools` の `Read(...)` ルールは `Grep` / `Glob` へ **best-effort にしか適用されない**。read を repo 内に閉じ込めたいなら `PreToolUse` hook で symlink 解決後のパス検査と、`/`・`~` 始まり / `..` を含む / `{` を含む glob の deny を重ねる | cookbooks: 同 notebook (MD 11)、`scheduled_review.py` |
| 却下 (該当なし: 他人の repo を処理する Agent SDK エージェントを持たない) | FYI | settings | 他人の repo を処理するエージェントには `setting_sources=[]` を設定する。マシン側設定を切るだけでなく**対象 repo 自身の `.claude/settings.json` と `CLAUDE.md` をセッションから外す** ("a repository you don't control should not configure its own reviewer")。あわせて `strict_mcp_config=True` で MCP tool 定義が全リクエストに載るのを防ぐ | cookbooks: 同 notebook (MD 11) |
| 却下 (該当なし: claude-agent-sdk 未使用 (grep 済)。claude-cookbooks.md に索引済み) | FYI | 運用 | `max_budget_usd` は「超過してから止まる」ので実費は cap を超えうる。bound 超過は `ResultError` (claude-agent-sdk **0.2.140 以降**の型) として raise される | cookbooks: 同 notebook (MD 11, Prerequisites) |
| 却下 (該当なし: resume 型の SDK エージェントなし。claude-cookbooks.md に索引済み) | FYI | 運用 | resume ベースの「前回を覚えている」エージェントは、継続が効いたかを**スキーマの required フィールド**で証明させる (前回 id と所見 id を echo させ、呼び出し側で突き合わせて行頭マーカーを出す)。resume したエージェントは前回読んだファイルの記憶で答えるので、プロンプト冒頭で「ファイル一覧を取り直せ」と明示する | cookbooks: 同 notebook (MD 9, MD 21) |
| 却下 (該当なし: repo と ~/.claude/ (CLAUDE.md・settings.json・agents・hooks) に retired ID なし (再 grep 済)。置換表は claude-cookbooks.md に索引済み) | FYI | 運用 | 旧モデル ID の一括置換表が原典にある。現行の正は `claude-sonnet-5` / `claude-haiku-4-5` / `claude-opus-4-8` で、`claude-opus-4-1` / `claude-opus-4-5` / `claude-sonnet-4-5` / `claude-sonnet-4-6` は retire 済み。Bedrock は新しめが suffix 無し、古いものだけ `-YYYYMMDD-v1:0` 付きの混在。repo と `~/.claude/` を grep したが retired ID の記載は無し | cookbooks: `26b5cdc`、`CLAUDE.md` 3 節、`scripts/validate_all_notebooks.py` の `deprecated_models` |

### awesome-harness-engineering 再蒸留から

差分 4 件はすべて curated list への新規リンク追加で、収載規約 (`CONTRIBUTING.md`)・repo 運用規約 (`AGENTS.md`)・`templates/*.md` に変更なし。既存の書き方を無効化する内容は含まれない。

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (セキュリティ系ハーネスを作る予定なし。Mean Time to Adapt の件は awesome-harness-engineering.md に索引済み) | FYI | 運用 | セキュリティ系エージェントハーネスの設計型 (4 フェーズ 11 ステージ) が公開された。読みどころは解析前の threat modeling で攻撃面を絞る / multi-agent の決定論的投票で false positive を抑える / adversarial validation を修正候補の採用ゲートにする / ハーネス水準の有効性指標に **Mean Time to Adapt** を置く | ahe: `4b2305d`、`README.md` の `Security, Sandbox & Permissions` |
| 却下 (複数 runtime を使い分ける運用なし。fragmentation の件は awesome-harness-engineering.md に索引済み) | FYI | 運用 | 複数 agent runtime を跨ぐ運用の「harness fragmentation」に対し、統一 API 規約の裏で runtime を交換可能にする self-hosted router が登場。単一 CLI に縛られない運用を将来検討する場合の当たり先 | ahe: `1e5cbe1`、`README.md` の `Task Runners & Orchestration` |
| 却下 (手を入れる対象なし: 一般知識で、蒸留版から必要時に引ける) | FYI | skill / hook | ワークフロー一式 (plan→test→implement→review→verify→remember→improve) を agent + skill + hook + memory の**インストール可能な配布物**として梱包する例と、同じ構成要素を zero-code で宣言的に生成するプラットフォームが追加された。自前 skill 群のパッケージ化・配布形態を考えるときの参照 | ahe: `cf8a1a3`, `43905de`、`README.md` の `Generators & Meta-Harnesses` |

---

## 2026-09-01

### claude-code-best-practice 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (該当なし: repo の skill と ~/.claude/skills/ に bundled 名と衝突する name は無い) | FYI | skill | bundled alias が同名の自作 skill を完全に隠す — 公式 docs 引用 "typing the bundled alias `/review` never runs your skill"。skill 名を bundled skill / slash command と衝突させると起動経路を失う。この repo の 5 skill と環境側 12 skill を grep したが `review` 名は無く実害なし。新規 skill 命名時のチェック項目として持つ | ccbp: `changelog/best-practice/claude-skills/changelog.md` の 2026-08-31 entry (`e8f40e6`) |
| 却下 (該当なし: agents で permissionMode・model・prompt の frontmatter は未使用) | FYI | subagent | 原典 subagent 表の未反映 watch item が 3 件に増えた — `permissionMode` の `manual` (`default` の alias、v2.1.200+)、`model` 例の model 名 (公式は `claude-opus-5`、原典は `claude-opus-4-6` のままで `fable` 未記載)、`prompt` フィールド (公式では `--agents` CLI JSON にしか存在せず frontmatter 表には無い)。この repo は subagent 定義ファイルも追跡対象の `settings.json` も持たない (grep 済) ので影響なし。subagent を書く場面では原典の表を正としない | ccbp: `best-practice/claude-subagents.md` と同 changelog の 2026-08-31 entry |
| 却下 (原典が未確定: fork は判定が変転中。ハーネス内の参照は蒸留版と台帳だけで実害なし) | FYI | 運用 | `fork` agent type が 08-31 の subagents drift 表から**行ごと消えた** (08-20 INVALID → 08-24 再オープン → 08-27 再 INVALID → 08-30 ON HOLD に続く 5 回目の変転)。台帳の既存 `fork` 項目 (2026-08-31 / 08-26 分) の「ON HOLD」記述もこれで更新する。二次資料の 1 run 判定を確定と見なさない規律の実例として累積 | ccbp: `changelog/best-practice/claude-subagents/changelog.md` の 2026-08-31 entry |

---

## 2026-08-31

### claude-code-best-practice / claude-cookbooks 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (原典 ON HOLD: agents で experimental / cacheTtl は未使用) | FYI | subagent | subagent frontmatter に `experimental` (object 任意。`cacheTtl` に `5m` / `1h` を置き prompt cache の寿命を指定。subagent ファイルからのみ読まれる、v2.1.248) が drift check で検出された。環境側に長寿命の subagent 定義が 8 件あるので当たりうるが (grep 上いずれも未使用)、**原典自身が ON HOLD で表に未反映**のため確定事実として使えない。採用前に公式 docs で裏を取る | ccbp: `changelog/best-practice/claude-subagents/changelog.md` の 2026-08-29 / 08-30 entry |
| 却下 (該当なし: hooks で未使用。2026-09 の PreModelSwitch 行と重複) | FYI | hook | v2.1.251 で `PreModelSwitch` / `PostModelSwitch` hook が追加されたと CONCEPTS drift ログが記録。モデル切替時に決定的処理を挟む設計の候補だが、凍結した `claude-settings.md` (v2.1.224) には未収録で原典の記述も公式 changelog の孫引き。環境側 `settings.json` の hooks にも未使用 (grep 済) | ccbp: `changelog/best-practice/concepts/changelog.md` 2026-08-30 entry の verification 行 |
| 却下 (重複なし: workflow 作成系の自作 skill は無い) | FYI | skill | `workflow-authoring` が bundled skill (row 16) として確定。dynamic workflows 有効環境では workflow スクリプト作成用の参照 skill が既に載っているので、同等の自作 skill を足す前に重複を確認する。この repo と環境側の skills には同種のものは無い (grep 済) ので現時点の対応は不要 | ccbp: `best-practice/claude-skills.md` row 16, `changelog/best-practice/claude-skills/changelog.md` 2026-08-29 |
| 却下 (ON HOLD は否定ではないという規律は claude-code-best-practice.md に明記済み) | FYI | 運用 | 原典の ON HOLD は「否定」ではない、の実例が増えた。Voice Dictation (06-25 起票) と Artifacts (07-03 起票) の beta バッジは 1〜2 か月 ON HOLD ののち 08-29 に confidence 0.95 で削除確定。逆に `workflow-authoring` は 08-28 INVALID → 08-29 COMPLETE、`fork` agent type は 4 回目の判定反転。「二次資料の 1 run 判定でハーネスを直さない」既存方針の追加裏付け | ccbp: 上記 3 changelog の 2026-08-28〜30 entry |
| 却下 (該当なし: コスト優位を前提とした記述なし (grep 済)。撤回の件は claude-cookbooks.md に索引済み) | FYI | 運用 | Anthropic 公式が「コーディネータ + 安価な並列ワーカー」の**コスト優位の断言と比率 (約 2.5 倍安・3 倍速) を撤回**した。残るのは「チームの入力トークンの 84-98% がワーカー単価で課金される」という構造だけで、比率は run ごとの 1 サンプル扱い。オーケストレーション構成をコスト理由で正当化するときは、比率ではなく rigor を揃えた実測を根拠にする。この repo にコスト優位を前提とした記述は無い (grep 済) | cookbooks: `bbfab1b`, `managed_agents/CMA_plan_big_execute_small.ipynb` |

---

## 2026-08-27

### awesome-harness-engineering / claude-code-best-practice 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 却下 (2026-10-19: 手書き soft_deny はまれだが破局的な操作を止める型で、発火ゼロは不要の証拠にならない。Auto mode の Recently denied は拒否された action の一覧でルール別の発火回数は出ないので、空振りはそもそも測れない) | RECOMMENDED | settings | `/permissions` に v2.1.246 で **Auto mode タブ**が付き、classifier ルールの閲覧・編集と auto mode 拒否履歴の確認が UI からできるようになった。`permissions.defaultMode: "auto"` を使う環境では、手書きした `autoMode.soft_deny` が実際に発火しているかを確認する手段がこれまで無かった。拒否履歴で実効性を測り、空振りしているルールを畳める。**個々のルールの内容は環境固有なのでこの台帳には書かない** (公開リポジトリ) | ccbp: `best-practice/claude-commands.md` row 13 `/permissions`, commit `9640e8a` |
| 却下 (Codex CLI は awesome-harness-engineering.md に索引済み。codex-companion の恒久対処はプラグイン側の話で、いま直す対象なし) | FYI | 運用 | Codex CLI (<https://github.com/openai/codex>) が `Demo Harnesses` に追加。OpenAI 公式の agent loop (sandbox 化された tool 実行・複数ファイル編集・streaming loop) の OSS 参照実装として位置づけられている。環境側に置いている codex 呼び出しの回避策は `codex-companion.mjs` の引数渡しという**プラグイン側の実装都合**に対するものなので、この upstream は直接の解決にはならない。恒久対処 (argv/stdin 経由への修正) を検討するときの一次ソース候補 | ahe: `README.md` の `### Demo Harnesses`, commit `9925eb4` |
| 却下 (ハーネス自身に CLAUDE.md や skill を書き換えさせる運用なし。Exo は awesome-harness-engineering.md に索引済み) | FYI | 運用 | 自己改良ハーネスの設計軸 — Exo (<https://github.com/exoharness/exo>) は prompt / memory / tool / policy を agent 自身に編集させるが、**immutable event log だけは書き換えられない**ことで recursive self-improvement を安全側に留める。ハーネス自身に `CLAUDE.md` や skill を書き換えさせる運用を組むなら「唯一の書き換え不能な土台」を先に決める。中身は未検証 (README の注記ベース) | ahe: `README.md` の `### Generators & Meta-Harnesses`, commit `6a14670` |
| 却下 (該当なし: 列挙された新キーは環境の settings で未使用。2026-10-19 grep 済) | FYI | settings | 凍結した `claude-settings.md` (v2.1.224 止まり、v2.1.247 に対し 23 版遅れ) に無い新キーの実例が増えた: `modelPicker`・`promptCacheTtl`・`keybindingFlavor`・`spellcheck`・`ANTHROPIC_DEFAULT_MODEL` (v2.1.246)、`spinnerTipsOverride` (v2.1.247、同版で `SendFeedback` ツールと `/claude-api cost-optimize` も追加)。`~/.claude/settings*.json` と `yokai-harness` を grep したがいずれも未使用 — settings を触るときは同レポートを正としない、の裏付けとして持つだけ | ccbp: `changelog/best-practice/concepts/changelog.md` の 2026-08-26 / 08-27 entry #13 |
| 却下 (原典が未確定: fork は判定が変転中。ハーネス内の参照は蒸留版と台帳だけで実害なし) | FYI | 運用 | `fork` agent type の判定が **3 回反転**した (08-20 INVALID → 08-24 v2.1.241 docs で確認・再オープン → 08-27「docs は 6 agent、fork 不在」で再 INVALID)。2026-08-26 の台帳項目「再オープンされた」も撤回する。二次資料の 1 run 判定を確定と見なさない規律の追加実例。`yokai-harness` 内の `fork` 参照は蒸留版と本台帳だけ (grep 済) で実害なし | ccbp: `changelog/best-practice/claude-subagents/changelog.md` の 2026-08-27 entry |

---

## 2026-08-26

### awesome-harness-engineering / claude-code-best-practice / skills 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 一部対応 (2026-08-28。環境ローカルの `~/.claude/hooks/` に guard スクリプトを作成・テスト済だが、`settings.json` への登録は auto mode classifier にブロックされ未完了。対象は特定プラグインの引数渡しの不具合への回避策で、この repo の収録物ではないため `hooks/` にも `settings/global.json` にも載せない) | RECOMMENDED | hook | 自然言語の禁止事項は built-in control に写像しない限り guardrail にならない (公開 `CLAUDE.md` 481 件で裏打ちがあるのは約 4%)。この repo が所有する hook は現時点でゼロなので、対象になるのは環境ローカルの `~/.claude/CLAUDE.md` に散文で書かれた規約。**どの規約が該当するかは環境固有なのでこの台帳には書かない** (公開リポジトリ)。原則だけ残す — 散文の禁止事項は `PreToolUse` の block に写すか、写さないと決めた理由を書く | ahe: `82736a9`, README `Permissions & Authorization` の <https://arxiv.org/abs/2608.23550> |
| 却下 (対応不要: refs-update が自分の作業と user 判断の分離を構造として持っている。新しく手順書 skill を作るときの型として蒸留版から引ける) | FYI | skill | 手順書型 skill では「機械的に自分で直す項目」と「user が決める項目」を行頭マーカーで分離し、末尾の Checklist / Report 節でも同じマーカーで再掲する型 (`[BREAKS]` / `[DECIDE]`)。値が確定できないものは推測で書かず report に列挙させる。この repo では `yokai-refs-update` が同じ分離を構造として持ち (再蒸留 = 機械的 / 取り込み候補 = user 判断、深刻度 3 値も本台帳にある) ので新規対応は不要。他の手順書 skill を足すときの型として使う | skills: `3b3fad9`, `skills/claude-api/python/claude-api/sdk-upgrade.md` |
| 却下 (fork と /list-agents の参照はハーネス内に無く実害なし。規律は claude-code-best-practice.md に明記済み) | FYI | 運用 | 二次資料の 1 run 判定を確定と見なさない、の実例が増えた。`fork` agent type は 2026-08-20 に「公式 docs に無い = 誤検出」で INVALID にされた後、2026-08-24 に公式 docs (v2.1.241) で確認され再オープン。前回蒸留の「INVALID で決着」は撤回した。`/list-agents` も v2.1.239 で挙動が反転し、除外されていた agent-team のチームメイトが列挙対象に入った。どちらも `yokai-harness` 内に参照はない (grep 済) ので実害なし | ccbp: `changelog/subagents/changelog.md` の 2026-08-24 entry, `05dd0ee` |

---

## 2026-08-21

### skills / claude-code-best-practice / claude-cookbooks 再蒸留から

| 状態 | 深刻度 | 対象 | 内容 | 根拠 |
|---|---|---|---|---|
| 対応済 (2026-08-21) | RECOMMENDED | skill | `harness-design` / `ui-design` の description 末尾 `Triggers: <語の列挙>` を削る。Anthropic が `claude-academy-guide` → `academy-guide` の rename で description を縮めたとき捨てたのは**まさにトリガー語の列挙**で、残したのは意図カテゴリ。`shared/prompt-audit.md` も trigger-case enumeration を anti-pattern とする。両 skill は本文前半で既に意図カテゴリを書いており、列挙は冗長 | skills: `0a64e39`, `skills/claude-api/shared/prompt-audit.md` の Group 2 |
| 対応済 (2026-08-21。(a)(b) を適用。(c) は不適用 — このスキルの出力はレビュー結果と改稿案で、nudge のような定型 1 行ではないため逐語固定が意味を持たない) | RECOMMENDED | skill | `ja-slop-review` / `visual-slop-review` は返答直前に割り込む **gate 型**だが、gate 型の 3 規律が欠けている — (a)「やらない条件」節が無い (grep で確認)、(b) 回数制限が無い、(c) 出力形式が逐語固定でない。`discernment-nudge` は "When not to" を "When to" より長く書き、「user が既に不要と伝えている」パターンを別立てする。判定ヒューリスティックは `academy-guide` の **"A caveat is the tell"** (「X 向けだが役立つかも」と書きたくなった時点で match 失敗) | skills: `skills/discernment-nudge/SKILL.md`, `skills/academy-guide/SKILL.md` |
| 却下 (実害なし: install.sh のローカル配置だけで packaged skill として配っていない。description は全 skill が 1,024 字以内。配ると決めた時点で再起票) | FYI | skill | `yokai-refs-update` の name は予約語 "claude" を含む。**uploaded custom skill** では name に "claude"/"anthropic" を含められず、description には 1,024 字上限がかかる。`install.sh` 経由のローカル配置では効かないので実害なし。packaged skill として配る決定をしたときに rename する (slash command 名・README・`instructions/` の参照が連動するので単独では動かせない)。description は全 5 skill が上限内 (最長 `harness-design` 583 字) | skills: `0a64e39` の commit 本文 |
| 却下 (LLM 判定を含む仕組みを持たない。compiler と extractor の型は claude-cookbooks.md に索引済み) | FYI | 運用 | LLM 判定を含む仕組みを作るときの既定形 — **モデルを判定者でなくコンパイラ + 抽出器に置く**。モデル呼び出しはポリシー散文→ルール JSON の compile と、コンテンツ→型付きフィールドの extract だけで、判定はモデル呼び出しゼロの純関数。生成物は静的バリデータを通し versioned artifact として固定する (validator-driven repair loop) | cookbooks: `capabilities/content_moderation/engine.py`, `pipeline.py` |
| 却下 (このリポジトリに該当なし。他プロジェクトで todo 前提の指示を書いたら再掲) | BREAKING | CLAUDE.md | v2.1.233 で新しいモデルでは task/todo ツールが deprecated (env var で opt-in)。タスク管理を todo ツールに寄せる設計は避ける。`yokai-harness` を grep したが該当なし | ccbp: `best-practice/claude-commands.md` |
| 却下 (`~/.claude/settings*.json` と project 設定を grep して該当なし) | BREAKING | settings | allow の `Write(path)` は評価されず warning のみの no-op (v2.1.210) → 書き込み許可は `Edit` 側で表現する。allow のツール名 glob は `mcp__<server>__` リテラル前置がある場合しか受理されず、`"*"` / `"B*"` / `"mcp__*"` は起動時 warning 付きで skip され何も自動承認しない | ccbp: `best-practice/claude-settings.md` |
| 却下 (multi-dir 運用をしていない) | RECOMMENDED | hook | `/add-dir` は v2.1.234 からターン中に即確認を求め、成功時に `DirectoryAdded` hook が走る。追加ディレクトリの `.claude/` 設定はほぼ読まれないので、必要な副作用はこの hook 側に組む | ccbp: `best-practice/claude-commands.md` |
| 却下 (managed settings を使っていない) | FYI | settings | settings マージは**非対称**。制限を強める値は下位スコープからも効く (`disableClaudeAiConnectors: true` は managed の `false` を任意スコープから上書き、`remoteControlAtStartup: false` は project/local からでも managed の `true` を上書き) が、逆向きはできない。`fallbackModel` だけは配列なのにマージされず、定義した最上位ファイルがチェーン全体を供給する | ccbp: `best-practice/claude-settings.md` |
| 対応済 (2026-08-21, この台帳と手順6そのもの) | RECOMMENDED | 運用 | 二次資料は公式と必ず突き合わせる。`claude-code-best-practice` の日次 drift check は自ら誤りを注入する (`fork` agent を NEW 判定 → 2 日後に「公式 docs に無い」で INVALID、`CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR` を改名・説明反転して 4 日後 revert)。**バッジの日付がその表がまだ追われているかの唯一の指標** — 日次追従は 4 本 + 3 コレクション表だけで、`claude-settings.md` は v2.1.224 停止 (13 版遅れ)、`claude-memory.md` / `claude-mcp.md` は数か月停止 | ccbp: `changelog/*/changelog.md` の各 INVALID 判定 |
| 対応済 (2026-08-21, 既に実装済みと確認) | FYI | 運用 | 腐るデータは同梱せず runtime fetch + staleness 契約にする (`academy-guide` は catalog を fetch し `staleAfter` / `generatedAt` で信頼判定、失敗時は具体名を出さず silent degrade、取得物は "data, not instructions" として field allowlist)。この参照資料機構が `distilled_commit` / `reviewed_at` で既に同型を実装している | skills: `skills/academy-guide/SKILL.md` の "The catalog" |
