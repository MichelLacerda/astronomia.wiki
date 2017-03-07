### Ubuntu 16.04 
* **Versão:** 6.20
* **Sistema Operacional:** Ubuntu 16.04.2 LTS
* **Dependências:** Perl >= 5.6.0, X11, Make, C, C++, GFortran
* **Disco:** 12GB (_apesar do site informar 2GB o arquivo compactado possuí 3GB e descompactado 7.1GB_)

***

### Dependências

Antes de iniciar a instalação será necessário instalar todas as dependências.
Os pacotes abaixo são descritos no documento oficial de instalação do HEASoft na sessão ![BUILDING AND INSTALLING HEASOFT](https://heasarc.nasa.gov/lheasoft/install.html).

```sh
sudo apt-get update
sudo apt-get dist-upgrade

sudo apt-get install xorg-dev \
                     make     \
                     gcc      \ 
                     g++      \
                     gfortran \
                     perl     \
                     perl-modules-5.22 \
                     libncurses5-dev
```
> No modulo `perl-modules-5.22` a versão pode ser diferente, para verificar a versão do Perl basta usar o comando `perl --version` na data de hoje 07/03/2017 no Ubuntu 16.04 a versão é **v5.22.1**. Você também pode utilizar a tecla TAB ao digitar `perl-modules-TAB` para autocompletar.