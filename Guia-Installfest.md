Esta página definirá os guidelines para os voluntários do installfest.
Deve-se estabelecer normas de conduta e procedimentos que visem, em primeiro lugar, padronizar as instalações de forma que qualquer voluntário possa ajudar qualquer calouro em caso de problemas, e que minimizem o risco de erros/danos durante o processo de instalação.

## Preparação anterior

O voluntário fica responsável por baixar a ISO e passa-la para o pendrive. Caso necessite de ajuda ou não tenha como baixar as imagens, o processo poderá ser feito com o grupo responsável pelo evento, meia hora antes do evento começar.

O voluntário tem autonomia para escolher qual distro usar, dentre as distribuições escolhidas para aquele evento. Recomenda-se usar distribuições de fácil instalação e/ou amplamente conhecidas por conta de possíveis problemas que serão encontrados durante o evento.

## Sobre o dia do evento

Aconselha-se que cada voluntário escolha apenas uma pessoa para auxiliar por vez (baseado em sua opção de distribuição). É importante explicar para o usuário o processo de instalação, o que será feito na máquina, o que acontecerá com a instalação prévia do Windows (caso exista) e pedir a assinatura do **termo de compromisso** antes que a instalação comece. A assinatura do termo garante que o usuário está ciente dos riscos da instalação e é responsável pela sua máquina, preservando o voluntário.

## Conduta durante a instalação

Durante a instalação, é ideal que o voluntário sente com o usuário e explique cada passo do processo. Queremos que o usuário saia do evento e saiba o que foi feito, assim como saiba como reproduzir no futuro, caso necessário. 

No caso de terem muitos usuários na fila da instalação, não há necessidade de ficar o tempo todo com o usuário, mas ainda é ideal explicar os passos da instalação para que entenda o processo. 

## Extras

### Lista fácil de ISOs

