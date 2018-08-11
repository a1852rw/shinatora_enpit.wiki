shinatora-enpitリポジトリの作業でよく使うGit-Hubのコマンドをまとめました。  
作業の順にまとめています。(内容の一部は作業開始前のチェックリストと重複します)  
  
■作業開始前チェックリスト  
[collaborative_checklist.pdf](https://github.com/a1852rw/shinatora_enpit/blob/master/document/collaborative_checklist.pdf)  
  
### ■作業開始時に使うコマンド  
作業開始時にはまず、shinatora-enpitリポジトリに移動しリポジトリを最新の状態まで更新します。  
~~~
cd shintora-enpit
~~~
  
次にGit-Hub上のリモートリポジトリとローカルリポジトリを同期し最新の状態に更新します。   
※最初にこれを行わないと後でコンフリクトが発生し修正に結構な手間がかかります。忘れないようにしましょう。
~~~
git pull
~~~
  
ファイルの編集を始める前にmasterブランチからその日使用するためのブランチに入ります。  
~~~
git checkout -b ブランチ名
~~~
リポジトリshinatora-enpitでは、ブランチ名を「ユーザ名_8桁の日時」で登録するよう命名規則を定めています。  
例：a1852rw_20180811  
  
ブランチを作成すると同時にそのブランチに入っているはずですが、念のため作業開始前に一度確認します。  
~~~
git status
~~~
このコマンドによりgitアカウントの現状が表示されます。branch名が定めた通りであれば問題ありません。そうでない場合は他のコマンドでブランチを切り替えます。  
~~~
git checkout ブランチ名
~~~
  
  
### ■作業時に使うコマンド
作業時に使うコマンドとしては、現状をバージョン管理の対象として記録する「add」、ローカルリポジトリに変更を反映する「commit」、リモートリポジトリに変更を反映する「push」などがあります。  
  
現状をバージョン管理の対象として記録します。(この手順を省略するとコミットができない。「add」の後ろに「.」を忘れずに)    
~~~
git add .
~~~
  
ローカルリポジトリに変更を反映します。(コメントを付けないとコミットは拒否される。なんでも良いので書き込む必要がある。)  
~~~
git commit -m "何がしかのコメント"
~~~
  
リモートリポジトリに変更を反映します。ブランチで作成したコミットがGit-hubに送信されます。    
~~~
git push -u origin 作業しているブランチ名
~~~
例：git push -u origin a1852rw_20180811  
マージの作業はGit-HUbのサイト上で行います。プルリクエストを作成しグループメンバーのレビューを受けた上でマージを実行するよう手順を定めていました。  
これはGit-Hub上の設定で全員に強制します。詳しくはWikiページ「ツールの設定 使い方など」を参照してください。([Wiki Page Link](https://github.com/a1852rw/shinatora_enpit/wiki/%E3%83%84%E3%83%BC%E3%83%AB%E3%81%AE%E8%A8%AD%E5%AE%9A-%E4%BD%BF%E3%81%84%E6%96%B9%E3%81%AA%E3%81%A9))
  
    
### ■作業終了時に使うコマンド  
作業終了後はブランチを「master」に戻しグループメンバーの変更内容をローカルリポジトリに反映します。  
  
ブランチを「master」に戻します。この作業を忘れると次回以降の作業で意図しないブランチで作業するミスを犯す可能性があります。    
~~~
git checkout master
~~~
  
ブランチを「master」に戻した後、ローカルリポジトリにグループメンバーの変更内容を反映します。  
~~~
git pull
~~~  

shinatora-enpitでは使い終わったブランチの削除は行いません。  
これにより変更の履歴が失われず変更管理を適切に行うことができます。  
  
  
### ■参考ページ
■Git-Hub演習手順説明ページ  
https://github.com/ychubachi/github_practice/blob/master/docs/github_practice.org
  
■[git] 基本操作（clone、add、commit、pushなど）を覚えて、開発出来るようになる  
https://www.yoheim.net/blog.php?q=20140104
  
■Git/GitHub演習（全2〜4回）に掲載されているスライド
コラボレイティブ開発特論：Git/GitHub演習ページ  
https://github.com/ychubachi/github_practice  
  
スライドダウンロードURL  
https://github.com/ychubachi/github_practice/raw/master/docs/github_practice.slide.pdf  


