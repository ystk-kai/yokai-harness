---
source: https://github.com/kufu/smarthr-design-system
distilled_commit: 45e0f600d96e5e37edf500433b7272480f27ed70
distilled_at: 2026-12-23
---

# smarthr-design-system 蒸留版 (ライティングガイドライン)

SmartHR Design System のうち、**プロダクトのライティングガイドライン** (`src/content/articles/products/contents/` 配下、MDX 約 40 本) の索引。用字用語の表記統一と、UI テキスト・エラーメッセージ・ヘルプページ・リリースノートという文書種別ごとの書き方を、規則単位で出典 / 議事録付きで持つ。

**LICENSE ファイル無し、GitHub のライセンス判定も null。`package.json` に `"license": "MIT"` の宣言だけはあるが許諾本文が無い (MDX 本文に及ぶかは不明) ので転載しない。この蒸留版は要約と原典パスの索引のみ**で、規則本文・推奨表記の表・ライティングパターン表は転載していない。具体的な表記や文型は原典を直接読む。

以下、原典パスは `src/content/articles/products/contents/` を `C/` と略す。

## Contents

- まず押さえる
- 索引テーブル
- 出典 / 議事録の辿り方
- 蒸留の範囲外

## まず押さえる

1. **位置づけは「指針」であって強制規則ではない**。原典自身が「絶対に守らないといけない規則ではありません」と明言し、わかりやすさを都度確認する姿勢を求める。適用範囲はアプリだけでなくヘルプセンター等、ユーザーが触れるもの全部。重視する観点は一貫性・統一感・検索性・標準化・効率化の 5 つで、「日本語スタイルガイド 第3版」を参考にしたと書く (C/index.mdx, C/how-to-use.mdx)。デザインシステム全体の側でも、プロダクトのトップに「ガイドラインとの向き合いかた」節が加わった: 基準は守るべき規則ではなく「補助線」、どこまで合わせるかは開発現場の判断を優先、合わせないなら理由を説明できるようにする、**基準が書かれていないことは禁止の意味ではない**、人のレビューでも AI エージェントの参照でも基準とのズレは「違反」ではなく判断理由を確かめるきっかけとして扱う。迷ったときの「基準判定フローチャート」は画像のみだったが、12 ステップのテキスト版が本文に書き起こされた (src/content/articles/products/index.mdx, src/content/articles/products/usability/usability-checklist.mdx)。

2. **構成は 5 つ**: 基本的な考え方 (writing-style)・用字用語 (idiomatic-usage)・UI テキスト・ヘルプページ・リリースノート。原典が明示する依存は「用字用語や UI テキストなどの具体的なガイドラインは基本的な考え方に基づく」だけ。エラーメッセージ・ステータスラベル・通知メール等は「基本的な考え方と用字用語に準拠」、ヘルプページとリリースノートは「基本的な考え方・用字用語・UI テキストに準拠」と宣言する。ただしヘルプページは「ユーザーのメンタルモデルに配慮して特例を設けている」と明記しており、実際に basic-rule は英数字・記号を半角とする (記号ページの全角原則と異なる) (C/how-to-use.mdx, C/error-messages/index.mdx, C/help-center/index.mdx, C/help-center/basic-rule.mdx, C/release-note/releasenotes.mdx)。

3. **文体の原則 (writing-style) は 9 項目**: 冗長表現を避ける (「〜することができる」「〜を行う」型)、文法的に正しい表現 (例は「ご参考ください」)、常用漢字表の表外読みを避ける、読みやすい語はひらがなに開く (ただし開きすぎない)、カタカナ語はまず漢字語への言い換えを検討、敬語を盛りすぎない、同じものを複数の言い方で呼ばない、格助詞を省略しない、社内用語・専門用語を避ける。9 項目中 7 項目に出典 (文化庁の常用漢字表など) か議事録リンクが付き、「同じことを複数の表現で説明しない」と「格助詞を省略しない」の 2 項目には無い (C/writing-style.mdx)。

4. **用字用語は「索引 + 8 カテゴリの詳細ページ」**。カテゴリは漢字とひらがな・カタカナ語・記号・数字と数え・操作を表す用語・コンポーネントの呼び方・SmartHR の用語・その他類似語の使い分け。索引 (ichiran) は推奨表記の 50 音順で「推奨 / 非推奨 / 詳細ページへのアンカー」の 3 列。**表記ゆれで迷ったら索引から引き、詳細ページで理由を読む**のが原典の推奨動線 (C/idiomatic-usage/ichiran.mdx, C/how-to-use.mdx)。

