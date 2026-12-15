# WHOOP MCP Server

### Conecte o seu WHOOP ao Claude, ao ChatGPT e ao Cursor com um link

Um **WHOOP MCP server** hospedado: pergunte ao seu assistente de IA sobre recovery, HRV, sono, strain e treinos. Ele lê os seus dados pela API oficial de desenvolvedor do WHOOP (v2), com o login OAuth do próprio WHOOP. Sem instalar nada, sem servidor próprio, sem chave de desenvolvedor.

**Site e guia de conexão: [mcp.ai/whoop/pt-br](https://mcp.ai/whoop/pt-br)**

- **7 ferramentas somente leitura**: recovery, sono, ciclos (strain), treinos, medidas corporais, perfil, contas
- **Uma URL**: `https://api.mcp.ai/p_whoop`
- **Funciona no** Claude (web, desktop, celular), ChatGPT (onde o seu plano permite conectores personalizados), Cursor, VS Code e outros clientes MCP
- **API REST** com a mesma conexão
- **US$ 4,90/mês**, teste grátis de 24 horas ou 10 chamadas

[English](README.md) · [Documentação](docs/) · [Skill para agentes](skills/)

---

## Conectar em 1 minuto

### Claude (web, desktop e celular)

1. Abra [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **+** → **Adicionar conector personalizado**.
2. Nome `WHOOP`, URL `https://api.mcp.ai/p_whoop`.
3. Entre na mcp.ai e, na primeira pergunta sobre o WHOOP, clique no link que o Claude mostra, entre no WHOOP e clique em **Autorizar**.

### ChatGPT

Adicione um conector personalizado (onde o seu plano permite conectores) com a URL `https://api.mcp.ai/p_whoop` e login OAuth.

### Cursor

[Instalar WHOOP no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=whoop&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF93aG9vcCJ9)

### VS Code (Copilot Chat)

[Instalar WHOOP no VS Code](vscode:mcp/install?name=whoop&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_whoop%22%7D)

### Qualquer outro cliente MCP (HTTP)

```
https://api.mcp.ai/p_whoop
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## O que dá para perguntar

```
Qual meu recovery e HRV de hoje no WHOOP, e como estão comparados com a minha média dos últimos 30 dias?
Como foi meu sono essa semana? Horas, eficiência e quanto tempo em REM e sono profundo por noite.
Compare o strain dos meus últimos 7 dias e liste os treinos com esporte, strain e FC máxima.
Nos últimos 30 dias, as noites com mais sono profundo foram seguidas de recovery melhor?
Com base no recovery e no sono de hoje, faz sentido um treino pesado ou é melhor algo leve?
```

---

## Ferramentas

| Tool | O que devolve |
|---|---|
| `whoop_recovery` | Recovery score (0-100%), HRV (rMSSD), FC de repouso, SpO2 e temperatura da pele |
| `whoop_sleep` | Duração, eficiência, performance (%), estágios (leve, REM, profundo) e frequência respiratória |
| `whoop_cycles` | Strain do dia (0-21), calorias (kilojoule), FC média e máxima |
| `whoop_workouts` | Esporte, strain, FC média e máxima, zonas de FC, e distância e altimetria quando disponíveis |
| `whoop_body_measurement` | Altura (m), peso (kg) e FC máxima |
| `whoop_profile` | Perfil básico do membro (user_id, nome, email) |
| `whoop_list_accounts` | Contas WHOOP vinculadas ao seu install |

Detalhes: [docs/ferramentas.md](docs/ferramentas.md).

---

## Preço

US$ 4,90 por mês: 1 conta WHOOP conectada e 6.000 chamadas por mês. Teste grátis de 24 horas ou 10 chamadas, o que vier primeiro. Preço atual: [mcp.ai/whoop/pt-br](https://mcp.ai/whoop/pt-br).

---

## Perguntas frequentes

**É o MCP oficial do WHOOP?**
Não. É um conector independente da [MCP.AI](https://mcp.ai) que usa a API oficial de desenvolvedor do WHOOP (v2) e o login OAuth do WHOOP. WHOOP é marca da WHOOP, Inc., sem afiliação, patrocínio nem endosso.

**A IA consegue alterar algo na minha conta WHOOP?**
Não. Todas as ferramentas são somente leitura.

**Como desconectar?**
No painel da mcp.ai, em contas conectadas. Isso também revoga o acesso do app no WHOOP.

**Os meus dados de saúde ficam guardados?**
O que o WHOOP devolve passa pela mcp.ai só para chegar ao assistente que você escolheu e não é guardado; o registro de uso tem só metadados. As credenciais ficam cifradas. Dados de wearable não substituem avaliação médica.

**O servidor é open source?**
O servidor é hospedado em `api.mcp.ai/p_whoop`. Este repositório tem os manifestos, a documentação e a skill para agentes, sob MIT.

---

## Suporte

- [whoop@mcp.ai](mailto:whoop@mcp.ai)
- [GitHub Issues](https://github.com/mcp-dir/whoop-mcp/issues)

## Licença

MIT, veja [LICENSE](LICENSE). O servidor hospedado em `api.mcp.ai/p_whoop` é proprietário; este repositório (manifestos, docs, skills) é MIT.
