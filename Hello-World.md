    10分ガイド  
    
## イントロダクション  

プログラミングにおいて、"Hello World"は由緒正しき伝統です。新しく何かを学ぶときの簡単なおけいこと言えます。GitHubでもやってみましょう！  

GitHubは、プロジェクトのホスティングと共同開発のためのプラットフォームです。自分のハードドライブ上でデータが消える心配も、複数コンピュータ横断でのプロジェクト管理も不要になります。どこからでも同期できるのです。何といっても1番重要なのは、GitHubが協力してよりよいソフトウェア開発を行うことを目指した、共同作業を非同期で行うワークフローであることです。  

このガイドでは、GitHubの肝をお見せします。リポジトリ、ブランチ、コミット、イシュー、そしてプルリクエストです。  

これらを覚えれば十分でしょう。そしてこの`hello-world`リポジトリを使えば、アイディアをためておくことも(例：別名未来のリポジトリ[jlord/hello-world](https://github.com/jlord/hello-world))、リソースとかその他普段使いのメモを残すことも、誰かとディスカッションすることだって出来ます(例：[holman/feedback](https://github.com/holman/feedback))。  

## インストール・コード要らず  

ここでは、チュートリアルとして用意したタスクをGitHub.com上で実行していきます。コマンドラインを使えなくても、Git(GitHubを支えるバージョン管理ツール)のインストールすらしなくても大丈夫。それから、コーディングの仕方を知らなくても問題ないです。ただ、GitHubのアカウントは必要なので、もしなければサインアップしてください！  

> ヒント: ブラウザのウィンドウ(タブ)を分割してこのガイドを開けば、チュートリアルを進めながら確認できますよ。  

## リポジトリの作成  
GitHubでは*リポジトリ*が基本的な単位となり、そこに1つプロジェクトを作るのが一般的です。リポジトリにはフォルダや画像なども含めプロジェクトで必要なファイルを何でも置くことができます。また、README、あるいは何かプロジェクトについて説明したファイルを含めることを推奨しているので、GitHubでリポジトリを作ると同時にREADMEが簡単に作成できます。_他にもリポジトリ作成時にはいくつかオプションがあり、例えばライセンスファイルを作ったりできますが、ここでは割愛します。_  

### リポジトリを新規作成するには  

1. 画面上部右側、ユーザ名の横にあるアイコンをクリックして下さい。  
1. *Repository name*に`hello-world`と入力して下さい。  
1. *Description*にリポジトリの簡単な説明を入力して下さい。  
1. *Initialize this repository with a README.*にチェックを入れて下さい。 

*Create repository*ボタンをクリックして下さい。リポジトリ爆誕！ :boom:  



## イシューのオープン  

イシューにはリポジトリに関する何か注意が必要なことをメモします。バグ、将来に向けた要望、質問など色々です。GitHubではイシューにラベルをつけたり、検索したり、誰かを担当として割り振ったりすることでプロジェクト管理をやりやすくします。  

さっきリポジトリは作ったものの、まだすっからかんです。READMEを編集してこのリポジトリ上で何をするか示すことができます。イシューをオープンしてみましょう！  

### READMEを編集するためのイシューをオープンしよう  

1. サイドバーにある*Issue*タブをクリックして下さい。  
1. *New Issue*ボタンをクリックして下さい。  
1. タイトルと詳細を入力して下さい。  

終わったら*Submit new Issue*をクリックして下さい。これで作ったイシューはパーマリンク(URL)を獲得し、クローズしたあとでも参照できるようになります。  

さぁ次は、READMEを編集し、イシューをクローズすることを目指して作業です。  

## ブランチの作成  
ブランチはリポジトリの色々な箇所で同時に作業することを可能にします。  

リポジトリを作ると、`master`という名前のブランチが1つ、デフォルトで作成されます。このブランチのみを使って作業することもできますし、それも悪くないでしょう。しかし、今やっている作業とは別の特徴やアイディアが浮かんでいたら、`master`から違うブランチを作ることができます。`master`上でやっている作業からはいったん離れることができるようになるのです。  

ブランチは、オリジナルとなるブランチを状態ごとコピーして作成します(スナップ写真のような感じです)。でももし新しく作ったブランチで作業しているうちにオリジナルブランチに変更が入ったらどうするでしょうか？大丈夫、ちゃんと新しい方へと取り込む(pullする)ことができます。  

これまで、違うバージョンのファイルを"story.txt"、"story_Joe編集.txt"、"story_Sue編集.txt"という風に管理したことはないでしょうか。ブランチもやりたいことは同じですが、GitHubのリポジトリ上で管理するためもっと簡単なものになっています。  

GitHub社でも、開発者やライター、デザイナーたちはブランチを使い、`master`(プロダクト用の)ブランチからは離れた場所でバグ修正やそれぞれ必要な作業をしています。修正や改善の作業が終わったら、使っていたブランチは`master`にマージされます。  

### 新しくブランチを作成するには  

1. `hello-world`リポジトリを開いて下さい。  
1. ファイル一覧上部にあるドロップダウンリストから、*branch: master*をクリックして下さい。  
1. テキストボックスに`readme-edits`というブランチ名を入力して下さい。  
1. 青色の*Create branch*部分をクリックするか、エンターキーを押して下さい。  

これで、`master`と`readme-edits`2つのブランチができました。両者は全く同じに見えますが、すぐにそうではなくなります！次のステップで、新しいブランチに変更を加えていきます。  

## コミットの作成  
GitHubでは、加えられた変更のことをコミットと呼びます。まとめるとプロジェクトの歴史を読んでいるかのようで、コミットとは実に見事なものです。  

コミットにはそれぞれコミットメッセージがつき、その変更が何故行われたかを示します。そのメッセージにより、コミットを追うことで何が何のために行われたか分かるというわけです。  

今、`readme-edits`ブランチのコードが表示されていますよね。そこに変更を加えてみましょう！  

### 変更をコミットするには  

1. READMEファイルをクリックして下さい。  
1. 編集ビューの上部右端にある鉛筆アイコンをクリックして下さい。  
1. エディタでちょっとした自己紹介を書いてみてください。  
1. 変更内容を説明するコミットメッセージを書いて下さい。  

*Commit changes*ボタンをクリックして下さい。これで、`readme-edits`ブランチ上のREADMEファイルに変更が入り、`master`とは内容・コミットの違いが生じました(ブランチの然るべき姿ですね！)。  


Open a Pull Request
Pull Requests are the heart of collaboration on GitHub. When you make a pull request, you’re proposing your changes and requesting that someone pull in your contribution - aka merge them into their branch. GitHub’s Pull Request feature allows you to compare the content on two branches. The changes, additions and subtractions, are shown in green and red and called diffs (differences).

As soon as you make a change, you can open a Pull Request. People use Pull Requests to start a discussion about commits (code review) even before the code is finished. This way you can get feedback as you go or help when you’re stuck.

By using GitHub’s @mention system in your Pull Request message, you can ask for feedback from specific people or teams, whether they’re down the hall or 10 time zones away.

You can even open, as we’re doing here, a Pull Request in your own repository and merge it yourself. It’s a great way to learn to process before working on larger projects.

Create a Pull Request for changes to the README

Click on the image for a larger version

Step	Screenshot
Click the  Pull Request icon on the sidebar, then from the Pull Request page, click the green New pull request button.	create pr
Select the branch you made, readme-edits, to compare with master (the original).	branch
Look over your changes in the diffs on the Compare page, make sure they’re what you want to submit.	diff
When you’re satisfied that these are the changes you want to submit, click the big green Create Pull Request button.	create-pull
Give your pull request a title and since it relates directly to an open issue, include “fixes #” and the issue number in the title. Write a brief description of your changes.	pr-form
When you’re done with your message, click Create pull request!

Tip: You can use emoji and drag and drop images and gifs onto comments and Pull Requests.

Merge your Pull Request
It’s time to bring your changes together – merge your readme-edits branch into the master branch.

Click the green button to merge the changes into master.
Click Confirm merge.
Go ahead and delete the branch, since its changes have been incorporated, with the Delete branch button in the purple box.
merge delete

If you revisit the issue you opened, it’s now closed! Because you included “fixes #1” in your Pull Request title, GitHub took care of closing that issue when the Pull Request was merged!

Celebrate!

You’ve learned to make a pull request on GitHub! :tada: :octocat: :zap:

For your humblebrag, here are the things you accomplished in this tutorial: created a repository, branch, issue, and pull request, then merged a pull request! Show off your new contribution squares!

If you want to learn more about the power of pull requests, we recommend reading the GitHub Flow Guide. You might also visit GitHub Explore and get involved in an Open Source project :octocat:

Tip: Check out our other Guides and YouTube Channel for more GitHub how-tos.
Last updated May, 2014
GitHub is the best way to build and ship software.
Powerful collaboration, code review, and code management for open source and private projects.