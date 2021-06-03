1. backlogでのgit使用可能に
2. ローカル環境で、旧プロジェクトソースを新プロジェクトにコピー
3. 新プロジェクトフォルダーの.gitフォルダーを削除（git履歴をクリアのため）
4. git init/ git add * 実施
5. さらに必要なdotから始まるファイル/フォルダーをgit add(ローカル環境で使う個人設定はaddしない)
6. git remote add origin https://xxx.backlog.com/git/newproject/source.git
7. ローカル環境git commitして、git pushでリモート更新
