Welcome to the Server-Linux wiki!
### Servidor FTP 


O FTP(File Transfer Protocol) é um servidor de compartilhamento de arquivos em formato web, permite acesso remoto 

No linux usaremos o ProFTPd, é bastante popular e de fácil instalação e configuração, compatíveis com muitos sistemas operacionais. 

terminal: # apt install proftpd
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/701ba0bb-478a-4d49-ae40-190ba0c4986e)

No fim, a instalação termina dessa forma 
![image](https://github.com/Gabriel-SSantos/Server-Linux/assets/97918580/bb63a9fa-fe18-42bc-b3f0-db40d0407805)

Devemos fazer configurações para a segurança do servidor, configurando o acesso dos usuários para isso devemos abrir o arquivo de configuração e fazer algumas edições 

comando: # nano /etc/proftpd/proftpd.conf

Editamos as linhas server name, para o seu nome 

Fazemos essas edições para evitar que no acesso remoto seja acessado o diretório principal apenas a pasta especifica do usuário