# Servidor Linux

## Introdução 

Este é um trabalho da disciplina de redes de computadores II, ministrada pelo professor [Paulo Henrique S. Barbosa](https://github.com/agenteph). O objetivo do trabalho em questão é o desenvolvimento de um servidor usando o ubunto server, oferecendo os seguintes serviços Apache, DNS, SAMBA, PROFTPD, DHCP, SQUID. 

O servidor foi feito usando o ubunto server 24.04 via máquina virtual. 

Aluno: Gabriel da Silva Santos
Disciplina: Redes de Computadores
Instituição: Instituto Federal de Educação, Ciência e Tecnologia do Maranhão 


## Máquina virtual  
Será usada a Virtual Box-7.0.16 

### Criação da máquina virtual 
Começamos nomeando e selecionando a ISO
![Captura de tela de 2024-05-15 19-20-02](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/6605a2e0-e42c-43ba-a60f-7f1fdf2228a5)

Configurando um usuário e senha 
![Captura de tela de 2024-05-15 19-22-01](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/8c28fd03-72e6-4bd9-878b-8d10487f2ccb)

Especificando a memória e os processadores (não que o servidor vá exigir tudo)
![Captura de tela de 2024-05-15 19-22-19](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/e7614d55-b127-40ea-841f-0162bcfd93a1)

Definir o espaço de armazenamento, os pacotes no linux serão pequenos, muito espaço não é necessário 
![Captura de tela de 2024-05-15 19-22-40](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/3147deae-670f-473c-a3ae-39839c232dcf)

Um resumo
![Captura de tela de 2024-05-15 19-22-45](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/0442a0d0-c14c-4ca5-98a6-dfd527b539d4)

Após isso ele vai iniciar, caso não, você poderá encontrar no virtual box, dê dois cliques que ele inicia 

Nas telas de instalação

Configuramos a linguagem
![Captura de tela de 2024-05-15 19-23-35](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/a83ff6f7-930a-4c0a-bbb1-0b091cef9287)

Linguagem português foi escolhida. 
![Captura de tela de 2024-05-15 19-24-34](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/f44e181c-7877-466a-8301-44c1e2ab24b7)

No tipo de instalação, marcaremos essa primeira opção 
![Captura de tela de 2024-05-15 19-25-14](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/365fabf5-b439-416d-a958-b16b18cee80a)

Damos ok na interface de rede, só há uma, nesse caso 
![Captura de tela de 2024-05-15 19-26-03](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/e957f1b3-4caf-414b-893e-11b9056d219a)

Ele irá baixar os pacotes do sistema
![Captura de tela de 2024-05-15 19-26-27](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/9948d368-cb6d-43a8-b82e-8e8208b42a9d)

Esperamos ele concluir e apertamos em continuar 

Em armazenamento temos somente um espaço de disco, vamos só continuar
![Captura de tela de 2024-05-15 19-27-10](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/ac416f6b-c09c-4691-8a0b-e910728e6811)

Podemos só continuar 
![Captura de tela de 2024-05-15 19-27-24](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/1d753f77-4fe1-4af4-bf5b-115fd901f633)

Aqui ele avisa que vai formatar o disco escolhido, concordamos 
![Captura de tela de 2024-05-15 19-27-38](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/4e166b09-ab50-4dff-acd8-6997b8a35233)

Aqui vem as configurações do servidor
![Captura de tela de 2024-05-15 19-27-48](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/80b65bf5-c0f0-482f-9fc4-3fe8c189c1bb)

Preencha da forma que preferir, preencherei dessa forma 
![Captura de tela de 2024-05-15 19-33-12](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/05769259-f6d9-4050-8cbe-ffdd480502d3)

Vai pedir atualização 
![Captura de tela de 2024-05-15 19-33-45](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/4734b51a-7489-47fe-9e65-74fb962de218)

Configuração de chave SSH, vamos só continuar 
![Captura de tela de 2024-05-15 19-33-53](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/2536951c-e97a-4966-aaf3-4e4bfb4c62b8)

Aqui ficou dessa forma, continuar 
![Uploading Captura de tela de 2024-05-15 19-34-00.png…]()

Ele vai começar a instalar os pacotes de sistema 
![Captura de tela de 2024-05-15 19-34-24](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/3abce3ca-b6f8-48f1-a98f-1ed1606c0cb2)

Vai terminar dessa forma
![Captura de tela de 2024-05-15 19-35-25](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/230a2c86-69c5-4a9d-bb9f-5a32980a1081)

Damos um Reboot Now
![Captura de tela de 2024-05-15 19-40-18](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/e407e4a3-66e1-4427-ad01-f2d55e8039ac)

Agora ele já inicia pedindo o usuário e a senha, e com isso já podemos usar nosso servidor linux 

![Captura de tela de 2024-05-15 19-41-17](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/722c78bf-95c4-4521-a6f5-18c25f8624f7)

#### Preparação 
É importante baixar alguma ferramentas, precisaremos monitorar a rede, verificar ip, acessar web, dentre outros. 
Vamos baixar o links, net-tools, iptraf, iptraf-ng

Comando: #sudo apt install net-tools links net-tools iptraf iptraf-ng
![Captura de tela de 2024-05-15 19-49-14](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/7e8fdefb-33e5-4092-a15e-ad56a7572f83)

Podemo testar o ifconfig
Comando: #ifconfig

![Captura de tela de 2024-05-15 19-48-56](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/48c416f4-43bf-4732-b605-103010be56f5)


### Apache 
#### Introdução 
O servidor web é um programa responsável por disponibilizar páginas, fotos, ou qualquer outro tipo de objeto ao navegador do cliente. Ele também pode operar recebendo dados do cliente, processando e enviando o resultado para que o cliente possa tomar a ação desejada (como em aplicações, banco de dados web, preenchimento de formulários, etc). É um servidor Web extremamente configurável, robusto e de alta performance.  

#### Instalação 
vamos instalar os pacotes apache2, apache2-doc e o php

Comando: #sudo apt install apache2 apache2-doc php

Para iniciar devemos dar o comando
Comando: #sudo /etc/init.d/apache2 start

#### Configuração 
Todos os pacotes baixados vão para a pasta etc, vamos dar uma olhada. 
Comando: #cd /etc/
Comando: #ls
![Captura de tela de 2024-05-15 19-54-05](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/c1194d58-5d76-47dd-95d7-3625a08f2617)

Podemos ver nosso pacote apache ali na 3º linha da 1º coluna

Dentro de apache, estará nos arquivos de configuração
![Captura de tela de 2024-05-15 19-54-58](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/b212e261-5226-44b8-924b-65037e1eec7c)

Vamos configurar o arquivo apache.conf
Comando: #sudo nano apache.conf

Dentro do arquivo, vamos procurar por timeout e deixar em 30, é o tempo de resposta em segundo
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/e7f07aa2-22cc-4997-80dc-2955fe65a848)

