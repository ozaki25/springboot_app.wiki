## Spring Initializr

* https://start.spring.io/

### 必要事項を入力

* gradle
* java
* 最新の安定版
* group
  * 任意のパッケージ名
* Artifact
  * 任意のプロジェクト名
* Dependencies
  * これくらい入れておけばとりあえずOK？
  * Web, Thymeleaf, DevTools, PostgreSQL, JPA
* generate projectを押すとzipでダウンロードできる

![spring_initializr](https://user-images.githubusercontent.com/10087419/27268106-57165e90-54e8-11e7-9d13-a0e83a11e2e3.png)

## Eclipseにimport

* ダウンロードしたzipを任意のworkspaceに展開する
* Eclipseでimportする
  * 「ファイル」 -> 「インポート」 -> 「gradle - Existing Gradle Project」 -> ダウンロードしたフォルダを選択 -> 「完了」

## HelloWorld

### DB設定

* ローカルのpostgresにデータベースを作成しておく
  * ここでは以下の情報でアクセスする
    * db名:test
    * ユーザ名:test
    * パスワード: (なし)
* application.propertiesにDB設定を追記
````
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.url=jdbc:postgresql://localhost:5432/test
spring.datasource.username=test
spring.datasource.password=
````

### htmlの作成

* `src/main/resources/templates/`に`index.html`を作成する
````html
<!DOCTYPE HTML>
<meta charset="utf-8" />
<title>hello world</title>
<h1>Hello World!</h1>
````

### controllerの追加

* `src/main/java/com/example/sample`に`Home.java`を作成する
````java
package com.example.sample;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class Home {
    @GetMapping("/")
    public String index() {
        return "index";
    }
}
````

### アプリの起動

* gradleタスクのbootRunを実行する
![bootRun](https://user-images.githubusercontent.com/10087419/27266713-2db1b964-54de-11e7-97d6-9c529d4e50ba.png)
* gradleタスクが表示されていない場合は「ウィンドウ -> ビューの表示 -> その他」からgradleタスクを追加する
* ちなみにアプリを停止する時は赤い四角をクリックする
![stop](https://user-images.githubusercontent.com/10087419/27269341-fe53091c-54f0-11e7-9548-19a7e63899b4.png)

### 画面で確認

* http://localhost:8080/ にアクセスする
![helloworld](https://user-images.githubusercontent.com/10087419/27269267-8b717262-54f0-11e7-9d84-f6bb883edeea.png)
