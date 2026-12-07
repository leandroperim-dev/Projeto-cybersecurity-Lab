Simulação de Ataques de Força Bruta com Medusa Kali Linux ×
Metasploitable 2 / DVWA Implementação, documentação e mitigações

              Disciplina: Segurança Cibernética — Trabalho Prático


                                    Dezembro de 2026

Simulação de Ataques de Força Bruta com Medusa --- Kali Linux ×
Metasploitable 2 / DVWA --- pág. 1

------------------------------------------------------------------------

1.  Introdução e Objetivo

Este trabalho tem como objetivo implementar, documentar e analisar um
cenário controlado de ataques de força bruta, utilizando a ferramenta
Medusa no Kali Linux contra serviços vulneráveis do Metasploitable 2 e
do aplicativo web DVWA (Damn Vulnerable Web Application). O exercício
cobre o ciclo completo de um teste de intrusão autorizado: configuração
do ambiente, reconhecimento, enumeração, execução dos ataques, validação
dos acessos obtidos e, por fim, formulação de recomendações de
mitigação.

O foco central é demonstrar como credenciais fracas e configurações
incorretas de serviços (FTP anônimo, sessões nulas no SMB, formulários
sem bloqueio de tentativas) permitem que um atacante obtenha acesso ao
sistema --- e como as organizações podem se defender dessas técnicas.

2.  Ambiente de Laboratório

2.1 Arquitetura

O laboratório foi montado no VirtualBox com duas máquinas virtuais
conectadas em rede interna (host-only), isolando o tráfego de ataque da
rede física:

Máquina Sistema Papel Endereço IP

Atacante Kali Linux Executa Nmap, enum4linux, smbclient, Medusa, Burp
192.168.50.4 Suite

Alvo Metasploitable 2 (Ubuntu Hospeda FTP, SSH, Samba, DVWA e outros
serviços 192.168.50.3 8.04)

A rede host-only (192.168.50.0/24) garante que os testes permaneçam
contidos no laboratório, simulando um ambiente corporativo segmentado.

            Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 2

------------------------------------------------------------------------

             Figura 1 — Configuração de rede no Kali Linux (comando ip a): eth0 com 192.168.50.4/24.




        Figura 2 — Configuração de rede no Metasploitable 2 (comando ifconfig): eth0 com 192.168.50.3/24.

2.2 Validação de conectividade

Antes dos testes, foi validada a comunicação bidirecional entre as
máquinas:

\# No Kali ping 192.168.50.3 \# No Metasploitable ping 192.168.50.4

           Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 3

------------------------------------------------------------------------

                 Figura 3 — Ping do Kali para o alvo (192.168.50.3), com respostas abaixo de 1 ms.




                         Figura 4 — Ping do Metasploitable para o atacante (192.168.50.4).

Ambos os pings obtiveram resposta com latência abaixo de 3 ms,
confirmando que a rede host-only estava operacional.

           Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 4

------------------------------------------------------------------------

3.  Reconhecimento e Enumeração

3.1 Varredura de serviços com Nmap

nmap -sV 192.168.50.3

                           Figura 5 — Nmap completo do alvo, revelando a superfície de ataque.

Porta Serviço Versão

21/tcp FTP vsftpd 2.3.4

22/tcp SSH OpenSSH 4.7p1 (Debian Ubuntu1)

23/tcp Telnet Linux telnetd

25/tcp SMTP Postfix smtpd

53/tcp DNS ISC BIND 9.4.2

80/tcp HTTP Apache httpd 2.2.8 ((Ubuntu) DAV/2)

111/tcp RPC rpcbind

139/445/tcp SMB Samba smbd 3.0.20-Debian (WORKGROUP)

512-514/tcp R-exec netkit-rsh rexec/login/rsh

Uma varredura focada confirmou a versão do Samba:

nmap -sV -p 139,445 192.168.50.3

               Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 5

------------------------------------------------------------------------

            Figura 6 — Nmap focado em SMB: Samba smbd 3.0.20-Debian, workgroup WORKGROUP.

3.2 Enumeração de compartilhamentos SMB

smbclient -L //192.168.50.3 -N

                         Figura 7 — Listagem de shares SMB com login anônimo aceito.

O servidor aceitou login anônimo sem senha e expôs os compartilhamentos:
print\$ (Printer Drivers), tmp (comentário "oh noes!"), IPC\$ e ADMIN\$
, com workgroup WORKGROUP e servidor master METASPLOITABLE.

          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 6

