# Fluxia

Mapeamento de processos a partir de entrevistas: o Fluxia lê a transcrição do Teams e os documentos da área, monta o fluxo de hoje (AS-IS) e o proposto (TO-BE) em BPMN, calcula as horas economizadas com automação e entrega o relatório em Word.

**Versão atual:** 6.0.0-prévia · **Abrir o app:** [Fluxia no GitHub Pages](https://eduardaarrudateles-web.github.io/Fluxia/)

## Como usar

1. Abra o Fluxia pelo link acima, ou baixe o `fluxia.html` deste repositório e abra no navegador. Funciona sem instalar nada.
2. Para conhecer o Fluxia, abra a **Demonstração guiada**, em Materiais de apoio: ela faz um mapeamento completo de exemplo, passo a passo.
3. Para uma análise real, comece pela **Entrada**: empresa, organograma, cargos, a área e o processo, as entrevistas e os documentos. Os 7 passos aparecem no menu lateral.

## Sem IA

Desde a 6.0.0, o Fluxia não usa IA: a FLUX saiu, junto com a chave de API, a pré-análise com IA e as perguntas geradas por IA. Os dados da análise não saem do navegador.

- O fluxo é editado pelo desenho, pela barra acima dele (Tarefa, Decisão, Paralela, Parada, Fim, Apagar), pelas tabelas de etapas e de ligações ou pelo editor livre (BPMN).
- O editor tem zoom (−, + e Ctrl + roda do mouse) e o botão **Recolher painel**, que dá a largura toda ao desenho.
- O roteiro da entrevista aceita pedidos simples em **Ajustar o roteiro**, por regras.

## Resultado em horas e em reais

No Resultado, informe o salário médio de cada função e os encargos (70% por padrão). O Fluxia calcula o custo-hora de cada uma e mostra as horas e o valor economizados por mês e por ano, nos cenários conservador e esperado.

## O que tem aqui

| Arquivo | Para que serve |
| --- | --- |
| `fluxia.html` | O app inteiro, num arquivo só |
| `CHANGELOG.md` | O que mudou em cada versão |
| `Fluxo de desenvolvimento.bpmn` | Como um item anda na sprint, do backlog à release |
| `.github/` | Modelos de pull request e de issue |

## Como trabalhamos

Scrum com sprints de 2 semanas, que terminam na quinta-feira. Ninguém commita direto na `main`: todo código entra por pull request na `develop`, revisado pelo ciclo (Pedro revisa Antonio, Antonio revisa Eduarda, Eduarda revisa Pedro). Cada entrega sobe o último número da versão (5.0.1, 5.0.2, 5.0.3...).

As regras completas estão no documento [Metodologia de desenvolvimento do Fluxia](https://claude.ai/artifact/BEvh2FR72f25aEixn8dEH6), revisado toda quinta.

## Time

Pedro, Antonio e Eduarda. Os três desenvolvem; Product Owner, Scrum Master e Qualidade e documentação giram a cada sprint.
