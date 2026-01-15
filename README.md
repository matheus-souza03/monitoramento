# monitoramento
Repositório para documentar a criação de um servidor onde rodará Zabbix e Grafana, focado em aprender as ferramentas e monitorar os equipamentos que tenho em casa

# Instalação do Zabbix

A nossa instância Zabbix rodará no Debian 13 (trixie), que estará hospedado no VirtualBox.

Após subir a VM, deveremos instalar o Zabbix, rodando os comandos presentes no seguinte link: 

```
https://www.zabbix.com/download?zabbix=7.4&os_distribution=debian&os_version=13&components=server_frontend_agent_2&db=mysql&ws=apache
```

Assim, conseguirá acessar o front-end do zabbix pela seguinte url:

```
IP_DA_VM/zabbix
```
.

Após a instalação, vamos começar o nosso laboratório.

# Monitorando o primeiro Host

A princípio a VM onde o zabbix está rodando já está sendo monitorada automaticamente com os templates padrões do Zabbix.O primeiro host a ser monitorado por mim será meu nootebook.

## Instalar o agent 

## Criar o host

## Criar Item 

## Criar Trigger