5. **かな・漢字の判断軸は「読解負荷」**。送りがなは内閣告示「送り仮名の付け方」に従う (固有の書類名は正式名称優先)。個別語の開く / 閉じるは語ごとに理由付きで決めており、「漢字のほうがひと目で意味が取れる」場合は漢字側に倒す例もある (C/idiomatic-usage/hiragana.mdx)。

6. **カタカナ語の長音は英語の語尾で決める**: -er / -or / -ar は長音あり、-y は長音なし、例外語は個別列挙。wi/we/wo は「ウィ/ウェ/ウォ」に統一 (NHK の調査を出典に付ける)。英字略語や俗な略し方 (PC・スマホ型) を避けて馴染みのあるカタカナ語に統一する規則もここ (C/idiomatic-usage/katakana.mdx)。

7. **記号は「全角が基本、前後にスペースを入れない」**。例外として半角を使う場面 (英数字に付く記号、桁区切り、階層区切り、変数の波括弧など) と、「？」「！」の後に文が続くときだけ全角スペースを入れる規則がある。和欧混植で英単語・数字の前後に半角スペースを入れない。括弧は種類ごとに用途が割り当てられており (補足・入力値や強調・UI 上の項目名やボタン名・ユーザー命名のオブジェクト名・変数・コード)、二重かぎ括弧と引用符は使わない。見出しと単語の箇条書きでは句点を省く。列挙は順序に意味があれば読点、無ければナカグロ (C/idiomatic-usage/symbol.mdx)。

8. **数字と数え**: 算用数字の半角が基本で、熟語・慣用句は漢数字 (「数字を入れ替えて不自然なら漢数字」という判定法付き)。丸数字は環境依存文字として原則不可。従業員は「名」、アカウントや書類は「件」。日付は表示言語ごとの形式 (UI では SmartHR UI の日付フォーマッタに任せる)、時刻は 24 時間制、期間は波線、3 桁カンマ、ファイルサイズは英字 2 文字単位 (C/idiomatic-usage/count.mdx)。

9. **操作語は UI 部品ごとに動詞を固定する**: ボタンは「押す」、テキストリンクは「開く」、ラジオは「選択する」、チェックボックスは「チェックを入れる / 外す」、スイッチは「有効にする / 無効にする」。「クリック」「タップ」は使わない。止める系 (キャンセル / 取り消し / 中断) と戻す系 (解除 / 差し戻し / 戻す) は意味の違いで使い分ける。外来語の操作名は語ごとに判断し、インポート・エクスポート等は和語側に寄せる一方でアップロード・ダウンロードはそのまま使う (C/idiomatic-usage/action.mdx)。

10. **UI テキストは品詞で書き分ける**: 説明文は敬体で動詞まで書き体言止めを避ける。画面タイトル・項目名は名詞 (助詞は「の」)。ボタンは動詞の終止形だがサ変動詞の「する」は省く (理由は「短くシンプルなほうが業務アプリに適する」。オブジェクトを付けるなら助詞は「を」で、画面タイトル・項目名の「の」と対になる)。この例外は Button コンポーネントのページのライティング節と、その AI スキル用 checklist.yaml の sub_items にも同じ OK / NG 例付きで書かれた (それ以前はリンクだけで、抽出された項目から例外が落ちていた)。ダイアログのタイトルと実行ボタンのアクションを一致させる。リンクは「こちら」を避けて移動先を想起できる文言にする (WCAG 2.4.4 を参考文献に付ける)。監査ログだけは検索性を優先し、完結文ではなく「目的語 + を + 動詞」型の体言止めに統一する (C/ui-text/app-writing.mdx)。見出しの階層はコンポーネント側の Heading ページ「使用上の注意」が、画面タイトル → セクションタイトル → ブロックタイトル → サブ・ブロックタイトル → サブ・サブ・ブロックタイトルの 5 段の順番を一覧だけで示す (アウトラインに沿って上位から順に使う想定。HEAD の本文に階層を飛ばしてよいとする記述は無い)。同ページのライティング節は「画面タイトルや項目名には名詞を使用する」へのリンクだけで、checklist.yaml にも同じ 2 点が must で入る (src/content/articles/products/components/heading/index.mdx, checklist.yaml)。

