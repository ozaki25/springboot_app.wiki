## インストール

### macの場合

* `brew install postgres`
* `initdb /usr/local/var/postgres -E utf8`
* `postgres -D /usr/local/var/postgres`

### windowsの場合

* 調べて下さい

## データベースとユーザの作成

* `createuser -P test`
  * パスワードなしでよければエンター連打
* `createdb test -O test`

## ログイン

* `psql test -U test`
  * ログインできればOK