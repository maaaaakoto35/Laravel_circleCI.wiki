Welcome to the Laravel_circleCI wiki!


## - image: circleci/php:7.1.5-browsers
10行目あたりの`- image: circleci/php:7.1.5-browsers`<br>
これは` - image: circleci/<language>:<version TAG>`こうしないといけないので<br>
`php -v`でPHPのバージョン確認の後、そのバージョンに合わせる。このブランチでは`- image: circleci/php:7.3-browsers`としている。<br>
小数点(?)第2位以降は入れないほうがいいのかも。。<br>
circleCI2.0はここからhttps://circleci.com/docs/2.0/docker-image-tags.json<br><br>

## checksum "package.json"
あんまり理解していないが、Node.jsのNPMを指定しているっぽい。<br>
Laravel7.16のこのブランチでは`package.json`がNPMのcomposerっぽかったので<br>
それに変更したらエラーが通った。とりあえずNPM探して、そのファイル名に変更する。<br>

## circleCIと接続する前にmysqlと接続
circleCIと接続するときにmysqlと接続していないとエラーが出る。<br>
`config/database.php`のconnectionにcircle-testを追加する。<br>
https://qiita.com/kazuhei/items/29ee2c3cbd5960814959<br><br>


## dockerのimageのビルド方法
`docker build --build-arg TZ=Asia/Tokyo -f <プロジェクトのルートディレクトリからみたDockerfileのパス> .`<br>
でビルドができる。参考したサイトはhttps://qiita.com/akashixi/items/22482e3a440981b44a50<br>


