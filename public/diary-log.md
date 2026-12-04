---
title: SpecKit で開発した絵日記アプリを、TailScaleによって許可された端末だけで利用する方法
tags:
  - SpecKit
  - ClaudeCode
  - tailscale
private: true
updated_at: '2026-12-05T00:44:53+09:00'
id: 62babb36dfe1ace88a09
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
# new article body

## はじめに

絵日記の Web アプリを、Spec-kit で仕様から実装まで作り、自宅の Mac で動かして、許可した特定の端末だけで利用できるようにしました。日記という極めて私的なデータを扱うため、インターネットに公開されたサービスへの攻撃や情報漏えいが後を絶たない昨今の状況を踏まえ、あえてインターネットには一切公開せず、許可した特定の端末だけで利用する構成にしました。

この記事では、次の流れを1本にまとめます。

- Spec-kit(仕様駆動開発)で、仕様、計画、タスク、実装を進めた流れ
- クラウドではなく「自宅の Mac + Tailscale」を選んだ理由
- Tailscale Serve と Tailnet Lock で、許可した端末だけに HTTPS で公開する構成
- Resend と Cloudflare Registrar で、ワンタイムパスワードのメールを届ける設定
- Cloudflare R2 と age で、暗号化したバックアップを30日以内に自動で消す仕組み

**作ったアプリ**: 日付ごとに絵と文章を残す絵日記。ID とパスワード(またはパスキー)でログインし、本文、画像、メールアドレスはアプリ側で AES-256-GCM で暗号化して PostgreSQL に保存します。構成は TypeScript(Node.js 26)、Hono、React、PostgreSQL の npm workspaces です。

**想定する読者**: 家族や友人など、ごく少人数で使う Web アプリを、安く安全に運用したい人。Spec-kit を実際の開発でどう回すかを知りたい人。

## 全体像

```mermaid
flowchart LR
  D["許可した端末<br>スマホ・PC<br>Tailnet Lock で署名済み"] -- "暗号化された経路" --> S
  subgraph mac["運営者の Mac(Compose: diary-prod)"]
    S["Tailscale Serve<br>tailnet 側の :443<br>HTTPS を Mac 上で終端"] --> A["app コンテナ<br>127.0.0.1:3080 だけ<br>本文・画像を暗号化"]
    A --> DB[("db(PostgreSQL)<br>ポートを公開しない")]
    DB --> B["launchd(毎時)<br>pg_dump | age | rclone<br>その日の分がなければ作る"]
  end
  B --> R2["Cloudflare R2<br>age で暗号化済み<br>28日で R2 側が削除"]
  A --> RS["Resend(SMTP)<br>OTP と通知のメール<br>送信用ドメインは Cloudflare"]
```

許可した端末は Tailscale の暗号化された経路だけを通って Mac に届き、Tailscale Serve が HTTPS を受けてアプリに渡します。インターネットからは到達できません。Mac の外に出るのは、暗号化したバックアップ(R2)と、ワンタイムパスワードのメール(Resend)だけです。

## Spec-kit での開発の流れ

Spec-kit は、「何をなぜ作るか」を仕様に書き、そこから計画、タスク、実装へと段階的に落としていく、仕様駆動開発のためのツールキットです。今回は Claude Code からスラッシュコマンドで使い、機能ごとに `specs/00N-<名前>/` のディレクトリとブランチを切って進めました。

| コマンド | 作るもの | 今回の使い方 |
| --- | --- | --- |
| `/speckit-constitution` | `constitution.md`(憲章) | 「セキュリティ最優先」「日記の内容を外部に送らない」「TDD」など、全機能が守る原則を決める |
| `/speckit-specify` | `spec.md` | やりたいことを1文で渡すと、ユーザーストーリー、要件(FR)、成功基準(SC)に展開される |
| `/speckit-clarify` | `spec.md` の Clarifications | 曖昧な点を最大3つ質問され、答えが仕様に記録される |
| `/speckit-plan` | `plan.md`、`research.md`、`data-model.md`、`contracts/`、`quickstart.md` | 技術の選定と理由、憲章との照合(Constitution Check) |
| `/speckit-tasks` | `tasks.md` | ユーザーストーリーごとに並んだ、ファイルパス付きのタスク |
| `/speckit-implement` | コード、テスト、文書 | テストを先に書き、失敗を確かめてから実装。終わったタスクに `[X]` を付ける |

### 例: 「パスキーだけでなく、ID とパスワードでもログインしたい」

最初の版(001)は、漏えいのリスクを抑えるため、ログインを ID とパスキーだけにしていました。ところが、パスキーに対応していない端末ではログインも利用もできません。そこで、ログインの方法の変更を1つの仕様(004)として進めました。`/speckit-specify` に渡したのは、次の1文だけです。