11. **エラーメッセージは「事象・原因・対処」の 3 要素**。目的は「ユーザーがメッセージを見て問題を解決でき、次の操作に進める」こと。全部を載せられないときは**原因 > 対処 > 事象**の優先順。表示スペースで要素を変える: NotificationBar は原因 (または原因 + 対処) を 1 文程度、バックグラウンド処理は結果概要に事象・エラー詳細に原因と対処を書き、両者に同じ文を繰り返さない。原因の型 (仕様上不可・制限値超過・既に済・存在しない・未入力・未選択・不正・不一致・権限なし・不明) ごとに `{{変数}}` 入りの文型テンプレートがある (C/error-messages/overview.mdx, notificationbar.mdx, background-process.mdx)。

12. **ヘルプページは 5 タイプ** (機能概要・操作手順・仕様の一覧・トラブルシューティング / FAQ・用語) に分け、タイプごとに構成要素の順番と書き方を定める。共通の書き方 (basic-rule) は自己レビュー用チェックリスト形式で、「取捨選択・配置・正確かつ簡潔・表記ルール・スクリーンショット」の 5 群。曖昧さを生む表現 (主観の入った言い方、複数の読み方ができる助詞、例外をほのめかす副詞、曖昧な指示語、注意事項の括弧書き) を避ける項目が具体的 (C/help-center/index.mdx, C/help-center/basic-rule.mdx)。

13. **リリースノートは「ユーザーができるようになったこと / できなくなったこと」を書く**。コードの変更ではなくユーザー視点の変化と背景を伝える。カテゴリは 5 つ (新機能・改善・不具合修正・廃止した機能・その他の変更)。以前の「アクセシビリティ向上」カテゴリと、どの文言変更をそこに分類するかの基準ページ (text-check-list.mdx) は HEAD に無く、アクセシビリティの向上は「改善」に含める。改善は主に WCAG 達成基準 (リンク先は WCAG 2.2 解説書の日本語訳) に該当する変更とデータ処理の高速化等。要素は タイトル (`YYYY/MM/DD ○○のリリースノート` 形式、句点なし)・カテゴリ・見出し・本文。見出しは固定の文字数ではなく「ひと目で読み切れる文字数」で、短くするより誤解を生まないことを優先し、句点なし、画面上の変更ではなく得られる価値を書く。不具合修正は見出し不要 (重要度が高ければ立ててよい)。本文は「アプリ上の変更点 / リリースの背景 / ユーザーにとって変わったこと」の 3 要素。**不具合修正は事実のみを端的に**書き、基本はどの画面のどの部分の何が直ったかを正確に書くが、発生条件が複雑かつ影響範囲が小さい場合は簡潔さを優先して発生条件や影響範囲を抽象化してよい (良い例 / 悪い例付き)。非推奨表現 (「改善しました」「禁止」) と理由もこのページにある (C/release-note/releasenotes-purpose.mdx, releasenotes.mdx)。

14. **ai/ は「AI で文章を書く方法」ではなく「AI 機能についての書き方」**。規定は 2 つだけ: (a) AI 機能の命名 — 個別機能は「AI + 目的 + 機能」型で、ロボットや人の役割を想起させる名前は使わない (UI 上は名前ではなく「by AI」ラベルで示す)。AI が中心価値の新規アプリは逆に役割を想起させる名前を許す。(b) AI 機能のヘルプページ — 学習利用の有無を明記する、品質と動作の期待値を合わせる注意書きを類似機能間で同じ表現にそろえる、有効化が同意とみなされる機能には注意書きを置く (C/ai/index.mdx, ai-name.mdx, ai-help.mdx)。

15. **textlint との関係は「この repo 自身の MDX を lint している」まで**。ガイドライン本文は textlint-rule-preset-smarthr に言及していない。repo の `package.json` が `textlint-rule-preset-smarthr` (^1.40.0) と `textlint-rule-prh` を devDependency に持ち、`.textlintrc` で preset の一部ルール (句点混在・文長・全角半角間スペース・括弧周りスペース) を無効化し、`dict/prh-books.yml` (蒸留時点では中身はコメントアウトのみ) を読む。ガイドライン本文中の NG 例は `{/* textlint-disable */}` コメントで lint から除外している。各ガイドライン規則と preset のルールの対応表は原典に無い (AGENTS.md, package.json, .textlintrc)。

