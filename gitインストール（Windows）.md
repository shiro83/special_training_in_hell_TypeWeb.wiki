## 参考URL
+ http://www.karakaram.com/git-install#create-sshkey

## ダウンロード
+ 以下からPCにあったバージョンをダウンロードする（32bit/64bit）
  - [Git for Windows](https://git-scm.com/download/win)

> 32bit/64bitの調べ方は[マイコンピュータを右クリック->システム何とか]だ！

## インストール
+ ひたすらOKとかAgreeとか押す。

## 設定
### SSH秘密鍵と公開鍵の作成  
githubにsshで接続するために公開鍵と秘密鍵を作成します。

  + [すべてのプログラム　->　Git　->　Git　Bash]でGit Bashを起動
  + 以下のコマンドを入力する  
    `$ ssh-keygen -t rsa`
  + 「passフレーズは？」とか聞かれるが不要なので全部エンターを押す  

完了するとホームディレクトリ(Windows7ではC:\Users\ユーザー名\)の直下に .ssh ディレクトリが作成され、その中に id_rsa(秘密鍵) と id_rsa.pub(公開鍵) が作成されます。

### SSH公開鍵をgithubに登録する
作成した**公開鍵（id_rsa.pub）**をgithubに登録する。

+ Bit Bashで公開鍵の中身を表示  
`$ cat ~/.ssh/id_rsa.pub`
+ コピーする(ssh-rsaで始まるところ)
+ githubにログインし、[ Account Settings -> SSH Keys　->　Add SSH Key　]と進む
+ titleには任意の名前を入力、Keyにはid_rsa.pubをの中身を貼り付ける

### SSH公開鍵の設定確認
+ Git Bash を起動し、下記コマンドを入力  
`$ ssh -T git@github.com`

初回アクセス時は確認を求められますのでyesを入力します。Hi ユーザー名! のメッセージが表示されれば公開鍵の設定はOKです。

## Gitの設定
リポジトリにpushする前にGitの初期設定を行います。まずは user.name と user.email を設定します。

+ Git Bash を起動し、下記のコマンドを入力します。  
```
$ git config --global user.name "githubに登録したユーザー名"
$ git config --global user.email "githubに登録したメールアドレス"
```
ユーザー名には、githubに登録したユーザー名を、メールアドレスにはgithubに登録したメールアドレスを入力します。


