# 全体の流れ

以下の順番で作業を進めます。すでに作業が済んでいるものは読み飛ばして構いません。
### 事前準備

**[0. 開発言語を決める](#0-開発言語を決める)**  
**[1. githubアカウントの作成](#1-githubアカウントの作成)**  
**[2. gitのインストール](#2-gitのインストール)**  

### GitHubからのソースコードの取得  
  
**[3. 3d_led_cubeのフォーク](#3-3d_led_cubeのフォーク)**  
**[4. フォークしたリポジトリのクローン](#4-フォークしたリポジトリのクローン)**  
**[5. コンテンツのファイル名の決定](#5-コンテンツのファイル名の決定)**  

### コンテンツの作成作業

**[6. コンテンツの実装](#6-コンテンツの実装)**  
**[7. コンテンツのテスト](#7-コンテンツのテスト)**  

### GitHubへのコンテンツのアップロードと本家リポジトリへの統合

**[8. コンテンツのコミットとプッシュ](#6-コンテンツの実装)**  
**[9. プルリクエストの発行](#9-プルリクエストの発行)**  

# 手順の詳細

## 事前準備
### 0. 開発言語を決める

以下を参考に開発環境および言語を選択してください。
詳細は、[[開発環境|Contents-DevelopEnvironment]](#プログラミング言語)を参照して下さい。

### 1. githubアカウントの作成

githubのアカウントを持っていない方は、以下からアカウントを作成してください
https://github.com/join

### 2. gitのインストール

おそらくMac、Linuxの方は既にインストールされていると思います。
Windowsの場合は、https://git-scm.com/からWindows版をダウンロードしてインストールします。  
開発環境のネットワークがプロキシを使用している場合は、環境変数「https_proxy」を作成する必要があります。

## コンテンツの作成作業

![Gitフロー](https://github.com/hiroshi-mikuriya/3d_led_cube_wiki/blob/master/images/gitflow.png)

### 3. 3d_led_cubeのフォーク

3d_led_cubeのリポジトリをコピーして、自分の領域で作業できるようにします。
このコピーで作業を行うことで、大本のリポジトリに影響を与えずに作業をすることができます。

1. 以下のURLにアクセスする
https://github.com/hiroshi-mikuriya/3d_led_cube

2. ページ右上の[Fork]をクリックする

### 4. フォークしたリポジトリのクローン

GitHubリポジトリ上のソースコードをローカルの開発環境にダウンロードします。

1. 左上のGitHubアイコンをクリックします。
2. フォークが成功してれば、[Your Repositories]に"3d_led_cube"がリストされています。
3. [3d_led_cube]をクリックします。
4. [Clone or Download]をクリックし、URLをクリップボードにコピーします。
5. 開発を行うOSのコンソールアプリケーション(Terminal, コマンドプロンプト等)を立ち上げます。
6. ソースコードのダウンロードを行う場所にカレントディレクトリを移動します。

例) `cd /Users/xxxx/mySourceCode`

7. gitアプリケーションを使い、ソースコードのダウンロード(clone)を行います。以下のコマンドを実行します。

`git clone https://github.com/(your github account)/3d_led_cube.git`

8. カレントフォルダ以下に"3d_led_cube"というフォルダが作成され、その中にソースコードがダウンロードされます。

### 5. コンテンツのファイル名の決定

コンテンツの格納場所は言語ごとに異なります。

| 言語 | 実行するときのパス |コンテンツの格納場所 | 
| -- | -- | -- |
| python2 | 3d_led_cube/content/python2/ | 3d_led_cube/content/python2/contents |
| python3 | 3d_led_cube/content/python3/ | 3d_led_cube/content/python3/contents |
| ruby | 3d_led_cube/content/ruby/ | 3d_led_cube/content/ruby/contents | 
| c++(windows) | 3d_led_cube/content/ruby/c++/(github id)_win-(コンテンツのタイトル) | ←同じ | 
| c++(macOS)   | 3d_led_cube/content/ruby/c++/(github id)_mac-(コンテンツのタイトル) | ←同じ | 

- python / rubyの場合

1. 上記表「コンテンツの格納場所」に置いてある"your-github-id_content_name"ディレクトリコピーして、自分のコンテンツを格納するフォルダを作成します。

2. フォルダ名を以下の命名規則に従い変更します。
[your github id] + "_" + [コンテンツのタイトル]

> 例) hiroshi-mikuriya_twinklestar

- C++の場合

1. 上記表「コンテンツの格納場所」に置いてある"hiroshi-mikuriya_win-sample"ディレクトリコピーして、自分のコンテンツを格納するフォルダを作成します。

2. フォルダ名を以下の命名規則に従い変更します。

| OS | 命名規則 |
| -- | ------ |
| windows  | [your github id] + "_win-" + [コンテンツのタイトル] |
| mac  | [your github id] + "_mac-" + [コンテンツのタイトル] |

> 例) hiroshi-mikuriya_mac-twinklestar


### 6. コンテンツの実装

コンテンツを実装します。
  
  
- python / rubyの場合

execute(led)メソッド内に記述します。
5.で作ったフォルダ内ならば、どのようなファイル構成にしてもOKです。
  
  
- C++の場合

sampleを参考に実装をします。

### 7. コンテンツのテスト

1. 各言語の「実行するときのパス」に移動します。 (上記5. コンテンツのファイル名の決定の表を参照)

> 例) rubyの場合は、 3d_led_cube/content/ruby/

| 言語 | 実行する時のパス | 実行方法| 
| -- | -- | -- |
| python2 | 3d_led_cube/content/python2/ | `python execute_contents.py -c contents/(5.で作ったディレクトリ)` |
| python3 | 3d_led_cube/content/python3/ | `python execute_contents.py -c contents/(5.で作ったディレクトリ)` |
| ruby | 3d_led_cube/content/ruby/ | `ruby execute_contents.rb -c contents/(5.で作ったディレクトリ)` | 
| c++(windows) | TBD | TBD | 
| c++(macOS)   | TBD | TBD | 

- python / rubyの場合

1. 上表の実行方法のコマンドを実行します
2. うまくいくとシミュレータが起動し、実装したコンテンツが表示されます

- C++の場合

IDEから実行をおこなってください。

### 8. コンテンツのコミットとプッシュ

出来上がったコンテンツをコミットします。

1. 出来上がったファイルが格納されているディレクトリに移動します。

例) `cd /Users/xxxx/mySourceCode/3d_led_cube/content/ruby/githubid_twinklestar`

2. 公開したいファイルを指定します。複数ある場合は複数指定します。

`git add (公開したいファイル名1) (公開したいファイル名2) (公開したいファイル名n)`

3. ローカルリポジトリにコミットします。この時点ではまだ、githubにアップロードできていません。

`git commit -m "(コミットメッセージ)"`

4. githubサーバーにアップロード(プッシュ)します。

`git push origin master`

これで、作成したコンテンツが自分のgithubのリポジトリにアップロードされます。

### 9. プルリクエストの発行

1. GitHubのプルリクエストという機能を使って、3d_led_cubeの本家のコードに反映(マージ)の依頼をします。
2. 本家リポジトリのオーナーがマージの許可をすれば、コンテンツの提出が完了です。
