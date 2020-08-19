# Credentials

``` swift
public enum Credentials
```

## Enumeration Cases

### `` `default` ``

``` swift
case `default`
```

### `plaintext`

``` swift
case plaintext(username:​ String, password:​ String)
```

### `sshAgent`

``` swift
case sshAgent(username:​ String)
```

### `sshMemory`

``` swift
case sshMemory(username:​ String, publicKey:​ String, privateKey:​ String, passphrase:​ String)
```
