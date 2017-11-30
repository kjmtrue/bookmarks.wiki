```yum install supervisor -y```

```service supervisord start```

```systemctl enable supervisord```

Edit file config

```vi /etc/supervisord.conf```

```
[include]
files = supervisord.d/*.conf
```

Add file config

```vi /etc/supervisord.d/name-worker.conf```

```
[program:name-worker]
command=php artisan queue:listen --env=production --timeout=0 --tries=2
directory=/home/domains/your-domain.com/public_html
```

Restart

```service supervisord restart```

Check it

```supervisorctl```