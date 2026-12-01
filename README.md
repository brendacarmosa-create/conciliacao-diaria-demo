# Conciliação diária de baixas × créditos (demo)

Ferramenta em **HTML, CSS e JavaScript** que concilia, por dia e por modalidade, as **baixas** registradas no sistema com os **créditos** que caem no banco. No uso real, ela é feita **só para as contas do Banco do Brasil** e suas modalidades de arrecadação (BolePix, Pix puro, Convênio, Guias e outras). Ela monta uma tabela dinâmica que se colore sozinha, avisa atrasos, separa o que zerou para compensação e gera o relatório de diferenças num clique.

🔗 **Demonstração:** https://brendacarmosa-create.github.io/conciliacao.html

🤖 **Apresentação guiada:** ao abrir a demo, um robozinho apresenta a ferramenta como no vídeo da conciliação, com slides e 5 partes: conciliação manual (baixa em duplicidade + estorno), gatilho de atraso, consolidado (documentos para compensar na F.13 do SAP), retirada pelo financeiro e relatório de diferenças. Ele mexe na tela sozinho; no fim, o botão "Explorar a demo" libera a ferramenta para você usar.

> **Aviso:** implementação independente, feita para portfólio, com **dados 100% fictícios** gerados por script (Empresas Alfa, Beta e Gama, Banco Exemplo) e **regras genéricas**. Não representa dados, contas, regras nem processos de nenhuma empresa real.

![Tabela dinâmica](img/conciliacao-tabela.webp)

## O problema

Antes, a conciliação era montada à mão todo dia:

1. Extrair a transação **FBL3N** no SAP, com as contas juntas, mas **uma empresa de cada vez**.
2. Rodar uma **macro** que aplicava as fórmulas e gerava a tabela dinâmica.
3. **Marcar à mão** as células que zeravam, seguindo o fluxo de cada modalidade, porque a macro não conhecia as regras.
4. A **macro** trazia só os valores marcados para a guia **Consolidado**, de onde eu copiava os documentos para compensar na F.13 do SAP.
5. **Digitar o relatório de diferenças** e enviar no grupo.

Isso levava **cerca de 3 horas por dia**.

## A solução

| Etapa | Antes | Agora |
|---|---|---|
| Base | FBL3N extraída à mão, empresa por empresa, e lenta para carregar | Consulta salva no Power BI e exportada pelo Power Automate; no uso real, a página confere o arquivo a cada 2 minutos (na demo, os dados são fixos) |
| Conferência | Marcar célula por célula | Regras de float aplicadas sozinhas e cores: verde zerou, laranja repasse a maior, vermelho baixa a maior, amarelo aguardando crédito |
| Consolidado | Copiar os documentos que zeraram | Aba pronta com os documentos a compensar |
| Análise | Olhar tudo, inclusive o que já batia | Foco só na diferença entre baixa e crédito |
| Relatório | Digitado | Gerado num clique, por empresa e modalidade, com total |
| **Tempo** | **~3 h por dia** | **~1h30 por dia** |

### Resultado

⏱ **De 3 horas para 1h30 por dia, metade do tempo.** Não é mais preciso exportar a FBL3N, que demorava a carregar, e o que já está dentro das regras de float sai conciliado sozinho. O tempo vai todo para analisar as diferenças.

## Como a lógica funciona

1. **Classificação:** cada lançamento recebe uma modalidade pela chave de referência (baixas) ou pelo texto (créditos).
2. **Regras de float:** cada modalidade tem um prazo para o crédito do repasse cair depois da baixa (no mesmo dia ou em D+1, por exemplo). A baixa do dia D casa com os créditos dentro desse prazo. Fim de semana e feriado nacional vão para o próximo dia útil.
3. **Dias juntos:** se um dia não zera, a ferramenta tenta somar com até 2 dias seguintes (crédito que atrasou).
4. **Status:** zerado, baixa a maior, repasse a maior (pendente baixa ou chave presa) ou aguardando crédito. O último dia da base é tratado como incompleto.
5. **Alerta:** diferença recente em Boleto ou Pix aparece no topo e na célula (⚠).
6. **Marcações manuais:** Ctrl + clique soma células. Dá para marcar como conciliado, como pendente de baixa ou como **pendente de retirada pelo financeiro** (créditos que não são da empresa), com exportação em Excel. Tudo fica salvo no navegador.

![Relatório de diferenças](img/conciliacao-relatorio.webp)

## Casos de teste na base fictícia

- Pares que zeram no mesmo dia e em D+1
- Crédito que atrasou um dia (dias juntos)
- Crédito de terceiro, para retirada pelo financeiro
- Baixa sem crédito (baixa a maior) e crédito sem baixa (chave presa)
- Estorno que se anula, estorno sem par e crédito sem regra
- Baixa em duplicidade estornada no dia seguinte (conciliado manual)
- Liquidação de boleto e crédito de Pix a menor
- Repasse de convênio a maior (pendente de baixa)
- Devolução de Pix e tarifas de cobrança
- Feriado nacional no meio do período

## Tecnologias

HTML · CSS · JavaScript (sem framework) · [SheetJS](https://sheetjs.com/) para ler e gerar Excel · File System Access API para a atualização automática

Feito por **Brenda Carmosa** · [Portfólio](https://brendacarmosa-create.github.io) · [LinkedIn](https://www.linkedin.com/in/brenda-carmosa-30208b361/)
