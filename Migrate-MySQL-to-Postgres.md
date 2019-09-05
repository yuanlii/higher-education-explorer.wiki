## Install psycopg2
```
$ pip install psycopg2
```

might encountered error, try below commands:
```
pip install psycopg2-binary
```

```
./manage.py dumpdata > hahahahaha.json
```

Go inside Heoku:
- add on -> add heroku postgres;
- create a new app in heroku, copy the info of the app (inside `settings`) to add to settings.py in Django app locally

for example, inside settings.py:
```
DATABASES = {
    'default': {
        # 'ENGINE': 'django.db.backends.mysql',
        # 'NAME': 'ipeds_colleges',
        # 'USER': 'liyuan',
        # 'OPTIONS': {
        #     'read_default_file': '/etc/mysql/my.cnf',
        # },
        'ENGINE': secrets.ENGINE,
        'HOST': secrets.HOST,
        'NAME': secrets.NAME,
        'USER': secrets.USER,
        'PASSWORD': secrets.PASSWORD,
        'PORT': secrets.PORT,
        'OPTIONS': {
            'sslmode': 'require',
        }
    }
}
```

more instructions please see: [link](https://github.com/rivernews/iriversland2-api/issues/4)
