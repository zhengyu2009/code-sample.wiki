Each User has a cron table, crontabで管理   

/etc/crontab master file, automatically executes items in several subdirectories at regular periods.   

/etc/cron.hourly	First minute of every hour   
/etc/cron.daily	        Between 3:05 AM to 10.55 PM each day   
/etc/cron.weekly	Between 3:25 AM and 11:10 PM after 7 days since last execution   
/etc/cron.monthly	Between 3:45 AM and 11:30 PM after a month since last execution   

 /var/spool/cron/ userごとのfile

スケジュールの設定は数値以外にも「*」（アスタリスク）が設定できます。   
「*」（アスタリスク）は各項目で設定できる全ての値を設定していることになります。   
例えば下記の設定では毎分コマンドが実行されます。   
\* \* \* \* \* [実行コマンド]
