# Dia 04 — Usuários, Grupos e Permissões no Linux

## Objetivo
Aprender a administrar usuários, grupos e permissões de acesso no Ubuntu Server, aplicando conceitos fundamentais de segurança e administração de servidores Linux.

## 1. Identificação de usuários e grupos

Comandos utilizados:

```bash
id
cat /etc/passwd
cat /etc/group
groups
```

**Aprendizados:**
- Identificação do usuário atual.
- Diferença entre UID e GID.
- Consulta de usuários cadastrados no sistema.
- Identificação dos grupos aos quais um usuário pertence.

## 2. Verificação de permissões

Comandos utilizados:

```bash
ls -l
stat
ls -ln
```

**Aprendizados:**
- Identificação das permissões de arquivos.
- Consulta de proprietário e grupo.
- Verificação de tamanho e datas de modificação.
- Identificação numérica de UID e GID.

## 3. Alteração de permissões com chmod

Comandos utilizados:

```bash
chmod 600 servidor.txt
chmod 644 servidor.txt
```

**Aprendizados:**

- `600`: somente o proprietário pode ler e escrever.
- `644`: proprietário pode ler e escrever; grupo e outros podem apenas ler.

## 4. Umask

Comando utilizado:

```bash
umask
```

Resultado observado:

```text
0002
```

Foi criado um arquivo de teste para verificar as permissões padrão:

```bash
touch teste-umask.txt
ls -l teste-umask.txt
```

Permissão observada:

```text
-rw-rw-r--
```

**Aprendizado:** a umask define quais permissões são retiradas das permissões-base de novos arquivos e diretórios.

## 5. Criação e gerenciamento de grupos

Comandos utilizados:

```bash
sudo groupadd suporte
getent group suporte
sudo usermod -aG suporte nataniel
groups nataniel
```

**Aprendizados:**
- Criar grupos no Linux.
- Adicionar usuários a grupos.
- Consultar membros de um grupo.
- Entender a importância do parâmetro `-a` no comando `usermod -aG`.

## 6. Gerenciamento de permissões em diretórios

Comandos utilizados:

```bash
mkdir /home/nataniel/projetos/suporte
sudo chgrp suporte /home/nataniel/projetos/suporte
chmod 770 /home/nataniel/projetos/suporte
```

**Aprendizados:**
- Alterar o grupo proprietário de um diretório.
- Configurar permissões de acesso.
- Restringir o acesso de usuários externos ao grupo.

## 7. SGID e herança de grupo

Comando utilizado:

```bash
sudo chmod g+s /home/nataniel/projetos/suporte
```

Foi criado um arquivo para testar a herança:

```bash
touch /home/nataniel/projetos/suporte/relatorio.txt
ls -l /home/nataniel/projetos/suporte/relatorio.txt
```

**Aprendizado:** o SGID em diretórios permite que novos arquivos e subdiretórios herdem o grupo proprietário do diretório.

## Conclusão

Neste quarto dia do laboratório, pratiquei conceitos essenciais de administração Linux, incluindo usuários, grupos, permissões, propriedade de arquivos, umask e SGID.

Esses conhecimentos são fundamentais para o gerenciamento de acessos, organização de equipes e segurança em ambientes de servidores Linux.

**Projeto:** Linux Server Lab  
**Ambiente:** Ubuntu Server em máquina virtual  
**Etapa:** Fundamentos Linux — Dia 04