Verifique as outras configurações
![Captura de tela de 2024-05-15 19-59-25](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/c2c386e6-7933-427d-9e5c-57215587c463)

Observe o MaxKeepAliveRequest o KeepAliveTimeout que devem verificar os tempos de resposta ou espera. HostnameLookups deve estar ativo.
![Captura de tela de 2024-05-15 20-01-07](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/afd5f24d-7697-4d8c-b35a-ba5b1aef6a8b)

Observe as tags directory, que devem estar descomentadas, indicarão a localização das nossas páginas

![Captura de tela de 2024-05-15 20-03-14](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/b6a60f03-5e2e-4c46-98a5-6f9a438f4dee)

Até aqui vão nossas configurações, algumas já vem por padrão e não precisa mexer
![Captura de tela de 2024-05-15 20-04-36](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/52ec5d4e-1e13-43e2-9b87-bffa5ffad4b7)

Podemos fechar, e vamos dar um restart e ver o status
Comando: #sudo /etc/init.d/apache2 restart 
Comando: #sudo /etc/init.d/apache2 status

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/79d96b5c-d778-4619-b828-24f1c896b396)

Termina aqui as configurações 

###  ProFTP 

#### Introdução
O FTP(File Transfer Protocol) é um servidor de compartilhamento de arquivos em formato web, permite acesso remoto 

