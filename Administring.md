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
```

* Дописать в `crontab -e` скрипт запуска
```
* * * * * /vjs/chat/tools/checkIfNewRevision.sh && /vjs/chat/tools/reBuildProject.sh

```