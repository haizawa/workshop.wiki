ODENOSのディレクトリ構成

```
 odenos/
  |
  +-- odenos -- 起動スプリクト
  +-- run-unittests.sh -- testスプリクト
  |
  |-- apps/
  |   +-- example/      --- sampleアプリ群
  |   +-- java/         --- java componentを作成する場合のsample(dummy_driver)
  |   +-- python/       --- python componentを作成する場合のsample(dummy_driver)
  |   +-- rest_sample/  --- rest実行時のサンプルスプリクト
  |
  |-- doc/  -- apiドキュメント
  |
  |-- etc/  -- ODENOS の config
  |    + -- odenos.conf --  起動プロセスの設定
  |                         (app配下のディレクトリを指定することで作成したcomponentを登録可能)
  |    + -- log_*.conf　--  log出力先(default : ./var/log)
  |
  |-- lib/   -- ODENOSのライブラリ(jar,python,ruby) <-buildファイルの格納
  |
  |-- src/   -- ODENOSのソース(java,python,ruby)
  |
  |-- var/
        +-- log  -- log格納
```