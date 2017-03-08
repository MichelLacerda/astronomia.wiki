### Ubuntu 16.04

* **Versão:** 16.0.0
* **Sistema Operacional:** Ubuntu 16.04.2 LTS
* **Dependências:** Perl >= 5.22.2, DS9 >= 7.5, Grace >= 5.1.25, [[HEASoft|internal-ref]] >= 6.20, WCSTools >= 3.9.4
* **Disco:** Aproximadamente 3 GB

***

### Dependências

Uma descrição completa dos requisitos para instalação pode ser encontrada na sessão do [XMM-Newton](https://www.cosmos.esa.int/web/xmm-newton/sas-requirements)

> [SCIENCE MISSIONS](https://www.cosmos.esa.int/) > XMM-NewtonData Analysis > Download and Install SAS > SAS Requirements

```sh
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install wcstools grace
```
> Dica: não use o comando `sudo apt-get upgrade` e sim `dist-upgrade`.

Vamos precisar baixar e instalar o [[SAOImage-DS9]].

Para testar se todas as dependencias estão instaladas podemos rodar o comando abaixo
```sh
ls -lha /usr/bin/{imwcs,grace,perl} $HOME/astronomia/ds9/ds9
```
e a saída deve ser mais ou menos assim:
```sh
-rwxr-xr-x 1 USER   USER    22M Nov 15 17:16 /home/USER/astronomia/ds9/ds9
lrwxrwxrwx 1 root   root      7 Jan 28  2016 /usr/bin/grace -> xmgrace
-rwxr-xr-x 1 root   root    27K Fev 14  2016 /usr/bin/imwcs
-rwxr-xr-x 1 root   root   1,9M Mar 13  2016 /usr/bin/perl
```

### Download

Presumindo que você já tenha instalado e configurado o [[HEASoft|internal-ref]], vamos baixar e mover SAS para pasta:
```SH
$HOME/astronomia/compactados
```

> [SCIENCE MISSIONS](https://www.cosmos.esa.int/) > XMM-NewtonData Analysis > Download and Install SAS > [SAS Download](https://www.cosmos.esa.int/web/xmm-newton/sas-download)

Vamos descer até a sessão **LINUX 64-BIT (X86_64)** e optar pelo arquivo **sas_16.0.0-Ubuntu16.04-64.tgz** para o sistema operacional **Ubuntu16.04.1LTS**.

Ao clicar sobre o link de download do arquivo você será redirecionado para uma página contendo um formulário, este formulário é apenas para estatística, não influência no download.

Após preencher todos os dados do formulário você será redirecionado para uma página que contem alguns links:

* _ftp area - Não funciona_
* _XMM-Newton Guest Observer Facility - Artigo sobre a missão_
* [mirror site](ftp://legacy.gsfc.nasa.gov/xmm/software/sas/) - ESSE FUNCIONA :+1:

Vamos navegar até encontrar o arquivo desejado:
> /sas/16.0.0/Linux/Ubuntu16.04/sas_16.0.0-Ubuntu16.04-64.tgz

Para baixar podemos usar o `wget` ou qualquer outro gerenciador de downloads:
```sh
wget --continue ftp://legacy.gsfc.nasa.gov/xmm/software/sas/16.0.0/Linux/Ubuntu16.04/sas_16.0.0-Ubuntu16.04-64.tgz
```
> o arquivo possui 1.1 GB	

Vamos criar uma pasta chamada `sas` dentro do diretório `$HOME/astronomia/` pois o mesmo gera vários arquivos ao descompactar.

```sh
mkdir -pv $HOME/astronomia/sas/
```

Agora vamos descompactar o arquivo:
```sh
tar xfv $HOME/astronomia/compactados/sas_16.0.0-Ubuntu16.04-64.tgz -C $HOME/astronomia/sas
```

### Instalação

Para instalar o SAS vamos acessar a pasta para onde descompactamos todos os arquivos:
```sh
cd $HOME/astronomia/descompactados/sas
```