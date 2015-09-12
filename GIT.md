* Клонирование репозитория
```
    git clone https://github.com/VanillaJs/chat
```

* Создание ветки и переход в нее
```
    git checkout -b s-srg-001
```
   Созданная ветка будет являться клоном ветки, в которой мы сейчас находимся
   Ветки должны наименоваться в формате [f/s - frontend/server]-[srg - ФИО]-[001 - название таска] s-srg-001

* Добавление файлов в коммит, установка сообщения и отправка ветки в удаленный репозиторий
```
   git add --all
   git commit -m 'message'
   git push origin BRANCH_NAME
```

* Внесение в свою ветку последних изменений из другой ветки (например, из master)
```
   git checkout master && git pull
   git checkout BRANCH_NAME
   git merge origin/master --no-commit --no-ff 
   git add --all && git commit - m 'upd 4rom master' && git push
```
   Важно, после merge изменений убедиться, что git не выдал сообщения о необходимости пофиксить конфликты, сделать это необходимо с каждым из конфликтных файлов 

* Внесение в master изменений из своей ветке (СНАЧАЛА НЕОБХОДИМО СВОЮ ВЕТКУ ОБНОВИТЬ ИЗ МАСТЕРА)
```
   git checkout master
   git merge origin/BRANCH_NAME --squash
   git add --all && git commit - m 'merge w BRANCH_NAME' && git push
```
   Важно, после merge изменений убедиться, что git не выдал сообщения о необходимости пофиксить конфликты, сделать это необходимо с каждым из конфликтных файлов 