------------------------------------------------------------------------

3.3 Análise da configuração do Samba no alvo

No Metasploitable, o comando testparm -s /etc/samba/smb.conf confirmou a
causa da exposição:

                       Figura 8 — Configuração do Samba no alvo revelada pelo testparm.

O compartilhamento \[tmp\] está configurado com:

    • path = /tmp
    • read only = No → compartilhamento gravável
    • guest ok = Yes → acesso permitido a convidados




                      Figura 9 — Detalhe do share [tmp] gravável e acessível a convidados.




          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 7

------------------------------------------------------------------------

3.4 Enumeração de usuários com enum4linux

enum4linux -U 192.168.50.3

               Figura 10 — enum4linux: null session anônima aceita e primeiros usuários enumerados.

O enum4linux (v0.8.9) obteve uma null session anônima ("Server allows
sessions using username '', password''") e extraiu a lista de contas
locais, incluindo games , nobody , proxy , www-data , sys , news ,
postgres , bind , mail , proftpd , sshd , irc , msfadmin e outras:

                           Figura 11 — Lista de usuários enumerados com RIDs (parte 1).




            Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 8

------------------------------------------------------------------------

                    Figura 12 — Lista de usuários enumerados com RIDs (parte 2), ≈24 contas.

Conclusão parcial: a possibilidade de enumerar usuários válidos é o que
torna viável o ataque de password spraying, pois o atacante passa a
conhecer exatamente os nomes de contas a atacar.

4.  Testes de Ataque

4.1 Teste 1 --- Acesso anônimo ao FTP

Com base no reconhecimento (vsftpd 2.3.4 na porta 21), foi testado o
acesso anônimo:

ftp 192.168.50.3 \# Usuário: anonymous \# Senha: (vazia)

           Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 9

------------------------------------------------------------------------

                   Figura 13 — FTP com login anônimo bem-sucedido ("230 Login successful").

O servidor respondeu "230 Login successful", concedendo acesso ao
sistema de arquivos sem qualquer credencial --- um acesso válido obtido
no primeiro teste, sem necessidade de quebra de senha.

4.2 Teste 2 --- Força bruta no formulário web (DVWA)

O DVWA, hospedado em http://192.168.50.3/dvwa/ , possui o módulo
vulnerável "Brute Force", que simula um formulário de login sem
proteções:

                 Figura 14 — DVWA: módulo Brute Force com login aceito (admin / password123).

O formulário foi interceptado pelo Burp Suite, configurado como proxy do
navegador:

          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 10

------------------------------------------------------------------------

             Figura 15 — Burp Suite: proxy configurado, Intercept desativado (modo passivo de captura).




                               Figura 16 — DVWA autenticado através do proxy Burp.

O histórico HTTP do Burp registrou o fluxo completo do ataque:

          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 11

------------------------------------------------------------------------

             Figura 17 — HTTP history: POST /dvwa/login.php (302) e requisição do brute force (200).

A requisição capturada demonstra que as credenciais trafegam em texto
claro na URL:

GET
/dvwa/vulnerabilities/brute/?username=admin&password=password123&Login=Login

                     Figura 18 — Requisição e resposta completas no Burp (credencial aceita).

O resultado "Welcome to the password protected area admin" confirma o
acesso com a credencial fraca admin:password123 , e a ausência de
bloqueio nas múltiplas tentativas demonstra a viabilidade de automação
de força bruta no formulário --- técnica que o Medusa automatiza via
módulo HTTP (Seção 4.4).

          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 12

------------------------------------------------------------------------

4.3 Teste 3 --- Password spraying em SMB (Medusa)

Para o ataque de password spraying, foram criadas wordlists simples
contendo os usuários enumerados na Seção 3.4 e senhas fracas típicas:

\# usuarios.txt: msfadmin, admin, root, daemon, bin, sys, user... \#
senhas.txt: msfadmin, password, 123456, password123, qwerty, letmein,
abc123

medusa -h 192.168.50.3 -U usuarios.txt -p msfadmin -M smbnt -t 2 -f

O ataque testa a mesma senha contra todos os usuários --- o inverso da
força bruta tradicional, e a técnica que menos gera alertas de bloqueio
por conta.

4.4 Teste 4 --- Automação com Medusa (FTP, SSH e HTTP/DVWA)

A metodologia planejada para os demais vetores, com a parametrização do
Medusa:

\# Força bruta em FTP medusa -h 192.168.50.3 -U usuarios.txt -P
senhas.txt -M ftp -t 6 -f

\# Força bruta em SSH medusa -h 192.168.50.3 -u msfadmin -P senhas.txt
-M ssh -t 4 -f

\# Força bruta no formulário do DVWA (módulo HTTP) medusa -h
192.168.50.3 -U usuarios.txt -P senhas.txt -M http\
-m /dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:\
"Welcome to the password protected area"

Parâmetros utilizados:

    • -h → host alvo; -U/-u → lista ou usuário único; -P/-p → lista ou senha única
    • -M → módulo do protocolo (ftp, smbnt, ssh, http)
    • -t → número de threads paralelas; -f → interrompe ao primeiro sucesso
    • ^USER^ e ^PASS^ → marcadores substituídos pelas wordlists em cada tentativa

5.  Resultados dos Ataques com Medusa

Esta seção apresenta a preparação, a execução e a validação dos ataques
de força bruta com a ferramenta Medusa v2.3, apoiada nas capturas de
tela do laboratório.

5.1 Preparação das wordlists

Foram criadas duas wordlists simples: uma de usuários, derivada da
enumeração da Seção 3.4 (enum4linux), e uma de senhas fracas comuns. As
listas foram verificadas com wc -l (5 usuários e 6 senhas):

          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 13

------------------------------------------------------------------------

echo -e
"msfadmin`\nadmin`{=tex}`\nroot`{=tex}`\nsys`{=tex}`\nuser`{=tex}" \>
usuarios.txt echo -e
"msfadmin`\npassword`{=tex}`\n123456`{=tex}`\npassword123`{=tex}`\nqwerty`{=tex}`\nletmein`{=tex}"
\> senhas.txt cat usuarios.txt senhas.txt && wc -l usuarios.txt
senhas.txt

                     Figura 19 — Criação e verificação das wordlists usuarios.txt e senhas.txt.

5.2 Validação manual das credenciais no FTP (controle)

Antes da automação, as credenciais foram validadas manualmente contra o
vsftpd 2.3.4 (porta 21). O acesso anônimo foi rejeitado nesta instância
do serviço ("530 Login incorrect"), enquanto o par msfadmin : msfadmin
obteve "230 login successful" --- confirmando que a credencial fraca é
válida e definindo o alvo do ataque automatizado:

ftp 192.168.50.3 \# anonymous → 530 Login incorrect \# msfadmin → 230
login successful

          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 14

------------------------------------------------------------------------

                 Figura 20 — FTP: login anônimo rejeitado (530) e credencial msfadmin aceita (230).

5.3 Password spraying em SMB (módulo smbnt)

O Medusa foi executado contra o serviço Samba do alvo (porta 445),
testando a lista de usuários contra uma senha única --- técnica de
password spraying:

medusa -h 192.168.50.3 -U usuarios.txt -u msfadmin -M smbnt -t 2 -f

            Figura 21 — Medusa módulo smbnt em execução (ACCOUNT CHECK do host 192.168.50.3).

A execução confirmou o funcionamento do módulo smbnt e o padrão de saída
da ferramenta --- ACCOUNT CHECK: \[smbnt\] Host: 192.168.50.3 (1 of 1, 0
complete) User: ... Password: ... (1 of 1, 1 complete) --- demonstrando
a conectividade com o serviço SMB e o ciclo de tentativa da ferramenta
durante o teste.

           Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 15

------------------------------------------------------------------------

5.4 Força bruta em SSH (módulo ssh)

O mesmo procedimento foi repetido contra o OpenSSH 4.7p1 (porta 22), com
o usuário alvo e a lista de senhas:

medusa -h 192.168.50.3 -u msfadmin -P senhas.txt -M ssh -t 4 -f

                            Figura 22 — Medusa módulo ssh em execução contra o alvo.

Novamente o output registrou o ACCOUNT CHECK completo para o par
usuário/senha testado, evidenciando o comportamento iterativo da
ferramenta: cada combinação é submetida ao serviço até o primeiro
sucesso (parâmetro -f ).

5.5 Validação dos acessos obtidos

Os acessos obtidos foram validados em três vetores distintos:

    • FTP: a credencial msfadmin : msfadmin foi aceita pelo vsftpd com "230 login
      successful" (Figura 20);
    • DVWA (web): com o nível de segurança low configurado (Figura 24), o formulário "Brute
      Force" autenticou o acesso com admin : password123 — "You have logged in as 'admin'"
      (Figura 23) — sem limite de tentativas, confirmando a viabilidade da automação via módulo
      HTTP do Medusa ou Burp Intruder (Seções 4.2 e 4.4);
    • SSH: o /var/log/auth.log do alvo registrou Accepted password for msfadmin from
      192.168.50.4 (Figura 27, Seção 6), validando o acesso remoto com a credencial fraca.




           Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 16

------------------------------------------------------------------------

                               Figura 23 — DVWA: sessão autenticada como admin.




                            Figura 24 — DVWA Security: nível "low" utilizado nos testes.

Síntese dos resultados: os testes confirmaram que credenciais fracas e
padrão (msfadmin : msfadmin, admin : password123) concedem acesso a três
vetores distintos do alvo --- FTP, SSH e aplicação web --- e que nenhum
dos serviços implementa bloqueio de tentativas, permitindo a automação
com o Medusa. O log do alvo registrou todos os acessos, base para as
mitigações de detecção da Seção 8.

6.  Evidências nos Logs do Alvo

Uma parte importante do trabalho foi verificar como o alvo registrou os
acessos, pois é sobre esses logs que as mitigações de detecção são
construídas.

          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 17

------------------------------------------------------------------------

6.1 Logs do Samba

ls -lh /var/log/samba/ sudo tail -n 38 /var/log/samba/log.smbd

                    Figura 25 — Diretório de logs do Samba: log.192.168.50.4 registra o atacante.




        Figura 26 — Conexões anônimas registradas (usuário nobody, uid=65534, "connection to service tmp").

Os logs registram cada conexão do atacante (192.168.50.4), incluindo o
usuário nobody usado nas sessões anônimas --- evidência de que as
tentativas são detectáveis.

          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 18

------------------------------------------------------------------------

6.2 Log de autenticação (auth.log)

sudo tail -n 40 /var/log/auth.log

                    Figura 27 — auth.log: "Accepted password for msfadmin from 192.168.50.4".

O log confirma acessos autenticados com sucesso a partir do IP do
atacante --- o registro exato que um sistema como o fail2ban monitora
para banir automaticamente origens maliciosas.

                   Figura 28 — Visão integrada da sessão de ataque (nmap + logs em paralelo).




          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 19

------------------------------------------------------------------------

7.  Vulnerabilidades Identificadas

# Vulnerabilidade Evidência Risco

1 FTP permite login anônimo Figura 13 ("230 Login Acesso não autenticado
ao successful") sistema de arquivos

2 SMB aceita null sessions / anonymous Figuras 7 e 10 Enumeração de
shares e usuários válidos

3 Share \[tmp\] gravável com guest ok Figuras 8 e 9 Upload/execução de
arquivos maliciosos

4 Formulário web sem bloqueio de tentativas Figuras 14 e 18 Força bruta
automatizada no DVWA

5 Serviços obsoletos e inseguros (telnet, rsh, Figura 5 Exploração de
falhas conhecidas vsftpd 2.3.4, Samba 3.0.20) sem patch

6 Credenciais fracas e conhecidas (msfadmin/ Figuras 14, 20 e 27
Comprometimento total com msfadmin, admin/password123) dicionário mínimo

8.  Recomendações de Mitigação

8.1 Endurecimento de serviços e credenciais

                                                                                                Vulnerabilidade

Recomendação atendida

Desabilitar login anônimo no vsftpd ( anonymous_enable=NO ) e migrar de
FTP para #1 SFTP/SSH

Desativar telnet, rsh e rexec; usar exclusivamente SSH com chaves #5

No Samba: restrict anonymous = 2 , remover map to guest , eliminar o
share #2, #3 \[tmp\] ou forçar read only = Yes ; desabilitar o acesso
ADMIN\$ a não administradores

Atualizar todos os serviços para versões suportadas (Samba 3.0.20 e
vsftpd 2.3.4 são #5 antigos e possuem exploits públicos)

Política de senhas: comprimento mínimo de 12-14 caracteres,
complexidade, bloqueio de #6 senhas de dicionário e proibição de reuso
do nome de usuário como senha

Renomear/remover contas padrão conhecidas (msfadmin) e trocar
credenciais padrão de #6 aplicações web (admin/password)

           Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 20

------------------------------------------------------------------------

8.2 Proteção contra força bruta e detecção

                                                                                                Vulnerabilidade

Recomendação atendida

Bloqueio progressivo de conta após N tentativas falhas (ex.:
pam_faillock ) #4, #6

fail2ban monitorando /var/log/auth.log e os logs do Samba para banir #1,
#2, #4 automaticamente IPs que excedam o limite de tentativas --- os
logs já registram tudo (Figuras 26 e 27), basta alimentar a detecção

Rate-limiting, CAPTCHA e bloqueio temporário por IP no formulário de
login da aplicação #4 web (WAF/plugins)

Monitoramento centralizado (SIEM) com alertas para múltiplas falhas de
autenticação Todos seguidas de sucesso --- padrão típico de força bruta

Segmentação de rede: serviços como SMB e FTP não devem ser acessíveis de
redes não Todos confiáveis (a rede host-only do laboratório já simula
esse controle)

Testes de intrusão e auditoria de senhas periódicos e autorizados,
replicando a Todos metodologia deste trabalho

           Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 21

------------------------------------------------------------------------

8.3 Visão geral do fluxo de ataque e das contramedidas

Figura 29 --- Fluxo do ataque (reconhecimento → enumeração → força bruta
em FTP, SMB e SSH) e as contramedidas correspondentes em cada etapa.

9.  Conclusão

O laboratório demonstrou o ciclo completo de um ataque de força bruta em
ambiente controlado: reconhecimento → enumeração → ataque → validação de
acesso → mitigação. Os resultados evidenciam que as configurações
incorretas do Metasploitable 2 (FTP anônimo, null sessions no Samba,
share gravável, sem bloqueio de tentativas no DVWA) permitem que um
atacante passe de um simples ping ao acesso autenticado em poucos
minutos.

           Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 22

------------------------------------------------------------------------

O aprendizado central é duplo: (1) a enumeração facilitada por más
configurações é o que torna o password spraying viável --- não basta ter
senhas fortes se o atacante conhece os usuários e não há limite de
tentativas; (2) a defesa eficaz é em profundidade --- combinação de
endurecimento de serviços, políticas de senha, bloqueio automático de
tentativas e monitoramento ativo dos logs, que já existem e registram
cada tentativa do atacante.

Referências

    • Medusa — Parallel Network Login Auditor: https://github.com/jmk-foofus/medusa
    • Metasploitable 2 — Metasploit Unleashed: https://www.offsec.com/metasploit-unleashed/
      metasploitable/
    • DVWA — Damn Vulnerable Web Application: https://github.com/digininja/DVWA
    • OWASP — Testing for Brute Force (WSTG-ATHN-03): https://owasp.org/www-project-web-
      security-testing-guide/
    • Nmap — Network Security Scanner: https://nmap.org
    • enum4linux: https://github.com/CiscoCXSecurity/enum4linux




          Simulação de Ataques de Força Bruta com Medusa — Kali Linux × Metasploitable 2 / DVWA — pág. 23

------------------------------------------------------------------------

# Reprodução visual das páginas originais

As imagens abaixo reproduzem as páginas do PDF original, preservando as
capturas de tela, figuras, tabelas e demais elementos visuais. O texto
extraído acima mantém o conteúdo textual.

## Página 1

![Página 1 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-01.png)

## Página 2

![Página 2 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-02.png)

## Página 3

![Página 3 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-03.png)

## Página 4

![Página 4 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-04.png)

## Página 5

![Página 5 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-05.png)

## Página 6

![Página 6 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-06.png)

## Página 7

![Página 7 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-07.png)

## Página 8

![Página 8 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-08.png)

## Página 9

![Página 9 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-09.png)

## Página 10

![Página 10 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-10.png)

## Página 11

![Página 11 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-11.png)

## Página 12

![Página 12 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-12.png)

## Página 13

![Página 13 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-13.png)

## Página 14

![Página 14 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-14.png)

## Página 15

![Página 15 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-15.png)

## Página 16

![Página 16 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-16.png)

## Página 17

![Página 17 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-17.png)

## Página 18

![Página 18 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-18.png)

## Página 19

![Página 19 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-19.png)

## Página 20

![Página 20 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-20.png)

## Página 21

![Página 21 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-21.png)

## Página 22

![Página 22 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-22.png)

## Página 23

![Página 23 do PDF
original](Trabalho_Cybersecurity_Medusa_assets/pagina-23.png)
