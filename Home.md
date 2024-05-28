Welcome to the Server-Linux wiki!
### Servidor FTP 


O FTP(File Transfer Protocol) é um servidor de compartilhamento de arquivos em formato web, permite acesso remoto 

No linux usaremos o ProFTPd, é bastante popular e de fácil instalação e configuração, compatíveis com muitos sistemas operacionais. 

terminal: # apt install proftpd
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/701ba0bb-478a-4d49-ae40-190ba0c4986e)

No fim, a instalação termina dessa forma 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/bb63a9fa-fe18-42bc-b3f0-db40d0407805)

O FTP utiliza o sistema cliente e servidor, baseado no acesso de usuário, por conta disse ele configura grupos de acesso, isso que é mostrado no final da instalação.

Devemos fazer configurações para a segurança do servidor, configurando o acesso dos usuários, para isso devemos abrir o arquivo de configuração e fazer algumas edições 

comando: # nano /etc/proftpd/proftpd.conf

Abrindo esse arquivo 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/d2b16576-7e5b-4c84-86c7-5280c64d7763)

Editamos as linhas server name, para o seu nome, ou um nome representativo 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/813c5103-d614-4dc7-89f0-d2a15e07a195)

A próxima linha que procuraremos será default root, estará comentada e teremos que descomentar 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/44cdb50b-7575-4c01-b22e-409df03b1ab5)
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/4a2e3f34-b267-4e03-924a-1ddaeebe24e5)

Isso faz com que o acesso remoto vá direto para o diretório home do usuário, sem que corra o risco dele cair no diretório principal

A próxima linha é MaxInstances e editaremos seu valor para 5

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/23b2746d-fe75-4537-988d-9bded8ef930b)

Essa configura define quantos acessos simultâneos são permitidos, deixaremos somente 5. 

Vamos configurar a limitação de banda, para isso precisaremos adicionar uma nova linha TransferRate RETR 8:10, ela vai limitar a taxa de download para 8 KB/s 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/03c5b9b8-22cb-47d3-8b76-2d69f87c734d)

Podemos adicionar no final do arquivo 

Mais configurações

ShowSymlinks, deixar em off, assim não mostrará links de sistema

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/6398a808-e4cc-4503-b2f8-8ff7568e1568)

RequireValidShell, deixar em off, não permitir acesso ao servidor pelo terminal, a linha estará comentada e deverá somente ser descomentada 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/492e33b1-c4f3-45c3-8c8f-75fed458ea2f)

Vamos bloquear o acesso root ao servidor, por isso deveremos escrever uma linha: RootLogin off

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/5d553e95-f050-482a-8d7b-757ba6f88b5b)

Por fim, ativaremos modo de acesso anônimo, para isso descomentamos a tags: 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/5f3d50bd-4cbc-40e9-9673-96ecf3e240d5)

Dessa forma 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/a9e9bede-14cb-4f18-adf1-9a9ecff8b4b1)

Podemos salvar e fechar o arquivo.
Com o arquivo fechado, reiniciamos o serviço 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/3e89595e-30b6-4ac7-8214-96147d435918)

Podemos checar o status 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/f579fa2e-1d0d-4cd8-ae43-09e9a7bf19e7)

tudo funciona corretamente. 

Agora criaremos um usuário para acessar nosso sistema. 

execute: # sudo adduser "nome do seu usuário"
Defina uma senha 
Defina um nome
Confirme

Dessa forma 

#sudo addruser usuarioftp1
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/c40319dd-ee1a-4cae-bf01-fb6e355f6b0c)

Após criado, precisamos adiciona-lo no grupo que usa o FTP. 
Começaremos primeiro criando uma pasta separada para o usuário, digitamos o comando (como root): #cd /home/"nome do usuário"/
criaremos um diretório e terá o nome ftp: #mkdir ftp 
Desta forma 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/5f617792-b75e-4c0e-a4b3-7be529f3152f)

Agora precisaremos editar o arquivo passwd (Arquivo importante para o SO, cuidado ao mexer)
#nano /etc/passwd

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/644e5b9a-3aec-4ac6-bfa7-a8bbfd84e2b7)
Aqui temos todos os usuários do sistema, nosso usuário está na última linha, com a terminação bash permite que ele faça login no sistema, nos iremos alterar para ele usar o serviço e entrar numa pasta específica, restringindo o acesso a todo o sistema.

Compare as linhas
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/573a8877-ac74-444b-87e4-dc7a2d0d254b)
Salve e feche o arquivo 

Vamos configurar alguma permissões
comando: #chown usuarioftp1:usuarioftp1 fpt

aqui alteramos as permissões de usuário e grupo e indicamos a pasta que terão direito 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/e230b0b3-a793-4a0e-aea3-879b731c71e5)
Dessa forma, podemos verificar as permissões da pasta com o comando ls -l

Por fim, terminamos as restrições com: #chmod 770 ftp
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/70d3c9e3-81e3-4be2-b5ae-9e4cfc77e0fb)
Permitiremos que somente o usuarioftp1 e seu grupo leiam e escrevam na pasta 

Agora daremos um restart e checaremos o status 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/68e43885-5b81-4e97-af14-08013b99fbf1)

Tudo funciona corretamente. 
Está pronto o FTP

### DNS 

#### Introdução
O servidor DNS é um servidor de nomes, ele traduz endereços ip em nomes, permitindo a localização dos hosts em um determinado domínio.

#### Servidor Bind9 
BIND (Berkeley Internet Name Domain) é uma implementação dos protocolos DNS que fornece abertamente componentes do Domain Name System. 

#### Instalação 
#sudo apt-get install bind9 bind9-utils 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/da804b14-f5f6-4e07-8072-1a1164746cbe)

terminando dessa forma 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/6ff71977-aef7-420e-9085-de07aa5e7f7d)

Deveremos configurar alguns arquivos

o primeiro deles é o named.conf.local

Vamos configurar, #sudo nano /etc/bind/named.conf.local

O arquivo estará desse modo 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/ade5fdb7-bbaa-4e5a-80f5-971feb38a18e)

Teremos que inserir as zonas manualmente, siga os passos exatamente conforme o modelo 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/9c96dd0a-61d5-4efb-9575-7f117dfbce6d)

Aqui criamos as zonas pelas quais o servidor será acessado, a primeira é do servidor, e a segunda é a zona reversa. 
Elas seguem o modelo:

zone "seunome.com" {

type <o tipo de servidor>;

file "/etc/bind/<arquivo de configuração>";

};

zone "<endereço de rede reverso>.in-addr.arpa" {

type <o tipo de servidor>;

file "/etc/bind/<endereço de rede reverso>.in-addr.arpa";

};

Salvamos e fechamos. 




 