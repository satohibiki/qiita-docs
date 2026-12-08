---
title: Spec Kit で開発した絵日記アプリを、Tailscaleによって許可された端末だけで利用する方法
tags:
  - SpecKit
  - ClaudeCode
  - tailscale
  - AIDD
  - sdd
private: false
updated_at: '2026-12-08T09:56:36+09:00'
id: 62babb36dfe1ace88a09
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
## はじめに

絵日記の Web アプリを、Spec Kit で仕様から実装まで作り、自宅の Mac で動かして、許可した特定の端末だけで利用できるようにしました。

この記事では、次の流れを1本にまとめます。

- Spec Kit(仕様駆動開発)で、仕様、計画、タスク、実装を進めた流れ
- Tailscale Serve と Tailnet Lock で、許可した端末だけに HTTPS で公開する構成
- Resend と Cloudflare Registrar で、ワンタイムパスワードのメールを届ける設定
- Cloudflare R2 と age で、暗号化したバックアップを30日以内に自動で消す仕組み

**作ったアプリ**: 日付ごとに絵と文章を残す絵日記。IDまたはメールアドレスとパスワード(またはパスキー)でログインし、本文、画像、メールアドレスはアプリ側で AES-256-GCM で暗号化して PostgreSQL に保存します。構成は TypeScript(Node.js 26)、Hono、React、PostgreSQL の npm workspaces です。

**想定する読者**: Spec Kit を実際の開発でどう回すかを知りたい人。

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

許可した端末は Tailscale の暗号化された経路だけを通って Mac に届き、Tailscale Serve が HTTPS を受けてアプリに渡します。インターネットからは到達できません。Mac の外に出るのは、暗号化したバックアップ(R2)と、ワンタイムパスワードや通知のメール(Resend)だけです。図の「運営者」は、アプリを管理する自分のことです。

## Spec Kit での開発の流れ

Spec Kit は、「何をなぜ作るか」を仕様に書き、そこから計画、タスク、実装へと段階的に落としていく、仕様駆動開発のためのツールキットです。今回は Claude Code からスラッシュコマンドで使い、機能ごとに `specs/NNN-<名前>/` のディレクトリとブランチを切って進めました。

| コマンド | 作るもの | 今回の使い方 |
| --- | --- | --- |
| `/speckit-constitution` | `constitution.md`(憲章) | 「セキュリティ最優先」「日記の内容を外部に送らない」「TDD」など、全機能が守る原則を決める |
| `/speckit-specify` | `spec.md` | やりたいことを1文で渡すと、ユーザーストーリー、要件(FR)、成功基準(SC)に展開される |
| `/speckit-clarify` | `spec.md` の Clarifications | 曖昧な点を最大5つ質問され、答えが仕様に記録される |
| `/speckit-plan` | `plan.md`、`research.md`、`data-model.md`、`contracts/`、`quickstart.md` | 技術の選定と理由、憲章との照合(Constitution Check) |
| `/speckit-tasks` | `tasks.md` | ユーザーストーリーごとに並んだ、ファイルパス付きのタスク |
| `/speckit-implement` | コード、テスト、文書 | テストを先に書き、失敗を確かめてから実装。終わったタスクに `[X]` を付ける |

### 例: 「公開された日記に、いいねやコメントを付けたい」

