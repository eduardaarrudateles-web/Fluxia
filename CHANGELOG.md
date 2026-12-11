# Changelog

Todas as mudanças do Fluxia ficam registradas aqui, da versão mais nova para a mais antiga.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Cada entrega sobe o último número (5.0.1, 5.0.2, 5.0.3...); o primeiro número só muda quando o grupo decidir que o Fluxia mudou de geração.
Cada pull request acrescenta sua linha em **Não lançado**; na release, essa seção vira a versão nova.
Ao publicar, atualize também `APP_VERSION` e `CHANGELOG` no início do script do Fluxia.

## [Não lançado]

### Novidades

### Melhorias

### Correções

## [6.0.0-prévia] - 2026-12-11

### Novidades
- Entrada refeita: Empresa tem só nome, funcionários e segmento. A área e o processo são escolhidos em Área e processo, no organograma e na arquitetura, depois de Organograma, Cadeia de valor e arquitetura e Cargos e funções.
- Vários processos na mesma empresa: cada processo guarda o próprio fluxo, as validações e a proposta. Outras análises desta empresa lista os processos já analisados, com o botão Abrir.
- O que a análise entrega: as entregas valem para todas as análises da empresa e ligam só as partes que usam.
- Quadro por pessoa, em Cargos e funções: código, cargo, área, jornada, ausências, horas extras e salário de cada pessoa.
- Dados de custos: encargos, adicional da hora extra, terceiros e DRE do mês de referência, com importação de planilha.
- Números de hoje com as abas Por pessoa e FTE, Capacidade e gargalos, Atividades fora dos fluxos e Custos.
- E agora?, no fim do Comparativo e proposta: seguir para a implantação deste processo ou analisar outro processo ou área.

### Melhorias
- Cada passo abre com o título, a descrição e as partes em cards numerados; o menu lateral mostra os 7 passos e os Materiais de apoio.
- Entrevistas e documentos ficam com o processo em análise quando são enviados; o processo de cada um pode ser trocado na lista.
- Turnos, sistemas, entrevistados e objetivo ficam guardados com cada processo.
- Cargos sem entrevista mostra só os cargos da área, da área superior, das áreas irmãs e das raias do mapa.
- O SIPOC saiu dos tipos de documento: o escopo do processo vem do DEIP.
- A FLUX, assistente de IA, saiu do Fluxia: não há mais botão Pedir à FLUX, chave de API, pré-análise com IA nem perguntas geradas por IA. Os dados da análise não saem do navegador. A chave guardada por versões anteriores é apagada ao abrir.
- O quadro Mudar o fluxo por texto saiu da validação do AS-IS e do TO-BE: o fluxo é editado pelo desenho, pela barra acima dele e pelas tabelas. O editor abre no Desenho guiado.
- O roteiro da entrevista continua com Ajustar o roteiro, que entende pedidos simples sem IA.
- Editor de fluxo: zoom no desenho (−, + e Ctrl + roda do mouse) e o botão Recolher painel, que dá a largura toda ao desenho.
- O menu mostra só o nome Fluxia.

## [5.0.9] - 2026-12-02

### Novidades
- FLUX, a agente do Fluxia, em todas as fases: o botão Pedir à FLUX abre um chat que edita a plataforma inteira só pela mensagem. Dados da área, perguntas do roteiro, etapas, tempos, frequência, sistemas, decisões e responsáveis do AS-IS e do TO-BE, o que automatizar ou apoiar com software, volume, salários, encargos, premissas, validações, navegação e o relatório. Vários pedidos numa mensagem, um por linha.
- Valor em reais no Resultado: informe o salário de cada função e os encargos; o Fluxia calcula o custo-hora de cada uma e mostra o valor economizado por mês e por ano, além das horas e da capacidade liberada. O relatório em Word traz a mesma conta.
- A FLUX agora é ela: todos os textos tratam a agente no feminino.

### Melhorias
- O que a FLUX não tem como fazer agora (fase travada, TO-BE que ainda não existe) é explicado na hora, sem mandar o pedido para a IA.
- Editor livre: clicar numa forma que já está selecionada a mantém selecionada, e o Delete e os atalhos continuam à mão.
- Ao abrir o editor livre, a área de desenho vem inteira para a tela.

### Correções
- Transformar uma decisão em tarefa tirava a pergunta, mas deixava o ponto de interrogação no nome.

## [5.0.8] - 2026-12-02

