UWSCRのwikiです

実行方法
----

※ 現時点ではPowerShellやコマンドプロンプトからの実行を推奨します

```powershell
uwscr FILE                       : スクリプトの実行
uwscr FILE [param1, param2, ...] : パラメータ付きでスクリプトを実行
uwscr [(-r|--repl) [FILE]]       : Replを起動 (スクリプトを指定するとそれを実行してから起動)
uwscr (-a|--ast) FILE            : スクリプトの構文木を出力
uwscr --ast-force FILE           : 解析エラーの場合も構文木を出力する
uwscr (-l|--lib) FILE            : スクリプトからuwslファイルを生成する
uwscr (-c|--code) CODE           : 渡された文字列を評価して実行する
uwscr (-s|--settings)            : 設定ファイル(settings.json)を開く
uwscr (-h|--help)                : ヘルプを表示
uwscr (-v|--version)             : UWSCRのバージョンを表示
uwscr (-o|--online-help)         : オンラインヘルプを表示
```

スクリプトファイルのエンコーディング
----

以下に対応しています

- UTF-8
- UTF-16 (BE, LE)
- Shift-JIS

ヘルプ
----

- [[スクリプト構文]]
    - [[新構文使用例]]
- ビルトイン関数
    - [[文字列操作関数]]
    - [[ウィンドウ操作関数]]
    - [[制御関数]]
    - [[システム関数]]
    - [[数学関数]]
    - [[COMオブジェクト]]
- [[特殊変数]]
- [[REPL]]
- [[設定ファイル]]

コミュニティ
----

- [Discord](https://discord.gg/Y9VtAMZ)
- [UWSC仮掲示板](http://www3.rocketbbs.com/601/siromasa.html)

開発支援
----

[UWSCR開発支援 - CAMPFIRE (キャンプファイヤー)](https://community.camp-fire.jp/projects/view/336074)
