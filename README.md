# 配信ランプ（haishin-lamp）のインフラ

複数の配信サイトでの配信中・オフラインの状況を、1つの画面で管理できるアプリです。<br>
YouTube・Twitch・Kick・ツイキャスの4サイトに対応しています。

- アプリ：https://lamp.awai-apps.com
- このリポジトリには、AWS の構成を定義したテンプレート（CloudFormation / AWS SAM）だけを置いています。アプリのコードは含みません。

| はじめて開いたときの画面 | 配信者を登録した画面 |
| --- | --- |
| ![使い方の説明が表示された、はじめの画面](docs/images/app-start.png) | ![配信中の配信者が上に並び、配信タイトルを開いた画面](docs/images/app-list.png) |

配信中のサイトは、アイコンの下線が明るくなります。1人の配信者に、複数のサイトをまとめて登録することができます。

## 構成

CloudFront で受付をして、内部の処理は Lambda、ユーザーごとの情報は DynamoDB で管理しています。

```mermaid
flowchart LR
  User[利用者のブラウザ] --> CF[CloudFront + WAF]
  CF -->|画面のファイル| S3[S3]
  CF -->|API| Lambda[Lambda]
  Lambda --> DDB[DynamoDB]
  Lambda --> Cognito[Cognito]
  Lambda --> Sites[各配信サイトの API]
  Cognito --> Resend[Resend でメール送信]
```

通常の費用は、月8ドル前後です。

## 使っている技術

| 分類 | 技術 |
| --- | --- |
| IaC | AWS SAM（CloudFormation） |
| 配信 | CloudFront、WAF、S3、Route 53、ACM |
| 処理 | Lambda（Node.js 24、arm64） |
| データ | DynamoDB |
| 認証 | Cognito、Cloudflare Turnstile |
| メール | Resend（送信）、SES（DMARC レポートの受信） |
| 秘密の値 | SSM Parameter Store、Secrets Manager、KMS |
| 監視 | CloudWatch、SNS、EventBridge、SQS、CloudTrail、GuardDuty、AWS Budgets |
| 画面 | PWA（HTML・CSS・JavaScript） |

## 設計で工夫したこと

- **入口は CloudFront のみ**：OAC により、S3 と Lambda には CloudFront からのみ届きます。
- **配信状況のキャッシュ**：調べた結果を配信者ごとに4分間保存し、利用者同士で共有して、外部 API の利用を抑えています。
- **データの消し方を分ける**：取り直せるデータはスタックと一緒に消え、利用者のデータは残して PITR で復元できるようにしています。
- **サインイン**：メール経由で送付したコードで認証し、Cookie には推測できない文字列だけを渡します。Cognito のトークンはブラウザに渡しません。
- **SES の代わりに Resend**：SES の本番利用の申請が通らなかったため、Resend でメールを送っています。届かなかったアドレスには送信を止めます。
- **監視は別のスタック**：GuardDuty の検知を全リージョンから東京に集めて通知し、DMARC でなりすましメールを見張っています。

選ばなかった案と理由は、[設計の詳細](docs/design.md) の「判断の記録」に、各部分の詳しい説明とあわせて書いています。

## スタック

| テンプレート | 内容 |
| --- | --- |
| `template.yaml` | アプリ本体 |
| `security-monitoring-template.yaml` | 操作記録（CloudTrail）と GuardDuty の通知 |
| `guardduty-delivery-queue-template.yaml` | 転送できなかった GuardDuty の検知の保管（リージョンごと） |
| `guardduty-delivery-monitoring-template.yaml` | GuardDuty の転送の見張り |
| `dmarc-monitoring-template.yaml` | DMARC のレポートの受信と通知 |

## 今後の改善

- セッションの自動更新（最長90日）
- 自動停止の条件の見直し
- SCP で使わないリージョンを閉じる
- Lambda ごとの予約同時実行
- GuardDuty の重要な検知への自動の対応
- DMARC の方針を段階的に `p=reject` まで上げる
- SES の本番利用を再申請し、メールの送信を Resend から SES へ移す

## 作り方について

要件、AWS の構成、本番の運用は、私が決めています。コードは生成 AI を使って書きました。
