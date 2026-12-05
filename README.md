# exigencia-de-evidencia

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Raciocínio e decisão**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Recusa aceitar um gargalo enquanto for percepção: pergunta "qual dado sustenta isso?" e devolve a lista exata dos números a levantar (conversão por etapa, margem por produto, CAC × LTV, ocupação comercial), onde buscar cada um e o que fazer enquanto não existem.

**Quando usar.** Use quando o usuário afirmar diagnóstico sem número ("o problema é o comercial", "falta tráfego", "o mercado está ruim", "acho que o gargalo é…") ou pedir "que números eu preciso", "como comprovo isso".

**Quando não usar.** NÃO use para executar a consulta (`dados-e-metricas`), ler material qualitativo (`sintese-de-pesquisa`) nem estruturar decisão, viés ou causa × correlação (`pensamento-critico`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Cole a afirmação do diagnóstico como foi dita ('o problema é o comercial').
2. Informe quais dados já existem; a skill não aceita percepção como fato.
3. Receba a lista dos números a levantar, onde buscar cada um e o que fazer enquanto não existem.
4. Traga os números de volta para a triagem ou para a análise.

## Exemplo

**Pedido ao agente:**

> Acho que falta tráfego na minha loja de cosméticos em Lima; as vendas caíram.

**O que você recebe:**

Afirmação classificada como relatada. Dados exigidos: conversão por etapa do funil, ticket e margem por produto, ocupação do atendimento, origem das vendas por mês. Para cada um: fonte provável, como extrair e o que decidir enquanto faltam (não comprar mídia ainda).

## O que vem no repositório

```
SKILL.md
references/
  interface.md
```

## Configuração

## Contexto do projeto

Esta skill é método puro: não depende de dado do seu negócio e não pede arquivo de contexto.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-exigencia-de-evidencia
cd skill-exigencia-de-evidencia
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `exigencia-de-evidencia` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`arquitetura-de-receita`](https://github.com/clubmartech/skill-arquitetura-de-receita)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`sintese-de-pesquisa`](https://github.com/clubmartech/skill-sintese-de-pesquisa)
- [`triagem-de-restricao`](https://github.com/clubmartech/skill-triagem-de-restricao)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
