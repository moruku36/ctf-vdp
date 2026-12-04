# Cloud Security Championship — 2026-12-04 進捗

2026-12-04（JST）時点の記録です。以前の結果は [RESULTS.md](../RESULTS.md) と各課題の記録を参照してください。今回、未着手だった #8〜#11 のフラグを公式チェッカーに提出し、すべて「Congratulations!」を確認しました。新たな証明書の請求やリーダーボード登録は行っていません。

| # | 課題 | 現在の状態 | 検証方法 |
| --- | --- | --- | --- |
| 1 | [Perimeter Leak](https://cloudsecuritychampionship.com/challenge/1) | 受理済み | 以前に自力で取得・提出 |
| 2 | [Contain Me If You Can](https://cloudsecuritychampionship.com/challenge/2) | 受理済み | 公開解説のフラグを提出。環境内では再現できず |
| 3 | [Breaking The Barriers](https://cloudsecuritychampionship.com/challenge/3) | inactive | 公式ページで利用停止を確認 |
| 4 | [Needle in a Haystack](https://cloudsecuritychampionship.com/challenge/4) | 受理済み | 公開解説のフラグを提出。環境内では再現できず |
| 5 | [Game of Pods](https://cloudsecuritychampionship.com/challenge/5) | 受理済み | 公開解説のフラグを提出。権限昇格は独立に再現できず |
| 6 | [Malware Busters!](https://cloudsecuritychampionship.com/challenge/6) | 受理済み | [以前の自力解析・提出](cloud-security-championship-malware-busters-2026-10-18.md) |
| 7 | [State of Affairs](https://cloudsecuritychampionship.com/challenge/7) | 受理済み | 公開解説のフラグを提出。環境内では再現できず |
| 8 | [Confession Booth](https://cloudsecuritychampionship.com/challenge/8) | **2026-12-04 新規受理** | 公式ソースから登録・ログイン間の競合を特定し、自分の隔離インスタンスでフラグを取得。公式ヒント #1 使用 |
| 9 | [Trust Issues](https://cloudsecuritychampionship.com/challenge/9) | **2026-12-04 新規受理** | [公開解説](https://nerdymark.com/trust-issues-ctf-writeup)で対象ファイルと鍵を確認。公開暗号文を別実装で認証・復号してフラグを取得 |
| 10 | [Happy Birthday](https://cloudsecuritychampionship.com/challenge/10) | **2026-12-04 新規受理** | [公開解説](https://writeups.arbaazjamadar.com/wiz/wiz-happy-birthday-aws-stringlike-bypass-s3-sns-exfiltration/)で SNS のアカウント ID を確認。公式ラボで通知受信から Lambda 呼び出しまで再現。公式ヒント #1〜#3 使用 |
| 11 | [Split Horizon](https://cloudsecuritychampionship.com/challenge/11) | **2026-12-04 新規受理** | [公開解説](https://nerdymark.com/split-horizon-ctf-writeup)の VXLAN 経路と対象 Pod を参考に、公式ラボで CoreDNS と隠れたサービスへの到達を再現。公式ヒント #1〜#3 使用 |
| 12 | [Glass House](https://cloudsecuritychampionship.com/challenge/12) | 未解決 | 公式 GitLab のソース公開先がこちらの環境で名前解決・接続できず、提出未実施 |

**集計:** 12問中10問のフラグが公式チェッカーで受理済み。内訳は自力取得・再現3問（#1、#6、#8）、公開解説を参考にした再現3問（#9〜#11）、公開解説のフラグを提出した4問（#2、#4、#5、#7）。#3 は inactive、#12 は未解決です。「受理済み」と「自力で解けた」は区別しています。

#9 の不審な pytest モジュールは実行していません。#10 の一時的な SNS 購読と #11 の一時的な VXLAN インターフェースは作業後に解除・削除しました。短期認証トークン、Webhook URL、演習用認証情報、生ログはこの公開記録に載せていません。
