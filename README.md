# AI Automation Discovery Framework

**Uma entrevista de negócio é suficiente para recomendar automação?** Neste projeto, duas equipes relatam o mesmo volume de trabalho e usam os mesmos arquivos. Uma tem uma regra para documentos faltantes. A outra precisa decidir quem pode liberar um lote incompleto. Essa única diferença muda o que pode ser especificado para desenvolvimento.

**[Experimentar a demonstração](https://luucasenjoy.github.io/ai-automation-discovery-framework/)**

## Como usar

1. Escolha uma das cinco entrevistas sintéticas. Comece pelos dois casos de lotes. Leia as falas antes de revelar a recomendação.
2. Abra a decisão e siga a relação entre a evidência E02, a regra ou lacuna, o requisito proposto e seu teste de aceite.
3. Para outra entrevista, cole uma transcrição fictícia no campo ao final da demonstração e baixe a instrução com o prompt v1.0. Execute no modelo de sua escolha e revise a saída com o dono do processo.

A demonstração exibe análises de referência e prepara a instrução localmente. Para executar offline, abra index.html no navegador.

## O que comparar

| Caso | Decisão esperada | Evidência decisiva |
|---|---|---|
| Lotes com regra aprovada | Automação determinística | A falta de um PDF bloqueia apenas a empresa afetada. |
| Lotes com regra em aberto | Discovery pendente | O negócio ainda precisa decidir sobre envio parcial. |
| Pesquisa em acervo técnico | Agente de IA | O resultado de cada busca orienta a escolha da próxima fonte ou pergunta. |
| Triagem de trocas | Híbrida | A IA interpreta o texto, a pessoa confirma o código e a regra controla a abertura do protocolo. |
| Revisão anual de catálogo | Manter manual | Só a manutenção estimada supera o esforço bruto anual. |

## Materiais reutilizáveis

- [Método e rubrica de avaliação](framework/metodo.md)
- [Prompt de discovery v1.0](prompts/discovery-v1.0.md)
- [Entrevistas e referências em JSON](examples/casos.json)
- [Blueprint preenchido e critérios de aceite](examples/blueprint-lotes.md)
- [Modelo de Solution Blueprint](templates/solution-blueprint.md)

Os exemplos e valores são sintéticos. O framework é independente de fornecedor. A recomendação de classe e a autorização para executar ações são decisões distintas.

**Lucas Galvão** · [Portfólio](https://github.com/luucasenjoy) · [Licença Apache 2.0](LICENSE)
