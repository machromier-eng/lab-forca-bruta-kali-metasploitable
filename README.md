# Laboratório de Ataques de Força Bruta — Kali Linux & Metasploitable 2

> Repositório de estudos de Segurança Ofensiva (Pentest), documentando um laboratório prático de ataques de força bruta, password spraying e enumeração de serviços, usando **Kali Linux** como atacante e **Metasploitable 2** como alvo vulnerável.
>
> ⚠️ **Uso estritamente educacional.** Todas as técnicas aqui descritas foram praticadas em um ambiente de laboratório isolado e controlado (VMs locais), com o único objetivo de aprendizado em segurança da informação. Nunca utilize essas técnicas contra sistemas sem autorização explícita — isso é crime (Lei nº 12.737/2012 e Marco Civil da Internet, no Brasil, entre outras legislações aplicáveis).

---

## 📑 Sumário

1. [Objetivo do laboratório](#-objetivo-do-laboratório)
2. [Ambiente utilizado](#-ambiente-utilizado)
3. [Principais tipos de ataques](#-principais-tipos-de-ataques)
4. [Ferramentas utilizadas](#-ferramentas-utilizadas)
5. [Metodologia do laboratório](#-metodologia-do-laboratório)
6. [Estrutura do repositório](#-estrutura-do-repositório)
7. [Como reproduzir o laboratório](#-como-reproduzir-o-laboratório)
8. [Lições aprendidas](#-lições-aprendidas)
9. [Referências](#-referências)

---

## 🎯 Objetivo do laboratório

Este projeto documenta a prática de técnicas de **ataque de força bruta** e **enumeração de credenciais** contra uma máquina intencionalmente vulnerável, com foco em:

- Entender como funcionam ataques de *brute force*, *password spraying* e *credential stuffing*;
- Praticar o uso de ferramentas padrão do Kali Linux para esse fim;
- Montar e explorar wordlists de usuários e senhas;
- Encadear ataques (enumeração de serviço → lista de usuários → spraying de senhas);
- Refletir sobre como esses ataques poderiam ser evitados do lado defensivo (hardening, bloqueio de contas, MFA, etc.).

## 🖥️ Ambiente utilizado

| Papel | Máquina | Observações |
|---|---|---|
| Atacante | Kali Linux | VM com as ferramentas de pentest já instaladas |
| Alvo | Metasploitable 2 | VM Linux propositalmente vulnerável, usada apenas para fins de treinamento |
| Rede | Rede interna/host-only | Isolada da internet, sem exposição externa |

## ⚔️ Principais tipos de ataques

- **Força bruta (Brute Force):** tentativa sistemática de todas as combinações possíveis de credenciais até encontrar a correta.
- **Password Spraying:** ao invés de testar muitas senhas em um único usuário (o que gera bloqueio de conta), testa-se **uma ou poucas senhas comuns contra muitos usuários**, reduzindo a chance de lockout e detecção.
- **Credential Stuffing:** uso de pares usuário/senha vazados em outros incidentes para tentar acesso em um novo serviço, explorando a reutilização de senhas pelos usuários.

## 🛠️ Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| **Hydra** | Força bruta em múltiplos protocolos (SSH, FTP, HTTP, SMB, etc.) |
| **Ncrack** | Força bruta voltada a autenticação de rede em larga escala |
| **John the Ripper** | Quebra de hashes de senha offline |
| **WPScan** | Enumeração e força bruta específicos para WordPress |
| **Patator** | Força bruta modular e multi-protocolo |
| **Medusa** | Força bruta paralela em diversos serviços de rede |
| **Smbclient / enum4linux** | Enumeração de compartilhamentos e usuários via SMB |

## 🧭 Metodologia do laboratório

O laboratório seguiu, em linhas gerais, a seguinte sequência (cada etapa está detalhada na Wiki/seções abaixo):

1. **Preparação do ambiente** — subida das VMs Kali Linux e Metasploitable 2 na mesma rede interna.
2. **Reconhecimento** — descoberta do IP do alvo e dos serviços expostos (`nmap`).
3. **Criação de wordlists** — montagem de listas de usuários e senhas comuns (`/wordlists`).
4. **Ataques de força bruta em serviços de rede** — uso de Hydra, Ncrack, Patator e Medusa contra serviços como SSH e FTP.
5. **Ataques em formulários web** — força bruta em formulário de login web usando Hydra/Patator com módulo HTTP.
6. **WPScan** — enumeração de usuários e tentativa de força bruta em um WordPress de teste.
7. **Enumeração SMB** — uso de `smbclient`/`enum4linux` para levantar usuários e compartilhamentos via SMB.
8. **Ataque em cadeia** — combinação de enumeração SMB + password spraying, simulando um cenário corporativo mal configurado (política de senha fraca, sem bloqueio de conta, usuários previsíveis).
9. **Quebra de hashes offline** — uso do John the Ripper sobre hashes obtidos no laboratório.

## 📂 Estrutura do repositório

```
.
├── README.md
├── scripts/
│   ├── gerar_lista_usuarios.py      # Gera lista de usuários comuns/previsíveis
│   └── gerar_wordlist_senhas.sh     # Gera wordlist de senhas comuns combinadas
├── wordlists/
│   ├── usuarios_comuns.txt          # Exemplo de lista de usuários
│   └── senhas_comuns.txt            # Exemplo de lista de senhas fracas/comuns
└── images/
    └── (capturas de tela do laboratório, organizadas por etapa)
```

## ▶️ Como reproduzir o laboratório

> Pré-requisitos: VirtualBox/VMware, imagem do Kali Linux, imagem do Metasploitable 2, rede host-only configurada.

1. Suba as duas VMs na mesma rede host-only/interna.
2. No Kali, identifique o IP do Metasploitable 2:
   ```bash
   nmap -sn 192.168.56.0/24
   ```
3. Gere (ou utilize) as wordlists de exemplo em `wordlists/`.
4. Execute os ataques de força bruta de acordo com o serviço-alvo, por exemplo:
   ```bash
   hydra -L wordlists/usuarios_comuns.txt -P wordlists/senhas_comuns.txt ssh://<IP_ALVO>
   ```
5. Documente cada etapa com capturas de tela em `images/`.

## 📘 Lições aprendidas

- Senhas padrão/fracas e ausência de política de bloqueio de conta tornam o *password spraying* extremamente eficaz.
- A enumeração (SMB, usuários do sistema, etc.) antes do ataque de força bruta aumenta muito a taxa de sucesso.
- Do lado defensivo, medidas como MFA, bloqueio progressivo de contas, monitoramento de tentativas de login e políticas de senha fortes mitigam a maior parte desses ataques.

## 📚 Referências

- Documentação oficial do Kali Linux (`https://www.kali.org/tools/`)
- Documentação do Metasploitable 2 (`https://docs.rapid7.com/metasploit/metasploitable-2/`)
- OWASP — Testing for Weak Password Policy

---

*Repositório criado para fins de estudo em segurança da informação.*