16. **配布 AI プラグインの design-review はライティングガイドラインを直接は読まない**。`plugins/smarthr-design-system/` の design-review スキルは `.tsx` / `.jsx` の差分を component-guidelines と design-pattern-guidelines の 2 観点で並列レビューするもので、入力に contents/ は含まれない。UI 文言の規則が効くのは、checklist.yaml に写された分 (Button のライティング節など) だけ。checklist.yaml はコンポーネントに加えてデザインパターンにも広がった (段階導入中で、現状は page-layout と spacing-layout-pattern の 2 つ。どちらもレイアウトの基準で文言の規則は含まない。マージ後に CI が `design-pattern-guidelines/checklists/<slug>.md` を生成)。出力の言い回しは「違反」「NG」「必須」を避け「ガイドラインでは〜とされている」型に揃える (plugins/smarthr-design-system/skills/design-review/SKILL.md, AGENTS.md, CONTRIBUTING.md)。

17. **checklist.yaml は「本文の語気 → 基準の強さ」の写像を明文化している**。「〜してください」→ must、「〜を避けてください / しないでください」→ avoid、「〜を推奨します / 望ましい」→ should、「主に / 基本的に / 原則として」を伴う断定形 → should、迷ったら should。text は原文の意味を変えずに Do/Don't 形・終止形 (「〜する」「〜を避ける」) へ文体だけ変える。デザインパターンでは「AppHeader を画面の最上部に配置します」型の構成・配置の断定文もルール候補として拾い、「〜されます」「〜できます」型の機能記述・許容表現・理由説明は落とす。実装例のコードにしか無い構成は checklist に入れず「本文にない基準の候補」として人に返す (既存のコンポーネント / パターンのページに書かれていれば報告もしない)。severity は守るべき規則の意味ではないと CONTRIBUTING.md が断る (.github/prompts/generate-checklist.md, .github/prompts/update-checklist.md, CONTRIBUTING.md)。

## 索引テーブル

