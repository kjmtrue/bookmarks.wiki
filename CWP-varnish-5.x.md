# Tham khảo link sau [laravel-varnish](https://github.com/spatie/laravel-varnish)

- Backend trả về Header X-Cacheable = 1
- Mở file `/etc/varnish/default.vcl` thêm đoạn code sau:

```
sub vcl_backend_response {
    if (beresp.http.X-Cacheable ~ "1") {
        unset beresp.http.set-cookie;
    }

    return (deliver);
}
```

Restart lại `sudo service varnish restart`