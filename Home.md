Welcome to the RingEngine wiki!

# 設計

|名前|パターン|
|:-|:-|
|ディレクトリ名|UpperCamelCase|
|ソースファイル名|UpperCamelCase|


# モジュール

|ディレクトリ名|内容|
|:-|:-|
|Private|外部に公開しない|
|Public|外部に公開する|
|Samples|サンプル|
|Tests|テスト|

# ソースファイルのエンコード
.editorconfigで指定する。
Gitのフックスクリプトでチェックする。
|種類|内容|
|:-|:-|
|C, CXX|UTF-8 with BOM|
|CMake|UTF-8|
|Batch|UTF-8|

# サードパーティ

事前にインストールできるものは、インストール用のスクリプトを用意する。（バージョン指定）

## インストール用のスクリプト
バージョンを明確にする。
必要なものは用意する。
ビルド済みのバイナリがある場合はそちらを使用する。
