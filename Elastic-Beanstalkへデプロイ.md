# Elastic Beanstalkのコンソールで空のアプリケーションと環境を作成
初期ページが表示される

# Elastic BeanstalkのコンソールでRDSを作成(ユーザとパスワードは.envから確認)
設定から「ソフトウェア」から「ドキュメントルート」を /public に変更
.env.prod を編集
DB_HOSTをで作成したRDSに変更

.ebextensions
起動時に実行するコマンド

.platform
サーバ設定ファイル Naginxの設定ファイルを追加

# Zip化コマンド
よしなに除外ファイルを追加

※Windowsは[このあたり](https://learn.microsoft.com/ja-jp/powershell/module/Microsoft.PowerShell.Archive/Compress-Archive?view=powershell-7.3)を参考に
```
Compress-Archive -Path C:\Reference\* -DestinationPath C:\Archives\Draft.zip
```

zip -r dest.zip ./ -x '*vendor*' '*node_modules*'
# zipファイルをAWSコンソール上でデプロイ