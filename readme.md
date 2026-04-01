# ardk_sample

ardkのサンプル

VPSの精度を確認できるサンプル

[screen-20250804-160636_1.webm](https://github.com/user-attachments/assets/2c5ae30a-cefd-4f32-a934-7c2bbfac88d5)

## ardk

Niantic SpatialがリリースしているARのSDK

https://lightship.dev/docs/ja/ardk

バージョン3.0からARFoundationをベースに機能を拡張するものという立場になり扱いやすくなった。

使える機能はが多く、それらを試すには[サンプルプロジェクト](https://lightship.dev/docs/ja/ardk/sample_projects/)を実際にビルドしてみるとよさそう。

## ardk vps

ardkを使ったvpsについて

ドキュメントは[こちら](https://lightship.dev/docs/ja/ardk/how-to/vps/real_world_location_ar/)。これに沿ってやればできる。

### 1. Niantic開発アカウントの作成

まず[niantic-dev](https://www.nianticspatial.com/products/niantic-sdk)にアクセスしてアカウントを作る。

### 2. Scaniverseのインストール

次にスマホで[scaniverse](https://apps.apple.com/jp/app/scaniverse-3d-scanner/id1541433223)を入れる。たぶんAndroidよりiPhoneの方がいい。

### 3. Scaniverseでスポットにしたい場所をスキャンする

scaniverse起動時にアカウントを求められるので、さっき作った開発者アカウントを使う。

すると「Geospatial Browser」というWebView画面が解放されるので、その流れでスポットに使いたい場所を3Dスキャンする。

スキャン後アップロード。

![](./docs/2.png)

### 4. 開発者ポータルでもGeospatial Browserを開く

Geospatial BrowserをWebブラウザで開くと、さっきのデータが処理中になっている。

![](./docs/3.png)

処理が終わったらzipファイルが生成されるのでダウンロードする。

```
中身は3Dスキャンデータと位置情報に関するデータ
```

### 5. 開発者ポータルでプロジェクトを作ってAPIキーを発行

APIキーを発行する。

![](./docs/1.png)

### 6. UnityでAR環境とARDKをセットアップする。

[こちら](https://lightship.dev/docs/ja/ardk/setup/)を参照してセットアップする。


### 7. UnityでWaySpotデータをパースしオブジェクトを配置する。

こんな感じ。

![](./docs/4.png)

全部上手くいってればこれでビルドしてスキャンした場所を見ればCubeが表示される。

![](./docs/5.png)


## ardkの所感

ardkはすごく高機能なSDKで、カメラを通して環境を把握する機能が多くてAPIも使いやすい。

ARにおいて環境のデータが多いのはいいことに違いないのでここは素晴らしい。

自分でスキャンした場所なら屋内で使えるのもすごい。昼夜対応もそれぞれの時間帯でスキャンを行って時間帯で切り替えれば対応できる。

