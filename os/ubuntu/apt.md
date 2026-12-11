# apt

<https://www.debian.org/doc/manuals/debian-handbook/sect.apt-get.en.html>

## Usage

> [!TIP]
> Use `apt-get` instead of `apt` in scripts for it has stable interfaces.

List installed packages:

```console
$ sudo apt list --installed
```

Show info about a package:

```console
$ sudo apt show libopenmpi-dev
```

Show installed files of a package:

```console
$ dpkg-query -L libopenmpi-dev
```

List files in a deb package:

```console
$ dpkg-deb -c slurm-smd_24.11.5-1_amd64.deb
```

Show info of a deb package:

```console
$ dpkg-deb -f slurm-smd-client_24.11.5-1_amd64.deb
```

Find the package which contains a file:

```console
$ dpkg -S $(which file)
```

Find reverse depends:

```console
$ apt rdepends lua5.1
```

Only see installed packages:

```console
$ apt rdepends lua5.1 --installed
```

Easter egg:

```console
$ apt moo
                 (__) 
                 (oo) 
           /------\/ 
          / |    ||   
         *  /\---/\ 
            ~~   ~~   
..."Have you mooed today?"...
```

## apt-mark

```console
$ apt-mark showauto
```

```console
$ apt-mark showmanual
```

## Popular packages

### Networking

```console
$ sudo apt install iputils-ping iproute2 inetutils-traceroute netcat
```

### File

```console
$ sudo apt install attr
```

### CUDA

```console
$ sudo apt install nvidia-cuda-toolkit
```
