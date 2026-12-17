# systemd-container

## Install

```console
$ sudo apt install systemd-container
```

```console
$ machinectl --version
systemd 249 (249.11-0ubuntu3.23)
+PAM +AUDIT +SELINUX +APPARMOR +IMA +SMACK +SECCOMP +GCRYPT +GNUTLS +OPENSSL +ACL +BLKID +CURL +ELFUTILS +FIDO2 +IDN2 -IDN +IPTC +KMOD +LIBCRYPTSETUP +LIBFDISK +PCRE2 -PWQUALITY -P11KIT -QRENCODE +BZIP2 +LZ4 +XZ +ZLIB +ZSTD -XKBCOMMON +UTMP +SYSVINIT default-hierarchy=unified
```

Service is installed:

```console
$ systemctl status systemd-machined
● systemd-machined.service - Virtual Machine and Container Registration Service
     Loaded: loaded (/lib/systemd/system/systemd-machined.service; static)
     Active: active (running) since Fri 2026-12-11 14:30:12 CST; 26s ago
       Docs: man:systemd-machined.service(8)
             man:org.freedesktop.machine1(5)
   Main PID: 2967841 (systemd-machine)
     Status: "Processing requests..."
      Tasks: 1 (limit: 38459)
     Memory: 1.0M
        CPU: 17ms
     CGroup: /system.slice/systemd-machined.service
             └─2967841 /lib/systemd/systemd-machined
```

## Usage

List the machines:

```console
$ machinectl list
MACHINE CLASS     SERVICE        OS     VERSION ADDRESSES
kube1   container systemd-nspawn ubuntu 24.04   -        

1 machines listed.
```

Open a shell to the machine:

```console
$ sudo machinectl shell kube1
Connected to machine kube1. Press ^] three times within 1s to exit session.
```

Copy a file to the machine:

```console
$ sudo machinectl copy-to kube1 /home/ubuntu/images/registry.k8s.io/kube-proxy-v1.36.7.tar /root/kube-proxy-v1.36.7.tar
```

The 2nd path is the target path, can be omitted.

Terminate the machine:

```console
$ sudo machinectl terminate kube1
```
