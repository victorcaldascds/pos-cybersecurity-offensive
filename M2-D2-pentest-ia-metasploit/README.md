# Penetration Testing with Metasploit

Trabalho de laboratório da disciplina **Exploração de Sistemas e Privilege Escalation** (pós-graduação em Cybersecurity Offensive). O exercício integra o **Claude** ao **Metasploit Framework** via **MCP (Model Context Protocol)**: as instruções são dadas em linguagem natural e a IA as traduz em módulos e ações do Metasploit, com aprovação manual antes de cada ação ofensiva.

> ⚠️ **Ambiente isolado de laboratório.** Todos os testes foram feitos contra máquinas virtuais criadas para serem atacadas (Metasploitable 2 e um Controlador de Domínio de laboratório), em rede sem acesso externo. Nenhum alvo real foi envolvido. As credenciais mostradas são do laboratório.

Baseado no tutorial *AI-Powered Penetration Testing with Metasploit* (Hacking Articles).

---

## Ambiente

| Função | Descrição |
|---|---|
| Atacante | Kali Linux — `192.168.1.3`. Roda Metasploit, o RPC (`msfrpcd`), o servidor MetasploitMCP e o Claude Code. |
| Alvo Linux | Metasploitable 2 — `192.168.1.8`. |
| Alvo Windows | Controlador de Domínio — `192.168.1.25` (DC01 / `invoke.local`), Windows Server 2022. |
| Rede | Segmento isolado `192.168.1.0/24`, sem acesso externo. |

**Arquitetura:** `Claude Code (IA) → MetasploitMCP → msfrpcd (RPC) → Metasploit → alvo`.

---

## Cenário 1 — Alvo Linux (Metasploitable 2)

### Reconhecimento
Varredura de portas e serviços do alvo.

![Descoberta inicial de portas](images/cen1-01-recon-app-inicial.png)
![Mapa completo de portas](images/cen1-02-recon-mapa-completo.png)
![Saída do nmap](images/cen1-03-recon-nmap.png)

Serviços relevantes: `vsftpd 2.3.4` (porta 21), Samba 3.x (139/445), MySQL (3306), UnrealIRCd (6667).

### Exploração do backdoor vsftpd 2.3.4 (CVE-2011-2523)
Um usuário de login terminado em `:)` aciona o backdoor, que abre um shell **root** na porta 6200.

![Exploração vsftpd → root](images/cen1-04-exploit-vsftpd.png)

### Confirmação da sessão
Sessão Meterpreter aberta como **root**.

![Sessão ativa](images/cen1-05-sessao.png)

### Segunda falha — UnrealIRCd 3.2.8.1 (CVE-2010-2075)
O serviço IRC na porta 6667 foi identificado como vulnerável; o backdoor foi acionado, confirmando a exposição (a sessão reversa não estabilizou neste ambiente).

![UnrealIRCd](images/cen1-06-unrealircd.png)

---

## Cenário 2 — Controlador de Domínio Windows (Active Directory)

### Reconhecimento
Serviços típicos de um Controlador de Domínio (Kerberos, LDAP, Catálogo Global, DNS, RPC) e vetores de acesso (SQL Server, RDP, WinRM).

![Portas do DC](images/cen2-01-recon-portas.png)
![Dados do DC](images/cen2-02-recon-info.png)

### Levantamento dos exploits de SMB (porta 445)
![Exploits de SMB](images/cen2-03-smb-exploits.png)
![Exploits legados](images/cen2-04-smb-legados.png)

### Exploração via psexec → acesso SYSTEM
Com as credenciais de administrador do domínio, o módulo `windows/smb/psexec` autenticou via SMB e abriu uma sessão Meterpreter como **NT AUTHORITY\SYSTEM** no DC01 (Windows Server 2022).

![psexec → SYSTEM](images/cen2-05-psexec-system.png)

### Pós-exploração — enumeração de compartilhamentos
Além dos shares padrão de DC (SYSVOL, NETLOGON), aparecem compartilhamentos não-padrão (`Finance$`, `IT-Tools`, `Public`).

![Compartilhamentos do DC](images/cen2-06-shares.png)

---

## Cenário 3 — Geração e entrega de payload

### Geração e handler
Um executável (`update.exe`) foi gerado com `msfvenom` (Meterpreter reverse TCP), e um `multi/handler` ficou aguardando a conexão.

![Geração do payload e handler](images/cen3-01-gen-handler.png)

### Entrega, execução e confirmação
O payload foi executado no DC01 e devolveu uma sessão **SYSTEM** ao atacante.

![Confirmação da sessão do payload](images/cen3-02-confirm.png)

### Evidência no alvo
O arquivo `update.exe` em `C:\Windows\Temp` e o processo correspondente em execução como SYSTEM.

![Arquivo no alvo](images/cen3-03-arquivo.png)
![Processo em execução](images/cen3-04-processo.png)

---

## Conclusão

Os três cenários foram cumpridos: comprometimento de um alvo Linux por backdoor de serviço, comprometimento de um Controlador de Domínio via credenciais por SMB, e geração/entrega de payload com retorno de sessão remota.

Observação do exercício: o pentest assistido por IA acelera o reconhecimento e a escolha de módulos, mas os filtros de segurança do modelo podem interromper ações ofensivas mais sensíveis (como atacar um Controlador de Domínio), exigindo que o operador conduza a etapa manualmente no `msfconsole`.

Os comandos usados estão em [`roteiro-comandos.md`](roteiro-comandos.md).
