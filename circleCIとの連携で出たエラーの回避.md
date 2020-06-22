Welcome to the Laravel_circleCI wiki!


## - image: circleci/php:7.1.5-browsers
10行目あたりの`- image: circleci/php:7.1.5-browsers`
これは` - image: circleci/<language>:<version TAG>`こうしないといけないので
`php -v`でPHPのバージョン確認の後、そのバージョンに合わせる。このブランチでは`- image: circleci/php:7.3-browsers`としている。
小数点(?)第2位以降は入れないほうがいいのかも。。
circleCI2.0はここからhttps://circleci.com/docs/2.0/docker-image-tags.json

## checksum "package.json"
あんまり理解していないが、Node.jsのNPMを指定しているっぽい。
Laravel7.16のこのブランチでは`package.json`がNPMのcomposerっぽかったので
それに変更したらエラーが通った。とりあえずNPM探して、そのファイル名に変更する。

