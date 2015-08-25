以下のページを参考にしてデーモン化した


[How To Install the Lita Chat Bot for IRC on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-install-the-lita-chat-bot-for-irc-on-ubuntu-14-04)

*_Step1_*

/etc/init/lita-slack.confを以下の内容で作成する

```
start on runlevel [2345]
stop on runlevel [^2345]

chdir [PROGRAM_ROOT]/home/vagrant/aki-work/asl-develop-lita
env HOME=[USER_HOME]
env SLACK_API_KEY=[API_KEY]
env LITA_SLACK_KEY=[SLACK_KEY]
setuid [USER]
setgid [USER]

respawn
respawn limit 10 5

exec bundle exec lita start
```

*_Step2_*

デーモンとして実行する

```
sudo start lita-slack
```

起動ログは以下で確認できる

```
sudo vi /var/log/upstart/lita-slack.log
```