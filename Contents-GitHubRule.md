
# 全体の流れ
## 事前準備
#### [[0. 開発言語を決める|determine_development_environment]]
#### [[1. githubアカウントの作成|sign_up_to_github]]
#### [[2. gitのインストール|install_git]]

## GitHubからのソースコードの取得
#### [[3. 3d_led_cube のフォーク|fork_3d_led_cube]]
#### [[4. フォークしたリポジトリのクローン|clone_forked_repository]]
#### [[5. コンテンツのファイル名の決定|determine_contents_file_name]]

## コンテンツの作成作業
#### [[6. コンテンツの実装|implement_contents]]
#### [[7. コンテンツのテスト|test_contents]]

## GitHubへのコンテンツのアップロードと本家リポジトリへの統合
#### [[8. コンテンツのコミットとプッシュ|commit_and_push_contents]]
#### [[9. プルリクエストの発行|issue_pull_request]]

# 手順の詳細

## 事前準備
#### 0. 開発言語を決める

以下を参考に開発環境および言語を選択してください。
開発環境の構築方法は、[[開発環境|test]]を参照して下さい。

| OS | python2/3 | ruby | c/c++ |
| -- | -- | -- | -- |
| Windows | ◯ | ◯ | ◯ |
| macOS | ◯ | ◯ | ◯ |
| Linux   | ☓ | ☓ | ◯ |


#### 1. githubアカウントの作成

githubのアカウントを持っていない方は、以下からアカウントを作成してください
https://github.com/join

## コンテンツの作成作業
#### 2. 3d_led_cube のフォーク

3d_led_cubeのリポジトリをコピーして、自分の領域で作業できるようにします。
このコピーで作業を行うことで、大本のリポジトリに影響を与えずに作業をすることができます。

1. 以下のURLにアクセスする
https://github.com/hiroshi-mikuriya/3d_led_cube

2. ページ右上の[Fork]をクリックする

#### 3. フォークしたリポジトリのクローン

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

#### 4. コンテンツのファイル名の決定

3d_led_cubeのコンテンツ名を決めます。
以下は命名時の要件です。

[your github id] + [コンテンツのタイトル]

#### 5. コンテンツの実装

コンテンツを実装します。

#### 6. コンテンツのテスト


#### 7. コンテンツのコミットとプッシュ

出来上がったコンテンツをコミットします。

1. 出来上がったファイルが格納されているディレクトリに移動します。

例) `cd /Users/xxxx/mySourceCode/3d_led_cube/content/ruby/githubid_twinklestar`

2. 公開したいファイルを指定します。複数ある場合は複数指定します。

`git add (公開したいファイル名1) (公開したいファイル名2) (公開したいファイル名n)`

3. ローカルリポジトリにコミットします。この時点ではまだ、githubにアップロードできていません。

`git commit -m "(コミットメッセージ)"`

4. githubサーバーにアップロード(プッシュ)します。

`git push`

これで、作成したコンテンツが自分のgithubのリポジトリにアップロードされます。


#### 8. プルリクエストの発行

GitHubのプルリクエストという機能を使って、3d_led_cubeの本家のコードに反映(マージ)の依頼をします。



