# Laboratório de Cibersegurança — Kali Linux, Medusa e Metasploitable 2

## 1. Sobre o projeto

Este projeto apresenta um laboratório prático de cibersegurança utilizando Kali Linux e Metasploitable 2 em um ambiente virtual isolado.

O objetivo foi estudar técnicas de reconhecimento de serviços, testes controlados de autenticação com Medusa e enumeração de informações através do protocolo SMB.

## 2. Ambiente utilizado

| Componente | Informação |
|---|---|
| Sistema de testes | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Ferramenta de força bruta | Medusa |
| Reconhecimento | Nmap |
| Enumeração SMB | enum4linux |
| Cliente SMB | smbclient |
| Rede | lab-int |
| IP do Kali | 192.168.56.102 |
| IP do alvo | 192.168.56.101 |

Todos os testes foram realizados em máquinas virtuais próprias, dentro de um laboratório isolado.

## 3. Reconhecimento da máquina-alvo

Foi utilizado o Nmap para identificar serviços e versões disponíveis:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

**Parâmetros:**
- `-sV`: identifica versões dos serviços.
- `-p`: especifica as portas que serão verificadas.
- `192.168.56.101`: endereço IP da máquina-alvo.

### Resultados encontrados

| Porta | Serviço | Versão identificada |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 80 | HTTP | Apache 2.2.8 |
| 139 | SMB | Samba 3.X - 4.X |
| 445 | SMB | Samba 3.X - 4.X |

## 4. Teste de autenticação FTP com Medusa

Foi criada uma pequena lista de senhas para realizar um teste controlado:

```bash
printf '%s\n' 'senha-incorreta' '123456' 'msfadmin' > senhas_teste.txt
```

Em seguida, foi executado o Medusa:

```bash
medusa -h 192.168.56.101 -u msfadmin -P senhas_teste.txt -M ftp -t 1 -f
```

**Parâmetros:**
- `-h`: endereço do servidor-alvo.
- `-u`: usuário utilizado no teste.
- `-P`: arquivo contendo a lista de senhas.
- `-M ftp`: seleciona o módulo FTP.
- `-t 1`: utiliza uma tarefa por vez.
- `-f`: interrompe a tentativa após encontrar uma credencial válida para o host.

**Resultado:** foi identificada uma combinação válida de usuário e senha:

- Usuário: `msfadmin`
- Senha: `msfadmin`

O teste demonstrou o risco do uso de credenciais padrão ou previsíveis.

## 5. Enumeração SMB com acesso anônimo

Foi utilizado o smbclient para verificar os compartilhamentos disponíveis:

```bash
smbclient -L //192.168.56.101 -N
```

**Parâmetros:**
- `-L`: lista os compartilhamentos disponíveis.
- `//192.168.56.101`: endereço do servidor SMB.
- `-N`: tenta estabelecer a sessão sem solicitar senha.

**Resultado:** o servidor aceitou uma sessão anônima e revelou os seguintes compartilhamentos:

- print$
- tmp
- opt
- IPC$
- ADMIN$

A listagem foi realizada com sucesso. Não foi verificado o acesso de leitura ou escrita a todos os compartilhamentos.

## 6. Enumeração de usuários SMB

Foi utilizada a ferramenta enum4linux:

```bash
enum4linux -U 192.168.56.101
```

**Parâmetros:**
- `-U`: solicita a enumeração de usuários.
- `192.168.56.101`: endereço da máquina-alvo.

**Resultado:** o servidor permitiu sessões anônimas e foram enumeradas 34 contas, incluindo:

`root`, `msfadmin`, `user`, `www-data`, `postgres`, `mysql`, `ftp`, `tomcat55`, entre outras.

A enumeração demonstra que informações sobre contas podem ser expostas sem autenticação. A descoberta de um nome de usuário não significa, por si só, que a conta permita login interativo.

## 7. Evidências

Os registros visuais dos testes estão organizados na pasta `screenshots/`.

- `nmap.png`: reconhecimento de portas e serviços.
- `ftp-medusa.png`: teste de autenticação FTP.
- `smb-anonymous.png`: listagem de compartilhamentos SMB.
![Enumeração SMB - Parte 1](enum4linux.1.png)
![Enumeração SMB - Parte 2](enum4linux.2.png)

## 8. Limitações do laboratório

Este projeto foi adaptado ao ambiente e ao tempo disponível.

Foram realizados testes de autenticação FTP com Medusa, identificação de compartilhamentos SMB e enumeração de usuários.

Não foram realizados testes de password spraying SMB nem a instalação e exploração do DVWA. Esses cenários não são apresentados como atividades concluídas.

## 9. Recomendações de segurança

Com base nos resultados observados, algumas medidas preventivas são:

- Remover ou alterar credenciais padrão.
- Utilizar senhas fortes e exclusivas.
- Desabilitar sessões anônimas quando não forem necessárias.
- Restringir o acesso SMB a redes confiáveis.
- Desabilitar versões antigas e inseguras do SMB, como SMB1.
- Manter serviços e sistemas atualizados.
- Substituir FTP sem criptografia por SFTP ou FTPS.
- Monitorar tentativas repetidas de autenticação.
- Aplicar políticas de bloqueio e limitação de tentativas de login.

## 10. Conclusão

A atividade permitiu praticar reconhecimento de serviços, testes controlados de autenticação e enumeração SMB em um ambiente vulnerável.

Também demonstrou como configurações inseguras, credenciais padrão e exposição de informações podem aumentar a superfície de ataque de um sistema.

O laboratório reforçou a importância de configurações seguras, atualização de serviços e controle de acesso.

---

**Aviso:** este laboratório possui finalidade educacional. Todas as atividades foram realizadas em máquinas virtuais próprias e em ambiente isolado.
