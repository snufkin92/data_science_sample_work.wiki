# 用語
## AWS（Amazon Web Services）
Amazonが、クラウドコンピューティングを利用して、ストレージやデータベース、サーバなど貸し出しているサービスプラットフォームの事。

## Amazon EC2 (Amazon Elastic Compute Cloud)
仮想サーバ。構築した仮想サーバをインスタンスと呼ぶ。
ちなみに、`Elastic` とは `弾力のある` 、`柔軟な`という意味。

## Amazon EBS (Amazon Elastic Block Store)
EC2用の永続ストレージ。
EC2にもデータを保存する領域はあるが、停止するとデータも消えてしまう為、永続的に保存したいデータはEBSを保存するのが基本。

## Amazon S3 (Amazon Simple Storage Service)
オンラインストレージ.
EBSとの違いは容量が無制限で、料金が安い事。（EBSの 約1/5倍）
EBSは容量に制限があるから、容量が大きくなってくると向かない。
S3はAPIまたはAWS CLIにてプログラムから操作（ファイルのアップロード、ダウンロード、削除）ができる。
- バケット：領域のこと。
- オブジェクト：バケットに格納されるデータのこと。
出典：[【AWS】S3まとめ](https://qiita.com/iron-breaker/items/f35c1d54887c434a321a)

## Amazon Route53
DNSサービス (53はDNSのポート番号から来ているらしい）  
AWSとオンプレミスのサーバをつなぐための名前解決などにも使われるらしい。  
AWSのRoute53でDNSのレコードを設定すると、世界中のDNSサーバにコピーされるから、ものすごく信頼性が高い。

## Amazon SageMaker 
機械学習用の環境。
ディープラーニング用はAWS 深層学習 AMI？

## ELB

## Amazon VPS (Amazon Virtual Private Cloud)
AWS上に利用者が占有可能な仮想プライベートネットワークを構築するためのサービス。
このVPCの内部にIPサブネットを作成し、その中に仮想サーバーの「EC2」やデータベースサーバーの「RDS」といったAWSのリソースを配置する。
- ユーザ側で使いたいIP空間(VPC) を作成
- VPCにユーザがサブネットを切ることができる
- サブネット単位で アクセスリストが設定できる

## エンドポイント
ウェブサービスのエントリポイントとなる URL。
例）Amazon DynamoDBの場合：　https://dynamodb.us-west-2.amazonaws.com

## CloudFormation
インフラ構築をソースコード化したものを読み込んでAWS上に環境構築してくれるサービス

## CodePipeline
システムのリリースにおけるプロセスを監視し、自動化・視覚化してくれるサービス。  
GitHubでMasterブランチへのマージを検知 ＝> ビルド => デプロイ作業を自動で行ってくれる、みたいな事ができるらしい。

## CodeBuild
CodePipelineで連携している機能の一部。自動でビルドしてくれる

## CodeDeploy
CodePipelineで連携している機能の一部。自動でデプロイしてくれる

## Direct Connect（DX）
いわゆる専用線


## EIP

## RDS
RDB。
- Amazon Aurora
- Oracle
- Microsoft SQL Server
- PostgreSQL
- MySQL
- MariaDB
が使える。
中でも Amazon Auroraは1分あたり600万回のインサート、3000万件のセレクトが可能らしい。

## Redshift
DWH。
2TBから最大1.6PBまでスケール可能でログなどのビッグデータを保存するのによく使用される。  
カラムナー（列指向）と呼ばれるデータ格納方式が特徴。

Redshift は、PostgreSQL 8.0.2 に基づいている。

## ElastiCache
KVSのキャッシュサービス。
Memcached・Redis から選べる。

## AMI (Amazon Machine Image)
ソフトウェア構成(OS、APサーバーなど)を記録したテンプレート。

## IAM (AWS Identity and Access Management)
AWSへのアクセスを安全に制御するための仕組み。
