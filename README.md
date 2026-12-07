# Fluxia

Mapeamento de processos a partir de entrevistas: o Fluxia lê a transcrição do Teams e os documentos da área, monta o fluxo de hoje (AS-IS) e o proposto (TO-BE) em BPMN, calcula as horas economizadas com automação e entrega o relatório em Word.

**Versão atual:** 5.0.9 · **Abrir o app:** [Fluxia no claude.ai](https://claude.ai/artifact/8wuX8V6wU19LqDJjNgtwuK)

## Como usar

1. Abra o Fluxia publicado no claude.ai. Lá a FLUX, a agente de IA do app, já vem conectada: cada pessoa autoriza uma vez e o uso sai da própria conta.
2. Ou baixe o `fluxia.html` deste repositório e abra no navegador. Funciona sem instalar nada; fora do claude.ai, a FLUX copia os pedidos para colar num chat de IA.
3. Para testar, use "Usar uma entrevista de exemplo" no passo 1 e clique em Analisar e mapear.
4. Ou abra o `fluxia-exemplo-carga-garantida.html`: um mapeamento completo de carga garantida num varejo, com as 6 fases preenchidas e validadas.

## A FLUX

A FLUX é a agente de IA do Fluxia. O botão **Pedir à FLUX**, no canto da tela, abre um chat que edita a plataforma inteira só pela mensagem, em qualquer fase. Alguns pedidos:

- `área é Contas a pagar` · `funcionários são 12` · `inclua a pergunta: Quem aprova acima de R$ 50 mil?`
- `inclua a tarefa "Conferir o lacre" depois de Conferir a carga, feita pela Expedição` · `tempo de Conferir o lacre é 5 min`
- `no TO-BE automatize Conferir com o estoque do CD` · `software de Corrigir a separação é WMS do ERP`
- `salário de Expedição é 3200` · `encargos de 80%` · `valide o AS-IS com Paulo Reis, planejamento` · `baixe o relatório`

Vários pedidos numa mensagem, um por linha. O que as regras não entendem vai para a IA, que devolve os pedidos em forma simples, e a FLUX os executa. Toda mudança pode ser desfeita.

## Resultado em horas e em reais

No Resultado, informe o salário médio de cada função e os encargos (70% por padrão). O Fluxia calcula o custo-hora de cada uma e mostra as horas e o valor economizados por mês e por ano, nos cenários conservador e esperado.

## O que tem aqui

| Arquivo | Para que serve |
| --- | --- |
| `fluxia.html` | O app inteiro, num arquivo só |
| `fluxia-exemplo-carga-garantida.html` | O app com um mapeamento completo de exemplo |
| `CHANGELOG.md` | O que mudou em cada versão |
| `Fluxo de desenvolvimento.bpmn` | Como um item anda na sprint, do backlog à release |
| `.github/` | Modelos de pull request e de issue |

## Como trabalhamos

Scrum com sprints de 2 semanas, que terminam na quinta-feira. Ninguém commita direto na `main`: todo código entra por pull request na `develop`, revisado pelo ciclo (Pedro revisa Antonio, Antonio revisa Eduarda, Eduarda revisa Pedro). Cada entrega sobe o último número da versão (5.0.1, 5.0.2, 5.0.3...).

As regras completas estão no documento [Metodologia de desenvolvimento do Fluxia](https://claude.ai/artifact/BEvh2FR72f25aEixn8dEH6), revisado toda quinta.

## Time

Pedro, Antonio e Eduarda. Os três desenvolvem; Product Owner, Scrum Master e Qualidade e documentação giram a cada sprint.
