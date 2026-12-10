# O que é este projeto?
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
'nmap -sV -p 21,22,80,445,139 192.168.56.101'

o que resulta em
```

