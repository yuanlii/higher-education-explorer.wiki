参考tutorial - [SI664 docs](https://github.com/arwhyte/SI664-docs/blob/master/install/mac-brew_python_django_mysql-install.md#mysqluser)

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


## TODO: Connect Django to MySQL
- migrate database to Django 


