# Laboratório de Cibersegurança com Medusa-Kalilinux


## Enumeração, força bruta e mitigação — DIO

Este projeto demonstra, em um ambiente controlado, técnicas de enumeração e
ataques de autenticação com o Medusa. Também apresenta medidas de mitigação
relacionadas aos controles da ISO 27001 e da LGPD.

> [!WARNING]
> **Aviso ético e legal:** todo o conteúdo, os comandos e as evidências deste
> repositório foram utilizados exclusivamente em máquinas virtuais próprias,
> dentro de uma rede isolada. Os testes tiveram finalidade estritamente
> educacional e defensiva (*Blue Team*). Nunca execute esses procedimentos em
> redes ou sistemas sem autorização formal.

---

## 1. Arquitetura do ambiente

O laboratório foi configurado no Oracle VirtualBox com uma rede isolada
**Host-Only**, na faixa `192.168.56.0/24`. Essa configuração impede a exposição
das máquinas virtuais à rede externa.

| Máquina | Função | Interface e IP | Observações |
| --- | --- | --- | --- |
| Kali Linux (`kalinu`) | Máquina atacante | `eth1` — `192.168.56.102/24` | Nmap, enum4linux, Medusa e smbclient |
| Metasploitable 2 (`ms04`) | Máquina alvo vulnerável | `eth0` — `192.168.56.103/24` | Serviços legados e aplicação DVWA |

### Recursos utilizados

- [Oracle VirtualBox](https://www.virtualbox.org/)
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/)
- [Máquinas virtuais Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines)

### Estrutura do repositório

- [`images/`](images/) — evidências visuais das etapas realizadas;
- [`notes/`](notes/) — saídas de comandos e anotações técnicas;
- [`wordlists/`](wordlists/) — listas reduzidas de usuários e senhas usadas nos testes;
- [`README.md`](README.md) — documentação principal do projeto.

### Arquivos técnicos disponíveis

#### Registros e saídas de comandos

- [Saída da enumeração SMB](notes/enum4_output.txt) — resultado obtido pelo
  `enum4linux`;
- [Anotação da varredura](notes/Varredura.txt) — registro textual da etapa de
  varredura;
- [Relatório da varredura](notes/Varredura.pdf) — versão em PDF da documentação
  da varredura.

#### Wordlists utilizadas

| Arquivo | Conteúdo |
| --- | --- |
| [`users.txt.txt`](wordlists/users.txt.txt) | Usuários utilizados nos testes de formulário web |
| [`pass.txt.txt`](wordlists/pass.txt.txt) | Senhas utilizadas nos testes de autenticação web |
| [`smb_users.txt.txt`](wordlists/smb_users.txt.txt) | Usuários utilizados no teste SMB |
| [`senhas_spray.txt.txt`](wordlists/senhas_spray.txt.txt) | Senhas utilizadas no password spraying SMB |

### Evidências de configuração e conectividade

![Configuração das máquinas virtuais e adaptador Host-Only](images/01-virtualbox-ambiente.png.png)

![Endereço IP do Metasploitable 2](images/02-ms2-ip.png.png)

![Endereço IP do Kali Linux](images/03-kali-ip.png.png)

![Teste de conectividade Host-Only](images/04-ping-host-only.png.png)

---

## 2. Enumeração inicial com Nmap

Primeiro, foram identificados os serviços ativos no endereço do alvo e suas
respectivas versões:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.103
```

| Porta/Protocolo | Estado | Serviço | Versão identificada |
| --- | --- | --- | --- |
| `21/tcp` | Aberta | FTP | vsftpd 2.3.4 |
| `22/tcp` | Aberta | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| `80/tcp` | Aberta | HTTP | Apache httpd 2.2.8 |
| `139/tcp` | Aberta | NetBIOS-SSN | Samba smbd 3.X–4.X |
| `445/tcp` | Aberta | NetBIOS-SSN | Samba smbd 3.X–4.X |

![Resultado do Nmap](images/05-nmap-servicos.png.png)

As anotações do processo estão disponíveis em:

- [Varredura em texto](notes/Varredura.txt);
- [Relatório da varredura](notes/Varredura.pdf).

---

## 3. Cenário 1: enumeração SMB e password spraying

### 3.1. Enumeração SMB

O `enum4linux` foi utilizado para coletar informações sobre usuários, grupos,
recursos compartilhados e configurações do Samba:

```bash
enum4linux -a 192.168.56.103 | tee enum4_output.txt
```

O resultado completo da enumeração foi salvo em
[notes/enum4_output.txt](notes/enum4_output.txt).

![Resultado da enumeração com enum4linux](images/10-enum4linux-smb.png.png)

### 3.2. Criação das wordlists

Foram criadas listas pequenas, contendo usuários e senhas comuns utilizados
apenas no ambiente de laboratório:

```bash
echo -e "user\nmsfadmin\nservice" > wordlists/smb_users.txt.txt
echo -e "password\n123456\nwelcome123\nmsfadmin" > wordlists/senhas_spray.txt.txt
```

Arquivos disponíveis:

- [Lista de usuários SMB](wordlists/smb_users.txt.txt);
- [Lista de senhas para password spraying](wordlists/senhas_spray.txt.txt).

![Wordlists utilizadas no teste](images/12-wordlists-smb.png.png)

### 3.3. Execução do Medusa

O módulo `smbnt` foi utilizado para testar cada combinação de usuário e senha:

```bash
medusa -h 192.168.56.103 \
  -U wordlists/smb_users.txt.txt \
  -P wordlists/senhas_spray.txt.txt \
  -M smbnt -t 2 -T 50
