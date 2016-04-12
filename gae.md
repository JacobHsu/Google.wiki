
[Google App Engine Docs](https://cloud.google.com/appengine/docs)

https://console.cloud.google.com/project

Google App Engine Launcher


Hello World
---
app.yaml
```
application: engineapp
version: 1
runtime: php55
api_version: 1
threadsafe: yes

handlers:
- url: /favicon\.ico
  static_files: favicon.ico
  upload: favicon\.ico

- url: .*
  script: main.php

```

main.php
```php
<?php
    echo 'Hello world!';

```



#install

[Python 2.7] (https://www.python.org/downloads/)

[Google App Engine SDK] (https://cloud.google.com/appengine/downloads?hl=zh)


#appengine

###[developers](https://console.developers.google.com/start/appengine)

下載範例應用程式

下載 [Php 範例程式碼](https://github.com/GoogleCloudPlatform/appengine-try-php/archive/master.zip)，解壓縮後即可建立專案目錄。


#Launcher

[NameError: global name 'execfile' is not defined trying to run an app on Google App Engine Launcher] (http://stackoverflow.com/questions/10227142/nameerror-global-name-execfile-is-not-defined-trying-to-run-an-app-on-google)

[Error while running Google App Engine : unable to open database file]
(http://stackoverflow.com/questions/6441369/error-while-running-google-app-engine-unable-to-open-database-file)

删除c槽用户下的兩個配置文件
'C:\Users\你的使用者名資料夾\google\google_appengine_launcher.ini和google_appengine_projects.ini'

[How can I change username in Windows 8.1?]
(http://superuser.com/questions/747564/how-can-i-change-username-in-windows-8-1)

