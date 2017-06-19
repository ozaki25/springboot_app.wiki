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
  * Web, Thymeleaf, DevTools, PostgreSQL, JPA, Security
* generate projectを押すとzipでダウンロードできる

![spring_initializr](https://user-images.githubusercontent.com/10087419/27265804-bcef12ec-54d5-11e7-8d5b-4ef4fbbc14f1.png)

## Eclipseにimport

* ダウンロードしたzipを任意のworkspaceに展開する
* Eclipseでimportする
  * 「ファイル」 -> 「インポート」 -> 「gradle - Existing Gradle Project」 -> ダウンロードしたフォルダを選択 -> 「完了」