```

A combinação válida foi identificada pelo seguinte resultado:

```text
ACCOUNT FOUND: [smbnt] Host: 192.168.56.103
User: msfadmin Password: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]
```

Os parâmetros `-t 2` e `-T 50` limitaram a concorrência e ajudaram a evitar
instabilidade na máquina virtual alvo.

![Resultado de sucesso no Medusa](images/13-medusa-smb-sucesso.png.png)

### 3.4. Validação pós-autenticação

A autenticação foi validada com o `smbclient`:

```bash
smbclient -L //192.168.56.103 -U msfadmin
```

A ferramenta confirmou o acesso às seguintes partilhas:

- `print$`
- `tmp`
- `opt`
- `IPC$`
- `ADMIN$`
- `msfadmin`

Também foi identificada a versão **Samba 3.0.20-Debian**, que utiliza o
protocolo legado **SMB1**.

![Partilhas acessadas pelo smbclient](images/14-smbclient-shares.png.png)

---

## 4. Cenário 2: testes no formulário web do DVWA

### 4.1. Falsos positivos no Medusa

Durante o teste com o módulo `http`, o uso de `-m 'FAIL=Login failed'` junto a
barras invertidas na mesma linha gerou a seguinte advertência:

```text
WARNING: Invalid method: FAIL=Login failed.
```

Consequentemente, algumas combinações incorretas foram marcadas como
`SUCCESS`. Esse comportamento não representa uma autenticação válida e exige
validação manual do retorno da aplicação.

### 4.2. Problemas na formatação das wordlists

Ao utilizar `echo -e`, o texto `\admin` foi interpretado incorretamente como
controle `\x07`, resultando em uma entrada como `msfadmin[07]dmin`.

As entradas foram validadas com `cat -A` e criadas com a forma mais segura:

```bash
cat << 'EOF' > wordlists/users.txt.txt
admin
msfadmin
EOF
```

Os arquivos utilizados no teste web são:

- [Lista de usuários web](wordlists/users.txt.txt);
- [Lista de senhas web](wordlists/pass.txt.txt).

![Wordlists corrigidas](images/06-wordlists.png.png)

### 4.3. Erros de sessão e redirecionamento

Uma tentativa inicial apontava incorretamente para `/dvwa/lohin.php`, endereço
que produzia erro 404. Além disso, a aplicação exige uma sessão válida
(`PHPSESSID`) e possui diferentes níveis de segurança definidos pela variável
`security`.

Após corrigir a URL e validar manualmente o fluxo de autenticação, o acesso ao
DVWA foi confirmado em:

```text
/dvwa/index.php
```

![Tela de login do DVWA](images/08-dvwa-login.png.png)

![Acesso autenticado ao DVWA](images/09-dvwa-autenticado.png%20(2).png)

---

## 5. Mitigação e recomendações

### Proteção do protocolo SMB

- Desativar sessões nulas (*null sessions*);
- desativar o SMBv1;
- aplicar atualizações de segurança;
- restringir as portas `139/tcp` e `445/tcp` no firewall;
- limitar o acesso às partilhas pelo princípio do menor privilégio.

### Defesa contra força bruta e password spraying

- exigir senhas fortes e remover credenciais padrão;
- implementar autenticação multifator (MFA);
- aplicar bloqueio temporário ou limite de tentativas;
- monitorar falhas de autenticação em uma plataforma SIEM;
- configurar alertas para padrões distribuídos de senha ou usuários.

### Segurança de formulários web

- utilizar tokens anti-CSRF;
- configurar cookies com `HttpOnly`, `Secure` e `SameSite`;
- aplicar proteção de taxa de requisições;
- validar o estado da sessão em todas as páginas protegidas;
- considerar o uso de uma WAF para detectar padrões maliciosos.

### Governança e conformidade

No contexto da ISO 27001 e da LGPD, é recomendado:

- controlar o acesso com base no menor privilégio;
- manter registros de auditoria relevantes;
- restringir e proteger dados pessoais;
- definir procedimentos de resposta a incidentes;
- registrar atividades de teste e preservar evidências quando aplicável.
