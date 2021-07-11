# macOSにおける環境構築の補足

Ruby on Railsの環境構築をMacOSで行った際、疑問として挙がった下記の内容についての補足を行う。

- homebrewとは
- シェルについて
- コマンドについて

補足するにあたって必要になる知識・用語の解説は都度記載するが、今回は上記の3つを理解できれば良いため、低レイヤーについての詳しい話は当ドキュメントでは割愛している。

## homebrewとは

macOSのパッケージ管理システム。

### パッケージ管理システムって何

普段Windowsを使用していて、Unix/Linuxをほとんど触ったことがない場合はあまり聞き馴染みがない言葉かもしれない。  
WindowsでRubyの環境構築を行いたい場合、インストーラーをダウンロードし、インストーラーから各種ライブラリ等のインストールを行うが（WSL2は除く）、Unix/Linuxの場合はパッケージ管理システムというものを用いてインストールを行う。  
パッケージもインストーラーと同様、動作に必要なライブラリ等が含まれており、パッケージ管理システムではインストールしたパッケージの一覧取得やパッケージの削除等がコマンド1つで行える。  
例として、`Node.js`のインストールをする場合の手順の違いを確認してみる。（Rubyは環境構築で説明していて、かつ必要なパッケージが多く面倒なため`Node.js`で・・・。）

#### Windows (GUI)

<details>

<summary>全て表示する</summary>

Node.jsのサイトへ移動し、インストーラーをダウンロードする。

![nodejs_1](https://user-images.githubusercontent.com/85621608/125204280-6d905480-e2b7-11eb-89e5-085813971b99.png)

ダウンロードしたインストーラーを起動し、インストールを進めていく。

![nodejs_2](https://user-images.githubusercontent.com/85621608/125204282-708b4500-e2b7-11eb-8526-49e6d86cbf09.png)

![nodejs_3](https://user-images.githubusercontent.com/85621608/125204283-7123db80-e2b7-11eb-8d26-032faa9d76eb.png)

![nodejs_4](https://user-images.githubusercontent.com/85621608/125204284-7123db80-e2b7-11eb-8251-edb0f8528078.png)

![nodejs_5](https://user-images.githubusercontent.com/85621608/125204285-71bc7200-e2b7-11eb-927c-278748bbced2.png)

![nodejs_6](https://user-images.githubusercontent.com/85621608/125204287-71bc7200-e2b7-11eb-9f17-e95d5787901b.png)

![nodejs_7](https://user-images.githubusercontent.com/85621608/125204288-71bc7200-e2b7-11eb-80bd-858aff9a64cc.png)

![nodejs_8](https://user-images.githubusercontent.com/85621608/125204289-72550880-e2b7-11eb-8c28-acc5d5680d6e.png)

バージョン確認

```cmd
node -v
v14.17.3
```

</details>

#### macOS (homebrew)

<details>

<summary>全て表示する</summary>

node.jsのバージョン管理ツール `n`をインストール

```zsh
brew install n
```

nで安定板のnode.jsをインストール

```zsh
sudo n stable
```

バージョンの確認
```zsh
node -v
v14.17.3
```

</details>

## シェルについて

### そもそもシェルって何

ユーザーからの指示を受けて、ソフトウェアの起動や制御などを行うプログラムのことを指す。  
`sh`, `bash`, `zsh`などが一般的に使われている。  
シェル実行の大まかな流れは以下。  

![shell](https://user-images.githubusercontent.com/85621608/125204902-733b6980-e2ba-11eb-9116-2a5da320205c.png)

1. ユーザーがシェルのプログラム（コマンド）をターミナルに入力
2. ターミナルがシェルにコマンドを投げる
3. カーネルで実行できるようコマンドを変換した後、シェルがカーネルへ処理を投げる
4. カーネルがハードウェアに対して処理を行う

### macOSにおけるシェル

MacOSでは`bash`というシェルが使われていたが、2019年にリリースされた`macOS Catalina`以降は`zsh`というシェルがデフォルトとして設定されている。  
macOSを使用した環境構築などの記事はたくさんあるが、`bash`を前提とした手順の場合、`zsh`に読み替えて実行する必要があるため注意。  
シェルスクリプト等を書いている場合はbashとzshの違いは把握しておく必要性が高いが、今回はコマンドをいくつか実行するくらいなので割愛。

### シェルの設定ファイル

シェルを構成するための設定ファイルがいくつか存在する。  


## コマンドについて

## 参考

[シェル入門](http://webcache.googleusercontent.com/search?q=cache:RYdotdNX1RUJ:www-kn.sp.u-tokai.ac.jp/com/computer/shell/shell.html+&cd=7&hl=ja&ct=clnk&gl=jp)

[由来で覚えるlinux用語集](https://qiita.com/essei0-0/items/65d0584ed28c951e5e2b)

[【初心者向け】Linuxカーネルって一体なんだ？](https://qiita.com/uguis410/items/17ec1e447e9716bfdca7)

[rbenvでrubyを使う【zsh】](https://qiita.com/itsmedachan/items/b86a124aec5a55b375e8)

[bashとzshの違い。bashからの乗り換えで気をつけるべき16の事柄](https://kanasys.com/tech/803)

[気を付けて！！Bashとzshの微妙な違い](https://qiita.com/umasoya/items/826d757a7d4353a1e259)

[「パッケージ管理システムとは」by Windowsユーザー](https://qiita.com/chihiro/items/e522f9be6115a7fc197d)

[新macOS Catalina が zsh を標準にするって聞いたので Mojave のまま移行してみた](https://qiita.com/tkooler_lufar/items/66e8fa451185e812a33a)
