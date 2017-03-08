### Ubuntu 16.04

* **Versão:** 16.0.0
* **Sistema Operacional:** Ubuntu 16.04.2 LTS
* **Dependências:** Perl >= 5.22.2, DS9 >= 7.5, Grace >= 5.1.25, [[HEASoft|internal-ref]] >= 6.20, WCSTools >= 3.9.4
* **Disco:** Aproximadamente 3 GB

***

### Dependências

Uma descrição completa dos requisitos para instalação pode ser encontrada na sessão do [XMM-Newton](https://www.cosmos.esa.int/web/xmm-newton/sas-requirements)

> Caminho: [SCIENCE MISSIONS](https://www.cosmos.esa.int/) > XMM-NewtonData Analysis > Download and Install SAS > SAS Requirements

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

Presumindo que você já tenha instalado e configurado o [[HEASoft|internal-ref]], vamos baixar e mover o SAS para pasta:
```SH
$HOME/astronomia/compactados
```

> Caminho: [SCIENCE MISSIONS](https://www.cosmos.esa.int/) > XMM-Newton > Data Analysis > Download and Install SAS > [SAS Download](https://www.cosmos.esa.int/web/xmm-newton/sas-download)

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
cd $HOME/astronomia/sas
```
e rodamos o comando de instalação:
```sh
./install.sh
```
> Este procedimento é automático e pode demorar um pouco, durante o processo de instalação o SAS verifica se você possui todos os componentes necessários, caso falte alguma configuração ele ira informar.
> Se tudo ocorrer bem a mensagem será `Installation successful !`.

Após após completar a instalação o SAS remove os arquivos utilizados durante a instalação deixando apanas uma pasta que pode variar de acordo com cada versão, no meu caso e nessa data o nome da pasta é `xmmsas_20170112_1337`. O caminho completo então seria:

```sh
$HOME/astronomia/sas/xmmsas_20170112_1337
```

### Configuração


Vamos acessar a pasta de instalação do SAS e fazer alguns ajustes:
```sh
$HOME/astronomia/sas/xmmsas_20170112_1337

cp setsas.sh sas-init.sh
```
> o arquivo que devemos trabalhar é de extensão `.sh` e não `.csh`.

E vamos editar esse arquivo criado com qualquer editor de texto, no caso do Ubuntu com Unity é GEdit e no Kubuntu é Kate:

```sh
gedit sas-init.sh
```

Vamos precisar adicionar algumas variáveis de ambiente ao final do arquivo, você encontra a lista com todas no [LINK](https://xmm-tools.cosmos.esa.int/external/sas/current/doc/idxEnvironments.html) disponibilizado pelo ESA

> Caminho: [SCIENCE MISSIONS](https://www.cosmos.esa.int/) > XMM-NewtonData Analysis > How to use SAS > [SAS on-line doc](https://xmm-tools.cosmos.esa.int/external/sas/current/doc/idxEnvironments.html) >> Environments.

É de extrema importância que leiam essa lista de Variáveis e entendam o que cada uma delas representa, coloquei links de referência para cada uma delas:

```sh
export SAS_CCFPATH=$HOME/astronomia/sas/ccf # https://xmm-tools.cosmos.esa.int/external/sas/current/doc/cal/node4.html#431
export SAS_IMAGEVIEWER=$HOME/astronomia/ds9/ds9 # http://www.mpe.mpg.de/xray/wave/xmm/cookbook/EPIC_PN/simple_image.html
export SAS_MEMORY_MODEL=high # https://xmm-tools.cosmos.esa.int/external/sas/current/doc/dal/node9.html#5847
export SAS_VERBOSITY=5 # https://xmm-tools.cosmos.esa.int/external/sas/current/doc/edetect_stack/node6.html#2385
export XPA_METHOD=local # http://hea-www.harvard.edu/saord/xpa/method.html
export GRACE_HOME=/usr/bin/grace # https://linux.die.net/man/1/gracebat
export SAS_ODF=$HOME/astronomia/sas/odf # Observation Data Files 
export SAS_CCF=ccf.cif # Current Calibration File https://xmm-tools.cosmos.esa.int/external/sas/current/doc/cal/node4.html#418
env | grep SAS
```

Agora vamos copiar o arquivo `sas-init.sh` para `sas-import.sh` e adicionar duas linhas ao final que serão responsáveis pela importação dos arquivos CCF e ODF.

> Deverá ser executado apenas uma vez.

```sh
cp $HOME/astronomia/sas/xmmsas_20170112_1337/sas-init.sh $HOME/astronomia/sas/xmmsas_20170112_1337/sas-import.sh

# https://xmm-tools.cosmos.esa.int/external/xmm_user_support/documentation/sas_usg/USG/cifbuild.html
echo "cifbuild" >> $HOME/astronomia/sas/xmmsas_20170112_1337/sas-import.sh

# https://xmm-tools.cosmos.esa.int/external/xmm_user_support/documentation/sas_usg/USG/odfingest.html
echo "odfingest" >> $HOME/astronomia/sas/xmmsas_20170112_1337/sas-import.sh
```

Na primeira execução vamos rodar o comando `sas-import.sh` nos demais podemos usar o `sas-ìnit.sh`:
```sh
bash $HOME/astronomia/sas/xmmsas_20170112_1337/sas-import.sh
```