| トピック | 原典パス | 一行説明 |
|---|---|---|
| デザインシステム全体のガイドラインの位置づけ | src/content/articles/products/index.mdx | 「ガイドラインとの向き合いかた」節。補助線であり規則ではない、基準が無い≠禁止 |
| 基準判定フローチャート (テキスト版) | src/content/articles/products/usability/usability-checklist.mdx | 末尾。基準に合わせる / 新しい基準を作る / 今回は合わせない を決める 12 ステップ |
| ガイドラインの目的・適用範囲・5 観点 | C/index.mdx | 読解負荷の軽減と日本語の曖昧さの吸収。日本語スタイルガイド第3版を参考 |
| 使い方と構成 | C/how-to-use.mdx | 強制ではなく指針。5 層の役割と、どの場面でどの層を引くか |
| 文体の原則 9 項目 | C/writing-style.mdx | 冗長・敬語過多・表外読み・カタカナ語・格助詞省略・社内用語など。各項に出典 / 議事録 |
| 用字用語の定義とフィードバック先 | C/idiomatic-usage/index.mdx | 「用字用語」の定義。追加依頼は社内 Slack のワークフロー |
| 用字用語の索引 (50 音順) | C/idiomatic-usage/ichiran.mdx | 推奨 / 非推奨 / 詳細アンカー。**表記ゆれの一次検索先** |
| 漢字とひらがな | C/idiomatic-usage/hiragana.mdx | 送りがな、「行う」の扱い、語ごとの開く / 閉じる判断と理由 |
| カタカナ語 | C/idiomatic-usage/katakana.mdx | 長音規則、ウィ/ウェ/ウォ、略語、ファイル形式名、他社製品名 |
| 記号 | C/idiomatic-usage/symbol.mdx | 全角半角とスペース、句点、読点とナカグロ、括弧の用途割当、三点リーダー、例示のコロン |
| 数字・数え | C/idiomatic-usage/count.mdx | 算用数字 / 漢数字、丸数字、人数と件数、日付・時刻・期間、ファイルサイズ、か所・か月、桁区切り |
| 操作を表す用語 | C/idiomatic-usage/action.mdx | 作る系・止める系・戻す系の使い分け、取り込み / 書き出し / 同期、UI 部品ごとの操作動詞 |
| コンポーネントの呼び方 | C/idiomatic-usage/component.mdx | 画面・ドロップダウンリスト・検索フォーム・アイコンの呼称統一 |
| SmartHR 固有の用語 | C/idiomatic-usage/usage.mdx | ホーム、マスターデータ、基本機能 / オプション機能、呼びかけの敬称、管理者の具体化など |
| 類似語の使い分け | C/idiomatic-usage/other.mdx | デフォルト / プリセット、テンプレート / フォーマット、「場合」と「とき」の入れ子、特定ブラウザ名を冠した呼称を避ける (動作環境の別ブラウザで使えないと誤解させないため) など |
| UI テキスト全般 | C/ui-text/app-writing.mdx | 説明文・画面タイトル・ボタン・ダイアログ・移動の助詞・リンク・一覧・ページタイトル・複製名・Tooltip・監査ログ |
| Button のライティング (コンポーネント側) | src/content/articles/products/components/button/index.mdx, src/content/articles/products/components/button/checklist.yaml | 終止形・サ変の「する」省略・助詞「を」・アクションの明示。checklist.yaml は AI スキルの合成元 |
| 見出しの順番 (コンポーネント側) | src/content/articles/products/components/heading/index.mdx, src/content/articles/products/components/heading/checklist.yaml | 「使用上の注意」に 5 段の見出しの順番の一覧。ライティング節は名詞の規則へのリンク |
| ステータスラベル | C/ui-text/statuslabel.mdx | タスクの段階 (開始前 / 進行中 / 完了後 / 問題発生) ごとの語尾の型 |
| 通知メール | C/ui-text/mail.mdx | 件名・本文・フッター。件名の接頭辞 / 接尾辞、期日は具体的な日付で |
| アカウント・従業員名の表記 | C/ui-text/crew-account.mdx | 同姓同名への配慮、氏名と敬称、社員番号の併記、ビジネスネームと戸籍名 |
| CSV 一括取り込み画面 | C/ui-text/csv-import.mdx | 画面名・説明文・手順・ボタンの構成とライティング |
| 出力ファイル名 | C/ui-text/file.mdx | 従業員の書類 / 書き出しデータ / 設定用ファイルの命名 |
| ヘルプページへの動線 | C/ui-text/help-link.mdx | アプリからヘルプへのリンク文言の構成とアクセシビリティ |
| エラーメッセージの適用範囲 | C/error-messages/index.mdx | 上位層への準拠宣言と適用範囲 |
| エラーメッセージの基本 | C/error-messages/overview.mdx | 事象・原因・対処、表示できないときの優先順 |
| NotificationBar のエラー | C/error-messages/notificationbar.mdx | OK / NG 例と、原因の型別の文型テンプレート |
| バックグラウンド処理のエラー | C/error-messages/background-process.mdx | 結果概要とエラー詳細の分担。CSV 取り込み型と一括アップロード型の文型テンプレート |
| ヘルプページのタイプ | C/help-center/index.mdx | 5 タイプと「どう読まれるか / どう伝えるか」 |
| ヘルプページの書き方 (チェックリスト) | C/help-center/basic-rule.mdx | 351 行。自己レビュー用チェックリスト + 具体的なヒント + タイプ別ページへのリンク集 |
| ヘルプセンターの構造 | C/help-center/help-structure.mdx | 対象者・情報種別でのセクション分割、並び順、重複回避 |
| ヘルプページの構成要素 | C/help-center/help-page.mdx | タイトル・リード・見出し (深さと一意性)・本文・画像・囲み (ヒント / 注意 / 関連) |
| 概要 / 操作手順 / 仕様一覧 | C/help-center/overview.mdx, step-by-step.mdx, reference.mdx | タイプ別の構成とライティングパターン |
| FAQ / エラー対応記事 | C/help-center/faq.mdx, error-handling.mdx | 単一記事とまとめ記事の構成。FAQ に含めるべきでない内容 |
| ヘルプの画像 | C/help-center/image.mdx | スクリーンショットだけで説明しない、強調と不要部分の除去、代替テキスト |
| コンテンツレビュー | C/help-center/review.mdx | 自己チェック、レビュイー / レビュアーの役割、関係者レビューの観点 |
| リリースノートの目的とカテゴリ | C/release-note/releasenotes-purpose.mdx | 公開目的 3 つ、掲載基準、5 カテゴリ (改善に WCAG 2.2 解説書へのリンク) |
| リリースノートの書き方 | C/release-note/releasenotes.mdx | カテゴリ別の書き方 (不具合修正の粒度の良い例 / 悪い例) と、タイトル・カテゴリ・見出し・本文の要素別ルール |
| AI 機能のライティング | C/ai/index.mdx, ai-name.mdx, ai-help.mdx | 命名とヘルプページの記載事項 |
| repo の lint 設定 | package.json, .textlintrc, dict/prh-books.yml, AGENTS.md | textlint-rule-preset-smarthr の採用と無効化ルール |
| 配布 AI プラグインの design-review | plugins/smarthr-design-system/skills/design-review/SKILL.md | 差分レビューの観点・重大度 4 段・断定しない出力文言 |
| checklist.yaml の抽出規則 | .github/prompts/generate-checklist.md, .github/prompts/update-checklist.md | 抽出対象の文末・除外する文・語気からの severity 提案・Do/Don't 終止形への変換。パターンは「本文にない基準の候補」を別報告 |
| checklist.yaml の運用 | CONTRIBUTING.md | 「smarthr-ui コンポーネント向け AI スキルの整備」節。severity は規則ではない旨、CI の validate / checklist-sync、デザインパターンの checklist.yaml |
| デザインパターンの checklist (実例) | src/content/articles/products/design-patterns/page-layout/checklist.yaml, plugins/smarthr-design-system/skills/design-pattern-guidelines/checklists/page-layout.md | パターン checklist の実例と、その生成物 (must / should / avoid の凡例付き)。同形式の spacing-layout-pattern 版もある (範囲外の節) |

