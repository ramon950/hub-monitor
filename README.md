# hub-monitor

Monitor externo do Hub de Dados do Sienge (RDO), no GitHub Actions. Dois workflows, com assuntos de e-mail diferentes:

| Workflow | O que significa quando falha | Frequência |
|---|---|---|
| **Hub FORA DO AR** (`monitor.yml`) | um serviço não responde: o hub (MCP ou banco), o túnel, ou algum serviço da SRV02 | a cada 15 min (agendado; ver a ressalva) |
| **Hub: dado em alerta** (`dados.yml`) | o serviço está no ar, mas o monitor interno do hub está crítico ou parado (coleta que falhou, backup atrasado, disco etc.) | 09:37, 13:37 e 17:37 (Brasília) |

Os endpoints consultados não expõem dado de negócio (só o estado do serviço e os identificadores das verificações em
alerta).

**Ressalva:** o agendador do GitHub não garante o intervalo entre execuções (pode atrasar ou pular). O desenho e os
passos de operação estão em `docs/DISPONIBILIDADE.md` do repositório do hub.

Repositório público só com os workflows: em repositório público o Actions não consome a cota da conta.
