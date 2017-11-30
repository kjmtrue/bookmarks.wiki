# nginx is forbidden (13: Permission denied)

If you still see permission denied after verifying the permissions of the parent folders, it may be SELinux restricting access.

To check if SELinux is running:

```getenforce```

To disable SELinux until next reboot:

```setenforce Permissive```

To disable SELinux:

```vi /etc/selinux/config```

Edit

```
SELINUX=permissive
```