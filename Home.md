開発時に利用されるであろう主な操作の手順を記載します。

GitHubやGitの情報は、Webに多くあるので、気になった部分、もっと知りたい部分は調べてみてください。

Gitコマンドも記載していますので、Webで検索すると何をしようとしているか等がヒットしやすいはずです。

Googleでよくヒットするわかりやすい解説ページとして[サル先生のGit入門](https://backlog.com/ja/git-tutorial/)もあります。

</br>

# 1. GitHub Flowについて

MIKE開発では、ブランチ戦略としてGitHub Flowを採用する予定です。

開発する機能や障害吸収毎にブランチを作成し、キリのいいタイミングでmainブランチへプルリクエストを投げます。

プルリクエスト承認後、mainブランへ取り込まれるという流れです。

![](https://github.com/yokogawaelectric/training_github/wiki/images/0-github-flow/flow.jpg)


下記のリンクをもとにGitHub Flowがどんな流れなのかを確認してください。

参考：

- [GitHub Flowとは](https://qiita.com/tatane616/items/aec00cdc1b659761cf88)

- [【図解】git-flow、GitHub Flowを開発現場で使い始めるためにこれだけは覚えておこう](https://atmarkit.itmedia.co.jp/ait/articles/1708/01/news015.html)

- [これだけは押さえておきたいGitHub Flowの基礎](https://thinkit.co.jp/article/8410)

</br>

# 2. 開発で利用する主な操作

主な操作について順番に実施します。

## 前提条件

- Gitのインストール
- Visual Studio Codeのインストール
- Git graphの インストール

本手順は一例です。
コマンドで実施することもできますし、別の操作方法でも実施できたりします。

参考になれば。。。

---

全体Git研修の内容と重なっている部分も多くあります。

- 全体Git研修の資料は[こちら](https://ykgwoffice.sharepoint.com/:f:/r/sites/SDC_Portal/001/SDC_ALL/Shared%20Documents/Seminar%20Event%20Materials/20211213%20Git%E5%85%A8%E4%BD%93%E7%A0%94%E4%BF%AE?csf=1&web=1&e=wARj1m)

- 全体Git研修のビデオは[こちら](https://ykgwoffice-my.sharepoint.com/personal/kyouko_yoshiwara_yokogawa_com/Documents/%E3%83%AC%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0/%E5%85%A8%E4%BD%93Git%E7%A0%94%E4%BF%AE-20220124_130221-%E4%BC%9A%E8%AD%B0%E3%81%AE%E9%8C%B2%E9%9F%B3.mp4?web=1)

---

</br>

## i. クローン（clone）
まずリモートリポジトリをクローンし、自分の環境（ローカル）にリポジトリを作成します。

Gitコマンド：
```
git clone [リポジトリURL]
```

</br>

VS Code：
1. Visual Studio Codeで`表示` - `コマンドパレット`を選択します。
ショートカットキーは「F1」です。</br>
コマンドパレットで「git」と入力します。

![](https://github.com/yokogawaelectric/training_github/wiki/images/1-clone/command-palette.png)

2. `Git：クローン`を選択します。
3. `GitHubから複製`を選択します。</br>
リポジトリ一覧が表示されます。
4. ここでは、`yokogawaelectric/training_github`を選択します。
5. フォルダーの選択画面が表示されます。リポジトリを配置する場所を決めます。任意の場所を選択します。

VSCodeでは、クローンしたリポジトリを開くか尋ねられるため、`開く`をクリックすると便利です。

![](https://github.com/yokogawaelectric/training_github/wiki/images/1-clone/repo-open.png)

以上でクローンが完了です。

開発したいリポジトリを同様の操作でクローンすることで、自分のローカルへリポジトリをコピーすることができます。

</br>

## ii. ブランチ（branch）

**mainのブランチは、必ずbuildが通る状態にしてある必要があります。**

自分の開発中のコードはmainブランチではなく、開発用のブランチを作成し、そちらに保存していきます。

<font color="Pink">**mainブランチを直接編集することはしないでください。**</font>

</br>

### ブランチの作成

Gitコマンド：
```
git branch <branchname>
```
</br>

VS Code：

VSCodeでブランチの作成手順2つを下記に記載します。

好きな方法で作成してください。

自分が現在、どのブランチをチェックアウトしているか？はVSCode左下に表示されています。

1. 下記画像の順番に`ソース管理`パネル - `・・・` - `ブランチ` - `分岐の作成`をクリックすることで新たなブランチを作成します。

（あるいは、コマンドパレットを表示し、`git create branch` と入力して、`Git: 分岐の作成`を選択します。）

![](https://github.com/yokogawaelectric/training_github/wiki/images/2-branch/new-banch.png)
 
2. ブランチ名を入力し、`Enter`を押します。

![](https://github.com/yokogawaelectric/training_github/wiki/images/2-branch/branch_name.png)

ローカルリポジトリに新たなブランチが作成できました。

しかし、状態は自分のローカル環境でブランチを作成した状態です。

1. `Branchの発行`をクリックすることで、GitHub上（リモートブランチ）でもブランチが見れるようになります。

![](https://github.com/yokogawaelectric/training_github/wiki/images/2-branch/publish-branch.png)![](https://github.com/yokogawaelectric/training_github/wiki/images/2-branch/branch_list_github.png)

</br>

### ブランチの切り替え


作業はmainブランチではなく、任意のブランチで作業をしますが、その際にはブランチを切り替えて作業を行います。

Gitコマンド：
```
git checkout <branch>
```
</br>

VS Code：

1. `ソース管理`パネル - `・・・` - `チェックアウト先...`をクリックします。

（あるいは左下の現在のブランチ名をクリックします。

2. ドロップダウンリストが表示され、ブランチの一覧が表示されます。切り替えたい（チェックアウトしたい）ブランチを選択します。

![](https://github.com/yokogawaelectric/training_github/wiki/images/2-branch/branch_list.png)

</br>

<ins>ドロップダウンリストにGitHubには表示されているブランチが表示されないとき…</ins>

`フェッチ（Prune）`を試してみてください。

![](https://github.com/yokogawaelectric/training_github/wiki/images/2-branch/fetch-prune.png)

[参考] https://www.curict.com/item/21/210b502.html

ブランチの切り替えは未保存のファイルやcommitしていない変更があるときには注意してくださいね。

</br>

## iii. コミット（commit）

gitのコミットは、「追加・変更したファイルをgitへ登録すること」です。

TFSをこれまで使用していた方は「チェックイン」と言うとイメージがつくかもしれません。

このコミットを行わないと、gitはファイル更新等ができません。

TFSとは違い、自分たちで作成したブランチへのコミットは制限をしないので、こまめにコミットしてくださいね。

</br>

1. ソース管理で変更されたファイルを確認する。

Gitコマンド：
```
git status
```

</br>

VS Code：

変更・追加・削除したファイルがある場合、下記画像のように表示されています。

![](https://github.com/yokogawaelectric/training_github/wiki/images/3-commit/change.png)

</br>

2. ステージング

Gitコマンド：
```
git add <directory or file>
```

</br>

VS Code：

変更にリストされたファイルのうち、コミットしたファイルを`+`をクリックして、ステージングします。

コマンドだと`git add`で実行します。

「変更はしたけど、まだこのコミットには入れたくないなぁ」という変更はステージングしなければ、コミットされないです。

下記の画像だと、function1.txtはステージングしましたが、demo.txtはそのままという状態です。

![](https://github.com/yokogawaelectric/training_github/wiki/images/3-commit/staging.png)

</br>

3. コミット

ステージングが完了したら、コミットを実施します。

コミット時は、どんな変更をしたのか？をコミットメッセージに記載します。

コミットのメッセージは、変更履歴を見た時にも表示されます。わかりやすく記載しましょう。

Gitコマンド：
```
git commit -m "コミットメッセージ"
```

</br>

VS Code：

コミットメッセージ入力後、`コミット`をクリックする。

![](https://github.com/yokogawaelectric/training_github/wiki/images/3-commit/commit.png)

</br>

## iv. マージ

プッシュ前に他開発者の変更をブランチへ取り込みましょう。

これは自分が作業している間に、他の人が開発した内容を自分のリポジトリへ取り込むために行います。

取り込んだ際、コンフリクトが発生している場合は、コンフリクトを解消します。

Gitコマンド：
```
git checkout main
git pull origin main
```

</br>

VS Code：

まず、mainブランチへ移動し、プルを実施します。

プルを実施することで、mainブランチから最新の変更を取得します。

![](https://github.com/yokogawaelectric/training_github/wiki/images/4-push/pull.png)

VSCodeでは、`変更の同期`ボタンをクリックすることでも最新を取り込めます。

mainブランチに最新を取り込んだ後は、開発中のブランチへマージを行います。

### マージ方法

Gitコマンド：
```
git checkout <branch>
git merge main
```

</br>

VS Code：

1. マージしたい先のブランチへ移動する。
2. ソース管理のメニューから`ブランチをマージ`をクリックする。

![](https://github.com/yokogawaelectric/training_github/wiki/images/4-push/merge.png)

3. マージ元のブランチ(main)を選択します。
4. このとき、コンフリクトが発生することがあります。コンフリクトをしっかりと解消しましょう。

これで開発中のブランチが

mainブランチの最新状態 & 自分の変更

という状態になりました。

## v. プッシュ（push）

コミットをしても、まだリモートリポジトリへは反映されていません。
ローカルで変更が行われた状態です。

このため、変更をリモートリポジトリへ反映するために行うのが、「プッシュ（push）」です。

Gitコマンド：
```
git push
```
</br>

VS Code：

VSCodeでは、プッシュは簡単です。

コミット後、`変更の同期`をクリックするのみです。

![](https://github.com/yokogawaelectric/training_github/wiki/images/4-push/douki.png)

VSCodeは、同期をすることで、プッシュとプルを実施してくれます。

他に変更したファイルがある場合、このボタンは表示されません。

そのときは、メニューから`プッシュ`をクリックしてください。

</br>

## vi. プルリクエスト

プルリクエストは、Git自身の機能ではなく、GitHubが最初に提供した機能です。

プルリクエストは以下のような機能を提供しています。

- 機能追加や改修など、作業内容をレビュー・マージ担当者やその他関係者に通知します。
- ソースコードの変更箇所をわかりやすく表示します。
- ソースコードに関するコミュニケーションの場を提供します。

[参照] https://backlog.com/ja/git-tutorial/pull-request/01/

</br>

### プルリクエスト作成

プッシュが完了すると、GitHub上でプルリクエストが作成できます。

1. GitHub上のリポジトリで`Compare & pull request`をクリックし、プルリクエストを作成します。

![](https://github.com/yokogawaelectric/training_github/wiki/images/5-pullrequest/pull-request-button.png)

2. プルリクエスト作成画面が表示されます。Reviewer、Assigneesなどを設定します。

   プルリクエスト作成に当たり、コメントも追加できます。

![](https://github.com/yokogawaelectric/training_github/wiki/images/5-pullrequest/open-pull-request.png)

3. `Create pull request`をクリックします。

プルリクエストが作成できます。

このプルリクエストの中でコメント等で確認を行ったり、Reviewerは確認を実施します。

4. Reviewerが承認後、Merge pull requestをクリックすると、変更がmainへマージされます。

5. 作成したブランチの開発が完了した場合は、`Delete branch`をクリックすることでブランチが削除されます。

引き続き、ブランチで開発を続ける場合は削除はしなくて大丈夫です。

</br>

### プルリクエスト承認

Reviewerに指定されたプルリクエストが作成されると、Reviewerのもとにメールが届きます。

対象のプルリクエストを開くと、`Add your review`というボタンが表示されています。

![](https://github.com/yokogawaelectric/training_github/wiki/images/5-pullrequest/review-disp.png)

1. `Add your review`をクリックします。

2. 変更内容を確認し、`Review changes`ボタンをクリックし、下記の選択から対応を選びます。

   - Comment
   - Approve
   - Request changes

3. `Approve`とした場合、レビューは完了です。

レビューが完了したことが、プルリクエストに表示されます。

プルリクエストの作成者へ承認された旨メールも送信されます。


</br>

## vi. コンフリクト（conflict）

最新ソースをマージした時にコンフリクトが発生した場合、ソースを修正し、コンフリクトを解消しましょう。

下記の説明はプルリクエスト作成時、変更したコードがリポジトリの内容とコンフリクトが発生した場合の例です。

![](https://github.com/yokogawaelectric/training_github/wiki/images/6-conflict/happen-conflict.png)

少なくともこのタイミングでコンフリクトを解消することで、mainブランチは問題がない状態を保つことができます。

プッシュ前にコンフリクトを解消しておく方が、いいでしょう。

1. `Resolve conflicts`をクリックする。

コンフリクトが発生しているファイルの編集画面が表示されます。

どのようなコンフリクトが発生しているかを確認します。

例として、下記のようなコンフリクトが発生しているとします。

```
<<<<<<< function-1
function-1
=======
function-2
>>>>>>> main
```

上記は、「function-1のブランチではfunction-1と記述されている部分が、
mainブランチではfunction-2と記述されており、コンフリクトが発生しているよ」というのを示しています。

2. 適宜、プルリクエスト内のコメントでどのようにするべきか議論する。

適宜、関係者と相談などを行い、どちらのコードが正しいか、どうするかを決定し
ます。

この時の相談はプルリクエスト内でコメント等で実施することで、後からどんなことがあり、どんな決定をしたのかが明確になります。

コメントのやり取りのイメージは下記。

![](https://github.com/yokogawaelectric/training_github/wiki/images/6-conflict/conflict-comment.png)

3. コンフリクトの修正

どう修正するかを決定したら、その修正を実施します。

GitHub上で解消することもできます。

今回は`function-1`を残すことにしました。

このため、下記の行を削除します。

```
<<<<<<< function-1
=======
function-2
>>>>>>> main
```

この時、コンフリクト用に挿入された行も削除をすることを忘れないでください。

修正後コンフリクトがなければ、マージすることが出来るようになります。

![](https://github.com/yokogawaelectric/training_github/wiki/images/6-conflict/resolve-conflict.png)


