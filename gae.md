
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