#### Instalação

No linux usaremos o ProFTPd, é bastante popular e de fácil instalação e configuração, compatíveis com muitos sistemas operacionais. 

terminal: # apt install proftpd
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/701ba0bb-478a-4d49-ae40-190ba0c4986e)

No fim, a instalação termina dessa forma 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/bb63a9fa-fe18-42bc-b3f0-db40d0407805)

O FTP utiliza o sistema cliente e servidor, baseado no acesso de usuário, por conta disso ele configura grupos de acesso, isso que é mostrado no final da instalação.

#### Configuração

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
Comando: #nano /etc/passwd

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

##### Servidor Bind9 
BIND (Berkeley Internet Name Domain) é uma implementação dos protocolos DNS que fornece abertamente componentes do Domain Name System. 

#### Instalação 
#sudo apt-get install bind9 bind9-utils 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/da804b14-f5f6-4e07-8072-1a1164746cbe)

terminando dessa forma 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/6ff71977-aef7-420e-9085-de07aa5e7f7d)

#### Configuração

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

type (o tipo de servidor);

file "/etc/bind/<arquivo de configuração>";

};

zone "<endereço de rede reverso>.in-addr.arpa" {

type (o tipo de servidor);

file "/etc/bind/<endereço de rede reverso>.in-addr.arpa";

};

Salvamos e fechamos. 

O próximo arquivo é o named.conf.options, localizado em /etc/bind/
comando: # sudo nano /etc/bind/named.conf.options   

Iremos alterar aqui 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/edaa861f-e582-40ac-bab9-f0c603678e06)

Adicionaremos um DNS real, dessa forma: 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/315cd8ce-d2c2-4dde-b920-9a67035488de)

Caso nosso servidor tipo master recebe um endereço diferente do que ele conhece, ele virá checar esse DNS para então redirecionar ao site. 

Salvamos e saímos.

O próximo arquivo será criado por nós.
Vamos fazer uma cópia do arquivo db.local que está na pasta bind. Para facilitar, vamos dar um dc /etc/bind/ 

Agora dentro da pasta podemos executar o comando conforme o modelo: 
#sudo cp db.local db.[seunome]
 
Dessa forma
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/321d6078-1af0-41ef-af1d-2bc664db16d5)

Abriremos esse arquivo db.[seunome]

Faremos algumas alterações aqui
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/36dceead-0012-41fb-a831-2fbe76f22945)

Dessa forma 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/d27272c6-d0a5-4ee2-a40b-b5d008bd727c)

Trocamos localhost pelo nome usado nas zonas,
Trocamos ip padrão pelo ip da máquina. 

Podemos salvar e fechar. 

O próximo arquivo é o reverso deste 

faremos também uma cópia do arquivo db.0
#sudo cp do.0 db.2.168.192.in-addr.arpa  
  
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/ff10d7ea-4a9e-46ad-b327-a521c8d6d04a)

agora: #sudo nano db.2.168.192.in-addr.arpa 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/5af89e4c-e751-43fc-befa-d08bbbdf5890)

Dexamos dessa forma 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/64f2582f-a3ad-43a7-8c71-2f50cb8d2bff)

Semelhante ao arquivo anterior. 

Um detalhe 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/8db9e52a-1f22-4f3a-9326-0d8513005411) 
aqui colocamos o último octeto do endereço ip da máquina, que no meu caso é 161
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/1b63a873-239b-4644-b17c-c8cb116be465)

Salvamos e fechamos 

