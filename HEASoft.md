### Ubuntu 16.04

* **Versão:** 6.20
* **Sistema Operacional:** Ubuntu 16.04.2 LTS
* **Dependências:** Perl >= 5.6.0, X11, Make, C, C++, GFortran, Python, NCURSES
* **Disco:** 12GB (_apesar do site informar 2GB o arquivo compactado possuí 3GB e descompactado 7.1GB_)

***

### Dependências

Antes de iniciar a instalação será necessário instalar todas as dependências.
Os pacotes abaixo são descritos no documento oficial de instalação do HEASoft na sessão [BUILDING AND INSTALLING HEASOFT](https://heasarc.nasa.gov/lheasoft/install.html).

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
                     libncurses5-dev   \
                     python-dev
```

> No modulo `perl-modules-5.22` a versão pode ser diferente, para verificar a versão do Perl basta usar o comando `perl --version` na data de hoje 07/03/2017 no Ubuntu 16.04 a versão é **v5.22.1**. Você também pode utilizar a tecla TAB ao digitar `perl-modules-TAB` para autocompletar.

Após instalar todas dependências podemos verificar se realmente estão instaladas digitando o comando abaixo:
```sh
ls -lha /usr/bin/{gcc,g++,gfortran,perl}
```
á saída deve ser mais ou menos assim:

```sh
lrwxrwxrwx 1 root root    5 Fev 11  2016 /usr/bin/g++ -> g++-5
lrwxrwxrwx 1 root root    5 Dez 18 11:02 /usr/bin/gcc -> gcc-5
lrwxrwxrwx 1 root root   10 Fev 11  2016 /usr/bin/gfortran -> gfortran-5
-rwxr-xr-x 1 root root 1,9M Mar 13  2016 /usr/bin/perl
```


### Download

Após instalar todas as dependências e certifica-se de que todas foram instaladas e estão funcionando será necessário fazer o download do HEASoft.

Antes de iniciar o Download vamos criar um ambiente organizado para não nos perder.

* Crie uma pasta no seu diretório HOME e dê um nome sugestivo ex: astronomia, pode ser via Terminal (`mkdir $HOME/astronomia/`) ou usando o gerenciador de arquivos no modo gráfico.

* Dentro dessa pasta crie outras duas pastas chamadas **compactados** e **descompactados**.
```sh
mkdir $HOME/astronomia/{compactados,descompactados}
```

Acessando esse [link](https://heasarc.nasa.gov/lheasoft/download.html) você será direcionado para página de Download do HEASoft, no primeiro contato a página pode parecer um pouco confusa. 

A página está dividida em três passos: tipo de pacote (código fonte ou binário), download e instalação.

1. **STEP 1 - Select the type of software:** Clique sobre o **Source Code**, ira aparecer uma lista de sistemas operacionais, selecione o que está utilizando, nesse caso é o Ubuntu, não vai influenciar em nada é apenas para estatísticas de utilização.

2. **STEP 2 - Download the desired packages:** O site informa que é possível selecionar uma lista de pacotes e missões, porém essa funcionalidade está instável, então recomendo baixar a versão completa de 3GB. Existe uma versão menor que não incluí o [Xspec](https://heasarc.nasa.gov/lheasoft/xanadu/xspec/index.html) e teria 345MB, mas essa versão também está indisponível nesse momento. Para efetuar o download podemos usar o terminal com o comando `wget --continue http://heasarc.gsfc.nasa.gov/FTP/software/lheasoft/release/heasoft-6.20src.tar.gz` dessa forma o download não será interrompido caso ocorra algum erro durante o download (o site é muito lento e caí constantemente, é recomendado usar essa opção ou algum gerenciador de downloads).

3. **STEP 3 - Install the software:** Nessa sessão você vai encontrar instruções de falhas conhecidas, instalação e instruções. Esse manual é baseado nos documentos [HEASoft installation guide](https://heasarc.nasa.gov/lheasoft/install.html) e [PC Linux - Ubuntu (or other Debian-based Linux)](https://heasarc.nasa.gov/lheasoft/ubuntu.html) dessa sessão.


### Instalação

Após concluir o download copie o arquivo para pasta que criamos no passo anterior (~/astronomia/compactados).

Os passos a seguir estão descritos na sessão [STEP-BY-STEP INSTALLATION INSTRUCTIONS](https://heasarc.nasa.gov/lheasoft/install.html).

Abra o Terminal e navegue até a pasta onde encontra-se a seus arquivos compactados: 
```sh
cd ~/astronomia
```

Descompacte os arquivos (pode demorar alguns segundos ou minutos):
```sh
tar zxf compactados/heasoft-6.20src.tar.gz -C descompactados/
```

Após concluir o processo de descompactação vamos acessar a pasta **BUILD_DIR** e preparar a instação:
```sh
cd descompactados/heasoft-6.20/BUILD_DIR
```

```sh
./configure --prefix=$HOME/astronomia/heasoft
```

```sh
make > build.log
```
> O comando `make` pode ser utilizado com parâmetro j (jobs) seguido de um numero que corresponde ao numero de processo paralelos ao compilar o pacote, reduzindo o tempo de espera, porém pode apresentar erros não esperados. Ex: `make -j4`.

> Após concluir o comando `make > build.log` será criado um arquivo com nome de **build.log** que contem todo o processo de construção do pacote, antes de dar continuidade na instalação sugiro que leia o arquivo e certifique-se de que nenhum erro ocorreu durante a construção. Caso tenha encontrado algum erro, não prossiga com a instalação até resolver o problema.

```sh
make install
```

Se tudo ocorreu bem HEASoft estará instalado na pasta **$HOME/astronomia/heasoft** será necessário fazer algumas configurações que serão descritas no próximo passo.

### Configuração

Nessa parte faremos a configuração do HEASoft, como estamos utilizando o Ubuntu 16.04 LTS vou assumir que não tenham alterado **bash** do seus sistema, então seu arquivo de configuração deverá ser `$HOME/.bashrc`.

> Caso tenha alterado para ZSH o arquivo correspondente é `$HOME/.zshrc`.

Para editar o RC podemos utilizar qualquer editor de texto, vou usar o GEdit, que é padrão do Ubuntu com interface Unity.

> Caso utilize o Kubuntu o editor de texto padrão é o `kate`.

```sh
gedit $HOME/.bashrc
```

E vamos adicionar as seguintes instruções no final do arquivo.

```sh
export HEADAS=$HOME/astronomia/heasoft/x86_64-unknown-linux-gnu-libc2.23/
    . $HEADAS/headas-init.sh
```

Para atualizar o bashrc na janela atual do terminal vamos utilizar o comando `source`.

```sh
source $HOME/.bashrc
```

Em seguida digite o comando `xspec` no Terminal e se tudo estiver certo o resultado será próximo da mensagem abaixo.

```sh
Creating a $HOME/.xspec directory for you

                XSPEC version: 12.9.1
        Build Date/Time: Tue Mar  7 22:17:53 2017

XSPEC12>
```
> Podemos também testar o PGPLOT digitando o comando `cpd /xs` no shell do XSpec.
> Para sair digite `quit`.

_Para liberar espaço e fazer uma instalação limpa, podemos excluir o conteúdo da pasta `$HOME/astronomia/descompactados` após concluir todo o processo._