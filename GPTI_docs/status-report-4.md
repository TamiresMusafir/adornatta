# Status Report 4 — Loja Virtual Adornatta

## 0. Identificação e base do relatório

- **Projeto:** Loja Virtual Adornatta.
- **Patrocinador:** Diogo Silveira Mendonça.
- **Gerentes (GPTI):** Fernando Lira Barbosa, Gabriel Felipe Martins da Silva, Igor Roberto da Silva Tabelini e Matheus Dinis Francellino.
- **Data de emissão e de corte:** 29/11/2026. Último commit da `main`: `60cb5b8` (28/11), o mesmo publicado no GitHub nessa data.
- **Período coberto:** 17/11/2026 a 29/11/2026, continuação do [Status Report 3](status-report-3-revisado.md) (corte em 16/11/2026).
- **Marco acompanhado:** Marco 2 (entrega PSW do back-end e do banco reais, planejado para **30/11/2026**, conforme o SR2), homologação e as etapas finais: carga, treinamento, lançamento (até 25/11) e Termo de Aceite (até 30/11).
- **Base de comparação e critérios:** Status Report 3 (corte em 16/11). As cores da seção 1 seguem os critérios da seção 0 do [Status Report 2](status_report2.md). O valor agregado segue o método da seção 6 do SR2: valor planejado linear por janela, crédito de 50% à atividade iniciada e de 100% à verificada.
- **Fontes:**
  - documentos: SR1, SR2, SR3, Plano de Projeto, Dicionário da EAP revisado, aulas 9 e 10, manuais e README;
  - repositório: histórico git e trechos do código;
  - testes: as duas rodadas de 29/11, registradas em [Resultado dos testes](resultado_testes.md), com as evidências em [`evidencias-testes`](../evidencias-testes/).
- **Limitações:**
  - **Testes:** as rodadas de 29/11 foram técnicas, feitas pela gerência sobre o seed de desenvolvimento e sem o Mercado Pago real (não há conta de homologação). Não são homologação pela Adornatta.
  - **"Não demonstrado":** significa que não foi apresentada evidência nos documentos e registros consultados. Não afirma que a atividade não ocorreu, exceto no critério de participação da PSW (seção 2).
  - **Donos e prazos:** os donos e prazos das ações novas são propostas deste relatório.
- **Entrega:** segundo o registro da aula de 16/11, este relatório é entregue junto com o termo de encerramento, de 30/11 a 07/12.

## 1. Situação geral

**Situação geral: VERMELHA para escopo, prazo e custo; VERMELHA para qualidade em produção.**

| Dimensão | SR3 (16/11) | SR4 (29/11) | Fato que sustenta a classificação |
|---|---|---|---|
| Escopo | 🔴 | 🔴 | Pelo critério do SR2 (vermelho abaixo de 80%), há 35 pacotes com janela encerrada em 29/11, e 13 estão verificados (37%). Os testes de 29/11 verificaram 1.2.3, 1.5.1 e 1.5.2. A reverificação com o back-end real derrubou 1.3.3 (detalhes sem a categoria) e 1.4.4 (não há registro de venda). As retiradas RET-A a RET-C3 (1.1) aguardam autorização |
| Prazo | 🔴 | 🔴 | O IDP em 29/11 é 0,62 (seção 4), abaixo de 0,80. O back-end real entrou na `main` em 23/11 e funciona em teste, mas o Marco 2 (30/11) não tem aceite. O lançamento previsto até 25/11 não ocorreu, e não há nova linha de base |
| Custo | 🔴 em previsão | 🔴 em previsão, não recalculado | A previsão do SR2 (excedente de 301 h, R$ 6.114, maior que a reserva de R$ 5.228) foi conferida no próprio SR2 (seção 9). Não há apontamento novo para recalcular |
| Qualidade | 🟡 | 🔴 para produção | 44 de 49 itens do roteiro e 46 de 47 verificações de API e segurança passaram. Foram encontrados 11 defeitos (3 de severidade alta) e 5 falhas nos manuais; há credenciais no histórico público do GitHub; 2 das 10 condições do Termo atendem |

Pontos que mais pesam no aceite de 30/11:
1. o lançamento previsto até 25/11 não está demonstrado;
2. não há Termo assinado nem nova data aprovada, e só 2 das 10 condições do Termo atendem;
3. as credenciais versionadas em 23/11 continuam no histórico do repositório, que é **público no GitHub** (DEF-11);
4. a gerência determinou retirar itens por falta de tempo, e a autorização do patrocinador está pendente;
5. a instalação do zero não é possível só com a `main`: o esquema-base foi removido em 28/11, e os testes precisaram de uma versão recuperada do histórico (DEF-07).

### 1.1 Mudança de escopo e do Termo de Aceite

Em 28/11 a gerência determinou formalizar as retiradas abaixo, **por falta de tempo**. **Nenhum item retirado foi concluído por força da retirada.** Pelo plano (8.2), mudança de escopo depende de autorização do patrocinador, que **ainda está pendente**. Não há registro de votação individual dos gerentes. As retiradas se somam à MUD-01 do SR2, que propunha retirar 1.8.1 a 1.8.5 e também não tem decisão (seção 5).

| ID | Retirada | Alcance | Situação do item | O que permanece |
|---|---|---|---|---|
| RET-A | Frete calculado e prazo por região | Escopo, EAP, testes e Termo | Não implementado | A confirmação mostra itens e valor; o subtotal não aparece identificado (DEF-04) |
| RET-B | Lista de desejos persistente (1.5.4) | Escopo, EAP, testes e Termo | Não implementada | Lista em memória, confirmada em teste: perde-se ao recarregar a página |
| RET-C1 | Textos legais e dados da empresa | Somente Termo de Aceite | Não localizados; o rodapé usa contatos que parecem fictícios | Continua no escopo (1.3.7), em aberto |
| RET-C2 | Pix e cartão reais | Somente Termo de Aceite | Sem comprovação | Pagamento continua no escopo (1.5.6), não homologado |
| RET-C3 | Evidências de treinamento e lançamento | Somente Termo de Aceite | Não demonstrados | 1.8.3 e 1.8.4 continuam no escopo, em aberto |

**Documentos revisados** (os originais foram preservados): declaração de escopo com a EAP, Dicionário da EAP, Manual do Usuário, roteiro de testes e [Termo de Aceite](Termo%20de%20Aceite%20-%20Adornatta%20-%20revisado.md). O Termo **não está assinado**. A revisão de documentos não é evidência de execução nem de aprovação.