Vamos dar um restart no serviço e verificar o status 
#sudo /etc/init.d/named restart
#sudo /etc/init.d/named status 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/9b74376c-d065-41d5-904f-084fe57ce937)
Deve aparecer dessa forma, não apresenta nenhuma mensagem de erro.

Se tudo estiver ok, prossiga, caso contrário, verifique os arquivo e refaça. 

Deveremos agora configurar os arquivos resolv.conf e hosts, vamos dar voltar para a pasta etc

Comando: #cd..
Comando: #sudo nano resolv.conf
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/1be72637-15f5-4525-82c0-2f6d9d46c796)

Vamos indicar nossa máquina como o endereço de DNS

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/8589f070-5d01-4b10-8e4b-4425182e5c4e)

Salvamos e fechamos, próximo 

Comando: #sudo nano hosts
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/0650177b-a5a6-4b28-b54a-4f211990a308)

Adicionaremos mais uma linha, observe a terceira linha 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/724d8f5f-cb65-4370-9af7-647cde56a5cd)
Damos o endereço da nossa máquina e nosso domínio 

Salvamos e fechamos. 

Damos o restart e vemos o status novamente.

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/bd387d37-75ad-4744-ab6c-e56afa745650)

Tudo funciona corretamente.  

### DHCP 
#### Introdução 

O DHCP trabalha distribuindo ip's para os dispositivos conectados na rede.  
Usaremos o serviço dhcpd-server (dynamic host control protocol daemon)

#### Instalação
##### Preparação

Começamos configurando um IP fixo na máquina do servidor
 
No Virtual Box podemos adicionar uma segunda placa de rede e configurar esta para esse serviço 

Desligamos nossa máquina virtual e mexemos nas configurações
Vamos em rede
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/86c9413e-bae1-4b35-81ca-600d425ac7ef)

Habilitaremos uma nova placa de rede e colocaremos ela em modo NAT
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/c3b1e654-3c0f-49bd-b8d6-d26a2647c610)

Podemos religar a máquina.

A placa de rede não estará ativa ainda, precisaremos buscar o nome e liga-la. Para buscar, vamos usar o comando lshw que vai listar o hardware e depois vamos mandar a saída para um arquivo de texto. 
usamos o comando: #lshw > saida.txt
Depois abrimos esse arquivo com o nano. 
comando: #nano saida.txt
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/2f428962-afc3-484d-b613-e0eee21b68cf)

Dentro arquivo faremos uma busca por ethernet e buscaremos até encontrar a placa disabled 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/b21a86c5-b521-4459-922a-e31f5df36f09)

Ela tem o logical nome enp0s8

Vamos voltar ao terminal e dar um up 
comando: #sudo ifconfig enp0s8 up

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/9695bc89-b120-4cdc-b3e4-7e1e503aeca6)
Podemos ver que a placa está ativa agora.

Isso é importante pois o servidor precisa de uma placa para receber internet e outra, de ip fixo, para distribuir DHCP. 

Vamos atribuir um ip para a placa. 
comando: #sudo ifconfig enp0s8 10.0.0.2 netmask 255.255.255.0
Nesse comando escolhemos a placa, atribuímos o ip, geralmente terminado em 2, e a máscara. 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/ace6277b-8234-4469-8278-165ce30da22f)

editaremos também o arquivo do netplan 
comando: #sudo nano /etc/netplan/50-cloud-init.yaml
temos que informar a placa, o serviço dhcp e o endereço 

Deixaremos dessa forma 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/59faef3a-6a43-41ac-8451-1e71a9eaef1c)

Por fim salvamos e damos apply no netplan
comando: #sudo netplan apply

Com o ip fixo, agora podemos configurar o serviço DHCP 

#### Instalação

Comando: #sudo apt-get install isc-dhcp-server 

Alteraremos o arquivo isc-dhcp-server, na pasta /etc/default/isc-dhcp-server
Comando: #sudo nano /etc/default/isc-dhcp-server 

O arquivo estará dessa forma
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/1e831093-7b15-4824-b897-e118b2537282)

