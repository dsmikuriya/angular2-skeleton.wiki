# 不明点メモ #

| 課題 | 解決策 |
| ----------- | ----------- |
| angularjs2のskeletonはどうやって作るのか | 標準搭載(Angular CLI)のngコマンドによって作成できる |
| componentはどうやって作るのか | 標準搭載(Angular CLI)のngコマンドによって作成できる |
| ベースとなるcssをstyle.cssからbootstrapに変更したい | .angular-cli.jsonのstylesにダウンロードしたcssを明記しサーバ再起動 |
| pathのルーティング機能はどうやって追加するのか | 標準搭載の@angular/routerを使うとできるっぽい。routing用のモジュールを作成すること。<br><a href="https://github.com/angular/angular/blob/master/aio/content/examples/toh-pt6/src/app/app-routing.module.ts" target="_blank">詳細はここ</a><br>app.component.htmlのコンテンツ可変箇所にrouter-outletタグを挿入しておくこと<br>app.module.tsにrouter用モジュールを追加しておくこと<a href="https://github.com/angular/angular/blob/master/aio/content/examples/toh-pt6/src/app/app.module.ts" target="_blank">詳細はここ</a> |
| コンポーネント間でデータを共有して使用する場合はどうする？ | Serviceを活用するっぽい。<a href="http://christina04.hatenablog.com/entry/2017/01/19/041235" target="_blank">詳細はここ</a> |
| 外部のAPIにアクセスする場合の実装方法は？ | angularjs2標準搭載のService、HTTPを使うっぽい。<a href="http://wordpress.honobono-life.info/code/angular2%E3%81%A7http-post%E9%80%81%E4%BF%A1/" target="_blank">詳細はここ</a>と<a href="http://chronosdeveloper.hatenablog.com/entry/2016/08/24/003636" target="_blank">詳細はここ</a> |
| 設定情報はどこに書いてどう呼び出す？（configモジュール的な） | おそらくenvironmentsディレクトリ以下のファイルに書くのが妥当。<a href="https://medium.com/beautiful-angular/angular-2-and-environment-variables-59c57ba643be" target="_blank">詳細はここ</a> |
| WEBからファイルをインポートして読み込ませるには？ | FileReaderを使って読み込める。<a href="https://www.syncfusion.com/forums/128693/data-binding-for-input-type-file">詳細はここ</a>。_handleReaderLoadedを記述しているコードが参考になる |
| モーダル（ダイアログ）を実装するには？ | angular materialが良い？<a href="https://material.angular.io/components/dialog/overview">詳細はここ</a>。<a href="https://medium.com/@tarik.nzl/making-use-of-dialogs-in-material-2-mddialog-7533d27df41">ここも参考になる</a> |