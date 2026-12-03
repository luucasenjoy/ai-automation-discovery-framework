# Blueprint de referência · Conferência de lotes

**Decisão preliminar:** testar automação determinística da conferência por empresa. Confiança alta na natureza da regra, média na viabilidade do piloto. Escopo de execução limitado à conferência e à preparação da revisão.

## Fonte e processo atual

E01, operação: “Cada semana conferimos 120 lotes. Levamos seis minutos por lote para cruzar o índice CSV com os PDFs da pasta de leitura.”

E02, operação: “Se faltar um PDF, o lote da empresa fica pendente. As demais empresas seguem. Só a supervisora libera o envio.”

A operação recebe o índice, localiza os PDFs e verifica a completude por empresa. Se faltar um documento, mantém aquele lote pendente. Os lotes completos seguem para a supervisora. O canal de envio e a frequência de faltas precisam de confirmação.

## Escopo proposto e evidências

| Evidência | Regra confirmada | Requisito proposto | Critério de aceite |
|---|---|---|---|
| E02, primeira e segunda frases | RN-001 · Isolar a pendência por empresa | RF-001 · Must · Cruzar o índice com os arquivos e produzir um resultado por empresa | CA-001 · Dados dois lotes e um PDF ausente no primeiro, ao conferir o índice, somente o primeiro fica pendente. |
| E02, última frase | RN-002 · A supervisora autoriza o envio | RF-002 · Must · Entregar a lista de lotes completos para revisão | CA-002 · Dado um lote completo sem liberação, ao concluir a conferência, ele aparece para revisão e nenhum envio ocorre. |

**Arquitetura proposta.** A leitura do CSV e da pasta alimenta uma conferência determinística. A saída identifica empresa, documentos encontrados e faltantes. A supervisora recebe os lotes elegíveis. Propor registro da execução para auditoria. Autenticação, retenção e chaves de correspondência estão a validar.

**Erro técnico proposto.** Se a pasta estiver indisponível, registrar falha de leitura e interromper a conferência. Um teste deve distinguir indisponibilidade de um PDF realmente ausente.

## Valor, risco e próxima decisão

O esforço bruto é 120 × 6 ÷ 60 = 12 horas por semana. A economia depende do tempo de revisão e da manutenção. A entrevista não identifica custo de implantação ou economia realizada. A associação de um arquivo à empresa errada é um risco operacional. Probabilidade em aberto. Comparar o resultado com a revisão humana antes de ampliar o piloto.

**Viabilidade preliminar.** Padronização 4/5 (E02), frequência 4/5 (ciclo semanal, E01), disponibilidade de dados 3/5 (duas fontes conhecidas, E01, chave por validar). A classificação relativa do volume, o impacto líquido, a viabilidade técnica, a complexidade e o risco quantitativo carecem de base comparativa. Risco e complexidade crescentes desfavorecem a adoção.

**Próxima decisão.** Operação e supervisão devem confirmar a chave do índice e revisar uma amostra contendo lotes completos, incompletos e indisponibilidade da pasta. Um piloto pode medir minutos por lote, divergências e tempo de revisão.
