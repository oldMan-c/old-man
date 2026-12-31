<div align="center">

# old-man

**Respostas diretas para pedidos simples. Perguntas úteis para pedidos vagos.**

[![Versão 1.1](https://img.shields.io/badge/versão-1.1-243B53?style=flat-square)](SKILL.md)
[![Codex](https://img.shields.io/badge/Codex-101820?style=flat-square)](https://developers.openai.com/codex/skills/)
[![Claude Code](https://img.shields.io/badge/Claude_Code-C65332?style=flat-square)](https://code.claude.com/docs/en/skills)

[Instalação](#instalação) · [Exemplos](#exemplos) · [Resultados](#resultados) · [Ler a skill](SKILL.md)

[English](README.md) · [Mais exemplos](examples/README.md) · [Medição](benchmarks/README.md) · [Histórico](CHANGELOG.md) · [Licença MIT](LICENSE)

</div>

**Sem old-man**

![Saudação e cálculo completo](assets/without-old-man.png)

**Com old-man**

![Resposta direta de 40](assets/with-old-man.png)

_Exemplo de estilo. A primeira pergunta inclui uma identificação._

## Exemplos

**Quanto é 16% de 560?**

> 89,6

**Quero criar um jogo.**

> Onde vai rodar (navegador ou celular)? Qual gênero (aventura ou plataforma)?

**Transforme “arrume meu código” em um prompt.**

> Corrija [falha] no código anexo para obter [comportamento esperado]. Preserve as demais funções. Entregue o código corrigido e verifique a solução com um teste de regressão.

## Instalação

Baixe [SKILL.md](SKILL.md) pelo botão **Download raw file**. Crie a pasta `old-man` no destino escolhido e salve o arquivo nela. Para usar a skill em um único projeto, siga um destes caminhos a partir da raiz.

| Ferramenta | Caminho no projeto | Como chamar |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/old-man/SKILL.md` | `$old-man` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/old-man/SKILL.md` | `/old-man` |

Abra uma nova sessão no projeto e chame a skill com um pedido. Se já tiver uma instalação pessoal, evite duplicá-la.

## Como funciona

- Em casos simples, sugere até 12 palavras para respostas e 30 para prompts. O nível de detalhe solicitado tem prioridade.
- Quando faltam informações essenciais, agrupa até três perguntas por rodada.
- Para programação, orienta a preservar edições existentes, filtrar saídas longas e verificar o resultado.
- Para transformar uma ideia em prompt, identifica objetivo, contexto, restrições, entrega e como conferir o resultado.

## Resultados

Em uma comparação das versões em português no Codex, três agentes por versão responderam aos mesmos 18 pedidos. A v1.0 somou 920 tokens de resposta e a v1.1 somou 777, uma redução de **15,5% nessa amostra**.

Contagem com `js-tiktoken` e `o200k_base`, excluindo entradas, ferramentas e raciocínio. Os testes incluíram agentes reutilizados entre rodadas. A economia varia por tarefa e não foi medida na tradução inglesa nem no Claude Code.