```text
/speckit-specify パスキー認証のみであるとパスキーが利用できない端末で利用ができなくなってしまうため、IDとパスワードでのログインをデフォルトとしてパスキーでのログインも可能であるアプリケーションにしてください
```

仕様には、例えば次のような成功基準が展開されました。

- パスキーに対応していないブラウザでも、初めての利用者が3分以内にアカウントを作成し、最初の絵日記を保存できる
- 変更の前にパスキーで登録した利用者は、全員が変更の後もパスキーでログインできる
- ID が存在しない場合とパスワードが違う場合とで、ログインの失敗の応答も応答の時間も区別できない
- パスワードの値が、保存したデータ、ログ、エラーメッセージ、メール、エクスポートのどこからも読み取れない

パスワードを扱うと、漏えいしたときのリスクが増えます。そのため「パスワードでのログインに、追加の確認を求めるか」を、選択肢とその影響を並べた表で聞かれました。「初めて使う端末でだけ、登録済みのメールアドレスに送るワンタイムパスワードも求める」と答え、仕様の Clarifications に記録されました。

その後の流れは次のとおりです。

- **`/speckit-plan`**: パスワードのハッシュには Node.js 標準の scrypt を選びました。第一候補の Argon2id はネイティブの依存が増え、bcrypt は72バイトの上限があり、長い日本語のパスフレーズを受け付けられないためです。憲章の「依存を増やさない」に照らした判断です。001 の「パスワードを扱わない」方針を置き換えるため、ADR-0008 も追加しました。
- **`/speckit-tasks`**: ユーザーストーリーごとに55個のタスクに分かれました。
- **`/speckit-implement`**: テストを先に書いてから実装しました。単体テストと統合テストの404件、E2E が通った状態で PR にしています。

### やってみて効いたところ

- **計画の段階で前提が崩れるのを捕まえられる**: `/speckit-plan` の調査(本番の公開を扱った005)で、iCloud Drive と Google Drive は削除したファイルをごみ箱に30日残すため「30日以内に消す」を守れないことが分かり、Cloudflare R2 に変えました。実装の後で気付くと、作り直しになっていたところです。
- **憲章が判断の物差しになる**: 「アナリティクスやトラッキングを組み込まない」と書いてあったので、メールの開封トラッキングを切る、DMARC の集計レポートを外部に送らない、といった判断が自然に出てきました。
- **「人がやるタスク」を分けられる**: Tailscale や Cloudflare の管理画面での操作は AI にはできないので、`tasks.md` で「(運営者)」と印を付け、手順書と確認表だけを用意してもらう形にしました。
- **実装したら仕様に戻って直す**: 実装中に「更新の前に DB を起動する段階が要る」と分かったときは、`contracts/` と `tasks.md` も更新し、文書とコードがずれないようにしました。

## ホスティング先の検討

最初はクラウドへの一般公開を前提にしていましたが、セキュリティを最優先に考え直し、インターネットに公開しない自宅ホスティングに方針を変えました。インターネットに公開したサービスは、利用者が何人であっても世界中から攻撃の対象になります。認証や暗号化をどれだけ固めても、脆弱性が1つ見つかれば漏えいにつながります。そこで、許可した端末以外はそもそも到達できない状態にすることを、いちばん確実な対策として選びました。

| 候補 | 届く範囲 | 月額の目安 | 見送った理由 / 選んだ理由 |
| --- | --- | --- | --- |
| Google Cloud(Cloud Run + Cloud SQL) | インターネット全体 | 約2,000円 | 監査ログなどの条件は満たすが、インターネットから到達できるため、攻撃を受ける範囲が残る |
| Render / Railway / Fly.io | インターネット全体 | 数百〜数千円 | 手軽だが東京リージョンがなく、鍵の参照や DB 接続の監査ログが取れない |
| Cloudflare Tunnel | インターネット全体 | ドメイン代 | TLS が Cloudflare で終わるため、日記の通信内容を事業者が読める |
| ルーターのポート開放 | インターネット全体 | ドメイン代 | 自宅の IP が公開される。MAP-E などの回線ではそもそも開けられないことが多い |
| **自宅の Mac + Tailscale** | **許可した端末だけ** | **ドメイン代と電気代** | **TLS は Mac 上で終わり、証明書は自動。ポート開放不要で、外出先の回線からも同じ URL で使える** |

引き換えになるものもあります。

- **Mac がスリープしている間は使えない**。書いている途中の内容は端末に残るので、復帰してから保存できればよい、2人で合意しました。
- **クラウドの監査ログがない**。運営者が本番の DB や鍵に触れたときは、日時、対象、理由をリポジトリの記録ファイルに手で書く運用にし、この判断を ADR に残しました。
- **ホスト名を変えられない**。`<マシン名>.<tailnet名>.ts.net` がパスキーの RP ID になるためです。

