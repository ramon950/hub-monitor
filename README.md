# hub-monitor

Monitor externo do Hub de Dados do Sienge (RDO), no GitHub Actions. Dois workflows, com assuntos de e-mail diferentes:

| Workflow | O que significa quando falha | Frequência |
|---|---|---|
| **Hub FORA DO AR** (`monitor.yml`) | um serviço não responde: o hub (MCP ou banco), o túnel, ou algum serviço da SRV02 | a cada 15 min (agendado; ver a ressalva) |
| **Hub: dado em alerta** (`dados.yml`) | o serviço está no ar, mas o monitor interno do hub está crítico ou parado (coleta que falhou, backup atrasado, disco etc.) | 09:37, 13:37 e 17:37 (Brasília) |

Os endpoints consultados não expõem dado de negócio (só o estado do serviço e os identificadores das verificações em
alerta).

**Ressalva:** o agendador do GitHub não garante o intervalo. De 19/10 a 10/12/2026 foram 196 execuções em 52 dias,
contra 96 por dia agendadas, e as duas quedas reais do período (08/12 18:00 e 09/12 15:27) não foram vistas daqui.
Este repositório é a reserva; a detecção em minutos é de um verificador de uptime externo. O desenho, o histórico e
os passos estão em `docs/DISPONIBILIDADE.md` do repositório `ramon950/sienge-hub`.

Repositório público só com os workflows: em repositório público o Actions não consome a cota da conta.
