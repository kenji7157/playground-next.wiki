# 前提知識

## Dockerfile

- Dockerfileとは、新規にDockerイメージを作成するための手順を記したテキストファイル。Dockerイメージの設計図。  
- Dockerfileをbuildすることで、Docker imageを作ることが出来

```
$ docker
```

### Dockerfile内のコマンド

- CMD
  - 完成したイメージからコンテナを作成するときに実行される
- RUN
  - ビルド時にコンテナ内で実行される

## docker-compose.yml

- 複数のコンテナの定義が記載されており、本ファイルを利用してDockerビルドやコンテナ起動をすることができる

### ymlファイルの書き方

- version
  - docker-composeで使用するバージョンを定義
  - バージョンによって、docker-compose.ymlの書き方が異なる
- services
  - アプリケーションを動かすための各要素
  - サービス名は任意で指定可能
  - 定義される各サービスは、`image`か`build`のどちらかを指定する必要がある
- servicesの設定項目
  - build
    - `Dockerfile`を含むディレクトリのパスか、GitレポジトリのURLを指定 
  - ports
    - ホスト側とコンテナ側の両方のポートを指定（`ホスト側:コンテナ側`）できる
  - container_name
    - デフォルトで生成される名前ではなく、カスタム・コンテナ名を指定
  - volumes
    - ボリュームとしてマウントするパス（場所）を指定
  - command
    - `docker-compose up` を実行したときに、その内容が実行される


## DockerによるNext.jsの環境構築

参考記事：https://zenn.dev/tkakmtst/articles/44d857610165d8  
いけない  
参考記事：https://amateur-engineer-blog.com/nextjs-docker-compose/  
いけた  

##