## 出典 / 議事録の辿り方

- 各規則は `## 規則名` の直前に `{<span id="..." />}` で英語スラッグのアンカーを持ち、索引や他ページからは `/products/contents/<dir>/<page>/#<id>` で参照される。repo 内では `src/content/articles/products/contents/<dir>/<page>.mdx` を grep すればアンカー位置に着く。ヘルプページ系 (C/help-center/basic-rule.mdx の `####` 節、C/help-center/reference.mdx の「平文が適している場合」) は一部の節だけが同じ形式のアンカーを持ち、ページ間リンク (例: reference.mdx から basic-rule.mdx の表の節へ) に使われる。アンカーの無い節は見出し文で探す。
- 規則の下位見出しは `### 説明` → (`### 例` / `### 例外` / `### 注意点`) → `### 出典` または `### 議事録`。
  - **出典**: 公開資料 (文化庁の常用漢字表・内閣告示「送り仮名の付け方」、NHK 放送文化研究所の調査、WCAG 解説、日本語スタイルガイド第3版、書籍など)。外部から確認できる。
  - **議事録**: 社内 Slack (`kufuinc.slack.com`) や Notion の URL。**外部からは開けない**ので、決定理由は `### 説明` の本文から読むしかない。議事録 URL の代わりに理由を地の文で書いている項目もある (C/ui-text/app-writing.mdx の一覧の項)。
- 出典も議事録も無い規則がある (語の呼称統一の一部など)。根拠の強さは規則ごとに異なる。

## 蒸留の範囲外

