# ローカルのブランチからブランチを作成する方法
### ブランチを作りたいgitのディレクトリに入る
cd ディレクトリパス

### ブランチの一覧を見る
git branch -a

### ブランチを作る元のブランチに切り替える
git checkout master

### ブランチを作成
git checkout -b 作成するブランチ名

### ブランチの一覧を見る
git branch -a

### ブランチをリモートに登録
git push -u origin 作成したブランチ名


# リモートブランチから作る方法
### リモートブランチからローカルブランチを作成
git checkout -b ローカルに作成するブランチ名 origin/作成元のリモートのブランチ名

### ブランチの一覧を見る
git branch -a

### ブランチをリモートに登録
git push -u origin 作成したブランチ名

### 作業中ブランチへ master を取り込む(--no-ff有無については運用ルール等によります。)
git merge --no-ff origin/master