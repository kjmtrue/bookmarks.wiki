```yum install supervisor -y```

```service supervisord start```

```systemctl enable supervisord```

```vi /etc/supervisord.conf```

Edit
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