Deveremos descomentar a linha DHCPD_CONF=/etc/dhcp/dhcpd.conf, e indicar qual a interface de rede que distribuirá o DHCP 

Dessa forma 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/0855fa1f-3e4c-4e68-bcaa-a801a009a50c)

#### Configuração
Vamos editar o arquivo dhcpd.conf 
comando: #sudo nano /etc/dhcp/dhcp.conf 

Devemos editar a linha option domain-name, colocamos nosso nome, em option domain-name-servers colocamos o dns server, default-lease-time e max-lease-time marcam o tempo que leva até trocar os ip's da rede, devemos deixar a linha ddns-update-style none e descomentar a authoritative, ficando dessa forma

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/4b6e575c-c44b-4567-889d-1fdc8e3f7daa)

Faremos mais configurações, devemos descer até essa parte e descomentar 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/4e900dcc-e689-4d5b-b01a-a419540db42a)

Devemos configurar essas linhas
subnet - endereço de rede, netmask - máscara de rede
range - faixa de ip's gerado
option domain-name-servers - servidores de dns
option domain-name - nome de domínio do servidor
routers - qual será o roteador, nesse caso, nosso próprio servidor
broadcast - para fazer a comunicação entre as máquinas da rede, geralmente escolhido o ip 255
default-lease-time e max-lease-time - configuram o tempo de duração dos ip's

Salvamos e restartamos o serviço 
comando: #sudo /etc/init.d/isc-dhcp-server restart

E depois daremos veremos o status 
comando: #sudo /etc/init.d/isc-dhcp-server status

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/3bbaab37-9a8c-4721-b8af-ed3044dfc19f)

Tudo parece bem.

Podemos testar o serviço vendo o log do sistema, vamos fazer uma busca filtrada 
comando: #tail -f -n 10 /var/log/syslog | grep dhcp

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/714d974f-6e39-4397-9c55-81a82569c835)

Vemos que o serviço está ativo.

### Samba
#### Introdução
 O Samba é um serviço de compartilhamento de arquivos, seu nome foi criado a partir de SMB, criado no início dos anos 90 por Andrew Tridgell. 
 Trabalha com os protocolos SMB (Server Message Block), NFS (Network File System) e NetBIOS (Network Basic Input/Output System).
 Com ele é possível compartilhar arquivos, impressoras e controlar o acesso a recursos de rede com igual ou maior eficiência que servidores baseados em sistemas operacionais da Microsoft no Linux.

#### Instalação 
Comando: #sudo apt-get install samba samba-common

#### Configuração
Vamos editar o arquivo smb.conf, localizado em /etc/samba/smb.conf
Mas antes de mexer neste arquivo, faremos uma cópia de segurança
Comando: #nano /etc/samba/smb.conf.backup

Com a cópia feita agora podemos editar o arquivo
Comando: #nano /etc/samba/smb.conf 

Neste arquivo deveremos configurar as tags global, public. homes, printers e uma tag especial que nomearemos de usuarios. 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/a8bcd1b4-9c21-46e6-a92f-0357d25e2afd)

Aqui na tag global, editaremos workgroup e server string para 
workgroup = ifma_gabriel  
server string = %h Servidor de redes II

Dessa forma 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/aae64e31-0bca-47b7-9716-e3ef2080b40f)

Agora adicionaremos as linhas: 
netbios name = ifma_gabriel
security = user

Dessa forma 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/ec8d06f0-0f4e-4396-bfe9-d0a29e408d07)

Descemos até encontrar essa parte do arquivo
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/265a323a-f31a-411c-9861-01b7c9cebd5f)

E apagamos tudo daí para baixo 

Dessa forma 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/c828d9e8-d49e-4719-9d0a-8e0f048c24f9)

Agora irei adicionar as tags dessa forma:

[printers]
comment = Compartilhando as Impressoras
browseable = no
path = /var/tmp
printable = yes
guest ok = yes
read only = yes
create mask = 0700

