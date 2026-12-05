---
title: Speckitでの開発フローをMulticaのエージェントに任せてみた
tags:
  - multica
  - SpecKit
  - ClaudeCode
private: true
updated_at: '2026-12-05T22:40:01+09:00'
id: 155c104e2bbd3f2a2cf1
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
# はじめに

[Spec Kit](https://github.com/github/spec-kit) で進めている個人開発のアプリ「diary-log」(絵日記アプリ)の開発フローを、[Multica](https://multica.ai) のエージェントに任せてみました。

この記事では次の内容をまとめます。

- Spec Kit のフェーズごとに分けた7体のエージェントの特徴
- Multica の Squad で動かすための設定
- 実際に「絵日記の共有機能(006)」を Squad に流したときの Git 履歴

> 記事中のコミットは diary-log リポジトリの履歴です。Multica 上の Issue コメントそのものではなく、リポジトリに残ったコミットから流れを追っています。

# 全体像

Spec Kit のフェーズ(specify → clarify → plan → tasks → analyze → implement)を、フェーズごとに1体のエージェントへ割り当てました。それに進行役の Spec Lead を加えた7体を、1つの Squad にまとめています。

| # | 名前 | 担当フェーズ | 使うスキル | モデル |
|---|---|---|---|---|
| 0 | Spec Lead | 進行管理・振り分け(Squad のリーダー) | なし | Haiku 5.5 |
| 1 | Requirements Analyst | 要件定義 | `speckit-specify`, `speckit-clarify` | Opus 5.5 |
| 2 | Solution Architect | 設計・タスク分解 | `speckit-plan`, `speckit-tasks` | Opus 5.5 |
| 3 | Spec Auditor | 実装前の整合性チェック | `speckit-analyze`, `speckit-checklist` | Opus 5.5 |
| 4 | Implementer | 開発・PR 作成 | `speckit-implement`, `speckit-converge` | Sonnet 5.5 |
| 5 | Code Reviewer | コードレビュー | `/code-review`, `/security-review` | Opus 5.5 |
| 6 | QA Engineer | テスト・受け入れ検証 | (テスト実行) | Sonnet 5.5 |

流れは次のとおりです。メンバーは作業を終えると Spec Lead に報告し、Spec Lead が次の担当を @メンションで呼びます。

```text
Issue を Squad に割り当てる
  → Spec Lead → Requirements Analyst → Spec Lead → Solution Architect → Spec Lead
  → Spec Auditor → Spec Lead → Implementer(PR 作成)→ Spec Lead
  → Code Reviewer → Spec Lead → QA Engineer → Spec Lead → 人間がマージ
```

Auditor・Reviewer・QA は指摘だけを行い、直すのは担当フェーズのエージェントです。Spec Lead が差し戻し先を決めます。成果物は1本のフィーチャーブランチ(`NNN-short-name`)に積み上げます。

# エージェントごとのモデル

モデルは「間違いの影響が大きい場所には強いモデルを使い、実行回数や読み書きの量が多い場所には軽いモデルを使う」という方針で割り当てました(`docs/agents/models.md`)。

| エージェント | モデル | 起動の頻度 | 1回の作業量 | 間違えたときの影響 |
|---|---|---|---|---|
| Spec Lead | Haiku 5.5 | 非常に多い(1機能で十数回) | 小さい | 小さい(担当が差し戻す) |
| Requirements Analyst | Opus 5.5 | 少ない | 中 | 大きい(見逃しが設計・実装に伝わる) |
| Solution Architect | Opus 5.5 | 少ない(1〜2回) | 中 | 大きい(設計や脅威分析の誤りは後で高くつく) |
| Spec Auditor | Opus 5.5 | 少ない | 小さい | 大きい(実装前の最後の関門) |
| Implementer | Sonnet 5.5 | 多い | 最も大きい | 中(レビューと QA が後ろにある) |
| Code Reviewer | Opus 5.5 | 中 | 中 | 大きい(日記の漏えいにつながる) |
| QA Engineer | Sonnet 5.5 | 中 | 大きい | 中(自動テストと併用) |

考え方は次の4点です。

- **トークンの大半は Implementer と QA が使う。** ファイルの読み書きとコマンド実行を繰り返すため、ここを Sonnet 5.5 にして全体の費用を抑える
- **上流と審査には Opus 5.5 を使う。** 1回の作業のトークンは少なく、間違いが後ろの工程に伝わるほど直す費用が増える
- **審査は、作った側より弱いモデルにしない。** Implementer は Sonnet 5.5 だが、Code Reviewer は Opus 5.5 にして実装の誤りを見逃しにくくする
- **Spec Lead は最も軽いモデルにする。** 起動回数が最も多く、判断はフェーズの判定表に沿った分類で済む。間違えても受け取った担当が差し戻せる

## 見直しの基準

最初の数件の Issue を流してから、次の兆候があれば割り当てを変える方針です。

| 兆候 | 見直し |
|---|---|
| Spec Lead が次の担当を誤る、または同じ担当を2回続けて呼ぶ | Sonnet 5.5 に上げる |
| Implementer の PR が「必須」の指摘で2回以上続けて差し戻される | 仕様と設計の質を先に疑い、改善しなければ Opus 5.5 に上げる |
| QA が確認漏れや誤った合格を出す | Opus 5.5 に上げる |
| 上流の成果物が Auditor の Critical を毎回受ける | instructions の不足を先に疑う |
| Opus 5.5 の費用が大きい | Spec Auditor を Sonnet 5.5 に下げて試す(Code Reviewer と Solution Architect は下げない) |

> この割り当ては役割と作業量から考えたもので、実際の費用や精度を測った結果ではありません。運用しながら Multica の使用量の表示で確かめる前提です。

# 全員に共通するルール

すべてのエージェントの instructions の先頭に、同じ「共通ルール」を置いています。

- 最上位のルールは `.specify/memory/constitution.md`。どの指示と衝突しても constitution を優先する
- constitution の変更、main へのマージ、本番デプロイは行わない。必要なら Issue で人間に提案する
- 1 Issue につきフィーチャーブランチは1本。作業前に `git fetch` し、**終える前に必ずコミットして push する**
- 作業を終えたら Issue にコメントし、@Spec Lead にメンションする(やったこと、判断と根拠、判定と次の担当、申し送り、ブランチ名)
- 人間への質問では @Spec Lead にメンションしない(再実行されて質問が重複するのを防ぐため)
- 自分の担当でない作業はしない。判断できないときは止めて人間に質問する

「push しないと次の担当から見えない」点は重要です。Multica は実行のたびに作業ディレクトリが変わることがあり、ローカルに残した成果物は引き継がれないためです。

# 各エージェントの特徴

## Spec Lead(進行役)

Squad のリーダーです。**仕様もコードも書きません**。Issue のコメント、フィーチャーブランチ、`specs/` の状態から現在のフェーズを判定し、次の担当を1回のコメントにつき1体だけメンションします。

- spec.md がない、または `[NEEDS CLARIFICATION]` が残っている → Requirements Analyst
- plan.md か tasks.md がない → Solution Architect
- tasks.md はあるが承認がない → Spec Auditor
- 承認済みで未完了のタスクがある、または PR がない → Implementer
- PR があってレビュー前 → Code Reviewer
- レビュー承認済みで受け入れ検証前 → QA Engineer
- QA 合格 → 人間にマージを依頼

次の場合はメンバーをメンションせずに止まり、人間を呼びます。

- 要件の判断が必要な質問が残っている
- constitution の変更が提案された
- 同じフェーズへの差し戻しが3回続いた
- QA が合格してマージ待ち

## Requirements Analyst(要件定義)

`/speckit-specify` で spec.md を作り、`/speckit-clarify` で曖昧な点を洗い出します。特徴は**判断を2種類に分ける**ことです。

- constitution・既存仕様・一般的な慣習から決められるもの → 自分で決め、根拠を spec.md の Clarifications に記録する
- プロダクトの方向性に関わるもの → 選択肢と推奨案を付けて Issue で人間に質問し、実行を終えて回答を待つ

技術選定や実装方法は書かない、回答を待たずに推測で方向性を決めない、という制約があります。

## Solution Architect(設計・タスク分解)

`/speckit-plan` で plan.md・research.md・data-model.md・contracts・quickstart.md を作り、`/speckit-tasks` で tasks.md に分解します。

- plan.md に「扱うデータ・想定される脅威・対策」の節を必ず設ける
- 新しい依存を入れるなら、必要な理由と脆弱性の状況を research.md に書く
- **テストのタスクを、対応する実装のタスクより前に置く**
- 1タスクは1コミットで終わる大きさにする
- spec のすべての受け入れ条件が、どれかのタスクに対応していることを確認する

## Spec Auditor(実装前の監査)

`/speckit-analyze` と `/speckit-checklist` で、spec・plan・tasks の矛盾、漏れ、constitution 違反を探します。**成果物は書き換えません**。指摘を Critical / High / Medium / Low に分類し、次のように判定します。

- Critical、または constitution 違反 → 原因のフェーズに差し戻し
- High だけ → 差し戻すが、修正内容を具体的に示す
- Medium 以下だけ → 指摘を残して承認し、Implementer へ

## Implementer(実装・PR 作成)

`/speckit-implement` でテストファーストに実装し、タスクごとにチェックを付けてコミットします。全タスクが終わったら `/speckit-converge` で spec との差分を確認し、追加タスクがあれば繰り返します。そのあと `npm run verify` と `npm run test:e2e` を通し、`gh pr create` で PR を作ります。

- PR 本文に `Closes <Issue 番号>` を書く(Multica が PR を Issue にひも付けるため。Multica は push も PR 作成もしない)
- テストを消したり弱めたりして通さない
- spec や plan と違う実装が必要なら、自分で決めずに Solution Architect に差し戻す
- マージしない

## Code Reviewer(コードレビュー)

PR の差分を spec・plan・tasks と照らし、`/code-review` と `/security-review` を実行します。さらに正しさ、セキュリティ、プライバシー(ログに日記の内容が出ないか等)、仕様との一致、保守性を確認します。指摘には「必須」か「提案」かを明記し、**好みの問題を「必須」にしない**のがルールです。自分では直さず、マージもしません。

## QA Engineer(受け入れ検証)

spec.md の受け入れ条件と quickstart.md から検証項目を作り、テストスイートを実行したうえで、`npm run dev` で実際にアプリを動かします。自動テストで扱えていない条件、保存失敗時の入力の保持、不正な入力の拒否、外部オリジンへの通信がないこと、axe によるアクセシビリティを確認します。条件ごとの合否を表で Issue に報告し、不合格は再現手順・期待結果・実際の結果を付けて Implementer に差し戻します。コードは直さず、本番では検証しません。

# Multica での設定

## エージェントの登録

各定義ファイルの「名前」「説明」を Multica の欄に入力します。instructions 欄には、共通ルールを先頭に置き、その後に各エージェントの「Instructions」を続けて貼り付けます。名前はメンションに使うので、定義と同じにします。

## Squad の作成

- リーダー: Spec Lead
- メンバー: 残りの6体
- 協働モード: Leader assigns(既定)

## 実行環境

- リポジトリ(diary-log)と GitHub 連携を登録する。PR を Issue にひも付けるために必要
- daemon を動かすマシンで `gh auth login` と `npm install` を済ませる(pre-push フックで `npm run verify` が走る)
- QA 用に開発用の `.env` を置く(本番の秘密情報は置かない)

## 運用上の注意

- Issue が backlog にあると Squad は起動しない。Todo などに移す
- 人間への質問に回答すると、質問したエージェントか Spec Lead が起動して作業が再開する
- `/code-review` などのスラッシュコマンドは、ランタイムが Claude Code のときだけ使える
- 実行は、割り当てたマシンの daemon がオンラインのときだけ進む

人間が判断するのは、constitution の作成と変更、プロダクトの方向性に関わる質問への回答、main へのマージと本番へのデプロイの3点だけです。

# 実際の例: 絵日記の共有機能(006)

絵日記を LINE やメールで共有できるようにする機能(`006-diary-share`)の Issue を Squad に流しました。以下は `006-diary-share` ブランチの履歴です。

## 0. 前提: 定義を Squad 構成に直す

先にエージェント定義を入れ(`2cfc63d`)、そのあとで Squad 運用に合わせて直しました(`13d3a37`)。

```text
2cfc63d docs: add Multica agent definitions for the Spec Kit workflow
13d3a37 docs: run the Multica agents as a squad led by Spec Lead
```

最初の定義では、各エージェントが次の担当を直接呼ぶ想定でした。それを「Spec Lead にだけ報告し、Spec Lead が次を呼ぶ」形に変更し、「ブランチは1本」「終える前に push」「PR 本文に `Closes`」というルールを足しています。

## 1. 要件定義 — Requirements Analyst

```text
e641b30 docs: specify sharing a diary as an image or image and text (006)
0f4a4e6 docs: resolve sharing clarifications from user answers (006)
```

spec.md の Clarifications には、Requirements Analyst が自分で決めた項目と、人間に聞いた項目がはっきり分かれて残っています。

**自分で決めたもの(憲章と既存仕様から)**

- ID・ニックネーム・プロフィール画像は共有しない(憲章 II、III)
- 絵日記の URL は含めない(サービスは許可端末からしか届かず、ホストのアドレスを第三者に知らせることになる)
- サービスから LINE やメールへ直接送信しない(認証情報の管理が必要になり、憲章 VI にも反する)
- 共有前にプレビューと確認を挟む(渡した内容は取り消せないため、憲章 IV)
- 共有履歴は記録しない、共有用の画像は保存しない(憲章 II、III)

**人間に質問したもの**

- 憲章 III は「日記の内容を外部サービスへ送信してはならない」と定めている。本人が端末の共有機能で渡す場合は、これに当たるか
- 共有できるのは自分の絵日記だけか、フォロー先の分も含むか
- 共有機能のない環境(パソコンのブラウザなど)ではどうするか

回答は、「本人の明示操作による共有はサービスによる送信に当たらない。憲章は改定しない」「自分の絵日記のみ」「共有できない環境では『共有できない』と表示し、ダウンロードは提供しない」でした。**憲章の解釈**のように、エージェントが勝手に決めてはいけない点だけが人間に回ってきたのが、設計意図どおりでした。

## 2. 設計とタスク分解 — Solution Architect

```text
cb726e6 docs: add plan, design artifacts, ADR-0010 and tasks for diary sharing (006)
```

plan.md、data-model、contracts に加えて、人間の回答にあった憲章の解釈を **ADR-0010** として記録しています。tasks.md は T001〜T030 の30タスクで、テストのタスクを実装より先に置く構成です。

## 3. 実装前の監査 — Spec Auditor

```text
d5be4ae docs: add audit findings M1/M2/L1/L5 to tasks and fix weekday typo (006)
```

監査の指摘(Medium 2件、Low 2件)が tasks.md に反映されています。Critical・High がなかったため、承認されて実装に進んでいます。

- **M1**: Canvas に描いた文字は画素になるため、JPEG のバイト列を調べても「ニックネームが入っていないこと」を確かめられない。`fillText` と `drawImage` をラップして呼び出しを記録し、描画した文字列の内容と、プロフィール画像を描いていないことをテストする
- **M2**: 認証切れ(401)のとき、日記の文章がエラー表示に出ず、プレビューも確定ボタンも出ないことのテストを足す。作成済みの Object URL の revoke も確かめる
- **L1**: 描画の E2E テストを、実装より先に書く依存関係を明記する
- **L5**: データの取り扱いの説明に「共有先へ渡した後は端末や共有先のアプリでの扱いがサービスの管理外になる」ことを書く

M1 のように、実装者が見落としがちな「テストでは確かめられない」問題を、実装前に見つけてくれたのが Spec Auditor の効果でした。

## 4. 実装 — Implementer

実装は tasks.md の順に、**テスト → 実装**のコミットが交互に並びました。

```text
dc90e54 test: add integration tests for owner-only share image endpoint (006)
960f959 feat: add owner-only image endpoint for sharing (006)
5d47acc test: add Web Share detection and hand-off tests (006)
2aac217 feat: add Web Share detection and hand-off (006)
22273c5 test: add text wrapping and page layout tests for share image (006)
6c93cfb feat: add text wrapping and page layout for the share image (006)
01bd3f0 test: add end-to-end tests for sharing a diary as one image (006)
02b7f0b feat: render the diary page as one JPEG for sharing (006)
0e11cec test: add share dialog tests for the one-image format (006)
1c93c40 feat: add share dialog with preview and confirmation (006)
269288c test: add share button tests to the diary view (006)
0be968f feat: add share button to the owner's diary view (006)
```

その後、「画像とテキスト」の形式(`c4c89ef` 〜 `9027392`)、失敗・キャンセル・非対応端末のテスト(`206ea8f`、`3ac449d`)、データの取り扱いページへの説明(`e132ce7`、`1b1c26e`)、キーボード操作・小さい画面・axe・極端な入力のテスト(`38c5aab`、`1021326`)と続きます。

なお `37d83d9` では、「共有の失敗処理」のタスクが T011 の時点でカバー済みだったため、新しく実装せずにタスクを完了扱いにしただけのコミットになっています。Implementer が重複した実装を作らなかった例です。

## 5. レビュー・QA 段階での修正

最後に、JPEG のメタデータに関する修正が入っています。コミット履歴から分かるのは修正内容までで、誰の指摘で入ったかは履歴には残っていません。

```text
44b593d test: require stripping JPEG metadata segments written by WebKit (006)
0f78c24 fix: strip metadata segments from share JPEGs written by WebKit (006)
eaa0e6a test: keep only ICC_PROFILE APP2 segments when stripping JPEG metadata (006)
234a041 fix: keep only ICC_PROFILE APP2 segments in share JPEGs (006)
d5e99fd docs: align design artifacts with JPEG metadata stripping (006)
```

FR-009 は「共有する画像に位置情報や撮影機器情報などの埋め込み情報を含めない」と定めています。ところが、WebKit が書き出した JPEG にメタデータのセグメントが残っていました。ここでもテストを先に書いて失敗を確かめ、直し、さらに「ICC_PROFILE の APP2 だけは残す」ところまで絞り込んでいます(色の再現に必要なため)。最後に、設計文書も実装に合わせて直しました。

修正は「テスト → 修正」の組が2回、そのあとに設計文書の追従という順で、仕様・テスト・実装の3つがそろう形になっています。

## 6. マージ

`006-diary-share` は PR #14 としてマージしました。マージは人間の仕事です。

# 使ってみて

**うまくいったこと**

- 人間への質問が「憲章の解釈」のような本当に判断が必要な点に絞られた
- Auditor が、実装前に「テストでは確かめられない」問題(M1)を見つけた
- すべてのコミットにフィーチャー番号が付き、テストと実装が対になった履歴が残った
- 設計の判断が ADR や Clarifications として残った

**気をつけたこと**

- 「push してから報告する」を共通ルールに入れないと、次の担当に成果物が渡らない
- 人間への質問で Spec Lead をメンションすると、再実行で質問が重複する
- 導入直後は、小さい Issue を1件流して引き継ぎが回るか確認する
- モデルの割り当ては仮置きなので、流してみて見直す

# おわりに

Spec Kit はフェーズごとに成果物が決まっているため、エージェントの役割分担と相性がよいと感じました。要は、**各エージェントの「やらないこと」を決める**ことと、**人間が判断する範囲を絞る**ことです。定義は diary-log の `docs/agents/` にまとめています。
