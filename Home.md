UWSCRのwikiです

実行方法
----

```powershell
uwscr 0.4.0

Usage:
  uwscr FILE                     : スクリプトの実行
  uwscr FILE [params]            : パラメータ付きスクリプトの実行
                                   半角スペース区切りで複数指定可能
                                   スクリプトからはPARAM_STRで値を取得
  uwscr [(-r|--repl) [FILE]]     : Replを起動 (スクリプトを指定するとそれを実行してから起動)
  uwscr (-a|--ast) FILE          : スクリプトの構文木を出力
  uwscr (-l|--lib) FILE          : スクリプトからuwslファイルを生成する
  uwscr --ast-force FILE         : 構文エラーでも構文木を出力
  uwscr (-c|--code) CODE         : 渡された文字列を評価して実行する
  uwscr (-s|--settings) [OPTION] : 設定ファイル(settings.json)を開く
                        省略時     設定ファイルが存在しない場合は新規に作成する
                        init       設定ファイルを初期化する
                        merge      既存の設定を可能な限り復元し新たな設定ファイルを作成する
  uwscr --schema [DIR]           : 指定ディレクトリにjson schemaファイル(uwscr-settings-schema.json)を出力する
  uwscr (-h|--help|-?|/?)        : このヘルプを表示
  uwscr (-v|--version)           : UWSCRのバージョンを表示
  uwscr (-o|--online-help)       : オンラインヘルプを表示
```

スクリプトファイルのエンコーディング
----

以下に対応しています

- UTF-8
- UTF-16 (BE, LE)
- Shift-JIS

実行環境について
----

### コンソールからの実行

コマンドプロンプトやPowerShellから実行された場合以下のように動作します

- スクリプトの実行
    - print文がコンソールに表示されます
        - `AttatchConsole(FALSE)`を実行することで表示されなくなります
    - printウィンドウが表示されません
        - 表示するには`logprint(TRUE)`を実行してください
    - エラーメッセージがコンソールに表示されます
- replモード
    - 現在のコンソール上で実行されます
- codeモード
    - print文がコンソールに表示されます
- その他
    - 出力はコンソール上で行われます

### コンソール以外からの実行

Explorer等から実行された場合以下のように動作します

- スクリプトの実行
    - print文がprintウィンドウに表示されます
    - エラーメッセージがダイアログで表示されます
- replモード
    - 新たにコンソールが作成されます
- codeモード
    - print文がprintウィンドウに表示されます
- その他
    - 出力はダイアログで行われます

ヘルプ
----

- [[スクリプト構文]]
    - [[新構文使用例]]
- ビルトイン関数
    - [[文字列操作関数]]
    - [[ウィンドウ操作関数]]
    - [[制御関数]]
    - [[システム関数]]
    - [[ファイル操作]]
    - [[ダイアログ]]
    - [[配列操作]]
    - [[数学関数]]
    - [[COMオブジェクト]]
    - [[ブラウザ操作]]
- [[特殊変数]]
- [[REPL]]
- [[設定ファイル]]
- [[ビルド方法]]

コミュニティ
----

- [Discord](https://discord.gg/Y9VtAMZ)
- [UWSC仮掲示板](http://www3.rocketbbs.com/601/siromasa.html)

開発支援
----

[UWSCR開発支援 - CAMPFIRE (キャンプファイヤー)](https://community.camp-fire.jp/projects/view/336074)
