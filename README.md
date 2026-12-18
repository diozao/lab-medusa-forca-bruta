# Simulação de Ataques de Força Bruta e Mitigação com Kali Linux, Medusa e DVWA/Metasploitable 2

Projeto prático de laboratório educacional voltado para a compreensão de ataques de autenticação (força bruta e *password spraying*) e implementação de controles defensivos em ambientes isolados.

> **Aviso Ético e Legal:** Todo o escopo deste projeto deve ser executado exclusivamente em redes e máquinas virtuais isoladas sob sua autorização explícita.

## Arquitetura do Laboratório

- **Atacante:** Kali Linux (VM no VirtualBox) com **Medusa**
- **Alvos:** Metasploitable 2 (FTP / SMB) e DVWA (formulário web)
- **Rede:** Host-Only / Rede Interna isolada (sem exposição à internet)

```text
[ Kali Linux (Medusa) ] ----( Host-Only )----> [ Metasploitable 2 (FTP/SMB) ]
                                            \--> [ DVWA (HTTP Auth) ]
