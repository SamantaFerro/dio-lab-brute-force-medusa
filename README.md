# 🛡️ Simulação de Ataques de Força Bruta com Medusa e Kali Linux

Este repositório documenta a execução prática de testes de intrusão focados em **quebra de credenciais (Brute Force e Password Spraying)** em um ambiente virtualizado controlado, desenvolvido como desafio prático de Cibersegurança.

> **⚠️ Aviso Legal:** Todos os testes aqui descritos foram realizados exclusivamente em ambiente de laboratório isolado (*Host-Only*), com fins estritamente educacionais e defensivos.

---

## 🎯 Objetivos do Projeto
1. Configurar uma rede isolada entre a máquina atacante (**Kali Linux**) e o servidor alvo vulnerável (**Metasploitable 2**).
2. Realizar reconhecimento de serviços ativos e enumeração de utilizadores.
3. Executar ataques automatizados de força bruta contra serviços **FTP**, **Aplicação Web (DVWA)** e **SMB**.
4. Propor medidas práticas de mitigação e endurecimento (*hardening*) para proteger cada serviço.

---

## 🛠️ Ambiente e Ferramentas Utilizadas
* **Virtualizador:** Oracle VM VirtualBox (Rede configurada em modo *Host-Only Adapter*).
* **Máquina Atacante:** Kali Linux (`192.168.56.102`).
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.101`).
* **Ferramentas:** `nmap`, `medusa` (v2.3), `hydra` (v9.7) e `enum4linux`.

---

## 🔍 Fase 1 e 2: Conectividade, Reconhecimento e Wordlists

### 1. Validação de Conectividade e Mapeamento de Portas
Após validar a comunicação via ICMP (`ping`), foi realizada uma varredura com o **Nmap** para identificar serviços ativos e versões:

<img width="698" height="552" alt="01-ping-conectividade" src="https://github.com/user-attachments/assets/a543e92d-8d9d-4189-9d5a-611caa0e1eb9" />


```bash
nmap -sV 192.168.56.101
```
* **Serviços críticos identificados:** Porta `21/tcp` (vsftpd 2.3.4), Porta `80/tcp` (Apache/DVWA) e Portas `139/445` (Samba SMB).

<img width="657" height="535" alt="02-nmap-reconhecimento" src="https://github.com/user-attachments/assets/adaa050e-d183-49c5-83d8-401a8943db4a" />


### 2. Criação das Wordlists Customizadas
Foram criadas listas focadas (`users.txt`, `passwords.txt` e `smb_users.txt`) contendo credenciais padrão e senhas fracas comuns para otimizar o tempo de execução em laboratório.

---

## ⚔️ Fase 3: Execução dos Ataques Simulados

### 1. Força Bruta no Serviço FTP
Utilizou-se o módulo `ftp` do Medusa para testar combinações de utilizador e senha contra a porta 21:
```bash
medusa -h 192.168.56.101 -U users.txt -P passwords.txt -M ftp
```
* **Resultado:** Credencial válida identificada (`msfadmin` : `msfadmin`).

<img width="685" height="542" alt="03-medusa-ftp" src="https://github.com/user-attachments/assets/b25884ef-3704-4719-80cc-142d5e8111cb" />


---

### 2. Automação em Formulário Web (DVWA)
O nível de segurança da aplicação **Damn Vulnerable Web Application (DVWA)** foi configurado para `Low` e o cookie de sessão (`PHPSESSID`) foi extraído via navegador para autenticar as requisições.

* **Nota Técnica (Troubleshooting):** Durante os testes iniciais no formulário `GET` do DVWA v1.0.7, observou-se que o módulo `web-form` do Medusa v2.3 apresentava falsos positivos devido à estrutura de resposta HTML sem redirecionamento HTTP 302. Para garantir precisão absoluta na auditoria, a validação foi concluída utilizando o **Hydra** (`http-get-form`) com cabeçalho de sessão personalizado e filtro explícito de falha (`F=`):

```bash
hydra -L users.txt -P passwords.txt 192.168.56.101 http-get-form "/dvwa/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:H=Cookie\: PHPSESSID=134a69a337678193b0fa5b5019a4fb0b; security=low:F=Username and/or password incorrect."
```
* **Resultado:** Credencial administrativa comprometida (`admin` : `password`).

<img width="646" height="517" alt="04-web-dvwa" src="https://github.com/user-attachments/assets/b9387fc1-0f38-4f51-be12-61f57d7cd0bf" />


---

### 3. Enumeração e Password Spraying em SMB
Para evitar bloqueios de conta (*Account Lockout*), aplicou-se a técnica de **Password Spraying** (testar uma única senha comum em vários utilizadores válidos).

1. **Enumeração de utilizadores com `enum4linux`:**
   ```bash
   enum4linux -U 192.168.56.101
   ```
2. **Execução do Password Spraying com Medusa (`smbnt`):**
   ```bash
   medusa -h 192.168.56.101 -U smb_users.txt -p msfadmin -M smbnt
   ```
* **Resultado:** Acesso administrativo confirmado (`User: msfadmin`, `Password: msfadmin`, `ADMIN$ - Access Allowed`).

<img width="650" height="513" alt="06-medusa-smb-spraying" src="https://github.com/user-attachments/assets/8013447b-5448-4153-a2be-989f69cdb266" />


---

## 🛡️ Fase 4: Medidas de Mitigação e Prevenção

Para proteger ambientes corporativos contra os vetores explorados neste laboratório, recomendam-se as seguintes contramedidas:

* **Política de Senhas Fortes:** Exigir senhas complexas (mínimo de 12 caracteres, combinando letras maiúsculas, minúsculas, números e símbolos) e proibir o uso de credenciais padrão de fábrica.
* **Bloqueio e Atraso Progressivo (Account Lockout / Rate Limiting):** Configurar bloqueio temporário após 3 a 5 tentativas falhadas de login e implementar ferramentas como **Fail2Ban** para banir endereços IP suspeitos automaticamente.
* **Autenticação Multifator (MFA):** Implementar MFA em serviços web, VPNs e acessos administrativos, tornando senhas comprometidas insuficientes para o acesso.
* **Hardening de Rede e Protocolos:**
  * Desativar o protocolo **FTP** em texto claro e substituí-lo por **SFTP** ou **FTPS**.
  * Restringir sessões nulas (*Null Sessions*) no **SMB** para impedir a enumeração anónima de utilizadores e desativar o SMBv1.
* **Monitorização e SIEM:** Centralizar logs de autenticação para alertar a equipa de SOC sobre picos de falhas de login ou tentativas simultâneas em múltiplas contas (assinatura típica de *Password Spraying*).