[homes]
Comment = Diretorio dos usuarios. 
path = /home/%U  (caminho da pasta do usuário)
valid users = %U (o %U é uma variável, indica o usuário) 
hosts allow = 192.168.2.161 (adiciono meu ip)
read only = Yes (apenas leitura)
create mask = 0700 (autoriza somente a leitura)
directory mask = 0700
browseable = No (diretório não visível, o acesso é somente do usuário)

[public] (pasta )
path = /home/samba/ (caminho das pastas compartilhadas)
guest ok = yes 
browseable = yes (visto pelo navegador)
writeable = yes (usuário pode realizar escrita)
printable = no (impede a visualização via terminal)
create mask = 0777 (libera as permissões da pasta, leitura, escrita, execução)
force create mode = 0777 (repete a mask)

[usuarios] (pasta exclusiva)
Comment = Diretorio dos alunos
path = /var/samba/usuarios
valid users = usuario1, usuario2
create mask = 0777
force create mode = 0777
guest ok = yes

Ficando dessa forma 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/4cd3d5ed-66e1-4784-88af-33d1d970aebd)


Devemos criar os diretórios /home/samba/ e /var/samba/usuarios 
comando: #sudo mkdir /home/samba/
comando: #sudo mkdir /var/samba/
comando #sudo mkdir /var/samba/usuarios

Agora vamos restartar e ver o status 

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/57027d32-8be3-48b4-b0cb-461f275b4f63)

Não apresenta nenhum erro. 
O serviço já funciona. 

### Squid 
#### Introdução 
É um servidor proxy web 

#### Instalação 
comando: #sudo apt install squid 

#### Configuração
Buscar o arquivo squid.conf 

O arquivo se localiza em /etc/squid/ mas antes de edita-lo vamos fazer uma cópia, 
Comando: #sudo cp /etc/squid/squid.conf /etc/squid/squid.conf.backup

Agora podemos abrir o arquivo
comando: #sudo nano /etc/squid/squid.conf

Devemos limpar todo esse arquivo 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/047570af-b2ec-4e5c-ac9d-69fe226345c0)

Vamos voltar ao terminal, para facilitar o processo, vamos entrar dentro da pasta.
Comando: #cd /etc/squid/

E vamos entrar no modo root 
Comando: #sudo su

Agora lá dentro e sendo root vamos sobrescrever o arquivo
Comando: #echo limpo > squid.conf

Vamos abrir 
Comando: #nano squid.conf

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/d81782d0-02dc-4599-84bc-f254bb22b8a6)

Arquivo limpo, vamos inserir as configurações. 

http_port 3128  (vamos liberar a porta sem especificar o modo)
error_directory /usr/share/squid/errors/Portuguese (Aqui são páginas de erros, que informaremos caso um acesso seja negado)
cache_mem 1024 MB (Define o tamanho de memória do servidor)
cache_dir ufs /var/spool/squid 10000 16 256 (diretório dos arquivos de cache)
maximum_object_size_in_memory 64 KB (número máximo do tamanho de um arquivo na memória)
maximum_object_size 512 MB (número máximo do tamanho de um arquivo)
cache_swap_low 70 (indica em quantos porcentos do acesso a cache é ativada, porcentagem mínima)
cache_swap_high 95 (indica em quantos porcentos do acesso a cache é ativada, porcentagem máxima)

access_log daemon:/var/log/squid/access.log squid (log de acesso)
cache_log /var/log/squid/cache.log (log de cache)

acl localnet src 192.168.2.0/24 (adicionamos a rede local)

Aqui são as regras da rede
acl Safe_ports port 80 # http (liberamos a porta 80 para http)
acl Safe_ports port 21 # ftp  (liberamos a porta 80 para ftp)
acl Safe_ports port 443 # https (liberamos a porta 80 para https)

acl CONNECT method CONNECT (criamos uma regra Connect no método de conexão)

