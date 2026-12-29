# 2026年12月29日 - Azure Updates 要約レポート (詳細モード)

**生成日時**: 2026年12月29日
**対象期間**: 過去 24 時間以内
**処理モード**: 詳細モード
**更新件数**: 2 件

## 更新一覧

### 1. Generally Available: IPv6 support for Application Gateway WAF 

**公開日時**: 2026年12月28日 17:28:27 UTC
**リンク**: [Generally Available: IPv6 support for Application Gateway WAF ](https://azure.microsoft.com/updates?id=573861)

**アップデートID**: 573861
**情報源**: Azure Updates API

**カテゴリ**: Launched, Networking, Security, Application Gateway, Web Application Firewall, Features

**要約**:

- 何が更新されたか  
Azure Application Gateway Web Application Firewall（WAF）でIPv6サポートが一般提供（GA）されました。

- 主な変更点や新機能  
Application Gateway v2のデュアルスタック構成において、WAFがIPv6トラフィックの検査およびポリシー適用を行えるようになりました。これにより、従来のIPv4と同様のセキュリティ保護をIPv6通信にも適用できます。

- 影響を受ける対象  
Azure Application Gateway v2をデュアルスタック（IPv4/IPv6）で利用している環境、および今後IPv6対応を検討しているユーザーや組織が対象となります。

- 注意点があれば記載  
本機能はApplication Gateway v2のデュアルスタック構成でのみ利用可能です。既存のシングルスタック（IPv4のみ）環境では影響がありません。また、WAFポリシーやルールセットの設定がIPv6トラフィックにも適用されることを確認してください。

**詳細**:

Azure Application Gateway Web Application Firewall（WAF）におけるIPv6サポートが一般提供（GA）となりました。このアップデートの背景には、インターネットにおけるIPv6アドレスの普及と、企業ネットワークやクラウド環境におけるIPv6トラフィックの増加があります。従来、Application Gateway WAFは主にIPv4トラフィックの検査と保護を提供していましたが、今回のアップデートにより、デュアルスタック構成（IPv4とIPv6の両方をサポートする構成）のApplication Gateway v2デプロイメントにおいて、IPv6トラフィックに対しても同等のセキュリティポリシーの適用と検査が可能となりました。

具体的な機能としては、WAFがIPv6アドレスからのトラフィックを検査し、既存のセキュリティルールやカスタムポリシーをIPv6トラフィックにも適用できる点が挙げられます。これにより、従来のIPv4環境と同様に、SQLインジェクションやクロスサイトスクリプティングなどのWebアプリケーション攻撃からアプリケーションを保護することができます。技術的には、Application Gateway v2のデュアルスタック構成を利用することで、フロントエンドIPとしてIPv4およびIPv6の両方を割り当てることができ、WAFエンジンがそれぞれのプロトコルに対応したトラフィックをリアルタイムで解析・制御します。

活用シナリオとしては、グローバル展開しているWebサービスや、IPv6対応が求められる公共機関・大規模企業のWebアプリケーションにおいて、IPv6経由のアクセスにも一貫したセキュリティ対策を適用したい場合に有効です。また、既存のApplication Gateway v2環境をデュアルスタック構成に拡張することで、追加のセキュリティ設定を変更することなく、IPv6トラフィックにもWAF保護を拡張できます。

注意点としては、IPv6サポートはApplication Gateway v2のデュアルスタック構成に限定されているため、v1 SKUやシングルスタック構成では利用できません。また、WAFポリシーやルールセットの挙動はIPv4と同一ですが、ネットワーク設計やファイアウォール設定においてIPv6特有の考慮が必要となる場合があります。

関連するAzureサービスとの連携については、Azure Front DoorやAzure Firewallなどの他のセキュリティサービスと組み合わせることで、エンドツーエンドのセキュリティ強化が可能です。特に、マルチレイヤーでの防御を実現したい場合や、グローバルな負荷分散とセキュリティを両立したい場合に有効です。

詳細は公式アップデートページ（https://azure.microsoft.com/updates?id=573861）を参照してください。

---

### 2. Public Preview: One click upgrade to Hyperscale

**公開日時**: 2026年12月28日 16:59:02 UTC
**リンク**: [Public Preview: One click upgrade to Hyperscale](https://azure.microsoft.com/updates?id=583246)

**アップデートID**: 583246
**情報源**: Azure Updates API

**カテゴリ**: In preview, Databases, Hybrid + multicloud, Azure SQL Database, Feature

**要約**:

【何が更新されたか】  
Azure SQL Database Hyperscaleへのワンクリックアップグレード機能が、SQL Server Management Studio（SSMS）でパブリックプレビューとして提供開始されました。

【主な変更点や新機能】  
SSMSから直接、既存のSQL ServerデータベースをHyperscaleにアップグレードできる統合されたエンドツーエンドの移行体験が追加されました。Hyperscaleへの対応状況のアセスメントもSSMS上で実施可能です。

【影響を受ける対象】  
オンプレミスやAzure上のSQL ServerデータベースをAzure SQL Database Hyperscaleへ移行・モダナイズしたい技術者や管理者が対象です。SSMSを利用しているユーザーが主に恩恵を受けます。

【注意点】  
本機能はパブリックプレビュー段階のため、商用環境での利用には慎重な検証が必要です。SSMSの最新バージョンが必要となる場合があるため、事前に対応状況を確認してください。

**詳細**:

本アップデートは、SQL Server Management Studio（SSMS）からAzure SQL Database Hyperscaleへのワンクリックアップグレード機能のパブリックプレビュー公開に関するものです。背景として、従来のオンプレミスSQL Serverデータベースをクラウド環境へ移行・モダナイズする際には、複雑な評価や移行プロセスが必要でしたが、今回のアップデートはそのプロセスを大幅に簡素化することを目的としています。これにより、技術者はSSMS上で直接、データベースのHyperscale対応状況を評価し、統合されたエンドツーエンドの移行パスを利用して、Azure上の最新スケーラブルデータベースサービスへアップグレードできるようになります。

具体的な機能としては、SSMSからデータベースのHyperscale対応状況を評価する機能が提供されます。これにより、既存のSQL ServerデータベースがHyperscaleに適合しているかどうかを事前に確認でき、適合している場合はそのままアップグレードプロセスを開始できます。アップグレード操作はSSMSのインターフェースから一貫して実行できるため、従来の手動による移行作業や複数ツールの利用が不要になります。

技術的な仕組みとしては、SSMSがAzure SQL Database Hyperscaleの評価機能とアップグレードプロセスを統合しており、データベースの互換性チェックや移行手順が自動化されています。これにより、データベースのスキーマやデータの整合性を保ちながら、Hyperscale環境への移行を効率的に実施できます。

活用シナリオとしては、オンプレミスで運用しているSQL Serverデータベースをクラウドへ移行し、Azure SQL Database Hyperscaleの高いスケーラビリティやパフォーマンスを活用したい場合に有効です。特に、データ量の増加やアクセス負荷の高まりに対応する必要があるシステムにおいて、Hyperscaleへのアップグレードは大きなメリットとなります。

注意点としては、Hyperscaleへのアップグレードが全てのデータベースに適用できるわけではなく、事前の対応状況評価が必須です。また、SSMSのバージョンやAzure環境の設定によっては、一部機能が利用できない場合があります。さらに、アップグレード後の運用や管理方法が従来と異なるため、事前にAzure SQL Database Hyperscaleの仕様や制限事項を十分に確認する必要があります。

関連するAzureサービスとしては、Azure SQL Database、Azure Data Migration Serviceなどが挙げられます。これらのサービスと連携することで、より高度なデータベース移行や運用管理が可能となります。今回のアップデートは、Azure SQL Database Hyperscaleへの移行をSSMSからシームレスに実施できる点で、技術者にとって実用的かつ効率的な機能拡張となっています。

---


*このレポートは自動生成されました - 2026-12-29 12:01:30 JST*