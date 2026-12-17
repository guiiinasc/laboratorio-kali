# Laboratório de Password Spraying em SMB com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da DIO sobre ataques de força bruta com Kali
Linux e Medusa. O laboratório reproduz um ataque de password spraying contra o serviço
SMB de uma máquina Metasploitable 2, passando pela enumeração de usuários, criação das
wordlists, execução do ataque e validação do acesso obtido, com as respectivas medidas de
mitigação.

Todo o ambiente foi montado de forma isolada, apenas para fins de estudo. Aplicar estas
técnicas contra sistemas de terceiros sem autorização é ilegal.

## Objetivo

Demonstrar de forma documentada e reprodutível como identificar um alvo em rede isolada,
enumerar usuários válidos de um serviço SMB, montar wordlists direcionadas, executar um
password spraying com o Medusa e validar o acesso conquistado, discutindo ao final como
cada etapa poderia ter sido evitada.

## Ambiente

- Virtualizador: Oracle VirtualBox
- Máquina atacante: Kali Linux
- Máquina-alvo: Metasploitable 2 (192.168.56.112)
- Rede: interna / host-only (192.168.56.0/24), sem acesso à internet
- Serviço-alvo: SMB (Samba 3.0.20-Debian)
- Ferramentas: ip, ping, enum4linux, medusa, smbclient

A rede host-only garante que o tráfego do ataque não saia do computador host, evitando
qualquer impacto em sistemas reais. É a configuração recomendada para esse tipo de
laboratório.

## Passo a passo

### 1. Descoberta do IP do alvo

No Metasploitable 2, o comando `ip a` mostra o endereço da interface eth0:
192.168.56.112/24.

![IP do Metasploitable](images/ipMeta.jpg)

### 2. Teste de conectividade

A partir do Kali, confirmei que o alvo estava acessível (3 pacotes recebidos, 0% de
perda):

```bash
ping -c 3 192.168.56.112
```

![Ping para o alvo](images/pingIp.jpg)

### 3. Reconhecimento com nmap

Antes de escolher um serviço para atacar, rodei um nmap para mapear as portas abertas e as
versões dos serviços do alvo:

```bash
sudo nmap -sV -O 192.168.56.112
```

O scan revelou um alvo bastante exposto, com diversos serviços legados abertos (FTP, SSH,
Telnet, SMTP, HTTP, MySQL, PostgreSQL, VNC, entre outros). Para este laboratório interessam
as portas 139 e 445 (netbios-ssn / Samba smbd 3.X-4.X, workgroup WORKGROUP), que expõem o
serviço SMB atacado nas etapas seguintes. O nmap também identificou o sistema como Linux
2.6.x.

![Scan de portas com nmap](images/nmapScan.png)

### 4. Enumeração de usuários e criação das wordlists

Usei o enum4linux para enumerar usuários e grupos expostos pelo SMB. Em seguida criei
duas wordlists, uma de usuários e outra de senhas comuns:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e 'password\n123456\nWelcome123\nmsfadmin' > senhas_spray.txt
```

![Enumeração e criação das wordlists](images/criandoWordLists.jpg)

As wordlists estão na pasta [wordlists/](wordlists/).

### 5. Password spraying com o Medusa

O ataque testa poucas senhas comuns contra vários usuários, que é a ideia do password
spraying. Como não concentra as tentativas em um único usuário, evita acionar bloqueios de
conta:

```bash
medusa -h 192.168.56.112 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

Significado das principais flags:

- `-h`: host alvo
- `-U`: arquivo com a lista de usuários
- `-P`: arquivo com a lista de senhas
- `-M smbnt`: módulo do serviço (SMB NT)
- `-t 2`: logins simultâneos por host
- `-T 50`: hosts testados em paralelo

A credencial foi encontrada:

```
ACCOUNT FOUND: [smbnt] Host: 192.168.56.112 User: msfadmin
Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

![Conta encontrada pelo Medusa](images/contaEncontrada.jpg)

### 6. Validação do acesso

Com a credencial descoberta (msfadmin:msfadmin), listei os compartilhamentos SMB para
confirmar que o acesso era real:

```bash
smbclient -L 192.168.56.112 -U msfadmin
```

![Acesso aos compartilhamentos SMB](images/acessoaConta.jpg)

Compartilhamentos expostos: print$, tmp, opt, IPC$, ADMIN$ e msfadmin.

## Medidas de mitigação

- Política de senhas fortes, com tamanho mínimo, complexidade e bloqueio de senhas comuns.
- Troca de todas as credenciais padrão, para remover alvos triviais como msfadmin:msfadmin.
- Bloqueio de conta após um número de tentativas, tornando o spraying lento e detectável.
- Autenticação multifator, que barra o acesso mesmo com a senha correta.
- Desativação do SMBv1 e de serviços legados, reduzindo a superfície de ataque.
- Monitoramento de autenticações falhas em massa, para detectar o ataque em andamento.
- Segmentação de rede e menor privilégio, limitando o alcance de uma conta comprometida.

A discussão completa está em [conclusao.md](conclusao.md).

## Estrutura do repositório

```
laboratorio-kali/
├── README.md              # este arquivo
├── conclusao.md           # conclusão, reflexão e mitigações
├── comandos/
│   └── comandos.md        # comandos utilizados, comentados
├── wordlists/
│   ├── smb_users.txt      # lista de usuários do spray
│   └── senhas_spray.txt   # lista de senhas comuns
└── images/                # capturas de tela das evidências
    ├── ipMeta.jpg
    ├── pingIp.jpg
    ├── nmapScan.png
    ├── criandoWordLists.jpg
    ├── contaEncontrada.jpg
    └── acessoaConta.jpg
```

## Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- [DVWA](http://www.dvwa.co.uk/)
- [Nmap](https://nmap.org/book/)
