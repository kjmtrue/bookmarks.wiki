`vi ~/.ssh/authorized_keys`

Copy Public key: `ssh-rsa AAAA...`

`vi /etc/ssh/sshd_config`

```
...
PubkeyAuthentication yes 
AuthorizedKeysFile .ssh/authorized_keys
...
```

`service sshd restart`

## Disable Login Password
`vi /etc/ssh/sshd_config`

Change
```
...
PasswordAuthentication no
...
```

`service sshd restart`