## 本番の構成

アプリは Mac の `127.0.0.1` だけで待ち受け、外からの入口は Tailscale Serve の1か所だけです。

### Docker Compose: 開発環境と完全に分ける

普段の開発も同じ Mac でするので、本番は Compose のプロジェクト名を `diary-prod` に固定し、ポート、ボリューム、設定ファイルを開発用と分けました。

```yaml
services:
  db:
    image: postgres:18
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?}
    # ports を書かない = ホストに公開しない
    healthcheck:
      test: ['CMD', 'pg_isready', '-U', 'diary', '-d', 'diary']
    restart: unless-stopped
  app:
    image: diary-log:prod
    env_file: ${DIARY_ENV_FILE:?}
    environment:
      DATABASE_URL: postgres://diary:${DB_PASSWORD:?}@db:5432/diary
    ports:
      - '127.0.0.1:3080:3000'   # LAN からも届かない
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
```

- 本番の設定はリポジトリの外の `~/.config/diary-log/production.env`(権限 600)に置きます。リポジトリが `~/Desktop` にあると、iCloud の「デスクトップと書類」の同期に乗ってしまうからです。
- `restart: unless-stopped` と Docker Desktop の「ログイン時に起動」で、再起動や異常終了の後も自動で戻ります。
- 操作は `npm run private:up` / `private:deploy` / `private:backup` / `private:restore` にまとめました。`private:deploy` は、未コミットの変更があると止まり、マイグレーションの前に必ずバックアップを取り、マイグレーションに失敗したら古い版を動かし続けます。

### Tailscale Serve: tailnet の中だけの HTTPS の窓口

```bash
tailscale serve --bg --https=443 http://127.0.0.1:3080
```

この1行で、Mac の tailnet 側の 443 番で待ち受け、`<マシン名>.<tailnet名>.ts.net` の Let's Encrypt の証明書を自動で取得・更新し、復号して `127.0.0.1:3080` に転送します。ブラウザが標準で信頼する証明書なので、スマホに mkcert の認証局を入れる必要はありません。`--bg` で設定が保存され、再起動後も自動で復活します。

よく似た `tailscale funnel` はインターネットに公開するコマンドです。誤って実行しても動かないよう、ポリシーから Funnel の権限を外しました。

### ポリシー: 443 番だけを許す

```hujson
{
  "hosts": { "diary-host": "<ホストの tailnet の IP>" },
  "grants": [
    { "src": ["autogroup:member"], "dst": ["diary-host"], "ip": ["tcp:443"] },
    { "src": ["autogroup:member"], "dst": ["autogroup:self"], "ip": ["*"] },
  ],
  // 既定の nodeAttrs の "funnel" は書かない
}
```

もう1人の利用者の端末からは、アプリには届き、Mac の SSH や開発サーバーには届きません。

### Tailnet Lock: 端末を1台ずつ許可する

Tailscale の無料プランには端末の承認機能(Device approval)がありません。そこで Tailnet Lock を使い、署名する端末が署名するまで、新しい端末はどことも通信できないようにしました。

```bash
tailscale lock status                 # 署名待ちの端末を確かめる
tailscale lock sign nodekey:...       # 署名して許可する
```

- 署名する端末は **2台以上**必要です。運営者の Mac と、運営者のもう1台を先に参加させてから有効にします。
- もう1人の利用者を招待するのは、有効にした**後**にします。
- 有効にするときに1度だけ表示される10個の disablement secret は、パスワードマネージャーに保管します。

## メール: Resend と Cloudflare Registrar

ワンタイムパスワードのメールは、Resend の無料プランと、Cloudflare Registrar で取った送信専用のドメインで送っています。メールが届かないと、登録も、初めて使う端末でのログインも、復旧もできなくなるので、届きやすさを最優先にしました。

### ドメインの選び方

- Resend は、認証した自分のドメインがないと、**自分のアカウントのアドレスにしか送れません**。もう1人に送るにはドメインが必須です。`ts.net` は使えません。
- `.com` か `.net` にしました。`.bid` など安いドメインは迷惑メールに悪用されてきた経緯があり、届きにくくなります。
- 名前には本名などを入れず、受け取った人が「絵日記からだ」と分かる名前にしました。`mail` を含む名前はフィッシングっぽく見えるので避けました。
- Cloudflare Registrar は原価で販売していて、WHOIS の登録者情報も既定で非公開です。自動更新は必ずオンにします。切れるとログインできなくなります。

### 設定の流れ

1. Resend でドメインを追加し、Region は Tokyo(ap-northeast-1)。Cloudflare との自動設定で、`send` の MX・SPF と `resend._domainkey` の DKIM が入ります。
2. Cloudflare の DNS に DMARC を追加します。集計レポートを外部に送らないよう、`rua=` は付けません。

   ```text
   _dmarc  TXT  "v=DMARC1; p=quarantine"
   ```

