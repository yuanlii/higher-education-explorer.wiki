参考tutorial - [SI664 docs](https://github.com/arwhyte/SI664-docs/blob/master/install/mac-brew_python_django_mysql-install.md#mysqluser)
- Si664 Django app: heritage sites - [code base](https://github.com/umsi-arwhyte/heritagesites/blob/master/mysite/settings.py)

## Set up MySQL

## Create User and Grant Privileges
```
CREATE USER . . . ;
GRANT ALL PRIVILEGES ON . . . ;
FLUSH PRIVILEGES . . . ;
```
for example:
```
CREATE USER 'arwhyte'@'localhost' IDENTIFIED WITH mysql_native_password BY 'MyPassword';
GRANT ALL PRIVILEGES ON *.* TO 'arwhyte'@'localhost' WITH GRANT OPTION;
CREATE USER 'arwhyte'@'%' IDENTIFIED WITH mysql_native_password BY 'MyPassword';
GRANT ALL PRIVILEGES ON *.* TO 'arwhyte'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

## Obfuscate User Password
change user accordingly:
```
$ mysql_config_editor set --login-path=client --host=localhost --user=arwhyte --password
```

after configuration, you will be able to get into mysql shell without specifying password:
```
$ mysql -uarwhyte
```

## Create a MySQL Options File
### Create my.cnf
MySQL is designed to read startup options from options files. This ability simplifies the task of configuring both MySQL Server and MySQL client programs like the mysql shell and mysqldump database backup/restore tool.
```
$ cd /etc
$ sudo mkdir mysql
Password:
```
when go into mysql folder, create a my.cnf file:
```
$ cd mysql
$ sudo nano my.cnf
```

Copy the annotated MySQL client, server and mysqldump options in the code blow below into nano and then change the default user "arwhyte" to the user account you created earlier.
```
# ------------------------
# MYSQL CLIENT APP OPTIONS
# ------------------------
[client]

# MySQL Server will listen on this TCP/IP port.
port=3306

# MySQL Server will utilize this pipe.
socket=/tmp/mysql.sock

# The default non-root user.
user=arwhyte

# If you use LOAD DATA LOCAL INFILE in scripts that read the [client] group from option
# files, you can add an local-infile option setting to that group. To prevent problems
# for programs that do not understand this option, specify it using the loose- prefix.
# See https://dev.mysql.com/doc/refman/8.0/en/load-data-local.html
# Values
# 0 disabled
# 1 enabled
loose-local-infile=1

# --------------------
# MYSQL SERVER OPTIONS
# --------------------
[mysqld]

# MySQL Server will listen on this TCP/IP port.
port=3306

# MySQL Server will utilize this pipe.
socket=/tmp/mysql.sock

# The Key Buffer is used to cache index blocks for MyISAM tables. Do not set it larger
# than 30% of your available memory, as some memory is also required by the OS to cache
# rows. Even if you're not using MyISAM tables, you should still set it to 8-64M as it
# will also be used for internal temporary disk tables.
key_buffer_size=16M

# Enable local-infile if LOAD DATA INFILE statements are scoped with the LOCAL keyword.
# See https://dev.mysql.com/doc/refman/8.0/en/load-data.html
# See https://stackoverflow.com/questions/36023339/mysql-python-load-data-local-infile-error
# Values
# 0 disabled
# 1 enabled
local-infile=1

# Specifies how database, table and table alias names are stored in the metadata.
# Values
# 0 will throw an error on case-insensitive operative systems
# 1 table names are stored in lowercase on disk and comparisons are not case sensitive.
# 2 table names are stored as given but compared in lowercase.
#lower_case_table_names=1

# Max size of 1 packet or any generated or intermediate string, or any parameter
# sent by the mysql_stmt_send_long_data() C API function.
max_allowed_packet=128M

# Limits which directories you can load files from when using LOAD DATA INFILE.
# See https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_secure_file_priv
# Values
# ''       disabled. No restrictions placed on file locations.  This is NOT a secure setting.
# dir_name MySQL Server limits import/export operations to work only with files in the named
#          directory. The directory must exist; the server will not create it.
# Null     import/output operations are not permitted.
secure-file-priv=''

# -------------------------
# MYSQLDUMP UTILITY OPTIONS
# See https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html
# -------------------------
[mysqldump]

# quick option dumps tables row by row.
quick
```

after configuration, need to restart mysql server from  Apple System Preferences MySQL Preference Pane.

## Install the Python mysqlclient Connector
cd to project directory, and install mysqlclient using pip:
```
$ cd ~/Development/repos/github/arwhyte/django_tutorial
$ source venv/bin/activate
$ pip3 install mysqlclient
```

## Update settings.py
inside Django project directory, edit settings.py:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'polls',
        'USER': '<YER USER>',
        'OPTIONS': {
            'read_default_file': '/etc/mysql/my.cnf',
        },
    }
}
```

## TODO: Prepare database in Mysql

python run_mysql_script.py - [reference: SI664](https://github.com/arwhyte/SI664-scripts/blob/master/scripts/run_mysql_script.py)

### Create a .yaml configuration file
Create a .yaml configuration file. The run_mysql_script.py script reads this file in order to retrieve the database connection settings. Add the following database connection settings to your .yaml file. Make sure you set the user and passwd variables to the correct values.
```
mysql:
  host: localhost
  port: [yer port number, typically 3306]
  user: [yer MySQL user]
  passwd: [yer MySQL user password]
  db: unesco_heritage_sites
  local_infile: True
```

__Script arguments__:
The run_mysql_script.py features the following arguments:

-h, --help (show this help message and exit)
-c, --config (path to config file)
-p, --path (path to script)


__Running the script__:
Run run_mysql_script.py as follows, tailoring the *.yaml and *.sql file paths as necessary:
```
(venv) $ python3 run_mysql_script.py -c ./path/to/config/file/*.yaml -p ./path/to/sql/script/*.sql
```

This script can populate database with configuration set up at yaml file, and create required tables for our own need.

After this step, you have the populated database locally on mySQL !!

## TODO: Connect Django to MySQL
- migrate database to Django 
```
$ cd ~/Development/repos/github/arwhyte/django_tutorial
$ source venv/bin/activate
(venv) $ python manage.py migrate
```

if error exists:
```
...
django.core.exceptions.ImproperlyConfigured
Did you install mysqlclient?
```
The error is due to Django's failure to locate the runtime library libmysqlclient.21.dylib (or an earlier version if using MySQL 5.x). This is due to the Mac OS System Itegrity Protection (SIP) which blocks write access to certain system directories such as /usr. Writing to /usr/local is however permitted.


solution:
Check /usr/local/mysql/lib and confirm that you have the same named lib files and open a new terminal session and create the symbolic links (ln -s source_file sym_link) using sudo:
```
$ sudo ln -s /usr/local/mysql/lib/libmysqlclient.21.dylib /usr/local/lib/libmysqlclient.21.dylib
$ sudo ln -s /usr/local/mysql/lib/libssl.1.0.0.dylib /usr/local/lib/libssl.1.0.0.dylib
$ sudo ln -s /usr/local/mysql/lib/libcrypto.1.0.0.dylib /usr/local/lib/libcrypto.1.0.0.dylib
$ sudo ln -s /usr/local/mysql/lib /usr/local/mysql/lib/mysql
```

Now that the sym links in place, return to your Django terminal session and reissue the migrate command.

```
(venv) $ python manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, polls, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying polls.0001_initial... OK
  Applying sessions.0001_initial... OK
```
* Before migrate, needs to have a prepared database with all required tables first!

migration might fail with error:
```
?: (corsheaders.E013) Origin 't' in CORS_ORIGIN_WHITELIST is missing  scheme or netloc
        HINT: Add a scheme (e.g. https://) or netloc (e.g. example.com).
```
simply change settings.py in Django project folder by adding http://
```
CORS_ORIGIN_WHITELIST = (
    # 'https://127.0.0.1:3000/'
    'http://localhost:3000',
    'http://localhost:8000',
    'http://localhost:8080',
)
```


## Create Django superuser account
Create a Django superuser account in order to access the Django administration site. Provide a username, email address, and password:
```
(venv) $ python manage.py createsuperuser
Username (leave blank to use 'arwhyte'):
Email address: arwhyte@umich.edu
Password:
Password (again):
Superuser created successfully.
```
## Create the Django tutorial polls app
```
(venv) $ python manage.py startapp polls
```
the project will have the following structure:
```
polls/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    views.py
```

MySQL commands - [link](https://www.pantz.org/software/mysql/mysqlcommands.html)