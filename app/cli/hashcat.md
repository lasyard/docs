# hashcat

<https://hashcat.net/hashcat/>

## Install

:::::{tab-set}
::::{tab-item} macOS
:sync: macos

```console
$ brew install hashcat
```

::::
::::{tab-item} Ubuntu
:sync: ubuntu

```console
$ sudo apt install hashcat
```

::::
:::::

## Tools to extract cipher text

Perl lib `lzma` is needed:

```console
$ sudo PERL_MM_OPT="INC=-I$(brew --prefix xz)/include LIBS='-L$(brew --prefix xz)/lib -llzma'" cpan Compress::Raw::Lzma
```

### Dedicated for hashcat

```console
$ curl -LO https://raw.githubusercontent.com/philsmd/7z2hashcat/refs/heads/master/7z2hashcat.pl
```

```console
$ perl 7z2hashcat.pl xxxx.7z > hash.txt
```

### john

Install john:

:::::{tab-set}
::::{tab-item} macOS
:sync: macos

```console
$ brew install john-jumbo
```

The tool to extract the cipher text from 7z files:

```console
$ find -L "$(brew --prefix john-jumbo)" -name "7z2john.*"
```

```console
$ "$(brew --prefix john-jumbo)"/share/john/7z2john.pl xxxx.7z > hash.txt
```

::::
:::::

`john` can also crack password, but without GPU support.

The cipher text procuded by `john` with extra filename and a `:` at the beginning, which must be removed for `hashcat`.