- Fedora 25
	- 32: [GNOME](https://download.fedoraproject.org/pub/fedora/linux/releases/25/Workstation/i386/iso/Fedora-Workstation-Live-i386-25-1.3.iso) ([checksum](https://getfedora.org/pt_BR/static/checksums/Fedora-Workstation-25-1.3-i386-CHECKSUM)) / [CINNAMON](https://download.fedoraproject.org/pub/fedora/linux/releases/25/Spins/i386/iso/Fedora-Cinnamon-Live-i386-25-1.3.iso) ([checksum](https://spins.fedoraproject.org/static/checksums/Fedora-Spins-25-1.3-i386-CHECKSUM))
	- 64: [GNOME](https://download.fedoraproject.org/pub/fedora/linux/releases/25/Workstation/x86_64/iso/Fedora-Workstation-Live-x86_64-25-1.3.iso) ([checksum](https://getfedora.org/pt_BR/static/checksums/Fedora-Workstation-25-1.3-x86_64-CHECKSUM)) / [CINNAMON](https://download.fedoraproject.org/pub/fedora/linux/releases/25/Spins/x86_64/iso/Fedora-Cinnamon-Live-x86_64-25-1.3.iso) ([checksum](https://spins.fedoraproject.org/static/checksums/Fedora-Spins-25-1.3-x86_64-CHECKSUM))
- Debian 
	- 32: [Debian 8](http://cdimage.debian.org/debian-cd/current/i386/iso-dvd/debian-8.7.1-i386-DVD-1.iso) ([sha](http://cdimage.debian.org/debian-cd/current/i386/iso-dvd/SHA512SUMS))
	- 64: [Debian 8](http://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/debian-8.7.1-amd64-DVD-1.iso) ([sha](http://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/SHA512SUMS))
	- 32: [Debian 9](https://cdimage.debian.org/cdimage/weekly-builds/i386/iso-dvd/debian-testing-i386-DVD-1.iso) ([sha](https://cdimage.debian.org/cdimage/weekly-builds/i386/iso-dvd/SHA256SUMS))
	- 64: [Debian 9](https://cdimage.debian.org/cdimage/weekly-builds/amd64/iso-dvd/debian-testing-amd64-DVD-1.iso) ([sha](https://cdimage.debian.org/cdimage/weekly-builds/amd64/iso-dvd/SHA256SUMS))
- Manjaro
	- 32: [KDE](https://downloads.sourceforge.net/manjarolinux/manjaro-kde-17.0-stable-i686.iso) ([sha](https://downloads.sourceforge.net/manjarolinux/manjaro-kde-17.0-stable-i686.iso.sha1)) /  [XFCE](https://downloads.sourceforge.net/manjarolinux/manjaro-xfce-17.0-stable-i686.iso) ([sha](https://downloads.sourceforge.net/manjarolinux/manjaro-xfce-17.0-stable-i686.iso.sha1))
	- 64: [KDE](https://downloads.sourceforge.net/manjarolinux/manjaro-kde-17.0-stable-x86_64.iso) ([sha](https://downloads.sourceforge.net/manjarolinux/manjaro-kde-17.0-stable-x86_64.iso.sha1)) /  [XFCE](https://downloads.sourceforge.net/manjarolinux/manjaro-xfce-17.0-stable-x86_64.iso) ([sha](https://downloads.sourceforge.net/manjarolinux/manjaro-xfce-17.0-stable-x86_64.iso.sha1))
- Ubuntu
	- 64: [Ubuntu 16.04 LTS](http://releases.ubuntu.com/16.04.2/ubuntu-16.04.2-desktop-amd64.iso)

### Verificando integridade da ISO

Quando baixamos arquivos grandes, é comum que alguns pacotes sejam perdidos no meio do caminho e o arquivo chegue corrompido. Isso é problemático principalmente para ISOs porque ele pode se mostrar corrompido já em uma fase final de instalação. Para verificar a integridade das imagens que você baixou, siga as instruções abaixo:

#### Debian

1. Baixe a chave da **Lista fácil de ISOS** no mesmo diretório que a imagem
2. Abra o terminal e navegue até o diretório onde baixou ambos os arquivos
3. Rode o comando: ``` sha256sum -c SHA256SUMS ```
4. Verifique se a imagem baixada indicou `SUCESSO`

#### Fedora

1. Baixe a chave da **Lista fácil de ISOs** no mesmo diretório que a imagem
2. Abra o terminal e navegue até o diretório onde baixou ambos os arquivos
3. Importe as chaves GPG do Fedora:
	- ````$ curl https://getfedora.org/static/fedora.gpg | gpg --import````
4. Verifique se o arquivo **checksum** é válido. O arquivo deve ter uma boa assinatura de pelo menos uma das chaves.
	- ````$ gpg --verify-files *-CHECKSUM````
5. Com o **checksum** verificado, vamos ver se ele coincide com o da imagem:
	- ````$ gpg --verify-files *-CHECKSUM````

Se a saída indica que o arquivo é válido, ele está pronto para uso. 

#### Manjaro

1. Baixe a chave da **Lista fácil de ISOs** no mesmo diretório que a imagem
2. Abra o terminal e navegue até o diretório onde baixou ambos os arquivos
3. Verifique se o arquivo é válido:
	- ```$ sha1sum -c manjaro*.sha1```


### Copiando a ISO para o USB

Com o pendrive plugado no computador, precisamos descobrir por qual nome ele foi reconhecido pelo sistema. Para tal, utilizaremos o **fdisk**.

    $ sudo fdisk -l 

O comando listará todos os discos reconhecidos pelo computador. Procure onde qual deles é o USB e veja por qual caminho ele está identificado. Este deverá ser do formato **/dev/sdX**. Para gravar a imagem no USB, utilizaremos o **dd**: 

    $ dd if="caminhodaiso.iso" of="/dev/sdX" bs=4M


### Problemas conhecidos

- [X Server do Manjaro não sobe em LiveCD com Driver da NVidia (Dell)](https://www.reddit.com/r/ManjaroLinux/comments/5wpdj6/unable_to_install_manjaro_on_my_asus_laptop_live/)
- [Windows não vê GRUB como BootManager principal (Acer)](https://askubuntu.com/questions/235567/windows-8-removes-grub-as-default-boot-manager/683657)