**Ressalvas:**
- A retirada não elimina obrigações legais: LGPD; Código de Defesa do Consumidor, inclusive o direito de arrependimento em 7 dias; e Decreto nº 7.962/2013, que exige informação clara sobre frete e prazos. Recomenda-se validação jurídica.
- Não liberar pagamento real sem homologação.
- O Termo reduzido não conclui as Entregas Principais. Encerrar com pacotes em aberto exige decisão expressa do patrocinador.
- O efeito em prazo e custo não foi calculado.

### 1.2 O que mudou no produto desde o SR3

O back-end que o SR3 localizou na branch `dev` (PRs #8 a #11, até 12/11) entrou na `main` em 23/11, já integrado ao front-end, e o servidor simulado (`json-server` e `db.json`) saiu. Em 27 e 28/11 entraram novos scripts de teste e o comando `test:all`, atualizações de README e manuais e SSL configurável no banco. Os scripts de 27/11 substituíram os do snapshot de 12/11 descritos no SR3 (ver 7.3). Em 29/11 não houve commit; a gerência executou as duas primeiras rodadas de testes com o sistema em funcionamento (seção 7).

| Commit (28/11) | Autor | Mudança |
|---|---|---|
| `ff12440` | Tamires | Merge da `main` na branch dela. No Manual de Instalação, os comandos `curl` e `git clone` ficaram com sintaxe de link dentro do bloco de código e falham se copiados (MAN-01) |
| `5c7d320` | Vinicius | Merge que levou à `main` os 29 commits anteriores da Tamires (21 arquivos). Saíram o servidor simulado e o `db.json`; entraram o esquema-base, o manual do banco e o roteiro do administrador |
| `60cb5b8` | Tamires | Apagou o esquema-base (169 linhas). A mensagem cita atualização do manual, mas o commit altera só esse arquivo; o motivo não está registrado |

## 2. Cumprimento das partes interessadas

Níveis da aula 10: **desinformado**, **resistente**, **neutro** e **apoiador**. Sem registro de envio e recebimento, a posição é "não avaliável". A posição planejada é proposta deste relatório. Apoiar no código não equivale a cumprir o papel inteiro.

**Critério de participação da PSW (decisão da gerência):** o aluno sem commit de sua autoria no histórico git entre 17/11 e 28/11 é registrado como **"não fez"**. O critério considera só commits; não mede horas nem trabalho fora do repositório local. Não houve commits em 29/11.

| Parte | Planejada | SR3 (16/11) | Atual (29/11) | Evidência | Ação, dono e prazo |
|---|---|---|---|---|---|
| Patrocinador | Apoiador | Não avaliável | Não avaliável | Nenhuma decisão registrada (MUD-01 a MUD-04, D1 a D5 e retiradas) | Levar as seções 5 e 8.2 — Gabriel, 30/11 |
| Proprietários/gerência da Adornatta | Apoiador | Apoiador em parte | Apoiador em parte | Fotos e descrições entregues (SR3); faltam textos legais, dados da empresa, tabela de frete, catálogo e estoque reais e dados para a linha de base; sem validação do sistema | Apresentar as retiradas e os defeitos, cobrar os insumos e agendar o aceite — Fernando, 30/11 |
| GPTI — Fernando (riscos, comunicação, requisitos, textos legais) | Apoiador | Não avaliável | Não avaliável | Sem registro individual | Atualizar riscos e insumos — 30/11 |
| GPTI — Gabriel (orçamento, aceites, decisões) | Apoiador | Não avaliável | Não avaliável | Sem registro individual | Enviar as decisões ao patrocinador — 30/11 |
| GPTI — Igor (teste dos manuais) | Apoiador | Não avaliável | Não avaliável | O teste dos manuais foi feito pela gerência em 29/11 (condição 7: 5 falhas); não há registro individual | Repetir o teste dos manuais após as correções — 03/12 |
| GPTI — Matheus (instalação, treinamento) | Apoiador | Não avaliável | Apoiador na instalação e no teste; treinamento não avaliável | Rodadas de teste da gerência em 29/11, com instalação seguindo os manuais; a instalação só com a `main` falhou (DEF-07) | Repetir a instalação após a correção do esquema-base e agendar o treinamento — 01/12 |
| PSW — Vinicius | Apoiador | Apoiador no código | Apoiador no código | 7 commits na `main` desde 23/11; os PRs #8 a #11 e 15 commits na `dev` são anteriores ao período | Revogar as credenciais (DEF-11) imediatamente; corrigir DEF-01, DEF-05, DEF-08 e DEF-10 — 02/12 |
| PSW — Tamires | Apoiador | Não avaliável | Apoiador no código | 31 commits na `main` em 23 e 28/11 | Restabelecer o esquema-base (DEF-07); corrigir DEF-02, DEF-03, DEF-04, DEF-06 e DEF-09 e os manuais (MAN-01 a MAN-05) — 02/12 |
| PSW — João | Apoiador | Não avaliável | **Não fez** | Nenhum commit no período; o SR2 (Q-10) já registrava João sem commits | Registrado pelo critério acima |
| PSW — Pedro | Apoiador | Não avaliável | **Não fez** (no período) | Nenhum commit no período; o último observado é `07b6f9f` (13/10) | Registrado pelo critério acima |
| Funcionários da loja | Apoiador no treinamento | Não avaliável | Não avaliável | Treinamento previsto para 18 a 24/11 não demonstrado | Agendar — Matheus, 01/12 |
| Clientes finais | Informados no lançamento | Não aplicável ainda | Não aplicável ainda | Sem lançamento | Aviso e canal de feedback — GPTI, após a nova data |
| Fornecedores | Informados | Não avaliável | Não avaliável | Sem registro | Registrar o contato — GPTI, 01/12 |
| Provedores de hospedagem e pagamento | Monitorados | Não avaliável | Não avaliável | Mercado Pago integrado, sem conta de homologação para teste; hospedagem não definida | Homologar o pagamento — PSW, antes do lançamento |

### 2.1 Comunicações (plano 8.1)

| Mensagem prevista | Envio | Recebimento e efeito |
|---|---|---|
| Andamento, impedimentos, riscos e decisões às equipes PSW e GPTI, incluindo os defeitos de 29/11 | Sem registro | Sem registro |
| Cobrança de insumos à Adornatta (ação do SR2, Fernando) | Feita antes do SR3; data não registrada | Fotos e descrições recebidas; o restante não chegou |
| Validações e demonstrações à Adornatta | Sem registro | Sem registro |
| Prestação de contas e decisões ao patrocinador (SR2, SR3 e retiradas) | Sem registro | Nenhuma resposta registrada |
| Treinamento aos funcionários e divulgação aos clientes | Depende da data de lançamento | Não aplicável ainda |

**Síntese:** há avanço técnico rastreável de dois integrantes da PSW, e o produto funciona em teste. João e Pedro não fizeram no período, pelo critério adotado. Desde o SR2, nenhuma decisão do patrocinador nem validação da Adornatta foi registrada; não há como afirmar que as demais partes cumpriram o seu papel.

## 3. Evolução do escopo por pacote

Legenda do SR2: ✅ Verificado · 🔶 Pendente — iniciado · ⬜ Pendente — não iniciado · ❌ Não demonstrado (pacote de gestão sem o registro exigido). "Testado em 29/11" refere-se às rodadas descritas em [Resultado dos testes](resultado_testes.md). Os critérios são os do Dicionário revisado.

| Pacote | SR3 (16/11) | SR4 (29/11) | Evidência e ressalva |
|---|---|---|---|
| 1.1.1 a 1.1.4 — Gestão | ❌ (🔶 iniciado) | ❌ (🔶 iniciado) | Retiradas e riscos registrados neste SR4, mas sem decisão de quem aprova, controle de gasto nem atas |
| 1.2.1 | 🔶 | 🔶 Sem evidência nova | Entrevistas não anexadas |
| 1.2.2 e 1.2.4 | ✅ | ✅ | Sem alteração |
| 1.2.3 — Atores e fluxos | 🔶 | ✅ | Testado em 29/11: o cliente não acessa o painel nem executa ação administrativa, na tela (1.2 e 1.3 do roteiro) e na API (403) |
| 1.2.5 | ⬜ | ⬜ | Sem validação do protótipo pela Adornatta |
| 1.3.1, 1.3.2 | ✅ (servidor simulado) | ✅ Reverificado com o back-end real | Páginas institucionais, cadastro com validação, login e logout |
| 1.3.3 — Catálogo, busca e detalhes | ✅ (servidor simulado) | 🔶 Reverificação falhou | Filtros e busca funcionam, mas os detalhes não mostram a categoria, exigida pelo critério (MAN-04) |
| 1.3.4 — Lista de desejos (em memória) | ✅ (servidor simulado) | ✅ Reverificado | Adiciona e remove; perde-se no F5 (limitação aceita no critério) |
| 1.3.5, 1.3.6 | ✅ (servidor simulado) | ✅ Reverificado | Carrinho, checkout com recusa de dados inválidos, pedido no painel e status para o cliente. No celular, rolagem lateral (DEF-02) e botão invisível (DEF-09), que pertencem a 1.6.3 |
| 1.3.7 — Informações legais | ⬜ | 🔶 | A confirmação mostra itens e valor, mas não o subtotal (DEF-04); textos legais e dados da empresa ausentes (RET-C1) |
| 1.4.1 a 1.4.3 — Painel | ✅ (servidor simulado) | ✅ Reverificado | Dashboard, estoque e pedidos. Ressalva em 1.4.3: o painel oferece um sexto status, "Confirmado", que a API recusa (DEF-03) |
| 1.4.4 — Registro de vendas | ✅ (servidor simulado) | 🔶 Diverge | Não há registro de venda: as vendas derivam do pagamento aprovado, e a baixa ocorre na criação do pedido. Depende da decisão D-7 (seção 5) |
| 1.5.1 — API de produtos e estoque | 🔶 | ✅ | Operações, consulta por categoria e ajuste de estoque lidos pelo catálogo, no banco real (3.1 a 3.10 e 13.3) |
| 1.5.2 — API de pedidos | 🔶 | ✅ | Criar, consultar e alterar status persistem com itens e valores; status fora dos cinco é recusado (400). O DEF-01 afeta o cancelamento após falha no pagamento |
| 1.5.3 — API de vendas e baixa | 🔶 | 🔶 Diverge | Mesma divergência de 1.4.4 |
| 1.5.4 — API da lista de desejos | ⬜ | ⬜ Retirado (RET-B), aguardando autorização | Sem persistência |
| 1.5.5 — Autenticação e acesso | 🔶 | 🔶 | bcrypt, cookie `HttpOnly`/`Secure`, isolamento entre clientes e rotas do painel recusando cliente comprovados em teste. HTTPS em produção não demonstrado; o logout não invalida o token (DEF-08) |
| 1.5.6 — Pagamento | 🔶 | 🔶 | O número de cartão não é guardado (testado). A `main` usa a API Orders (`/v1/orders`). Assinatura do webhook validada; compras de teste com Pix e cartão bloqueadas por falta de conta de homologação. Falha do provedor gera DEF-01 e DEF-05 |
| 1.6.1 — Fluxos principais | ⬜ | 🔶 | Os quatro fluxos passaram com o back-end real; a rodada com o back-end simulado (Marco 3, até 30/10) nunca foi registrada |
| 1.6.2 — Compra e estoque | ⬜ | 🔶 | Compra e baixa funcionam, mas o DEF-01 é falha grave de estoque |
| 1.6.3 — Computador e celular | ⬜ | 🔶 | Correto no computador; no celular, rolagem lateral (DEF-02) e botão invisível (DEF-09) |
| 1.6.4 — Defeitos tratados | 🔶 | 🔶 | Lista criada (DEF-01 a DEF-11, MAN-01 a MAN-05), sem correção nem regressão |
| 1.6.5 — Homologação aceita | ⬜ | ⬜ | Sem termo de homologação |
| 1.7.1 — Manual de Instalação | 🔶 | 🔶 Teste falhou | Seguido por quem não o escreveu: comandos e links quebrados e esquema-base ausente (MAN-01 a MAN-03, DEF-07) |
| 1.7.2, 1.7.3 — Manuais de Operação e do Usuário | 🔶 | 🔶 | Manual do Usuário seguido pela gerência, com divergências (MAN-04, MAN-05, DEF-03, DEF-08). Falta o teste por alguém de fora do projeto (1.7.3) e do guia do painel (1.7.2) |
| 1.7.4 — Documentação técnica | 🔶 | 🔶 | O Manual do Banco aponta para um arquivo removido; a API não está documentada |
| 1.8.1 a 1.8.4 | ⬜ | ⬜ | Carga, linha de base, treinamento e lançamento não demonstrados |
| 1.8.5 — Termo de Aceite | ⬜ | 🔶 | Termo revisado, com as condições verificadas em 29/11; sem assinatura |

**Contagem em 29/11 (critério do SR2).** São 13 pacotes verificados, 23 pendentes (16 iniciados e 7 não iniciados) e 4 não demonstrados, de 40 pacotes. Dos 35 pacotes com janela encerrada (todos, exceto 1.1.1 a 1.1.4 e 1.8.5, que vão até 30/11), 13 estão verificados (37%).
- **Passaram para ✅:** 1.2.3, 1.5.1 e 1.5.2.
- **Voltaram para 🔶 na reverificação com o back-end real:** 1.3.3 e 1.4.4.
- **Saíram de ⬜ para 🔶:** 1.3.7, 1.6.1, 1.6.2, 1.6.3 e 1.8.5.

### 3.1 Quem fez o quê desde o SR3

Foram 38 commits entre 17 e 28/11, todos na `main`: 7 de Vinicius (contas `Mendes-Vinicius` e `Vinicius Mendes`) e 31 de Tamires (contas `musafir` e `Musafir`).

| Autor e commit | Data | Contribuição |
|---|---|---|
| Vinicius — `34bb702` | 23/11 | Reorganização, back-end, migrations e seed na `main`; incluiu um arquivo de ambiente preenchido (DEF-11) |
| Vinicius — `cec07b2`, `52bea33` | 23/11 | Esvaziou os valores; merge e remoção do arquivo |
| Vinicius — `cc69492` | 23/11 | Integração do front-end à API, manual, README e imagens; o `gsap` passou a constar no `package.json` (fecha a Q-05 do SR2) |
| Vinicius — `5833060` | 27/11 | Três scripts de teste, `test:all`, manuais e dependências |
| Vinicius — `b8d948a`, `5c7d320` | 28/11 | README, instalação, SSL do banco, status e perfil de administrador; merge. A mensagem de `b8d948a` cita "testes conclusivos", mas não há saída de teste anexada |
| Tamires — banco e back-end | 23/11 | Esquema-base reconstruído; correções em pedidos, usuário, produtos, categorias e no erro 503 |
| Tamires — front-end | 23/11 | Login no acompanhamento, status "Confirmado", tela de pedidos e erros de estoque |
| Tamires — limpeza e documentação | 23/11 | Remoção do servidor simulado; manuais, manual do banco, roteiro do administrador e README |
| Tamires — `ff12440`, `60cb5b8` | 28/11 | Merge com resolução de conflitos; remoção do esquema-base |
| Gerência GPTI | 29/11 | Duas rodadas de testes com evidências, incluindo o teste dos manuais (sem commit): [Resultado dos testes](resultado_testes.md) |

Algumas mensagens de commit não descrevem o que foi alterado: `9bffd1d`, `5b190bf`, `68b61fa`, `9074646` e `60cb5b8`.

**João Henrique Lima Gualberto e Pedro Pimentel Nunes:** não fizeram no período (critério da seção 2).

### 3.2 Declaração de encerramento do desenvolvimento

Há relato de mensagens em que quem desenvolveu o site declara encerrada a sua parte. As mensagens originais não foram conferidas nem estão anexadas. As rodadas de 29/11 mostram que o sistema funciona na maior parte dos roteiros, mas encontraram 11 defeitos e 5 falhas nos manuais. A declaração não substitui homologação nem aceite.

## 4. Cronograma, valor agregado e custo

### 4.1 Datas

| Marco/atividade | Planejado | Situação em 29/11 |
|---|---|---|
| Insumos da Adornatta | 06/11 | Parcial: fotos e descrições entregues; faltam textos legais, dados da empresa e tabela de frete |
| Fim de 1.5 no Dicionário (risco R-11) | 10/11 | O back-end ficou pronto na `dev` em 12/11 e entrou na `main` em 23/11 |
| Homologação, rodada 2 (1.6) | 11 a 17/11 | Não feita na janela; duas rodadas técnicas da gerência em 29/11, sem a Adornatta |
| Documentação (1.7) | até 20/11 | Commits em 23, 27 e 28/11; manuais testados em 29/11, com 5 falhas |
| Carga e treinamento (1.8.1, 1.8.3) | até 20/11 e 24/11 | Não demonstrados |
| Linha de base dos indicadores (1.8.2) | 26/10 a 24/11 | Não demonstrada; janela vencida |
| Lançamento (1.8.4) | até 25/11 | Não ocorreu |
| **Marco 2** — back-end e banco reais (SR2) | 30/11 | Entregue na `main` em 23/11 e funcionando em teste; sem aceite registrado e com DEF-01 e DEF-07 abertos |
| Termo de Aceite (1.8.5) | 26 a 30/11 | Condições verificadas em 29/11; sem assinatura |

A previsão do SR2 para o Marco 2 (05/01/2027) não foi recalculada, porque a alocação por pessoa (D2) nunca foi definida. O caminho crítico do plano (1.5 → rodada 2 de 1.6 → 1.8.1/1.8.4 → 1.8.5) não cabe até 30/11: a rodada 2 só ocorreu em 29/11, e carga e lançamento não começaram. O prazo de entrega da disciplina (até 07/12) não altera as datas da linha de base.

### 4.2 Valor agregado em 29/11 (método do SR2)

| Medida | SR2 (02/11) | SR3 (16/11) | SR4 (29/11) | Como se chega |
|---|---:|---:|---:|---|
| VP (valor planejado) | 1.922,2 h | ≈ 2.256 h | ≈ 2.492,5 h | Todas as janelas estão encerradas, exceto 1.1 (97 de 98 dias; faltam 2,7 h) e 1.8.5 (4 de 5 dias; faltam 4,8 h). VP = 2.500 − 7,5 |
| VA (valor agregado) | 1.227 h | 1.452 h | 1.554 h | +102 h, detalhadas abaixo |
| VPr (VA − VP) | −695,2 h | ≈ −804 h | ≈ −938,5 h | |
| IDP (VA ÷ VP) | 0,64 | 0,64 | **0,62** (0,623) | Pelo critério do SR2, IDP abaixo de 0,80 é vermelho |

Composição das +102 h de VA, pela regra 50/50 do SR2:
- **1.2.3-P:** de 50% para 100%, +12 h.
- **1.5.1 e 1.5.2:** de 50% para 100%, +80 h.
- **1.3.7-P:** iniciado, 50% de 70 h, +35 h. A parte 1.3.7-G (textos legais) segue em 0.
- **1.6.1 a 1.6.3:** as partes PSW e GPTI iniciadas, 50% de 160 h, +80 h.
- **1.7.1-G:** instalação independente feita, mas com falha; 50% de 6 h, +3 h.
- **1.8.5-G:** iniciado, 50% de 24 h, +12 h.
- **1.3.3:** volta de 100% para 50% de 160 h, −80 h.
- **1.4.4:** volta de 100% para 50% de 80 h, −40 h.

Valores arredondados. CR, VC, IDC, ENT e EPT **não foram recalculados**, porque nenhum apontamento de horas foi fornecido desde o SR2. Pela mesma regra, o esforço restante da linha de base é de 2.500 − 1.554 = 946 h.

### 4.3 Custo

- **Apontamento:** não há apontamento novo. A decisão D4 do SR2 (apontamento semanal por pessoa e atividade desde 03/11) não foi implantada.
- **Previsão:** o excedente de **301 h (R$ 6.114)** é a previsão do SR2 (EPT da PSW de 909 h menos 608 h de capacidade orçada até 30/11), conferida na seção 9 do SR2. Com a reserva de R$ 5.228 (257 h), faltariam 44 h (R$ 886). A reserva não tem uso autorizado.
- **Efeito das retiradas:** RET-A a RET-C3 e a MUD-01 reduziriam o esforço restante, mas nada foi aprovado e o efeito não foi calculado.

## 5. Propostas de mudança e decisões

As propostas do SR2 (seções 11.2 e 12) e as retiradas de 28/11 dependem do patrocinador. Implementação ou retirada sem decisão não altera a linha de base.

### 5.1 Pedidos de mudança

| ID | Proposta | Dono | Situação em 16/11 (SR3) | Situação em 29/11 |
|---|---|---|---|---|
| MUD-01 | Retirar 1.8.1 a 1.8.5 e ajustar o Termo (D1) | Gabriel (solicitante: Matheus) | Pendente | Pendente. As retiradas RET-C3 (evidências de treinamento e lançamento fora do Termo) vão na mesma direção, também sem decisão |
| MUD-02 | Vincular a reserva (R$ 5.228) ao risco 6 e criar reserva gerencial (D3) | Gabriel | Pendente | Pendente; nenhum uso da reserva autorizado |
| MUD-03 | Responsáveis nominais no Dicionário | Fernando | Pendente | Atendida em documento: o Dicionário revisado (28/11) traz o responsável nominal (A), ainda como proposta e sem aceite |
| MUD-04 | Redistribuir 1.5 entre os desenvolvedores (D2) | Gabriel | Pendente | Não ocorreu: o back-end ficou com Vinicius e a integração e a documentação com Tamires; João e Pedro não fizeram no período |
| RET-A a RET-C3 | Retiradas de 28/11 (seção 1.1) | Gabriel e Fernando | — | Determinadas pela gerência, aguardando autorização |

### 5.2 Decisões pedidas ao patrocinador

**Nenhuma está registrada como tomada** até o corte de 29/11.

| # | Decisão | Dono | Origem | Impacto de não decidir |
|---|---|---|---|---|
| D1 | Linha de base: manter a implantação comercial ou retirar 1.8 (MUD-01) | Gabriel | SR2 | Lançamento e carga seguem no escopo sem prazo |
| D2 | Alocação de 1.5 (MUD-04) | Gabriel | SR2 | Perdeu o objeto: 1.5 foi feito por uma pessoa |
| D3 | Reserva (MUD-02) | Gabriel | SR2 | Excedente de 301 h sem cobertura |
| D4 | Apontamento semanal de horas | Fernando | SR2 | CR, IDC e ENT continuam sem cálculo |
| D5 | Escopo de 1.5.6 | Gabriel | SR2 | O Mercado Pago foi integrado sem decisão; a homologação depende de conta de teste |
| D-6 | Nova data de lançamento e aceite, ou 30/11 com escopo reduzido | Gabriel | SR4 | Aceite sem base |
| D-7 | Aceitar as vendas derivadas do pagamento (1.4.4 e 1.5.3) | Gabriel | SR3 | 1.4.4 e 1.5.3 continuam divergentes |
| D-8 | Cinco status ou inclusão de "Confirmado" (DEF-03) | Gabriel | SR4 | Código, manuais e EAP divergem |
| D-9 | Autorizar RET-A, RET-B e RET-C1 a RET-C3, com a ressalva legal | Gabriel e Fernando | SR4 | As condições e o escopo originais permanecem |
| D-10 | Como tratar os pacotes em aberto no encerramento (1.3.7, 1.5.6, 1.8.1 a 1.8.4) | Gabriel | SR4 | O encerramento normal não se sustenta |
| D-11 | Exigir a correção de DEF-01 a DEF-04, DEF-07 e DEF-09 antes do aceite ou aceitá-los como limitação escrita | Gabriel | SR4 | As condições 2, 3, 4, 6 e 7 do Termo continuam sem atender |

## 6. Registro de riscos

A legenda e os IDs são os do SR3: **Em aberto** significa que o risco ainda pode ocorrer ou que a resposta não foi verificada; **Ocorrido**, que a condição se materializou; **Fechado**, que a resposta foi concluída, com evidência suficiente.

| ID | Risco | SR3 (16/11) | Situação em 29/11 | Resposta executada e efeito observado | Dono / próxima ação |
|---|---|---|---|---|---|
| R-1 | Indisponibilidade do gerente da loja | Em aberto | **Em aberto** | Sem agenda de validação nem substituto | Fernando / agenda e substituto — 30/11 |
| R-2 | Baixa adesão dos clientes | Em aberto | **Em aberto** | Sem lançamento | GPTI / divulgação após a nova data |
| R-3 | Estoque desatualizado ou venda de item esgotado | Em aberto | **Em aberto, causa confirmada em teste** | Reserva, devolução e recusa de compra acima do estoque funcionam. Mas, se o Mercado Pago falhar, o pedido não pode ser cancelado e o estoque fica preso (DEF-01) | Vinicius / corrigir DEF-01 — 02/12 |
| R-4 | Vazamento de dados | Ocorrido no protótipo (senhas em texto puro no `db.json`) | **Ocorrido** | O `db.json` saiu da `main`, e as senhas usam bcrypt (testado). Novo evento em 23/11: credenciais de desenvolvimento versionadas e visíveis no histórico público do GitHub (DEF-11). Vazamento de dados de clientes não demonstrado | Vinicius / revogar e trocar imediatamente |
| R-5 | Atraso do catálogo por falta de imagens e descrições | Fechado | **Fechado** | O catálogo de teste tem imagens e descrições nos 11 produtos | — |
| R-6 | Back-end simulado chegar à produção | Em aberto, em mitigação | **Em aberto, mitigado** | `json-server` e `db.json` removidos da `main` (`5c7d320`); todos os testes usaram a API real. Falta o deploy | Tamires / confirmar no deploy |
| R-7 | Falha ou atraso da integração de pagamento | Ocorrido (atraso na definição) | **Ocorrido** | Com o provedor recusando, o cliente vê "Erro interno do servidor." (DEF-05) e o pedido trava (DEF-01). Sandbox e estorno sem teste. A RET-C2 tira a comprovação do Termo, não o risco | Vinicius / corrigir e testar Pix e cartão em sandbox |
| R-8 | Perda de integrante ou sobrecarga | Ocorrido (sobrecarga) | **Ocorrido** | Commits do período concentrados em 2 pessoas; João e Pedro não fizeram | GPTI / redistribuir |
| R-9 | Estouro de custo ou prazo | Ocorrido | **Ocorrido** | IDP de 0,62; lançamento de 25/11 não ocorreu; custo em previsão acima da reserva | Gabriel / replanejar — 30/11 |
| R-10 | Crescimento ou alteração de escopo | Em aberto | **Em aberto** | Movimento inverso: retiradas determinadas sem autorização (RET-A a RET-C3) | Gabriel / obter decisão (D-9) — 30/11 |
| R-11 | Datas de 10/11 e 30/11 sem confirmação do patrocinador | Em aberto | **Em aberto** | O Marco 2 vence em 30/11 sem aceite nem nova data | Gabriel / confirmar (D-6) — 30/11 |
| R-12 | Disponibilidade menor que a planejada | Ocorrido | **Ocorrido** | Sem apontamento novo; trabalho concentrado em 23 e 28/11 | GPTI / confirmar a disponibilidade |

**Risco novo, fora do registro do plano:** vender sem textos legais, dados da empresa ou informação de frete e prazo pode descumprir obrigação legal. Ação proposta: validação jurídica antes de qualquer venda — Fernando.

Não há uso autorizado da reserva nem evidência de que a entrega caiba até 30/11. A decisão é do patrocinador.

## 7. Problemas de qualidade

### 7.1 Evidências positivas (comprovadas em teste em 29/11)

- Build do front-end, `test:security` (8/8) e `test:http` (7/7) aprovados nas duas rodadas.
- **Instalação:** as etapas de banco, migrations, seed e execução dos manuais produzem exatamente as saídas descritas, exceto o esquema-base.
- **Banco:** roda com a role restrita `adornatta_app`, sem superusuário, e o próprio banco impede a conta do site de criar administradores.
- **Controle de acesso:**
  - visitante e cliente não entram no painel;
  - a API recusa um cliente com 403;
  - um cliente não vê nem altera pedidos, itens, dados ou formas de pagamento de outro;
  - token forjado e sessão expirada são recusados.
- **Segurança mínima:**
  - senhas com bcrypt;
  - cookie `HttpOnly`, `SameSite=Lax` e, em produção, `Secure`;
  - JWT de 1 hora;
  - CORS restrito;
  - injeção SQL no login recusada;
  - total adulterado pelo cliente recusado;
  - número completo de cartão recusado;
  - webhook sem assinatura válida recusado.
- **Produtos e estoque:** cadastro, validação, duplicidade, edição, ajuste e exclusão funcionam.
- **Pedidos:**
  - a reserva de estoque, a devolução no cancelamento e a recusa de transições inválidas funcionam;
  - compra acima do estoque e CEP inexistente são recusados.
- **Vendas:** o painel lista só pagamentos aprovados, com faturamento correto.
- **Computador e Firefox:** sem rolagem horizontal em 1366 e 1440 px; fluxo de compra completo também no Firefox.

### 7.2 Problemas abertos

Os IDs QL-01 a QL-11 são os do SR3; os seguintes foram abertos neste relatório.

| ID | Problema | Situação em 29/11 | Ação requerida |
|---|---|---|---|
| QL-01 | Sem evidência de execução do `test:http` | **Resolvido:** executado duas vezes (7/7) | — |
| QL-02 | Sem teste ponta a ponta front-end–API–PostgreSQL | **Resolvido em parte:** roteiro de 49 itens executado (44 passaram) | Repetir após as correções (regressão) |
| QL-03 | Sandbox e reembolso do Mercado Pago não comprovados | Bloqueado: sem conta de homologação; só a assinatura do webhook foi testada | Testar Pix, cartão, webhook repetido e estorno em sandbox |
| QL-04 | Segurança operacional de produção não comprovada | Segurança mínima aprovada, exceto as **credenciais no histórico público (DEF-11)** e o logout (DEF-08). HTTPS, logs e backup sem produção | Trocar as credenciais e cumprir o checklist de produção |
| QL-05 | Banco sem usuários e pedidos para a jornada completa | **Resolvido para teste:** os scripts criam contas e pedidos fictícios. Não há massa de homologação permanente | Criar massa sanitizada para a homologação com a Adornatta |
| QL-06 | Lista de desejos persistente não demonstrada | Confirmado: em memória (e o carrinho também se perde no F5) | Limitação sob a RET-B; obter autorização (D-9) |
| QL-07 | Vendas como pedidos pagos, sem entidade própria | Confirmado em teste; 1.4.4 e 1.5.3 voltaram a 🔶 | Decisão D-7 |
| QL-08 | Frete, prazo e transporte não demonstrados | Não há colunas de frete ou prazo | Limitação sob a RET-A; definir como informar o consumidor |
| QL-09 | `test:http` é só um teste de fumaça | Continua; os fluxos com login, perfis, pedidos e status foram cobertos pelos scripts da gerência (pasta `evidencias-testes`), fora da suíte do projeto | Incorporar esses casos ao `test:http` |
| QL-10 | Sem lista de defeitos nem regressão | **Lista criada:** DEF-01 a DEF-11 e MAN-01 a MAN-05; regressão pendente | Corrigir e repetir os roteiros |
| QL-11 | Documentação não validada por terceiro | **Testada:** 5 falhas (MAN-01 a MAN-05); documentação técnica sem a API | Corrigir os manuais e documentar a API, o banco e o deploy |
| QL-12 | "Confirmado" inconsistente entre painel, API e manuais | Confirmado em teste (DEF-03) | Decisão D-8 e alinhamento |
| QL-13 | Esquema-base ausente da `main` | Confirmado (DEF-07) | Publicar o script oficial ou restaurar e validar o reconstruído (`5c7d320`) |
| QL-14 | Rolagem horizontal no celular | Confirmado no Chromium e no Firefox (DEF-02) | Corrigir o rodapé e repetir 7.8 e 13.8 |
| QL-15 | O teste de segurança com banco temporário do snapshot de 12/11 (citado no SR3) foi substituído na `main`, em 27/11, por verificações sobre o banco configurado | Aberto | Recuperar o teste em banco temporário ou registrar a troca |
| QL-16 | `test:mercado-pago` aprova sempre o item de homologação manual | Confirmado (DEF-10) | Marcar como não executado |
| QL-17 | Links e comandos quebrados no README e no Manual de Instalação | Confirmado (MAN-01, MAN-02) | Corrigir e testar |
| QL-18 | `span` vazio na tela de pedidos | Confirmado (DEF-06), sem efeito visível | Corrigir |
| QL-19 | `npm install` e `npm ci` misturados no README e no manual | Os dois funcionaram no teste | Padronizar |
| QL-20 | O Manual de Operação ainda manda conferir frete e prazo | Aberto | Alinhar à RET-A |
| QL-21 | Pedido travado e estoque preso quando o Mercado Pago recusa o checkout | DEF-01, severidade alta | Desfazer a reserva `pending-N` em caso de erro, ou permitir o cancelamento e a expiração |
| QL-22 | Confirmação sem subtotal identificado | DEF-04 | Exibir o subtotal e o total |
| QL-23 | Falha de pagamento exibida como "Erro interno do servidor." | DEF-05 | Mostrar uma mensagem orientativa |
| QL-24 | O logout não invalida o token no servidor | DEF-08 | Revogar o token no logout, ou corrigir o Manual do Usuário (seção 14) |
| QL-25 | Botão "Adicionar ao carrinho" invisível no celular | DEF-09 | Exibir o botão em telas de toque |
| QL-26 | Manuais divergem da tela e do esquema | MAN-03 a MAN-05 | Corrigir os manuais ou a tela |
| QL-27 | Carga de produção não demonstrada | Bloqueado: falta o catálogo real | Obter os dados da Adornatta (condição 8) |

### 7.3 Cobertura dos testes da `main`

Os scripts da `main` (de 27/11) não são os do snapshot de 12/11 descrito no SR3. Naquele snapshot, o `test:security` criava um banco temporário, e o `test:mercado-pago` testava o payload e a assinatura localmente.

| Comando | O que verifica hoje | O que não cobre | Resultado em 29/11 |
|---|---|---|---|
| `test:security` | Variáveis, usuário do banco não superusuário, existência de tabela e trechos da primeira migration | Banco temporário, migrations, seed e permissões na prática | Passou (8/8) |
| `test:http` | Saúde, categorias, produtos e recusas sem login | Login, perfis, pedido, estoque e status | Passou (7/7) |
| `test:mercado-pago` | Variáveis, token no provedor e HTTPS em produção | Pedido, webhook, Pix e cartão | Bloqueado: 5/6, token fictício recusado (403); o item manual é sempre aprovado (DEF-10) |
| `test:build` | Build do front-end | Comportamento da interface | Passou |

O que esses comandos não cobrem foi exercitado por scripts da gerência:
- o roteiro revisado (49 itens);
- 50 verificações de API, segurança e webhook;
- o Manual do Usuário;
- a responsividade em Chromium e Firefox.

Nada disso homologa Pix e cartão.

### 7.4 Condições do Termo e critérios de aprovação

As evidências estão em [Resultado dos testes](resultado_testes.md) (seção 7) e nas pastas [`20261129-153020`](../evidencias-testes/20261129-153020/) e [`20261129-160745`](../evidencias-testes/20261129-160745/).

| # | Condição | Resultado | Evidência / motivo |
|---|---|---|---|
| 1 | Consultar catálogo, adicionar ao carrinho, cadastrar produto e atualizar status do pedido sem erro crítico, com o back-end real | **Atende** | Itens 7.1, 7.5, 3.3 e 4.11 do roteiro; 13.3 |
| 2 | Compra (sem exigir Pix ou cartão reais) e gestão de estoque sem falha grave, incluindo a baixa de estoque | **Não atende** | A compra e a baixa funcionam (7.6 e 7.7), mas o pedido com falha no pagamento não pode ser cancelado e o estoque fica preso (DEF-01) |
| 3 | Confirmação do pedido com itens, subtotal e valor | **Não atende** | Itens e valor presentes; subtotal não identificado (item 7.6, DEF-04) |
| 4 | Uso em computador e celular sem rolagem horizontal | **Não atende** | Computador correto; no celular, 12–13 px de rolagem (DEF-02) e botão de compra invisível (DEF-09) |
| 5 | Lista de desejos adiciona e remove itens em memória | **Atende** | Itens 7.2 a 7.4 |
| 6 | Defeitos corrigidos ou listados como limitação | **Não atende** | DEF-01 a DEF-11 listados; nenhum corrigido nem aceito como limitação |
| 7 | Manuais testados por quem não os escreveu | **Não atende** | Seguidos ao pé da letra pela gerência, que não os escreveu: não é possível instalar só com eles (MAN-01 a MAN-03, DEF-07), e o Manual do Usuário diverge da tela. Novo teste após as correções (ação Q-I) |
| 8 | Carga do catálogo e do estoque | Não testado (bloqueado) | Só há o seed de desenvolvimento; faltam os dados da Adornatta |
| 9 | Linha de base dos indicadores | Não testado (bloqueado) | Depende de dados da loja, não fornecidos |
| 10 | Registro escrito das mudanças e das decisões | **Não atende** | As retiradas estão escritas, mas faltam as decisões de quem aprova |

**Critérios de aprovação (plano 6.1):**

| Critério | Avaliação |
|---|---|
| Quatro fluxos principais com o back-end real | **Atende** (condição 1) |
| Compra e estoque sem erros críticos | **Não atende** (condição 2, DEF-01) |
| Termo assinado pelos proprietários e aprovação do patrocinador | **Não obtido** |
| Uso em computador e celular sem rolagem horizontal | **Não atende** (condição 4, DEF-02 e DEF-09) |

As retiradas não alteram esses critérios.

**Classificação de qualidade: VERMELHA para produção** (amarela no SR3). A base funcional e a segurança mínima estão comprovadas. Os defeitos que bloqueiam o aceite (DEF-01 a DEF-04, DEF-07 e DEF-09) são localizados e corrigíveis. As credenciais expostas (DEF-11) exigem ação imediata, independentemente do aceite.

## 8. Ações do SR3 e próximas ações

### 8.1 Acompanhamento das próximas ações do SR3 (seção 8.2 do SR3)

| Ação do SR3 | Responsável | Prazo | Situação em 29/11 |
|---|---|---:|---|
| Executar testes HTTP e E2E dos fluxos principais | PSW; GPTI verifica | 17/11 | **Feito com atraso, pela gerência**, em 29/11 (seção 7); sem registro de execução pela PSW |
| Confirmar o Mercado Pago em sandbox e testar reembolso | PSW/Adornatta | 30/11 | Não feito; bloqueado sem conta de homologação |
| Validar conteúdo legal, frete e prazo por região | Adornatta/GPTI | 06/11 | Não feito; a gerência determinou as retiradas RET-A e RET-C1 |
| Aprovar MUD-01 a MUD-04 e D1–D5 | Patrocinador/GPTI | 30/11 | Sem decisão (seção 5) |
| Atualizar o registro de riscos e o apontamento por pessoa e atividade | GPTI/PSW | 30/11 | Riscos atualizados neste relatório; nenhum apontamento de horas |
| Completar a documentação técnica e a instalação independente | PSW/GPTI | 20/11 | Instalação independente feita em 29/11, com falha (MAN-01 a MAN-03, DEF-07); a documentação da API continua ausente |
| Confirmar a carga do catálogo e do estoque | Adornatta/PSW/GPTI | 20/11 | Não feito; faltam os dados reais |
| Realizar o treinamento | GPTI/PSW/Adornatta | 24/11 | Não feito |
| Preparar a produção e o canal de feedback | PSW/GPTI/Adornatta | 25/11 | Não feito; não há ambiente de produção |
| Formalizar o Termo de Aceite e o encerramento | Patrocinador/proprietários/GPTI | 30/11 | Termo revisado, com as condições verificadas; sem assinatura |

Questões do SR2 com mudança no período:
- **Q-05** (`gsap` fora do `package.json` da `main`): fechada em 23/11 (`cc69492`).
- **Q-06** (rodada 1 de homologação) e **Q-09** (testes independentes): substituídas pelas rodadas de 29/11.
- **Q-10** (executores divergentes): continua, com João e Pedro sem commits no período.

### 8.2 Próximas ações

| ID | Ação | Dono | Prazo | Evidência de conclusão |
|---|---|---|---|---|
| Q-A | Revogar o token de pagamento, trocar o segredo de sessão e a senha do banco expostos no histórico, verificar o ambiente e avaliar a limpeza do histórico | Vinicius | Imediato | Registro da troca, sem expor valores |
| Q-B | Corrigir os defeitos de 29/11: DEF-01, DEF-05, DEF-08 e DEF-10 (pagamento, sessão e teste); DEF-02, DEF-03, DEF-04, DEF-06 e DEF-09 (telas e status); MAN-01 a MAN-05 (manuais) | Vinicius; Tamires | 02/12 | Commits e reteste dos itens que falharam |
| Q-C | Replanejar o lançamento e obter a decisão D-6 | Gabriel | 30/11 | Nova data aprovada |
| Q-D | Levar ao patrocinador as decisões D1 a D5 e D-7 a D-11 | Gabriel e Fernando | 30/11 | Decisões datadas e assinadas |
| Q-F | Restabelecer a instalação do zero (DEF-07) | Tamires e Vinicius | 02/12 | Instalação limpa registrada por outra pessoa |
| Q-G | Repetir os testes após Q-B (regressão) e testar Pix, cartão e webhook em sandbox, Safari e aparelho físico | Gerência GPTI (regressão); Vinicius (sandbox) | 03/12; antes do lançamento | [Resultado dos testes](resultado_testes.md) atualizado |
| Q-H | Obter os insumos (catálogo e estoque reais, dados de vendas para a linha de base), fazer a carga e o treinamento e registrar as comunicações | GPTI | 01/12 | Condições 8 e 9 testadas; registro de envio e recebimento |
| Q-I | Repetir o teste dos manuais (condição 7) após a correção de MAN-01 a MAN-05 | Igor | 03/12 | Registro do teste assinado |
| Q-J | Colher o Termo de Aceite revisado com o resultado das condições | Gabriel | Até a entrega final (07/12) | Termo assinado ou recusa registrada |
| Q-K | Retomar o apontamento de horas (D4) para fechar custo e valor agregado no encerramento | Fernando | 01/12 | CR por pessoa e atividade |

**Alternativas de prazo:**
- fazer documentação e carga em paralelo à correção dos defeitos, com risco de retrabalho;
- dividir os testes na PSW;
- usar a reserva, com o risco nomeado e com autorização;
- aprovar nova data.

As retiradas reduzem o escopo ou as condições de aceite, mas a economia de esforço não foi calculada.

## 9. Conclusão

O back-end que o SR3 localizou na `dev` entrou na `main` em 23/11, integrado ao front-end, e o servidor simulado saiu. Em 29/11 o sistema foi testado em funcionamento pela primeira vez, em duas rodadas:
- 44 dos 49 itens do roteiro passaram;
- 46 das 47 verificações de API e segurança passaram;
- build e testes automatizados passaram;
- o fluxo de compra funciona no Chromium e no Firefox.

Isso verificou 1.2.3, 1.5.1 e 1.5.2, mas a reverificação com o back-end real derrubou 1.3.3 e 1.4.4. Pelos critérios do SR2:
- **escopo:** 37% dos pacotes com janela encerrada estão verificados;
- **prazo:** IDP de 0,62;
- **custo:** previsão acima da reserva.

As três dimensões continuam em vermelho, e a qualidade passa a vermelha para produção.

Os testes encontraram 11 defeitos e 5 falhas nos manuais. Os mais graves são:
- o pedido que fica travado, com estoque reservado, quando o pagamento falha;
- a instalação do zero impossível sem o esquema-base;
- as credenciais de desenvolvimento no histórico público do GitHub.

Das 10 condições do Termo, 2 atendem, 6 não atendem e 2 estão bloqueadas por falta de dados da Adornatta. Pix e cartão reais seguem sem teste, por falta de conta de homologação. Nenhuma decisão do patrocinador foi registrada desde o SR2, nem sobre as mudanças MUD-01 a MUD-04, nem sobre as retiradas de 28/11.

**Prioridades:**
1. Revogar e trocar as credenciais expostas.
2. Corrigir DEF-01 e restabelecer o esquema-base.
3. Corrigir DEF-02 a DEF-04 e DEF-09, decidir sobre o status "Confirmado" e corrigir os manuais.
4. Repetir os roteiros (regressão) e testar o pagamento em sandbox.
5. Obter as decisões sobre data, escopo e ressalvas.

No corte de 29/11, **o projeto não está pronto para lançamento nem para a assinatura do Termo de Aceite sem ressalvas**, e o Marco 2 de 30/11 não tem aceite.
