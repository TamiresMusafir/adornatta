# AV2 de GPTI

Repositório: https://github.com/TamiresMusafir/adornatta

A nota abaixo soma os três relatórios e o termo de encerramento. A nota é do grupo.

| Aluno | Nota |
| --- | ---: |
| Fernando Lira Barbosa | 84/100 |
| Matheus Dinis Francellino | 84/100 |
| Gabriel Felipe Martins da Silva | 84/100 |
| Igor Roberto da Silva Tabelini | 84/100 |

| Relatório | Arquivo | Nota |
| --- | --- | ---: |
| Status Report 1 | `GPTI_docs/status_report1.md` | 21/25 |
| Status Report 2 | `GPTI_docs/status_report2.md` | 23/25 |
| Status Report 3 | `GPTI_docs/status_report_3.md` | 23/25 |
| Termo de encerramento | `GPTI_docs/termo-de-encerramento-adornatta.md` | 17/25 |

## Status Report 1 — 21/25

São 3 pontos de data e período, 3 de situação geral, 5 de escopo do marco 1, 4 de requisitos, 3 de questões e mudanças e 3 de próximas ações.

**O que custou pontos.** Situação geral, 1 ponto. A seção 2 classifica o projeto como "AMARELA — escopo" e mostra os fatos (back-end `json-server`, sem pagamento homologado, sem aceite). Mas o relatório não diz se recomenda aceitar ou não a entrega. A seção 6 só pede ao patrocinador que escolha entre "aceite parcial, recusa ou aceite condicionado". Faltou a frase de vocês: "recomendamos aceitar com as condições X e Y", por exemplo.

Escopo do marco 1, 3 pontos. A base de verificação (seção 1) cita código, `db.json`, manuais e build de produção, mas não registra que vocês rodaram a aplicação e percorreram os fluxos. O pacote 1.2.4 admite "sem roteiro formal de demonstração". Por isso há pacotes marcados como Verificado sem o teste que o dicionário pede: 1.2.3 ("falta teste registrado de tentativa de acesso do cliente ao painel") e 1.7.3 ("teste independente de cadastro, escolha e pedido não foi registrado"). O próprio Report 2 rebaixou 1.2.3, 1.7.1, 1.7.2 e 1.7.3. A qualidade do que foi entregue (defeitos, comportamento em celular) não aparece, e o relatório não confere se algum pacote previsto sumiu. O certo era rodar o software, anotar o resultado de cada critério e só então marcar Verificado.

**O que ficou bom.** A tabela da seção 3 percorre os 40 pacotes do dicionário e separa "verificado", "pendente" e "não demonstrado", com a janela prevista para cada pendência. As próximas ações têm responsável, prazo e o que o patrocinador precisa decidir.

**Para melhorar.** A seção 4 é uma lista de requisitos por tema ("parte de RF-05", "parte de RF-06/RF-09"). Uma matriz de rastreabilidade com requisito, pacote, critério e situação, limitada ao marco 1, é mais fácil de conferir. As questões da seção 5 não têm dono nem data. Vale dar um nome a cada uma desde o primeiro relatório, como vocês fizeram a partir do Report 2.

## Status Report 2 — 23/25

São 4 pontos de escopo, 6 de prazo, 7 de custo, 3 de recursos e 3 de decisão.

**O que custou pontos.** Custo, 2 pontos. As horas anteriores à medição não foram reconstituídas por atividade. A seção 1 diz que "as semanas de 25/08 a 11/10 não foram medidas e não serão reconstituídas". Com isso, o CR acumulado, o VC, o IDC e o ENT ficaram "não calculáveis" (seções 7 a 9). O critério aceita reconstituir essas horas como o planejado, desde que o texto diga, em cada atividade, que semana foi reconstituída e com que premissa. Assim a conta fecharia.

**O que ficou bom.** O valor agregado está por atividade, com uma só regra escrita (50/50), VP calculado por janela e exemplo de conta. VPr e IDP saem de totais com origem, e o EPT tem fórmula e premissa. As decisões D1 a D5 trazem opções com efeito em horas e no marco 2, e o caminho crítico mostra por que o marco 2 cai em 05/01/2027.

**Para melhorar.** No cronograma, quase todas as atividades da PSW estão com responsável "A definir (PSW)". O cronograma fica mais útil com uma pessoa em cada linha, mesmo que provisória. As datas reais das atividades concluídas vêm da premissa 1 (início igual ao planejado e fim em 06/10), não dos commits. O commit da lista de desejos, por exemplo, é de 02/10. Dado assumido como real pode estar errado. Quando houver commit, usem a data dele. Na seção 10, as horas da PSW aparecem como "4 (média)" para cada pessoa. A média esconde quem trabalhou.

## Status Report 3 — 23/25

