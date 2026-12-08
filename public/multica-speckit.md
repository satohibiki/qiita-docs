---
title: Spec Kit での開発フローを Multica のエージェントに任せてみた
tags:
  - multica
  - SpecKit
  - ClaudeCode
  - AIDD
  - sdd
private: false
updated_at: '2026-12-08T10:07:25+09:00'
id: 155c104e2bbd3f2a2cf1
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
# はじめに

[Spec Kit](https://github.com/github/spec-kit) で進めている個人開発の絵日記アプリ [diary-log](https://github.com/satohibiki/diary-log) の開発フローを、[Multica](https://multica.ai) のエージェントに任せてみました。エージェントの役割分担、Multica の設定、実際に機能を1つ作った結果を紹介します。

# 全体像

Spec Kit のフェーズごとの担当6体と、進行役の Spec Lead の計7体を、1つの Squad にまとめました。

| 名前 | 担当 | 使うスキル | モデル |
|---|---|---|---|
| Spec Lead | 進行管理・振り分け(リーダー) | なし | Haiku 5.5 |
| Requirements Analyst | 要件定義 | `speckit-specify`, `speckit-clarify` | Opus 5.5 |
| Solution Architect | 設計・タスク分解 | `speckit-plan`, `speckit-tasks` | Opus 5.5 |
| Spec Auditor | 実装前の整合性チェック | `speckit-analyze`, `speckit-checklist` | Opus 5.5 |
| Implementer | 実装・PR 作成 | `speckit-implement`, `speckit-converge` | Sonnet 5.5 |
| Code Reviewer | コードレビュー | `/code-review`, `/security-review` | Opus 5.5 |
| QA Engineer | 受け入れ検証 | (テスト実行) | Sonnet 5.5 |

メンバーは作業を終えると Spec Lead に報告し、Spec Lead が次の担当を @メンションで呼びます。

```text
Issue を Squad に割り当てる
  → 要件定義 → 設計 → 監査 → 実装(PR 作成)→ レビュー → QA
    (各工程の間に Spec Lead が入る)
  → 人間がマージ
```

## モデルの選び方

「間違いの影響が大きい場所には強いモデル、実行回数や読み書きの量が多い場所には軽いモデル」という方針です。

- **要件定義、設計、審査は Opus 5.5**: 1回の作業量は大きくない一方、間違いが後ろの工程に伝わると直す費用が増える
- **実装と QA は Sonnet 5.5**: ファイルの読み書きやコマンド実行を繰り返し、トークンの大半を使う
- **Spec Lead は Haiku 5.5**: 起動回数が最も多く、判断は判定表に沿った分類で済む

この割り当ては役割と作業量から考えたもので、実際の費用や精度を測った結果ではありません。

# エージェントのルール

## 全員共通

- `.specify/memory/constitution.md`(憲章)を最上位のルールにする
- 憲章の変更、main へのマージ、本番デプロイはしない
- 1 Issue につきフィーチャーブランチ(`NNN-short-name`)は1本
- **終える前に必ずコミットして push し**、Spec Lead に報告する
- 自分の担当でない作業はしない。判断できないときは人間に質問する
- 人間への質問では Spec Lead をメンションしない(再実行されて質問が重複するため)

Multica は実行のたびに作業ディレクトリが変わることがあるため、push しないと次の担当に成果物が渡りません。

## 役割ごと

| 名前 | 主なルール |
|---|---|
| Spec Lead | 仕様もコードも書かない。ブランチと `specs/` の状態からフェーズを判定し、次の担当を1体だけ呼ぶ |
| Requirements Analyst | 憲章や既存仕様から決められることは自分で決めて根拠を残し、プロダクトの方向性に関わることは選択肢と推奨案を付けて人間に聞く |
| Solution Architect | 脅威と対策を plan.md に書く。テストのタスクを実装より前に置き、1タスクは1コミットの大きさにする |
| Spec Auditor | 成果物は書き換えない。Critical・High・憲章違反は差し戻し、Medium 以下だけなら指摘を残して承認する |
| Implementer | テストファーストで実装する。テストを弱めて通さない。仕様や計画と違う実装が必要なら差し戻す |
| Code Reviewer | 指摘に「必須」か「提案」かを付ける。好みの問題を「必須」にしない。自分では直さない |
| QA Engineer | 実際にアプリを動かして受け入れ条件の合否を表で報告する。コードは直さない |

Spec Lead は、要件の判断が必要なとき、憲章の変更が提案されたとき、同じフェーズへの差し戻しが3回続いたとき、QA に合格したときに、人間を呼びます。

# Multica での設定

- **エージェント**: 名前と説明を登録し、instructions 欄に「共通ルール」と各エージェントの指示を続けて貼る。名前はメンションに使う
- **Squad**: リーダーを Spec Lead、残り6体をメンバーにする。協働モードは Leader assigns(既定)
- **リポジトリ**: リポジトリと GitHub 連携を登録する(PR を Issue にひも付けるため)
- **実行マシン**: `gh auth login` と `npm install` を済ませ、QA 用に開発用の `.env` を置く(本番の秘密情報は置かない)

次の点に注意します。

- Issue が backlog にあると Squad は起動しないので、Todo などに移す
- 実行は、割り当てたマシンの daemon がオンラインのときだけ進む
- `/code-review` などのスラッシュコマンドは、ランタイムが Claude Code のときだけ使える
- PR 本文には `Closes <Issue 番号>` を書く。push と PR 作成は Multica ではなくエージェントが行う

# 実際の例: 絵日記の共有機能

絵日記を LINE やメールで共有できる機能(`006-diary-share`)の Issue を Squad に流し、[PR #14](https://github.com/satohibiki/diary-log/pull/14) としてマージしました。

## 要件定義と設計

Requirements Analyst が spec.md を作り、人間の回答を受けて確定しました。Clarifications には、自分で決めた項目と人間に聞いた項目が分かれて残っています。

Solution Architect は plan.md などの設計文書と26個のタスクを作り、憲章の解釈を ADR-0010 に記録しました。

## 実装前の監査

Spec Auditor の指摘は Medium 以下だったため、tasks.md に反映して実装に進みました。特に効いたのが次の指摘です。

> Canvas に描いた文字は画素になるため、JPEG を調べても「ニックネームが入っていないこと」は確かめられない。描画の呼び出し(`fillText`、`drawImage`)を記録してテストする。

実装者が見落としがちな「普通のテストでは確かめられない」問題を、実装前に見つけてくれました。

## 実装

テストのコミットが、対応する実装より先に入る履歴になりました。

```text
dc90e54 test: add integration tests for owner-only share image endpoint (006)
960f959 feat: add owner-only image endpoint for sharing (006)
5d47acc test: add Web Share detection and hand-off tests (006)
2aac217 feat: add Web Share detection and hand-off (006)
```

実装中には、WebKit が書き出した JPEG にメタデータが残ることも見つかりました。仕様では埋め込み情報を含めないと定めているため、テストを追加してから、書き出した後に取り除く処理を入れています。

## レビュー

Code Reviewer の最初の判定は差し戻しでした。コードに問題はなかったものの、上のメタデータの修正が設計文書に反映されていなかったためです。文書の修正と、提案された改善(残すセグメントをさらに絞る)に対応し、承認されました。

なお、実機の LINE とメールでの確認はエージェントにはできないため、人間の作業として残りました。

# 使ってみて

- 人間への質問が、本当に判断が必要な点に絞られた
- 監査とレビューを別のエージェントにすると、テストの盲点や文書のずれが見つかる
- 設計の判断が ADR や Clarifications に残り、後から理由をたどれる
- 導入直後は、小さい Issue を1件流して引き継ぎが回るか確認するのがおすすめ

# おわりに

Spec Kit はフェーズごとに成果物が決まっているため、エージェントの役割分担と相性がよいと感じました。ポイントは、**各エージェントの「やらないこと」を決める**ことと、**人間が判断する範囲を絞る**ことです。エージェントの定義は diary-log の [`docs/agents/`](https://github.com/satohibiki/diary-log/tree/main/docs/agents) にまとめています。
