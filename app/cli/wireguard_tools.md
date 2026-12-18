# WireGuard Tools

<https://www.wireguard.com/>

## Install

:::::{tab-set}
::::{tab-item} Ubuntu
:sync: ubuntu

```console
$ sudo apt install wireguard-tools
```

```console
$ wg --version
wireguard-tools v1.0.20210914 - https://git.zx2c4.com/wireguard-tools/
```

::::
:::::

## Usage

```console
$ wg
interface: wg51820
  public key: ...
  private key: (hidden)
  listening port: 51820

interface: wg51821
  public key: ...
  private key: (hidden)
  listening port: 51821

peer: ...
  endpoint: 10.220.70.56:51821
  allowed ips: 10.225.4.0/24, 192.168.0.0/16
  latest handshake: 1 minute ago
  transfer: 12.39 MiB received, 1.77 MiB sent
  persistent keepalive: every 25 seconds
```
