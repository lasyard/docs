# ctr

`ctr` is installed along with `containerd`. Check the version:

```console
$ ctr --version
ctr containerd.io 1.7.27
```

## Usage

List images:

```console
$ sudo ctr -n k8s.io image ls
REF                                                                                                                                     TYPE                                                      DIGEST                                                                  SIZE      PLATFORMS                                                                                                           LABELS
...
```

Export an image:

```console
$ sudo ctr -n k8s.io image export kube-proxy-v1.36.7.tar registry.k8s.io/kube-proxy:v1.36.7
```

Import an image from a tar ball (for use in {{k8s}}):

```console
$ sudo ctr -n k8s.io image import busybox.tar
```

Show the content currently imported:

```console
$ watch 'ctr -n k8s.io content active'
```
