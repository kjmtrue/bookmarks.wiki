```vi /etc/php.ini```

edit

```
post_max_size = 100M
upload_max_filesize = 200M
```

```service php-fpm restart```