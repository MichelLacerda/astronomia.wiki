### Ubuntu 16.04

* **Versão:** 7.5
* **Sistema Operacional:** Ubuntu 16.04.2 LTS
* **Dependências:** ...
* **Disco:** 22 MB

***

### Download

Na página de [download](http://ds9.si.edu/site/Download.html) você encontrará as versões disponíveis, vamos optar pela versão do sistema operacional Linux Ubuntu 16.

Vamos criar algumas pastas para organizar nossos projetos:

```sh
mkdir -p $HOME/astronomia/ds9
mkdir -p $HOME/astronomia/compactados
```

Em seguida baixamos o DS9 e descompactamos para pasta criada (`$HOME/astronomia/ds9`):

```sh
wget --continue -P $HOME/astronomia/compactados http://ds9.si.edu/download/ubuntu16/ds9.ubuntu16.7.5.tar.gz 
```

### Instalação

```sh
tar zxfv $HOME/astronomia/compactados/ds9.ubuntu16.7.5.tar.gz -C $HOME/astronomia/ds9
```

Pronto, o DS9 está instalado na pasta `$HOME/astronomia/ds9/`.

> Pode ocorrer do arquivo não abrir ao clique de mouse, provavelmente não foi habilitado o modo de execução, para isso você pode clicar com o botão direito do mouse sobre o ds9 > propriedades > permissões e marcar a opção EXECUÇÃO.
> Você também pode fazer isso através de linha de comando  `chmod +x $HOME/astronomia/ds9/ds9`.



