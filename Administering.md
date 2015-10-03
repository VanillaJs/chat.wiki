* OS: `Ubuntu server v ^15.*`
* VM: `vjs.cloudapp.net`
* ssh port: `22`
* port mapping: `3000 -> 80`

* Обновить, поставить зависимости и Homebrew
```
apt-get update &&
apt-get upgrade &&
apt-get install build-essential curl git m4 ruby texinfo libbz2-dev libcurl4-openssl-dev libexpat-dev libncurses-dev zlib1g-dev
mkdir /brew
git clone https://github.com/Homebrew/linuxbrew.git /brew
```

* Дописать в `~/.bash_profile`
```
export PATH="/brew/bin:$PATH"
export MANPATH="/brew/share/man:$MANPATH"
export INFOPATH="/brew/share/info:$INFOPATH"
```

* Установка NodeJS
```
brew install node
cd /vjs/chat/tools && ls /vjs/chat/tools/ | xargs chmod +x
brew install mongodb
```

* Дописать в `crontab -e` скрипт запуска
```
* * * * *  cd /vjs/chat/ && ./tools/checkIfNewRevision.sh && ./tools/reBuildProject.sh
```

* reBuildProject.sh
```
#!/usr/bin/env bash

export PATH="/brew/bin:$PATH"
export MANPATH="/brew/share/man:$MANPATH"
export INFOPATH="/brew/share/info:$INFOPATH"

cd ../server
npm install 
cd ../web 
npm install
cd ../web
rm -rf build
gulp build
ps -ax | grep 'node' | grep -v grep | awk '{print $1}' | xargs kill -9
cd ../server && node app.js
```

* checkIfNewRevision.sh
```
#!/usr/bin/env bash

git rev-parse HEAD > /tmp/.githead
git pull
 [[ `cat /tmp/.githead` != `git rev-parse HEAD` ]] || [[ -z $(pgrep "node") ]]
```