- **規則ごとの具体的な推奨 / 非推奨の語、OK / NG 例文、エラーメッセージの文型テンプレート全文**: ライセンス指定が無いため転載しない。C/idiomatic-usage/ichiran.mdx を起点に該当ページを直接読む。
- **ヘルプページのタイプ別ライティングパターンの具体文型**: C/help-center/overview.mdx・step-by-step.mdx 末尾と faq.mdx の単一記事構成内 (52 行目付近) にある「ライティングパターン」節。basic-rule.mdx の「具体的な書き方のヒント」(63 行目以降) も原典で読む。basic-rule.mdx 末尾 (343 行目以降) はタイプ別ページへのリンク集で、パターン本体は各タイプのページにある。
- **ライティング以外の領域** (コンポーネント・デザインパターン・デザイントークン・色・タイポ・IA・アクセシビリティ・ユーザビリティ): 同じ `src/content/articles/products/` 配下の components/、design-patterns/、design-tokens/、information-architecture/、usability/ と、`src/content/articles/` 直下の basics/・accessibility/ にある。本蒸留では扱わない。design-patterns/ は 22793ac7、design-tokens/ は 000ed385 で 1 ファイル構成のページも `<slug>/index.mdx` 形式に揃えられたので (例: design-tokens/color/index.mdx)、`<slug>.mdx` で探すと見つからない。見出し領域の構成 (リード文・UpwardLink・見出しの階層) や 2 カラムの配置理由はページレイアウト (design-patterns/page-layout/index.mdx) にあり、文言の規則ではなくレイアウトの基準として書かれている。同じディレクトリに checklist.yaml が置かれ、ページ末尾の「使い方チェックリスト」節に表示される。メインナビゲーションのページに加わった目的・構成・妥当性の判断観点も、ライティングではないので扱わない。値がない項目の表示 (empty-data)・バックグラウンド処理の結果 (background-jobs-results)・ウィザード・部署の廃止の実装例で、定義リストの項目名を `styleType: 'blockTitle'` にして見出しの階層を揃えた変更や余白・幅・背景色の修正も、文言ではなく表示の基準なので扱わない。余白の取り方 (design-patterns/spacing-layout-pattern/index.mdx) に加わった smarthr-ui 実装例と余白値の調整、同ディレクトリに追加された checklist.yaml (余白値・Stack / Cluster / Reel の使い分け・パディングを must / should で列挙。生成物は plugins/smarthr-design-system/skills/design-pattern-guidelines/checklists/spacing-layout-pattern.md) も同じ扱い。「または」で 2 値ある余白は判断に任せると本文に明記された。Stack / Cluster のコンポーネント説明 (components/layout/stack/index.mdx, components/layout/cluster/index.mdx) が「余白を空けて並べるため」と書き直されたのも表示の話。画面タイトル横の操作ボタンを「アイコンのみにせずテキストで表示する」変更 (968842ee) は実装例の DropdownMenuButton の trigger 文言に出るだけで、本文に文言の規則としては書かれていない。ドラッグ&ドロップ (design-patterns/drag-and-drop/index.mdx) とテーブル内の一括操作 (design-patterns/table-bulk-action/index.mdx) でキャプチャを smarthr-ui の実装例に置き換え / 併置し、実装例を `<details>` で折りたたんで summary を「実装例」(末尾の「：」なし) にした変更も表示の話で扱わない。なお table-bulk-action の本文には「選択状態のライティングパターン」(句点を省略しない、件数の単位は対象に合わせる) と一括操作ボタンのラベル表記 (「一括{操作名}」型) の表があり、UI 文言を書くときはここも当たる。
- **checklist 生成スキル本体** (`.claude/skills/generate-checklist/SKILL.md`, `.claude/skills/update-checklist/SKILL.md`): CONTRIBUTING.md の関連ファイル表に載るが、ローカル clone では `.claude/skills` を worktree から外しているため読めない。スキップ判定や severity の横串確認などの運用判断はそちらにあり、本蒸留では抽出規則のプロンプト (.github/prompts/) だけを見た。
- **design-review スキルの手順詳細** (対象の決め方、`--fix` / `--no-existing`、サブエージェントの雛形 references/reviewer-prompt.md、指摘のまとめ方): コードレビューの手順でライティングの規則ではないので要点だけに留めた。plugins/smarthr-design-system/skills/design-review/ を直接読む。
- **textlint-rule-preset-smarthr の個別ルール内容**: 別 repo (原典外)。この repo で分かるのはバージョン指定と無効化したルール名だけ (.textlintrc)。
- **多言語 (英語ほか) の表記規則**: 対象ディレクトリ内にあるのは断片のみ — 日付形式の言語別一覧 (C/idiomatic-usage/count.mdx)、全文英語・翻訳結果での半角括弧 (C/idiomatic-usage/symbol.mdx)、「母国語」ではなく「得意な言語」(C/idiomatic-usage/other.mdx)、多言語化ページのレビュー (C/help-center/review.mdx)。翻訳文の書き方を体系的に定めたページは無い。