http_access deny !Safe_ports (ativamos as regras, negamos o acesso de todas as portas exceto as que já definimos anteriormente)

acl sitesproibidos url_regex -i "/etc/squid/sitesproibidos" (aqui criamos uma regra de sitesproibidos, adicionaremos uma lista de conteúdos que não serão permitidos indicados no caminho do arquivo)

http_access deny localnet sitesproibidos (negamos o acesso para tudo que foi encontrado em sitesproibidos)

http_access allow localnet (liberamos tudo o que sobra da rede local)
http_access allow all (liberemos tudo que saia das nossas regras de excessão)

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/54f12f52-913e-41e3-80ff-819e59db2396)

Ficando dessa forma. 

Agora vamos criar os arquivos indicados. 

Precisamos verificar o diretório do cache ufs, verifique se existe o diretório 
Comando: #cd /var/spool/squid

Se retornar erro por diretório inexistente, você terá que criar
Comando: #mkdir -p /var/spool/squid

Vamos configurar as permissões
Comando: #chown www-data:www-data /var/spool/squid

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/7505cbc2-d377-4fc1-960e-9ee1b1cab99b)
Podemos ver que foi aplicado as permissões na pasta squid

Agora vamos criar o arquivo de sites proibidos 
Comando: #nano /etc/squid/sitesproibidos

Vamos bloquear alguns conteúdos, por exemplo sites de dowload pirata, conteúdo adulto, redes sociais etc. 

Colocamos as palavras: 
torrent
sex
instagram 
facebook
tiktok   

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/1286a61e-7cde-41e2-b4b8-7b21aab96ccb)

Podemos salvar e o arquivo será criado. 

Vamos fazer a checagem agora 
Comando: #squid -k check

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/b5608138-7059-4266-84d7-4ed913beea2d)
Ele apresentou um erro de escrita (cahce_mem), devemos abrir o arquivo, corrigir e testar novamente

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/1565f758-baa8-4889-a8a6-ffd3cea310a6)
Tudo ok. 

Vamos agora redirecionar o acesso da porta da rede para a porta 3128 do squid

Comando: #echo 1 > /proc/sys/net/ipv4/ip_forward 

Isso vai nos permitir mudar as rotas 
Agora:
Comando: #iptables -t nat -A POSTROUTING -o enp0s3 -s 192.168.2.0/24 -j MASQUERADE
Aqui recebemos o acesso 

Comando: #iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3128
Aqui redirecionamos o acesso 

Podemos testar vendo o netstat
Comando: #netstat atunp | grep 3128

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/82b091e1-bf13-4254-8334-65831e64b467)
Vemos que a porta está ok. 

Vamos criar os diretórios de cache,

Vamos começar liberando o acesso da pasta 
Comando: #cd /var/spool
Comando: #chmod 777 -R squid

Agora tempos que fechar o squid
Comando: #/etc/init.d/squid stop
Espere um finalizar 

Agora dê um shutdown
Comando: #squid -k shutdown 

Depois damos o comando de criação da cache 
Comando: #squid -z

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/b26709be-669f-4743-bedf-1691f129d223)
Ele criou os 16 diretórios 

Agora vamos reiniciar o serviço 
Comando: # /etc/init.d/squid restart 
Comando: # /etc/init.d/squid status

![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/ac4e3803-2e76-4235-9614-57444905a0ce)

Finalizamos aqui o squid.

### Conclusão 

Finalizado o servidor ubunto, foi instalado o apache, configurado os serviços para servidor FTP com o ProFTP,  serviço de compartilhamento de arquivo SAMBA, serviço de distribuição de ip, DHCP, resolvedor de nomes DNS com o Bind9, e proxy Squid. Foram construídos os serviços necessários para um servidor funcional, com regras de acesso e restrições. 
O servidor aqui construído é apenas um modelo, cada servidor feito deve ser configurado de acordo com as necessidades, isso inclui o acesso e as restrições, elementos que podem ser aprofundados em servidores com objetivos mais específicos. 