São 7 pontos de escopo, prazo e custo, 6 de partes interessadas, 4 de comunicações e 6 de riscos.

**O que custou pontos.** Comunicações, 2 pontos. A tabela 2.1 tem quase todas as linhas com "Sem registro" no envio e no recebimento. A única marcada como feita, a cobrança de insumos à Adornatta, está "Feita; data não registrada". Não há ata nem mensagem enviada que prove a comunicação. O certo era juntar, para cada mensagem do plano, o envio (e-mail, ata, comentário no PR) com data, destinatário e a resposta recebida.

**O que ficou bom.** A seção 3 atualiza o escopo pacote a pacote e não promove 1.5 a verificado só porque o código existe. A seção 7 transforma o que vocês viram na verificação em problemas de qualidade com ID e ação (QL-01 a QL-11). O registro de riscos da seção 6 diz a situação de cada risco e a resposta executada, como em R-4 (bcrypt, JWT e teste de segurança aprovado no PR #10).

**Para melhorar.** Na seção 4.2, só VP, VA e IDP foram reestimados. CR, VC, IDC, ENT e EPT "não foram recalculados", e a previsão do marco 2 também não. Sem apontamento, a conta fica parada desde o Report 2. Na seção 2, a posição atual da maioria das pessoas é "Não avaliável", inclusive a dos quatro gerentes. O relatório pede um plano de ação para cada pessoa e a prova de que ele foi executado. Nos riscos, falta dizer quanto da reserva foi consumido e quanto resta, e várias respostas continuam só propostas ("Resposta proposta", "execução não demonstrada").

## Termo de encerramento — 17/25

As duas portas passam. A seção 7 traz as lições aprendidas (LA-01 a LA-12). A seção 10 tem o campo do patrocinador: no cabeçalho `| Papel | Nome | Assinatura | Data |`, a linha "Patrocinador — assino aqui para encerrar o projeto | Prof. Diogo Silveira Mendonça", com assinatura e data em branco.

São 5 pontos do termo de abertura, 4 das seis áreas, 1 do que ficou de fora, 2 de desempenho e arquivo e 5 de lições.

**O que custou pontos.** Seis áreas, 2 pontos, na parte de riscos. A seção 4.5 diz que "Nenhum risco aberto foi encerrado com evidência; apenas R-5 está fechado". R-1, R-2, R-3, R-6, R-10 e R-11 seguem em aberto, e os outros só têm "destino proposto". No encerramento, cada risco precisa sair fechado: ocorreu e foi tratado, não ocorreu ou foi transferido a alguém que aceitou.

O que ficou de fora, 3 pontos. As retiradas RET-A, RET-B e RET-C1 a RET-C3 foram "Determinada[s] pela gerência em 28/11" e seguem "aguarda[ndo] autorização" (seção 5.1). A linha de base não mudou, e o tipo de encerramento da seção 1 está em branco. Assim, os pacotes 1.3.7, 1.5.6 e 1.8.1 a 1.8.4 não saem por solicitação de mudança aprovada nem são cancelados pelo termo. O certo era o termo registrar cada item que ficou de fora, com a condição em que ficou e a causa, ou trazer a solicitação de mudança aprovada.

Desempenho e arquivo, 3 pontos. A seção 8 diz que todos os documentos vivos estão "atualizados e versionados no repositório", mas vários links da seção 9 não abrem. `resultado_testes.md` e a pasta `evidencias-testes/` não estão no repositório. O link do Termo de Aceite aponta para "Termo de Aceite - Adornatta - revisado.md", e o do termo de abertura para `TERMO_E_BUSINESS_CASE_ADORNATTA_GRUPO_A.md`. Na `main`, esses documentos estão com outros nomes. O mesmo vale para o plano v2, o dicionário e a declaração de escopo "revisados", o `status-report-3-revisado.md` e os manuais "revisado". Sem os resultados e as evidências dos testes de 29/11, as afirmações de qualidade da seção 4.4 não podem ser conferidas.

**O que ficou bom.** A seção 2.2 confronta cada objetivo e critério do termo de abertura com o resultado e a causa. As lições são do grupo e têm fato com data e commit, causa e uso. A LA-05, por exemplo, liga o merge `5c7d320` e o commit `60cb5b8` à instalação quebrada e propõe revisão obrigatória antes do merge.

**Para melhorar.** Na seção 4.3, o custo estimado (3 h por semana mais 2 h por commit) é uma premissa, não custo real. Vocês avisam isso, e é melhor manter o aviso do que tratar a estimativa como dado. O apontamento semanal desde o início evitaria essa estimativa. A tabela de comunicações da seção 4.6 também está quase toda "Sem registro", o mesmo problema do Report 3. Nas lições, as causas aparecem como "hipótese". Vale confirmar a causa com a equipe antes de fechar o termo.
