# Aula de brute force com medusa


## O que é este projeto?
Este projeto é um relatório da aula "Simulando um ataque de brute force de senhas com medusa e kali linux" do bootcamp Santander - Cibersegurança do zero a prática.
O objetivo foi simular um ataque de brute force em ambientes controlados como a VM Metasploitable 2.

## Ambiente 
A simulação foi feita em máquinas virtuais configuradas pelo Virtual Box da Oracle, uma contendo o Kali Linux que realizou os ataques e a outra foi o Metasploitable 2 que serviu de alvo para nossos ataques,
ambas com a configuração de rede (host-only) para isolar as VM's de minha rede pessoal.
ip das máquinas durante os testes:
- Kali: 192.168.56.102
- Meta: 192.168.56.101

## Testes Realizados

### Acesso via FTP

Primeiramente verificamos as portas abertas com o código:
`nmap -sV -p 21,22,80,445,139 192.168.56.101`

o que resulta em:<br>
![img-resultado-ftp](./images/resultado-ftp.png)
<br>
com a linha "21/tcp open ftp vsftpd 2.3.4" percebemos que a porta para o acesso ao ftp está aberta e podemos prosseguir com o ataque.
Para prosseguir executamos ```echo -e "user\nmsfadmin\nadmin\nroot" > users.txt```
depois ```echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt``` o que irá gerar os arquivos de lista de usuários e senhas comuns que serão utilizados para realizar o ataque de brute force com o medusa.
Para iniciar o ataque utilizamos o código: ```medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6```
então obtemos o resultado:

![img-resultado-medusa-ftp](./images/resultado-medusa-ftp.png)

Uma linha resulta em "SUCCESS" o que significa que o ataque deu certo e podemos acessar a máquina via acesso ftp com o usuário "msfadmin" e a senha "msfadmin" 

acessando a máquina via ftp:

![img-acesso-ftp](./images/acesso-ftp.png)

### Brute force em formulários web

Primeiramente acessamos a aplicação web que desejamos invadir pelo link: ```192.168.56.101/dvwa/login.php```.
Entrando no site tentamos executar um log-in, que resulta em falha pois não temos as credenciais corretas. Então abrimos as opções de desenvolvedor apertando a tecla F12 e na aba network apertamos em uma requisição, então vamos para a aba request como vemos no print a seguir:

![img-aba-request](./images/aba-request.png)

Os campos username, password, e login são os parâmetros que o servidor espera receber, portanto serão os alvos do nosso ataque de brute force.
Tendo essas informações iniciamos o ataque com o código: 
```
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

![img-resultado-medusa-web](./images/resultado-medusa-web.png)

Que nos retorna com credenciais válidas para acessar o sistema, usamos o username "admin" e a senha "password" para acessar o sistema.

![img-acesso-web](./images/acesso-web.png)

### Acesso via SMB através de password spraying

Para iniciar o ataque primeiramente iniciamos uma enumeração para descobrirmos usuários válidos na rede, para isso utilizamos o enum4linux com o código: ```enum4linux -a 192.168.56.101 | tee enum4_output.txt```

![img-enum4linux](./images/enum4linux.png)

O que nos retorna uma lista de usuários e os armazena no arquivo 'enum4_output.txt',tendo esses usuários válidos criaremos uma lista com o código: ```echo -e "user\nmsfadmin\nservice" > smb_users.txt```
os usuários dentro deste arquivo serão os alvos do password spraying.
Tendo a lista de usuários pronta criaremos a lista de senhas com o código: ```echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt```
Agora que temos tudo preparado partimos para o ataque com o código: ```medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50```

![img-resultado-medusa-smb](./images/resultado-medusa-smb.png)

Uma linha resultou em "SUCCESS" o que significa que conseguimos acesso com as credenciais usuário "msfadmin" e senha "msfadmin".
Agora podemos acessar o sistema com o código: ```smbclient -L //192.168.56.101 -U msfadmin``` e inserindo a senha obtida anteriormente.

![img-acesso-smb](./images/acesso-smb.png)

## Medidas preventivas

Primeiramente não deixar portas abertas a não ser que o serviço dependa disso, onde caso ele dependa adicionar camadas extras de proteção, como autenticação em dois fatores, limite de requisições por IP, senhas fortes para os usuários e configuração segura dos serviços e firewalls.