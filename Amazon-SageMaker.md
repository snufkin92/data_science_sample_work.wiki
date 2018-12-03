出典：[【初心者向け】Amazon SageMakerではじめる機械学習 #SageMaker](https://dev.classmethod.jp/machine-learning/getting-started-with-amazon-sagemaker/)
出典：[GitHubのWikiに画像を貼付ける際にちょっと迷ったのでメモ。](https://qiita.com/jollyjoester/items/55a863d6b53f8ffd2d48)

# AWSアカウントおよび管理ユーザーの作成

# S3バケットの作成
![バケットの作成](img/sagemaker/001.jpg)

# Amazon SageMaker ノートブックインスタンスの作成
[1. ノートブックインスタンスの作成](https://console.aws.amazon.com/sagemaker/)をクリック。
1. インスタンス名に適当な名前を設定して、「新しいロールの作成」を選択します。他の設定は全て初期状態のままにしておきます。 

# 無料アカウントで、ml.m4.xlargeインスタンスを使ってdeployしようとすると

>The account-level service limit 'ml.m4.xlarge for endpoint usage' is 0 Instances, with current utilization of 0 Instances and a request delta of 1 Instances. Please contact AWS support to request an increase for this limit.

と怒られる。
> サインアップ後最初の 2 か月間に、1 か月あたり、モデル構築のための notebook 利用に t2.medium インスタンスを 250 時間、トレーニングに m4.xlarge インスタンスを 50 時間、リアルタイム推論とバッチ変換用の機械学習モデルのデプロイに m4.xlarge インスタンスを合計で 125 時間、無料でご利用いただけます。

とあるのに・・・
とにかく、AWSのサポートに連絡して制限を緩和してもらう必要がある。
参照：[Amazon SageMakerでml.p2.xlargeを使おうとしたらResourceLimitExceededって怒られた](https://qiita.com/okazy/items/b32e552cf36c3c815810)

https://qiita.com/okazy/items/b32e552cf36c3c815810