### Novidades
- Validação com a FLUX primeiro: escreva a mudança, a FLUX edita o fluxo, pinta de laranja o que mudou e pergunta se ficou certo. Se não ficou, "Desfazer e editar à mão" volta ao estado anterior e abre a edição manual. Vale no AS-IS e no TO-BE.
- Apagar ligação ou etapa pela barra: clique numa seta ou numa etapa (no desenho guiado ou no editor livre) e use Apagar ou a tecla Delete.
- Botão Salvar alterações: mostra a hora do último salvamento, confere o fluxo e leva direto à validação; se houver erro, abre a Revisão BPMN.
- Tela cheia para editar o fluxo, com o painel da etapa ao lado. Esc volta.

### Correções
- Refazer o mapeamento e Refazer o TO-BE descartavam tudo sem volta; agora dá para desfazer logo em seguida.

## [5.0.7] - 2026-12-02

### Melhorias
- Nos diagnósticos AS-IS e TO-BE, que só mostram o desenho, o botão Editar o fluxo e um clique no desenho levam direto à edição, na validação.
- Se o editor livre (BPMN) não conseguir abrir o fluxo, o Fluxia volta sozinho ao desenho guiado em vez de deixar a tela vazia.

## [5.0.6] - 2026-12-02

### Novidades
- Demonstração guiada, no menu Ferramentas e no passo 1: o Fluxia faz um mapeamento completo na tela, fase por fase, e a pessoa clica em cada etapa para ver o que acontece. Dois casos: contas a pagar e carga garantida de um varejo.

### Melhorias
- Sugestões de TO-BE para abastecimento de lojas: cálculo da carga no ERP, relatório automático, sugestão publicada para as lojas, separação e conferência com coletor, recebimento pela nota eletrônica e registro de divergência no sistema.

### Correções
- A leitura da entrevista repetia a mesma decisão para quem falava depois de uma pergunta do tipo "e se...?" (ex.: "O CD não tiver o produto?" aparecia 5 vezes).
- A resposta a "onde vocês mais perdem tempo?" virava uma etapa do processo, com um responsável inventado; agora vai para os problemas citados.

## [5.0.5] - 2026-12-02

### Melhorias
- Sugestões do TO-BE com nome próprio para pedir e aprovar pagamento, conferir saldo, programar pagamentos, baixar o retorno do banco e enviar comprovante.
- Etapas incluídas ou renomeadas na validação do AS-IS também recebem sugestão de automação no TO-BE.
- A simulação do TO-BE mostra o tempo das pessoas no cenário esperado e não conta o Sistema como troca de responsável.

### Correções
- A FLUX não entendia "se X for Não, vai para Y" quando o nome da decisão tinha "tiver" ou "for" (ex.: "Não tiver pedido?").
- Depois de validar o AS-IS ou o TO-BE, aparecia o texto "nullnull" ao lado da validação.

## [5.0.4] - 2026-12-02

### Novidades
- Editor de fluxo no AS-IS e no TO-BE: barra com Tarefa, Decisão, Fim e Excluir, tecla Delete, e dois modos (desenho guiado e editor livre BPMN, que passa a abrir por padrão).
- Simular: percorre o processo do início ao fim, perguntando a resposta em cada decisão, e soma o tempo de trabalho, as trocas de responsável e o retrabalho; mostra onde o processo trava.
- Ver todos os caminhos: lista cada caminho possível com etapas, tempo e trocas, e destaca o mais demorado e os que travam.
- Revisão BPMN: confere o fluxo com as regras de um especialista (início e fim, etapas soltas, decisões como pergunta com saídas rotuladas, verbo nas tarefas, vai e volta entre responsáveis) e corrige vários pontos com um clique.

## [5.0.3] - 2026-12-03

### Novidades
- FLUX, a agente de IA do Fluxia: com o Fluxia publicado no claude.ai, ela já vem conectada e usa o Claude da plataforma com a conta de quem usa, sem chave. Cada pessoa autoriza uma vez.
- O que as regras não entendem vai direto para a FLUX, no roteiro e na edição do fluxo, sem copiar e colar.
- Setor fora do banco ganha perguntas da FLUX assim que a pessoa sai do campo.

### Melhorias
- Downloads pelo recurso da plataforma; o .bpmn vai dentro de um .zip, porque a plataforma não aceita .bpmn direto.
- Modelador BPMN com o visual embutido no arquivo, para funcionar na página publicada.
- Tema escuro segue o do sistema.
- Fora do claude.ai, a FLUX usa a chave própria ou o pedido copiado, como antes.

