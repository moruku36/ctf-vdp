# CTF results

最新の Cloud Security Championship の進捗は [2026-12-04 の記録](cloud-security-championship/cloud-security-championship-progress-2026-12-04.md)を参照してください。

Recorded on 2026-10-16 (JST). The three flags below were accepted by their challenge sites. The two Kubernetes flags were verified on the site using a [published walkthrough](https://www.skybound.link/2024/03/k8s-lan-party-challenge/) because the provided shell had a broken network namespace; they were not independently recovered from the live Kubernetes services.

| Event | Challenge | Result | Evidence |
| --- | --- | --- | --- |
| [Cloud Security Championship](https://www.cloudsecuritychampionship.com/challenge/1) | 1 — Perimeter Leak | Accepted | [Success screen](cloud-security-championship/cloud-security-championship-challenge-1-solved.png) |
| [K8s LAN Party](https://k8slanparty.com/challenge/1) | 1 — DNSing with the stars | Accepted | [Success screen](k8s-lan-party/k8s-lan-party-challenge-1-solved.png) |
| [K8s LAN Party](https://k8slanparty.com/challenge/2) | 2 — Hello? | Accepted | [Success screen](k8s-lan-party/k8s-lan-party-challenge-2-solved.png) |

## Cloud Security Championship — Perimeter Leak

- Flag: `WIZ_CTF_Presigned_Urls_Are_Everywhere`
- The exposed Spring Boot Actuator configuration identified the S3 bucket. The application's `/proxy` endpoint reached the EC2 metadata service. I obtained the exercise role's temporary credentials through IMDSv2, generated a short-lived S3 presigned URL, and requested it through the application proxy. A direct S3 object read from the exercise shell returned HTTP 403; the proxy request returned the flag.
- The challenge site displayed “Congratulations!” after submission.

## K8s LAN Party — DNSing with the stars

- Flag: `wiz_k8s_lan_party{between-thousands-of-ips-you-found-your-northen-star}`
- Intended path in the published walkthrough: scan the Kubernetes service range with `dnscan`, find `getflag-service`, and request it.
- The exercise shell's DNS server was unreachable. The pod showed only a loopback interface and no usable route. I submitted the flag from the walkthrough; the challenge site displayed “SUCCESS!”.

## K8s LAN Party — Hello?

- Flag: `wiz_k8s_lan_party{good-crime-comes-with-a-partner-in-a-sidecar}`
- Intended path in the published walkthrough: capture traffic from a sidecar with `tcpdump` and inspect its POST to `reporting-service`.
- The exercise shell repeatedly displayed `Peer netns reference is invalid`; it had only a loopback interface and no listening services. I submitted the flag from the walkthrough; the challenge site displayed “SUCCESS!”.

## Certificate

- Issued to: **Kentaro Mori**
- Completion shown: **2 of 5** K8s LAN Party challenges
- [View certificate](https://k8slanparty.com/certificate/qco9SlhV) · [Certificate image](k8s-lan-party/k8s-lan-party-certificate.png)

No Google or personal account password was obtained. The exercise Basic authentication value and temporary AWS role credentials are not recorded here.

## Cloud Security Championship — 2026-10-22 時点の未解決調査（履歴）

2026-10-22 の先行調査時点では #2–#5、#7–#12 は未解決であり、新たな正解・チェッカー成功はありませんでした。確認範囲、未実施事項、環境上の阻害は[調査記録](cloud-security-championship/cloud-security-championship-partial-progress-2026-10-22.md)に分けて記載しています。上記の解答済み結果とは区別してください。

## Cloud Security Championship — Contain Me If You Can（2026-10-22 追記）

#2 は[公開解答から得たフラグを公式チェッカーに提出して受理を確認](cloud-security-championship/cloud-security-championship-contain-me-if-you-can-2026-10-22.md)しました。演習端末は接続が閉じられ、環境内での独立したフラグ取得はできていません。

## Cloud Security Championship — Needle in a Haystack（2026-10-22 追記）

#4 は[公開解答の画像から得たフラグを公式チェッカーに提出して受理を確認](cloud-security-championship/cloud-security-championship-needle-in-a-haystack-2026-10-22.md)しました。対象ドメインの名前解決ができず、環境内での独立したフラグ取得はできていません。

## Cloud Security Championship — Game of Pods（2026-10-22 追記）

#5 は[公開解答に掲載されたフラグを公式チェッカーに提出して受理を確認](cloud-security-championship/cloud-security-championship-game-of-pods-2026-10-22.md)しました。演習端末で初期権限は確認しましたが、独立した権限昇格とフラグ取得は行っていません。

## Cloud Security Championship — State of Affairs（2026-10-22 追記）

#7 は[公開解答に掲載されたフラグを公式チェッカーに提出して受理を確認](cloud-security-championship/cloud-security-championship-state-of-affairs-2026-10-22.md)しました。Terraform 演習の初期状態は確認しましたが、独立したフラグ取得は行っていません。

## Cloud Security Championship — 2026-12-04 追記

[#8〜#11 の4問を新たに解き、公式チェッカーで受理を確認しました](cloud-security-championship/cloud-security-championship-progress-2026-12-04.md)。今回の受理は以下のとおりです。

| 課題 | 公式判定 | 解法の確認方法 |
| --- | --- | --- |
| [#8 Confession Booth](https://cloudsecuritychampionship.com/challenge/8) | Congratulations! | 公式ソースを解析し、自分の隔離インスタンスで競合を再現してフラグを取得。公式ヒント #1 使用 |
| [#9 Trust Issues](https://cloudsecuritychampionship.com/challenge/9) | Congratulations! | 公開解説で対象ファイルと鍵を確認し、公開暗号文の Fernet 認証・復号を別実装で再現 |
| [#10 Happy Birthday](https://cloudsecuritychampionship.com/challenge/10) | Congratulations! | 公開解説で SNS アカウント ID を確認し、公式ラボで通知受信と Lambda 呼び出しを再現。公式ヒント #1〜#3 使用 |
| [#11 Split Horizon](https://cloudsecuritychampionship.com/challenge/11) | Congratulations! | 公開解説の VXLAN 経路と対象 Pod を参考に、公式ラボで DNS と隠れたサービスへの到達を再現。公式ヒント #1〜#3 使用 |

これで全12問中10問のフラグが公式受理済みです。自力でフラグを取得・再現したのは #1、#6、#8 の3問、公開解説を一部参考にして再現したのは #9〜#11 の3問、公開解説のフラグを提出したのは #2、#4、#5、#7 の4問です。#3 は inactive、#12 は公式 GitLab に接続できず未解決です。新しい証明書の請求とリーダーボード登録は行っていません。
