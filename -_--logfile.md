COMMEND

nohup java -jar lotteryJob.jar > logfile.log&

----
.sh FILE FOR COPY AND PASTE

#!/bin/bash
NAME="MYLittleJAR.jar"
filepath="/home/me/somewhere/there"

cd $filepath

ps aux | grep $NAME | grep -v "grep" | awk '{print $2}' | xargs kill -9

echo "123456" | sudo -S rm -rf $filepath/logfile.log

nohup java -jar $filepath$NAME >/home/me/somewhere/there/logfile.log &