## [5.0.2] - 2026-12-03

### Novidades
- Perguntas-chave na hora: ao digitar o setor, o passo 1 mostra as perguntas que não podem faltar na entrevista, com botão para copiar. O Word do roteiro começa por elas.
- Com a IA conectada, um setor fora do banco ganha perguntas próprias assim que a pessoa sai do campo.

### Melhorias
- Banco de perguntas passa de 11 para 25 setores: jurídico, contratos, facilities, qualidade, manutenção, produção e PCP, controladoria, crédito e cobrança, cadastro, comércio exterior, e-commerce, segurança do trabalho, treinamento e licitações.
- O campo do setor sugere os 25 setores enquanto a pessoa digita.

## [5.0.1] - 2026-12-03

### Novidades
- Assistente do roteiro no passo 1: ajusta as perguntas da entrevista por pedido em português (focar em temas, incluir, reescrever ou retirar perguntas, roteiro curto), com Desfazer. O que ele não entende vai para uma IA.
- Botão Gerar perguntas com IA: perguntas específicas da área, sem repetir as que o roteiro já tem.

### Melhorias
- O roteiro muda sozinho com o que é digitado: áreas fora do banco ganham perguntas com o nome da área; o processo em foco e os sistemas entram nas perguntas; 15 temas (aprovações, prazos, pagamentos, qualidade e outros) entram quando a área ou o foco citam o assunto.
- As perguntas mostram o código (como C04) e podem ser retiradas com um clique; as essenciais ficam sempre.
- O arquivo do app passa a se chamar fluxia.html em todas as versões; a versão fica na tag e no próprio app.

## [5.0.0] - 2026-12-01

### Novidades
- Modelador BPMN (bpmn.io) dentro das validações AS-IS e TO-BE: paleta, arrastar e soltar, ligar e renomear; cada mudança entra no fluxo na hora.
- Assistente "Diga o que quer mudar": entende pedidos em português para incluir, excluir, renomear, mudar de responsável ou de lugar, ligar etapas e definir caminhos de decisão. O que ele não entende vai para uma IA (copiando o pedido ou, com chave da API, direto no app).
- Tela Versões e novidades no menu, com aviso na primeira abertura de uma versão nova.

### Melhorias
- Tarefas de usuário (feitas com sistema) e de serviço (automatizadas) no desenho e no arquivo .bpmn.
- O .bpmn leva a descrição, o sistema e o tempo de cada etapa, e informa a versão do Fluxia que o gerou.
- O relatório em Word e o POP informam a versão do Fluxia no rodapé.
- As bibliotecas de Word carregam sem travar a abertura da página.

### Correções
- Na tela do POP, os botões Baixar .bpmn e Baixar imagem exportavam o fluxo do mapeamento em vez do fluxo do POP.
- Quando o navegador não conseguia salvar o rascunho (espaço cheio), nada avisava. Agora aparece um aviso.

## [4.0.0] - 2026-11-19 (reconstruída)

### Novidades
- Nome Fluxia e nova identidade visual.
- Mapeamento em 6 passos, com validação editável do AS-IS e do TO-BE.
- Leitura automática da transcrição, sem IA.
- Leitura de SIPOC, DEIP, cadeia de valor e árvore de processos.
- Relatório do mapeamento em Word e POP a partir de uma entrevista sem IA.

## [3.0.0] - 2026-11-05 (reconstruída)

### Novidades
- Mapeamento de área em 3 passos (entrada, diagnóstico e resultado): questionário por área, leitura das respostas, AS-IS, TO-BE e cálculo de horas economizadas.

## [2.0.0] - 2026-10-22 (reconstruída)

### Novidades
- Fluxograma BPMN no POP, com download .bpmn e imagem.
- Oportunidades de automação e cálculo do ganho de tempo.
- Pendências para confirmar com o entrevistado.

### Melhorias
- Novo formato do rascunho salvo (v2).

## [1.0.0] - 2026-10-08 (reconstruída)

### Novidades
- Gerador de POP: sobe a transcrição do Teams (.vtt ou .docx), copia o pedido para a IA, recebe a resposta colada e monta o POP para baixar em Word.

<!-- As versões 1.0.0 a 4.0.0 foram reconstruídas a partir de pistas no código (nome antigo "Gerador de POP", rascunhos v1 e v2, mapeamento que já teve 3 passos). Confirmem com os arquivos e commits antigos. -->
