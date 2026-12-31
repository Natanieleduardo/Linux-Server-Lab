# Dia 01 — Identificação e diagnóstico inicial do Ubuntu Server 

## 🎯 Objetivo

Conhecer as configurações básicas de um servidor Ubuntu Linux executado em ambiente virtualizado pelo Oracle VirtualBox.

## 🛠️ Ambiente utilizado

- Sistema operacional: Ubuntu Server
- Virtualização: Oracle VirtualBox
- Hostname: linuxlab
- Usuário: nataniel

## 💻 Comandos executados

| Comando | Finalidade |
|---|---|
| `hostname` | Identificar o nome do servidor |
| `whoami` | Identificar o usuário conectado |
| `uname -a` | Consultar informações do kernel |
| `ip addr` | Consultar interfaces e endereços IP |
| `free -h` | Verificar memória RAM e Swap |
| `df -h` | Verificar armazenamento |

## 📊 Resultados encontrados

- Hostname: linuxlab
- Usuário: nataniel
- Kernel informado: 7.0.0-48-generic
- Endereço IPv4: Endereço IPv4: 192.168.1.x (IP privado da rede local)
- Memória RAM: aproximadamente 1,6 GB (valor informado no terminal)
- Swap: aproximadamente 2,0 GB (valor informado no terminal)
- Armazenamento total da partição principal: 5,9 GB
- Armazenamento utilizado: 2,5 GB
- Armazenamento disponível: 3,1 GB

## 📚 Conhecimentos adquiridos

Durante esta atividade, aprendi a identificar informações fundamentais de um servidor Linux, consultar interfaces de rede, verificar a memória RAM e analisar o espaço de armazenamento.

Também compreendi a importância do kernel na comunicação entre o hardware e o sistema operacional.

## 📝 Conclusão

Primeira atividade prática concluída no Linux Server Lab, utilizando Ubuntu Server em ambiente virtualizado.

A atividade proporcionou um primeiro contato com comandos de identificação e diagnóstico do sistema, fundamentais para a administração de servidores Linux.

**Próxima etapa:** aprofundar os conhecimentos em comandos essenciais do Linux.