実際の開発の例として、いいねとコメントの機能を追加した [PR #19](https://github.com/satohibiki/diary-log/pull/19) を紹介します。仕様一式は `specs/011-diary-likes-comments/` にあります。それまでは、フォローしている相手の公開日記を読めても、感想を伝える手段がありませんでした。最初に渡した要望は、次の1文だけです。

```text
/speckit-specify フォロー中のメンバーの公開された日記に「いいね」やコメントが入力できるようにする
```

#### 仕様: 1文が7つのユーザーストーリーになる

`spec.md` では、7つのユーザーストーリーと、受け入れシナリオ、要件、成功基準に展開されました。「いいねを付ける」「コメントを書く」だけでなく、次のような、要望の1文には書いていない場面も含まれています。

- 閲覧できない日記には操作できない。拒否の応答は、存在しない日記への応答と区別できない
- 投稿に失敗したら、入力した内容を残し、成功したように見せない
- フォロー関係が終わった後の、いいねとコメントの扱い
- ブロックしている相手どうしには、第三者の日記の上でも互いの反応を見せない

#### 確認: 憲章で決まることは決め、残りだけを聞かれる

「1人が同じ日記に何回いいねできるか」「コメントは何文字までか」などは、AI が憲章や過去の仕様を根拠に決め、理由と一緒に Clarifications に記録されました。人に聞かれたのは、次の3つだけです。

| 聞かれたこと | 回答して決まった仕様 |
| --- | --- |
| いいねとコメントを誰に見せるか | 日記を閲覧できる全員に見せる |
| 日記の本人は、新しい反応にどう気付くか | アプリ内に未読の印を出す(メールは送らない) |
| フォロー関係が終わったら、反応はどうするか | 削除せずに残す |

回答の後には、それが憲章と矛盾しないかの照合も記録されています。例えば未読の印は、データを最小限にするため、保存するのを「まだ見ていない」かどうかだけにして、見た日時は残さないことになりました。

#### 計画: 設計の判断を理由付きで残す

`/speckit-plan` では、22個の脅威と対策、憲章との照合が `plan.md` に、検討して見送った案が `research.md` に書かれました。

- 閲覧の判定は、反応のために新しく作らず、日記の閲覧と同じ関数を使う(別々に持つと、ずれる危険があるため)
- 権限がないときは 403 ではなく 404 を返す(403 だと日記があることが分かるため)
- 反応を書いた人の ID(ハンドル)は応答に含めない(他のフォロワーに ID を知られ、検索されるのを防ぐため)
- 新しい依存パッケージは追加しない

保存の形式とセキュリティの判断は、ADR-0013 にも残しています。

#### タスクと実装: テストを先に書く

`/speckit-tasks` では、49個のタスクに分かれました。共通の土台の次に、「閲覧できない日記には操作できない」を、いいねやコメントより先に作る順番になっています。

`/speckit-implement` では、テストのタスク、実装のタスクの順に進みます。実装中に設計を変えたときは、理由を `tasks.md` や `research.md` に書き戻します。例えば既読化は、当初の「その日記の未読をすべて既読にする」から、「画面に表示した反応だけを既読にする」に変わりました。画面を表示した直後に届いたコメントが、一度も読まれないまま既読になるのを防ぐためです。

#### レビュー: 差し戻して直してからマージ

PR を作った後は、コードレビュー役の AI にレビューしてもらいました(これは Spec Kit のコマンドではありません)。最初の判定は差し戻しで、「コメントが20件を超える日記では、投稿したコメントが画面に出ない」という不具合が見つかりました。この不具合と提案への対応を済ませて、承認後にマージしています。

受け入れシナリオとテストがそろっていても漏れは出るので、レビューの工程は別に用意しておくと安心です。

### やってみて効いたところ

- **計画の段階で前提が崩れるのを捕まえられる**: `/speckit-plan` の調査(本番の公開を扱った005)で、iCloud Drive と Google Drive は削除したファイルをごみ箱に30日残すため「30日以内に消す」を守れないことが分かり、Cloudflare R2 に変えました。実装の後で気付くと、作り直しになっていたところです。
- **憲章が判断の物差しになる**: 「アナリティクスやトラッキングを組み込まない」と書いてあったので、メールの開封トラッキングを切る、DMARC の集計レポートを外部に送らない、といった判断が自然に出てきました。
- **「人がやるタスク」を分けられる**: Tailscale や Cloudflare の管理画面での操作は AI にはできないので、`tasks.md` で「(運営者)」と印を付け、手順書と確認表だけを用意してもらう形にしました。
- **実装したら仕様に戻って直す**: 実装中に「更新の前に DB を起動する段階が要る」と分かったときは、`contracts/` と `tasks.md` も更新し、文書とコードがずれないようにしました。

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

- 本番の設定はリポジトリの外の `~/.config/diary-log/production.env`(権限 600)に置きます。
- `restart: unless-stopped` と Docker Desktop の「ログイン時に起動」で、再起動や異常終了の後も自動で戻ります。
- 操作は `npm run private:up` / `private:deploy` / `private:backup` / `private:restore` にまとめました。`private:deploy` は、未コミットの変更があると止まり、マイグレーションの前に必ずバックアップを取り、マイグレーションに失敗したら古い版を動かし続けます。

### Tailscale Serve: tailnet の中だけの HTTPS の窓口

```bash
tailscale serve --bg --https=443 http://127.0.0.1:3080
```

この1行で、Mac の tailnet 側の 443 番で待ち受け、`<マシン名>.<tailnet名>.ts.net` の Let's Encrypt の証明書を自動で取得・更新し、復号して `127.0.0.1:3080` に転送します。ブラウザが標準で信頼する証明書なので、スマホに mkcert の認証局を入れる必要はありません。`--bg` で設定が保存され、再起動後も自動で復活します。

### ポリシー: 他の利用者には 443 番だけを許す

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

他の利用者の端末からは、アプリには届き、Mac の SSH や開発サーバーには届きません。

また、`tailscale funnel` はインターネットに公開するコマンドです。誤って実行しても動かないように、ポリシーから Funnel の権限を外しました。

### Tailnet Lock: 端末を1台ずつ許可する

端末の承認には Device approval という機能もありますが(Tailnet Lock とは併用できません)、今回は Tailnet Lock を使い、署名されるまで新しい端末がどことも通信できないようにしました。

```bash
tailscale lock status                 # 署名待ちの端末を確かめる
tailscale lock sign nodekey:...       # 署名して許可する
```

- 署名する端末は **2台以上**必要です。運営者の Mac と、運営者のもう1台を先に参加させてから有効にします。
- 他の利用者を招待するのは、有効にした**後**にします。
- 有効にするときに1度だけ表示される10個の disablement secret は、パスワードマネージャーに保管します。

## メール: Resend と Cloudflare Registrar

ワンタイムパスワードのメールは、Resend の無料プランと、Cloudflare Registrar で取った送信専用のドメインで送っています。Resend は、認証した自分のドメインがないと自分のアカウントのアドレスにしか送れないため、ドメインを用意しました。メールが届かないと、登録も、初めて使う端末でのログインも、復旧もできなくなるので、届きやすさを最優先にしました。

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

バックアップは、DB のダンプを age の公開鍵で暗号化して Cloudflare R2 に置き、R2 のライフサイクルルールで28日で自動削除します。プライバシーポリシーで「削除したデータはバックアップに最長30日残る」と約束しているため、これを守れることを条件に、この保存先と削除の方法を選びました。

```bash
pg_dump -Fc | age -r <公開鍵> | rclone rcat r2:diary-log-backups/diary-<日時>.dump.age
```

### 設定のポイント

- **age は公開鍵だけを Mac に置く**。秘密鍵はパスワードマネージャーにだけ置くので、Mac が乗っ取られても R2 の過去のバックアップは読めません。
- **暗号化の前のダンプをディスクに書かない**。パイプでつなぎ、途中のどのコマンドの失敗も失敗として扱います(最後の `rclone` だけ成功しても、`pg_dump` が失敗していたら失敗)。
- **R2 のトークンはこのバケットだけの Object Read & Write**。そのため rclone では `no_check_bucket = true` が必要です(バケットの存在確認が権限エラーになるため)。バケットのロックはライフサイクルより優先されるので設定しません。
- **launchd で1時間ごとに実行し、その日の分があれば何もしない**。「毎日決まった時刻」だと、スリープや電源オフの日に抜けます。毎時実行なら、短時間しか起動しない日を除けば、その日の分が作られます。
- **失敗は macOS の通知で知らせる**。ログには段階名(`dump`、`encrypt`、`upload`)だけを書き、鍵や中身は書きません。
- **復元できることを定期的に確かめる**。`private:restore` は本番とは別の Compose のプロジェクトに復元し、全件を復号できたかを件数だけで表示します(`restored: 2 diaries, 1 users, 4 likes, 5 comments, decrypted: all`)。
- **暗号鍵の写しはパスワードマネージャーへ**。アプリの暗号鍵(`DATA_ENCRYPTION_KEYS`)を失うと全データが読めなくなります。R2 と同じ Cloudflare のアカウントには置きません。

## まとめ

- Tailscale Serve と Tailnet Lock で、証明書の手間もなく、許可した端末だけに HTTPS で公開できます。
- Spec Kit で「本番の公開」も1つの仕様として扱ったことで、仕様 → 調査 → 手順書 → 確認表までがつながり、あとから「なぜこうしたのか」をたどれる状態になりました。

## 参考

- [Tailscale Serve](https://tailscale.com/kb/1312/serve)
- [Tailnet Lock](https://tailscale.com/docs/features/tailnet-lock)
- [Tailnet names and types](https://tailscale.com/kb/1217/tailnet-name)
- [Resend: Add a domain](https://resend.com/docs/add-a-domain)
- [Resend: Send with SMTP](https://resend.com/docs/send-with-smtp)
- [Cloudflare R2: Object lifecycles](https://developers.cloudflare.com/r2/buckets/object-lifecycles)
- [rclone: Amazon S3 (Cloudflare R2)](https://rclone.org/s3/)