3. Open Tracking と Click Tracking がオフであることを確かめます(既定でオフ)。
4. API キーは **Sending access** で、対象をそのドメインだけにします。
5. アプリは既存の nodemailer のまま、SMTP の URL を渡すだけです。

   ```text
   SMTP_URL=smtps://resend:<API キー>@smtp.resend.com:465
   MAIL_FROM=diary-log <no-reply@example.com>
   ```

Gmail の「メッセージのソースを表示」で、SPF、DKIM、DMARC がすべて PASS になっていれば完了です。

## バックアップ: R2 と age で「暗号化して、30日以内に消える」

バックアップは、DB のダンプを age の公開鍵で暗号化して Cloudflare R2 に置き、R2 のライフサイクルルールで28日で自動削除します。プライバシーポリシーで「削除したデータはバックアップに最長30日残る」と約束しているため、これを守れることを条件に選びました。

```bash
pg_dump -Fc | age -r <公開鍵> | rclone rcat r2:diary-log-backups/diary-<日時>.dump.age
```

### 設定のポイント

- **age は公開鍵だけを Mac に置く**。秘密鍵はパスワードマネージャーにだけ置くので、Mac が乗っ取られても R2 の過去のバックアップは読めません。
- **暗号化の前のダンプをディスクに書かない**。パイプでつなぎ、途中のどのコマンドの失敗も失敗として扱います(最後の `rclone` だけ成功しても、`pg_dump` が失敗していたら失敗)。
- **R2 のトークンはこのバケットだけの Object Read & Write**。そのため rclone では `no_check_bucket = true` が必要です(バケットの存在確認が権限エラーになるため)。バケットのロックはライフサイクルより優先されるので設定しません。
- **launchd で1時間ごとに実行し、その日の分があれば何もしない**。「毎日決まった時刻」だと、スリープや電源オフの日に抜けます。毎時実行なら、Mac が少しでも動いた日には必ず1つ作られます。
- **失敗は macOS の通知で知らせる**。ログには段階名(`dump`、`encrypt`、`upload`)だけを書き、鍵や中身は書きません。
- **復元できることを定期的に確かめる**。`private:restore` は本番とは別の Compose のプロジェクトに復元し、全件を復号できたかを件数だけで表示します(`restored: 2 diaries, 1 users, decrypted: all`)。
- **暗号鍵の写しはパスワードマネージャーへ**。アプリの暗号鍵(`DATA_ENCRYPTION_KEYS`)を失うと全データが読めなくなります。R2 と同じ Cloudflare のアカウントには置きません。

## 費用とまとめ

毎月かかるのは、ドメインの更新料の月割りと Mac の電気代だけです。

| 項目 | 費用 |
| --- | --- |
| Tailscale(Personal プラン) | 無料 |
| Resend(無料プラン、1日100通まで) | 無料 |
| Cloudflare R2(無料枠の範囲。有効化にはカードの登録が必要) | 無料 |
| 送信用のドメイン(`.com`、Cloudflare Registrar) | 年に約1,500〜2,000円 |
| Mac の電気代(常時稼働の場合) | 月に数百円程度 |

セキュリティを優先して選んだ構成ですが、結果として費用も抑えられました。同じことをクラウド(Cloud Run + Cloud SQL)でやると、DB の固定費だけで月約2,000円かかる見積もりでした。

**まとめ**

- 日記のような私的なデータを扱うなら、「インターネットに公開しない」こと自体がいちばん効くセキュリティ対策です。Tailscale Serve と Tailnet Lock で、証明書の手間もなく、許可した端末だけに HTTPS で公開できます。
- バックアップの「消す」側は見落としがちです。ごみ箱の保持期間まで含めて考えると、保管先の候補はかなり絞られます。
- Spec-kit で「本番の公開」も1つの仕様として扱ったことで、仕様 → 調査 → 手順書 → 確認表までがつながり、あとから「なぜこうしたのか」をたどれる状態になりました。

### 参考

- [Tailscale Serve](https://tailscale.com/kb/1312/serve)
- [Tailnet Lock](https://tailscale.com/docs/features/tailnet-lock)
- [Tailnet names and types](https://tailscale.com/kb/1217/tailnet-name)
- [Resend: Add a domain](https://resend.com/docs/add-a-domain)
- [Resend: Send with SMTP](https://resend.com/docs/send-with-smtp)
- [Cloudflare R2: Object lifecycles](https://developers.cloudflare.com/r2/buckets/object-lifecycles)
- [rclone: Amazon S3 (Cloudflare R2)](https://rclone.org/s3/)
