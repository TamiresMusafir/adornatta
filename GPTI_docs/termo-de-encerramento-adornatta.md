# Termo de Encerramento do Projeto — Loja Virtual Adornatta

**Versão:** 2.0 (final para assinatura)
**Data de elaboração:** 29/11/2026 (mesmo corte do Status Report 4)
**Data de encerramento prevista:** 30/11/2026; entrega à disciplina de 30/11 a 07/12/2026
**Base:** Status Reports 1 a 4, Termo de Aceite revisado (29/11, sem assinatura) e resultado dos testes de 29/11, conforme registrados no SR4 e no Termo de Aceite.

Este é um documento executivo. Os detalhes e as evidências estão nos documentos ligados na seção 9. "Não demonstrado" significa que não foi apresentada evidência suficiente nos documentos consultados; não afirma que o trabalho não foi feito. Dados de horas e de custo real não existem desde o SR2 e, por isso, não são inventados aqui.

---

## 1. Identificação e tipo de encerramento

| Campo | Informação |
|---|---|
| Projeto | Loja Virtual Adornatta (semijoias) |
| Patrocinador | Prof. Diogo Silveira Mendonça |
| Gerentes do projeto (GPTI) | Fernando Lira Barbosa, Gabriel Felipe Martins da Silva, Igor Roberto da Silva Tabelini e Matheus Dinis Francellino |
| Equipe de desenvolvimento (PSW) | João Henrique Lima Gualberto, Pedro Pimentel Nunes, Tamires Barbosa dos Santos e Vinicius da Silva Mendes |
| Período do projeto | 25/08/2026 a 30/11/2026 |
| Repositório | <https://github.com/TamiresMusafir/adornatta> (último commit da `main`: `60cb5b8`, de 28/11/2026) |
| Último status report | [Status Report 4](status-report-4.md), com corte em 29/11/2026 |
| Termo de Aceite | [Termo de Aceite revisado](Termo%20de%20Aceite%20-%20Adornatta%20-%20revisado.md), de 29/11/2026, **não assinado** |

**Tipo de encerramento (decisão do patrocinador):**

( ) Conclusão bem-sucedida
( ) Conclusão com ressalvas, com as pendências tratadas por solicitação de mudança (seção 5)
( ) Cancelamento

**Recomendação dos gerentes: encerramento com ressalvas.**

- **Há software utilizável.** Os testes de 29/11 mostraram que os quatro fluxos principais funcionam com o back-end real (condição 1 do Termo de Aceite), com 44 de 49 itens do roteiro e 46 de 47 verificações de API e segurança aprovados.
- **Conclusão bem-sucedida não se sustenta.** Só 2 das 10 condições do Termo de Aceite atendem, a loja não foi lançada, não há Termo de Aceite assinado e há 3 defeitos de severidade alta (DEF-01, DEF-07 e DEF-11).
- **Cancelamento não é recomendado,** porque a base funcional e a segurança mínima estão comprovadas e os defeitos que bloqueiam o aceite são localizados e corrigíveis. O encerramento com ressalvas exige as decisões D-9 e D-10 do patrocinador (seção 5.2).

---

## 2. Resumo executivo e validação do Termo de Abertura

### 2.1 Resumo

- O back-end real (Express, PostgreSQL e integração com o Mercado Pago) entrou na `main` em 23/11/2026, integrado ao front-end. O servidor simulado (`json-server` e `db.json`) foi removido.
- Em 29/11 o sistema foi testado em funcionamento, em duas rodadas técnicas da gerência (sem o Mercado Pago real, por falta de conta de homologação). Passaram `test:security` (8/8), `test:http` (7/7) e o build; foram encontrados **11 defeitos (3 de severidade alta) e 5 falhas nos manuais**.
- **Dos 40 pacotes da EAP, 13 estão verificados, 23 pendentes (16 iniciados e 7 não iniciados) e 4 não demonstrados** (seção 3). Nenhum pacote tem aceite formal registrado.
- **A loja não foi lançada.** Não há produção, carga final do catálogo, treinamento nem linha de base dos indicadores.
- O SR4 classifica o projeto como **VERMELHO** em escopo, prazo e custo, e **VERMELHO para produção** em qualidade.
- Em 28/11 a gerência determinou retiradas de escopo e de condições do Termo de Aceite por falta de tempo (seção 5). **Nenhuma decisão do patrocinador está registrada** desde o SR2.
- Credenciais de desenvolvimento versionadas em 23/11 continuam no histórico público do GitHub (DEF-11). A troca imediata é a ação Q-A.

### 2.2 Objetivos e critérios de sucesso do Termo de Abertura

| Item | Meta do Termo | Resultado no encerramento |
|---|---|---|
| Objetivo 1 | 70% das vendas na aplicação web em 3 meses após o lançamento (60% no 1º mês) | **Não atingido.** A loja não foi lançada e não há medição. Linha de base 0%. |
| Objetivo 2 | Redução de 80% dos erros de pedido e falhas de envio | **Não atingido.** A linha de base dos 30 dias anteriores ao lançamento (1.8.2) não foi levantada. |
| Objetivo 3 | 100% de visibilidade do catálogo e do estoque, com estoque atualizado a cada venda ou ajuste | **Parcial.** O painel e a API de estoque foram verificados em teste (1.4.1 a 1.4.3, 1.5.1 e 1.5.2), mas o pedido com falha no pagamento mantém o estoque preso (DEF-01) e a carga real não foi demonstrada. |
| Critério: aceite formal dos proprietários | Termo de Aceite assinado | **Não obtido.** O Termo revisado em 29/11 não está assinado e registra que o aceite sem ressalvas não se sustenta. |
| Critério: medição do 1º e do 3º mês | Registrada no Termo de Aceite | **Registrada** na seção 5 do Termo de Aceite (gerente da loja; patrocinador no 3º mês), **sem data de início**, porque não há lançamento. |

### 2.3 Marcos e requisitos para aprovação

Os "Marcos 1 a 4" seguem o Termo de Abertura. O "Marco 2 (SR2)" é a entrega do back-end e do banco reais, como nos status reports.

| Marco / requisito | Planejado | Situação em 29/11 |
|---|---|---|
| Marco 1 — Termo de Abertura aprovado e requisitos levantados | agosto/2026 | Requisitos no plano; Termo de Abertura assinado (confirmado pelo grupo); entrevistas sem evidência anexada (1.2.1). |
| Marco 2 — Protótipo validado pela Adornatta | setembro/2026 | Protótipo verificado (1.2.4); validação pela gestão da loja não demonstrada (1.2.5). |
| Marco 3 — Sistema integrado testado e homologado | outubro/2026 | **Não cumprido.** A rodada com o back-end simulado nunca foi registrada; as rodadas de 29/11 foram técnicas, com o back-end real, e não são homologação pela Adornatta. |
| Marco 2 (SR2) — Back-end e banco reais | 30/11/2026 | Entregue na `main` em 23/11 e funcionando em teste; **sem aceite registrado**, com DEF-01 e DEF-07 abertos. |
| Marco 4 — Lançamento e Termo de Aceite | até 25/11 (lançamento) e 30/11 (aceite) | Lançamento **não ocorreu**; Termo de Aceite revisado, sem assinatura. |

| Requisito para aprovação (plano 6.1) | Avaliação |
|---|---|
| Quatro fluxos principais com o back-end real | **Atende** (condição 1) |
| Compra e estoque sem erros críticos | **Não atende** (condição 2, DEF-01) |
| Uso em computador e celular sem rolagem horizontal | **Não atende** (condição 4, DEF-02 e DEF-09) |
| Termo assinado pelos proprietários e aprovação do patrocinador | **Não obtido** |

### 2.4 Critérios de encerramento do Termo de Abertura

**Encerramento normal** (todas as Entregas Principais e requisitos de aprovação atendidos; Termo de Aceite assinado até a AV2): **não atendido.**

**Critérios de cancelamento ou encerramento antecipado** — situação observada:

| Critério | Situação |
|---|---|
| Proprietários desistem ou ficam indisponíveis por mais de 2 semanas | Sem evidência de desistência. A participação da Adornatta não é avaliável: não há registro de validações nem de comunicações (SR4, seção 2). |
| Custo projetado acima de R$ 57.508 sem mudança aprovada | **Possível.** A previsão do SR2 (seção 9, conferida) indica excedente de 301 h (R$ 6.114) sobre a capacidade orçada de R$ 52.280, ou seja, cerca de R$ 58.394 (R$ 886 acima do orçamento total). Não há custo real apurado nem uso da reserva autorizado; a estimativa por horas da seção 4.3 não altera essa previsão. |
| Perda de 2 ou mais dos 4 desenvolvedores sem reposição | **Em análise.** Pelo critério de participação da gerência (só commits), dois dos quatro desenvolvedores constam como "não fez" entre 17/11 e 28/11. O critério não mede horas nem trabalho fora do repositório, e não há registro de saída de integrante. |
| Previsão de entrega depois da AV2 sem novo prazo autorizado | **Sim.** O lançamento de 25/11 não ocorreu, e não há nova data aprovada (decisão D-6). |
| Premissa essencial deixa de valer (insumos da loja) | **Parcial.** Fotos e descrições foram entregues; faltam textos legais, dados da empresa, tabela de frete, catálogo e estoque reais e dados para a linha de base. |

---

## 3. Validação do escopo (EAP item por item)

Fonte: Dicionário da EAP (40 pacotes) e SR4, seção 3. **Verificado** = evidência suficiente, sem aceite formal. Legenda do SR2: ✅ verificado · 🔶 pendente, iniciado · ⬜ pendente, não iniciado · ❌ não demonstrado (pacote de gestão sem o registro exigido).

| Pacote | Situação em 29/11 | Observação |
|---|---|---|
| 1.1.1 a 1.1.4 — Gestão | ❌ (🔶 iniciado) | Retiradas e riscos registrados no SR4, sem decisão de quem aprova, controle de gasto nem atas. |
| 1.2.1 | 🔶 | Entrevistas não anexadas. |
| 1.2.2, 1.2.3, 1.2.4 | ✅ | Escopo, atores e protótipo. O acesso do cliente ao painel foi testado em 29/11 (tela e API, 403). |
| 1.2.5 | ⬜ | Sem validação do protótipo pela Adornatta. |
| 1.3.1, 1.3.2, 1.3.4, 1.3.5, 1.3.6 | ✅ | Reverificados com o back-end real. A lista de desejos é só em memória (perde-se ao recarregar). |
| 1.3.3 — Catálogo, busca e detalhes | 🔶 | Reverificação falhou: os detalhes não mostram a categoria (MAN-04). |
| 1.3.7 — Informações legais | 🔶 | A confirmação mostra itens e valor, sem subtotal (DEF-04). Textos legais e dados da empresa ausentes (RET-C1); frete e prazo retirados (RET-A). |
| 1.4.1, 1.4.2, 1.4.3 — Painel | ✅ | Reverificados. O painel oferece um sexto status, "Confirmado", que a API recusa (DEF-03). |
| 1.4.4 — Registro de vendas | 🔶 | Diverge: não há registro de venda; as vendas derivam do pagamento aprovado (decisão D-7). |
| 1.5.1, 1.5.2 | ✅ | APIs de produtos/estoque e de pedidos verificadas no banco real. O DEF-01 afeta o cancelamento após falha no pagamento. |
| 1.5.3 | 🔶 | Mesma divergência de 1.4.4. |
| 1.5.4 | ⬜ | Retirado (RET-B), aguardando autorização; sem persistência. |
| 1.5.5 | 🔶 | bcrypt, cookie `HttpOnly`/`Secure`, isolamento entre clientes e rotas do painel comprovados. HTTPS em produção não demonstrado; o logout não invalida o token (DEF-08). |
| 1.5.6 | 🔶 | O número do cartão não é guardado (testado) e a assinatura do webhook é validada. Pix e cartão não testados, por falta de conta de homologação. |
| 1.6.1, 1.6.2, 1.6.3 | 🔶 | Os quatro fluxos passaram; compra e baixa funcionam, mas o DEF-01 é falha grave de estoque; no celular há rolagem lateral (DEF-02) e botão invisível (DEF-09). |
| 1.6.4 | 🔶 | Lista criada (DEF-01 a DEF-11 e MAN-01 a MAN-05), sem correção nem regressão. |
| 1.6.5 | ⬜ | Sem termo de homologação. |
| 1.7.1, 1.7.2, 1.7.3, 1.7.4 — Documentação | 🔶 | Manuais testados pela gerência, com 5 falhas; o Manual do Banco aponta para arquivo removido; a API não está documentada. |
| 1.8.1 a 1.8.4 | ⬜ | Carga, linha de base, treinamento e lançamento não demonstrados. |
| 1.8.5 — Termo de Aceite | 🔶 | Revisado, com as condições verificadas em 29/11; sem assinatura. |

**Contagem:** 13 verificados, 16 iniciados, 7 não iniciados e 4 não demonstrados, de 40 pacotes. Dos 35 pacotes com janela encerrada em 29/11 (todos, exceto 1.1.1 a 1.1.4 e 1.8.5, que vão até 30/11), 13 estão verificados (37%).

**Entregas Principais do Termo de Abertura:** (1) protótipo validado: **parcial**, falta a validação da loja; (2) módulo do cliente: **implementado e reverificado, com ressalvas** (1.3.3, DEF-02, DEF-04 e DEF-09); (3) painel administrativo: **implementado e reverificado, com ressalvas** (1.4.4 e DEF-03); (4) documentação: **parcial**, com 5 falhas nos manuais e sem a API documentada.

**Itens fora da EAP:** o status "Confirmado" nas telas diverge dos cinco status do Dicionário (decisão D-8). A inclusão do pacote 1.3.7 no escopo (plano e dicionário 2.0, em 04/10) não tem decisão do patrocinador registrada nos documentos consultados; ela é tratada junto com RET-A e RET-C1.

---

## 4. Desempenho final por área (planejado vs. realizado)

### 4.1 Escopo

| Planejado | Realizado | Desvio e causa |
|---|---|---|
| 40 pacotes, 4 Entregas Principais, lançamento em produção | Código na `main` com front-end e back-end reais; manuais; 13 pacotes verificados; sem produção | **Desvio alto.** Em 28/11 a gerência determinou as retiradas RET-A a RET-C3 por falta de tempo (seção 5.1), sem autorização do patrocinador. Causas: seção 7. |

O que deu certo: telas do cliente e do painel, back-end com autenticação, pedidos e estoque, e remoção do servidor simulado. O que deu errado: nenhum aceite registrado, lançamento e carga não realizados e pacotes em aberto.

### 4.2 Tempo (cronograma)

| Marco / atividade | Planejado | Situação em 29/11 |
|---|---|---|
| Insumos da Adornatta | 06/11 | Parcial: fotos e descrições entregues; faltam textos legais, dados da empresa e tabela de frete |
| Fim de 1.5 no Dicionário (risco R-11) | 10/11 | Back-end pronto na `dev` em 12/11 e na `main` em 23/11 |
| Homologação, rodada 2 (1.6) | 11 a 17/11 | Não feita na janela; duas rodadas técnicas da gerência em 29/11, sem a Adornatta |
| Documentação (1.7) | até 20/11 | Commits em 23, 27 e 28/11; manuais testados em 29/11, com 5 falhas |
| Carga e treinamento (1.8.1, 1.8.3) | até 20/11 e 24/11 | Não demonstrados |
| Linha de base dos indicadores (1.8.2) | 26/10 a 24/11 | Não demonstrada; janela vencida |
| Lançamento (1.8.4) | até 25/11 | Não ocorreu |
| Marco 2 (SR2) — back-end e banco reais | 30/11 | Na `main` desde 23/11, sem aceite |
| Termo de Aceite (1.8.5) | 26 a 30/11 | Revisado, sem assinatura |

- **Índice de desempenho de prazo (IDP/SPI): 0,62** em 29/11 (VA 1.554 h; VP ≈ 2.492,5 h; esforço restante de 946 h pela regra do SR2). Tinha sido 0,64 no SR2 e no SR3.
- A previsão do SR2 para o Marco 2 (05/01/2027) não foi recalculada, porque a alocação por pessoa (D2) nunca foi definida. O caminho crítico do plano não cabe até 30/11.
- Causas principais: disponibilidade da equipe PSW abaixo do planejado e back-end real concluído tarde, com o primeiro teste de sistema só em 29/11.

### 4.3 Custo

| Item | Valor |
|---|---|
| Orçamento aprovado | R$ 57.508 (R$ 52.280 base + R$ 5.228 de reserva) |
| Custo real apurado por apontamento | **Não apurado:** nenhum apontamento de horas foi fornecido desde o SR2 (a decisão D4, apontamento semanal, não foi implantada). O SR2 registrou 16 h da PSW entre 12/10 e 02/11 |
| Custo estimado por horas (premissa dos gerentes, abaixo) | **360 h da PSW, ou R$ 7.312,50** (14,1% dos R$ 52.000 da PSW; 12,7% do orçamento total) |
| Índice de desempenho de custo (IDC/CPI) | Não calculável e não usado como medida de eficiência (ver abaixo) |
| Previsão do SR2 (conferida na seção 9 do SR2) | Excedente de 301 h (R$ 6.114), acima da reserva; faltariam 44 h (R$ 886) mesmo com a reserva |
| Uso da reserva | Nenhum uso autorizado registrado |
| Efeito das retiradas e da MUD-01 | Reduziriam o esforço restante, mas nada foi aprovado e o efeito não foi calculado |

**Estimativa do custo por horas (premissa dos gerentes, complementar ao SR4).** Como não há apontamento, as horas da PSW foram estimadas com duas premissas: (a) cada um dos quatro desenvolvedores trabalhou 3 h por semana nas 14 semanas do projeto (25/08 a 30/11/2026, 98 dias), ou seja, 42 h por pessoa; (b) cada commit realizado soma 2 h de trabalho ao desenvolvedor que o fez. Os commits foram contados no histórico do GitHub, nos oito branches do repositório (`Frontend`, `Mendes-Vinicius/Backend`, `Mendes-Vinicius/Frontend`, `Second`, `Tamires/update`, `dev`, `main` e `second`), sem repetir os commits que aparecem em mais de um branch: 99 commits distintos, dos quais 96 de desenvolvedores da PSW. A taxa é a do plano: R$ 20,3125 por hora (R$ 52.000 ÷ 2.560 h).

| Desenvolvedor (PSW) | Base: 14 semanas × 3 h | Commits | Horas dos commits (× 2 h) | Horas totais | Custo estimado |
|---|---:|---:|---:|---:|---:|
| Vinicius da Silva Mendes | 42 h | 46 | 92 h | 134 h | R$ 2.721,88 |
| Tamires Barbosa dos Santos | 42 h | 38 | 76 h | 118 h | R$ 2.396,88 |
| Pedro Pimentel Nunes | 42 h | 12 | 24 h | 66 h | R$ 1.340,63 |
| João Henrique Lima Gualberto | 42 h | 0 | 0 h | 42 h | R$ 853,13 |
| **Total** | **168 h** | **96** | **192 h** | **360 h** | **R$ 7.312,50** |

Os custos por pessoa estão arredondados ao centavo; o total é calculado sobre as 360 h (360 × R$ 20,3125).

- **Critério de contagem:** entram todos os commits, inclusive os 12 de merge, o mesmo critério da seção 4.7 (38 commits na `main` entre 17/11 e 28/11). Sem os merges, o total seria de 336 h (R$ 6.825,00).
- **Autoria:** as identidades do mesmo integrante foram unificadas (`Mendes-Vinicius` e `Vinicius Mendes`; `musafir` e `Musafir`; `PedroPimentelN` e `Pedro`). Dois commits do branch `Second`, de 06/10, têm autor "unknown" (computador de laboratório do CEFET-RJ) e foram atribuídos a Pedro, o que o grupo confirmou; tratam do mesmo trabalho que ele continuou nas horas seguintes (estilização de produtos, cabeçalho e rodapé). Sem eles, o total seria de 356 h (R$ 7.231,25).
- **Fora da conta:** os 3 commits de 29/11 da GPTI (Gabriel, Igor e Matheus, com envio de documentos), porque o custo calculado é o da PSW.
- **João:** não tem commits no repositório; suas 42 h vêm só da premissa de 3 h por semana.
- **Limites:** o número de commits não mede esforço de fato, e o trabalho fora do repositório (reuniões, testes, documentos) não aparece, a não ser pelas 3 h semanais da premissa. As horas da GPTI não estão no orçamento (8 h apontadas na semana de 26/10 a 01/11; as demais não foram informadas).
- **Uso:** a estimativa **não substitui** o custo real, **não gera IDC** (1.554 h de valor agregado contra 360 h estimadas dariam um índice sem significado) e **não altera** a previsão de excedente do SR2. Como ela fica muito abaixo das 2.560 h orçadas para a PSW, a previsão do SR2, calculada por esforço restante contra capacidade, continua sendo a referência de custo do projeto até o patrocinador decidir sobre D3 e D4 (seção 5.2).

### 4.4 Qualidade

**Classificação do SR4: VERMELHA para produção** (era amarela no SR3).

| Condição do Termo de Aceite | Resultado |
|---|---|
| 1. Quatro fluxos principais com o back-end real | **Atende** |
| 2. Compra e estoque sem falha grave | **Não atende** (DEF-01) |
| 3. Confirmação com itens, subtotal e valor | **Não atende** (DEF-04) |
| 4. Computador e celular sem rolagem horizontal | **Não atende** (DEF-02, DEF-09) |
| 5. Lista de desejos em memória | **Atende** |
| 6. Defeitos corrigidos ou aceitos como limitação | **Não atende** (11 defeitos listados, nenhum tratado) |
| 7. Manuais testados por quem não os escreveu | **Não atende** (MAN-01 a MAN-05, DEF-07) |
| 8. Carga do catálogo e do estoque | Não testado (bloqueado: faltam os dados da Adornatta) |
| 9. Linha de base dos indicadores | Não testado (bloqueado: faltam os dados da loja) |
| 10. Registro escrito de mudanças e decisões | **Não atende** (faltam as decisões de quem aprova) |

**Resumo:** 2 condições atendem, 6 não atendem e 2 estão bloqueadas.

**Pontos positivos (comprovados em teste em 29/11):** senhas com bcrypt, cookie `HttpOnly` com `SameSite=Lax` e `Secure` em produção, JWT de 1 hora, CORS restrito, role restrita do banco, isolamento entre clientes, rotas do painel recusando cliente (403), recusa de total adulterado, de número completo de cartão e de webhook sem assinatura, reserva e devolução de estoque.

**Defeitos de maior peso:**

| ID | Severidade | Defeito |
|---|---|---|
| DEF-01 | Alta | Pedido com falha no pagamento não pode ser cancelado e mantém o estoque reservado |
| DEF-07 | Alta | Instalação do zero impossível: o esquema-base foi removido da `main` em 28/11 |
| DEF-11 | Alta | Credenciais de desenvolvimento no histórico público do GitHub (devem ser revogadas) |
| DEF-02 | Média | Rolagem horizontal no celular, causada pelo rodapé |
| DEF-03 | Média | O status "Confirmado" aparece como "Em preparação" |
| DEF-09 | Média | No celular, o botão "Adicionar ao carrinho" do catálogo é invisível |
| DEF-04 | Baixa | Confirmação sem subtotal identificado |

Os demais (DEF-05, DEF-06, DEF-08 e DEF-10) e as falhas dos manuais estão no resultado dos testes e no SR4 (seção 7.2).

### 4.5 Riscos

Numeração do plano (R-1 a R-12), a mesma usada no SR2, no SR3 e no SR4. Nenhum risco aberto foi encerrado com evidência; apenas R-5 está fechado. Destino proposto, sujeito à decisão do grupo:

| # | Risco | Situação em 29/11 (SR4) | Destino proposto |
|---|---|---|---|
| R-1 | Indisponibilidade do gerente da loja | Em aberto; sem agenda nem substituto | Encerra com o projeto |
| R-2 | Baixa adesão dos clientes | Em aberto; sem lançamento | Transfere à operação (Adornatta) |
| R-3 | Estoque desatualizado ou venda de item esgotado | Em aberto, causa confirmada em teste (DEF-01) | Transfere à operação, após corrigir o DEF-01 |
| R-4 | Vazamento de dados | **Ocorrido** (credenciais no histórico público, DEF-11; vazamento de dados de clientes não demonstrado) | Transfere à operação, após a ação Q-A |
| R-5 | Atraso por falta de imagens e descrições | **Fechado** (catálogo de teste com imagens e descrições nos 11 produtos) | Fechado |
| R-6 | Back-end simulado chegar à produção | Em aberto, mitigado (`json-server` e `db.json` removidos da `main`) | Transfere à operação, até confirmar no deploy |
| R-7 | Falha ou atraso da integração de pagamento | **Ocorrido** (DEF-01 e DEF-05; sandbox e estorno sem teste) | Transfere à operação, após a homologação do pagamento |
| R-8 | Perda de integrante ou sobrecarga | **Ocorrido** | Encerra com o projeto |
| R-9 | Estouro de custo ou prazo | **Ocorrido** (IDP 0,62; lançamento não ocorreu) | Encerra com o projeto |
| R-10 | Crescimento ou alteração de escopo | Em aberto; retiradas sem autorização | Encerra com a decisão D-9 |
| R-11 | Datas de 10/11 e 30/11 sem confirmação | Em aberto; sem aceite nem nova data | Encerra com a decisão D-6 |
| R-12 | Disponibilidade menor que a planejada | **Ocorrido** | Encerra com o projeto |

Não há uso autorizado da reserva de contingência. **Risco novo, fora do registro do plano:** vender sem textos legais, dados da empresa e informação de frete e prazo pode descumprir a LGPD, o Código de Defesa do Consumidor (inclusive o direito de arrependimento em 7 dias) e o Decreto nº 7.962/2013. Ação proposta no SR4: validação jurídica antes de qualquer venda (Fernando).

### 4.6 Comunicações e partes interessadas

| Mensagem prevista (plano 8.1) | Envio | Recebimento e efeito |
|---|---|---|
| Andamento, impedimentos, riscos e decisões às equipes, incluindo os defeitos de 29/11 | Sem registro | Sem registro |
| Cobrança de insumos à Adornatta | Feita antes do SR3; data não registrada | Fotos e descrições recebidas; o restante não chegou |
| Validações e demonstrações à Adornatta | Sem registro | Sem registro |
| Prestação de contas e decisões ao patrocinador (SR2, SR3 e retiradas) | Sem registro | Nenhuma resposta registrada |
| Treinamento e divulgação | Depende da data de lançamento | Não aplicável ainda |

O SR1 a SR4 foram produzidos. O engajamento do patrocinador, da Adornatta e dos funcionários da loja é "não avaliável", exceto: a Adornatta aparece como "apoiador em parte" (entregou parte dos insumos). Há avanço técnico rastreável de dois integrantes da PSW, e a gerência executou as rodadas de teste de 29/11. Desde o SR2, nenhuma decisão do patrocinador nem validação da Adornatta foi registrada.

### 4.7 Recursos

- **PSW:** entre 17/11 e 28/11 foram 38 commits na `main`: 7 de Vinicius e 31 de Tamires. Pelo critério da gerência (só commits, sem medir horas nem trabalho fora do repositório), João e Pedro constam como **"não fez"** no período; o último commit de Pedro observado é de 13/10 (`07b6f9f`), e o SR2 (Q-10) já registrava João sem commits.
- **GPTI:** não há registro individual das atividades no SR4; a gerência executou as duas rodadas de teste de 29/11 (sem commit).
- **Liberação:** informal, como no calendário acadêmico; os integrantes são liberados ao fim do período, exceto quem estiver em prova final.

### 4.8 Aquisições e contratos

Não há contratos formais de fornecedor nos documentos consultados. O Mercado Pago está integrado, mas sem conta de homologação (Pix, cartão e estorno sem teste); o token exposto no histórico deve ser revogado (Q-A), e a titularidade da conta não está registrada. A hospedagem não está definida e o domínio não consta como contratado; portanto, não há contrato de hospedagem ou domínio a transferir ou encerrar.

---

## 5. Solicitações de mudança, pendências e decisões

Nenhuma decisão do patrocinador está registrada como tomada até 29/11. A linha de base do plano não foi alterada.

### 5.1 Mudanças em análise

| ID | Proposta | Situação em 29/11 |
|---|---|---|
| MUD-01 | Retirar 1.8.1 a 1.8.5 e ajustar o Termo (D1) | Pendente; a RET-C3 vai na mesma direção, também sem decisão |
| MUD-02 | Vincular a reserva (R$ 5.228) ao risco 6 e criar reserva gerencial (D3) | Pendente; nenhum uso da reserva autorizado |
| MUD-03 | Responsáveis nominais no Dicionário | Atendida em documento (Dicionário revisado de 28/11), como proposta e sem aceite |
| MUD-04 | Redistribuir 1.5 entre os desenvolvedores (D2) | Não ocorreu: o back-end ficou com Vinicius e a integração e a documentação com Tamires; João e Pedro não fizeram no período |
| RET-A | Retirar frete calculado e prazo por região (escopo, EAP, testes e Termo) | Determinada pela gerência em 28/11; aguarda autorização |
| RET-B | Retirar a lista de desejos persistente (1.5.4) | Idem |
| RET-C1 | Retirar textos legais e dados da empresa **só do Termo de Aceite** | Idem; o item continua no escopo (1.3.7), em aberto |
| RET-C2 | Retirar Pix e cartão reais **só do Termo de Aceite** | Idem; o pagamento continua no escopo (1.5.6), não homologado |
| RET-C3 | Retirar evidências de treinamento e lançamento **só do Termo de Aceite** | Idem; 1.8.3 e 1.8.4 continuam no escopo, em aberto |

Nenhum item retirado foi concluído por força da retirada, e o efeito em prazo e custo não foi calculado. O Termo de Aceite não atesta conformidade legal, funcionamento de pagamento real, equipe treinada nem loja lançada.

### 5.2 Decisões do patrocinador necessárias para o encerramento

| # | Decisão | Origem |
|---|---|---|
| D1 | Linha de base: manter a implantação comercial ou retirar 1.8 (MUD-01) | SR2 |
| D2 | Alocação de 1.5 (MUD-04) — perdeu o objeto: 1.5 foi feito por uma pessoa | SR2 |
| D3 | Reserva de contingência (MUD-02) | SR2 |
| D4 | Apontamento semanal de horas | SR2 |
| D5 | Escopo de 1.5.6 — o Mercado Pago foi integrado sem decisão | SR2 |
| D-6 | Nova data de lançamento e aceite, ou 30/11 com escopo reduzido | SR4 |
| D-7 | Aceitar as vendas derivadas do pagamento (1.4.4 e 1.5.3) | SR3 |
| D-8 | Cinco status do pedido ou inclusão de "Confirmado" (DEF-03) | SR4 |
| D-9 | Autorizar RET-A, RET-B e RET-C1 a RET-C3, com a ressalva legal | SR4 |
| D-10 | Como tratar os pacotes em aberto no encerramento (1.3.7, 1.5.6 e 1.8.1 a 1.8.4) | SR4 |
| D-11 | Exigir a correção de DEF-01 a DEF-04, DEF-07 e DEF-09 antes do aceite ou aceitá-los como limitação escrita | SR4 |

A decisão sobre o **tipo de encerramento** (seção 1) completa a lista. Sem D-9 a D-11, o encerramento com ressalvas não tem base formal.

### 5.3 Pendências com dono e prazo (do SR4, seção 8.2) e destino proposto

| ID | Pendência | Dono | Prazo | Destino proposto |
|---|---|---|---|---|
| Q-A | Revogar o token de pagamento, trocar o segredo de sessão e a senha do banco expostos; avaliar a limpeza do histórico | Vinicius | Imediato | Antes de qualquer outra ação |
| Q-B | Corrigir DEF-01, DEF-05, DEF-08 e DEF-10; DEF-02, DEF-03, DEF-04, DEF-06 e DEF-09; e MAN-01 a MAN-05 | Vinicius e Tamires | 02/12 | Antes da implantação |
| Q-C | Replanejar o lançamento e obter a decisão D-6 | Gabriel | 30/11 | Decidir no encerramento |
| Q-D | Levar ao patrocinador as decisões D1 a D5 e D-7 a D-11 | Gabriel e Fernando | 30/11 | Decidir no encerramento |
| Q-F | Restabelecer a instalação do zero (DEF-07) | Tamires e Vinicius | 02/12 | Antes da implantação |
| Q-G | Repetir os testes após Q-B (regressão) e testar Pix, cartão e webhook em sandbox, Safari e aparelho físico | Gerência GPTI (regressão); Vinicius (sandbox) | 03/12; antes do lançamento | Antes do lançamento |
| Q-H | Obter catálogo e estoque reais e dados para a linha de base, fazer a carga e o treinamento e registrar as comunicações | GPTI | 01/12 | Fase de implantação posterior |
| Q-I | Repetir o teste dos manuais (condição 7) após a correção de MAN-01 a MAN-05 | Igor | 03/12 | Antes da implantação |
| Q-J | Colher o Termo de Aceite revisado com o resultado das condições | Gabriel | até 07/12 | Até a entrega final |
| Q-K | Retomar o apontamento de horas (D4) para fechar custo e valor agregado | Fernando | 01/12 | Até o fechamento do custo |

---

## 6. Transição para operação (handover)

Responsáveis previstos depois do projeto: **operação diária** pelo gerente e funcionários da Adornatta; **manutenção** por equipe de desenvolvimento ou profissional contratado, a definir com a loja (custo estimado de R$ 305 por mês); **medição dos indicadores** pelo gerente da loja, com apoio do patrocinador (seção 5 do Termo de Aceite).

**A transição não foi concluída**, porque não há produção. Situação dos itens:

| Item | Situação |
|---|---|
| Código-fonte na `main` (`60cb5b8`) | Entregue; funciona em teste, com defeitos abertos |
| Esquema-base do banco | Ausente na `main` (DEF-07); uma versão recuperável está no histórico (`5c7d320`) |
| Manuais (Instalação, Operação e Usuário) e README | Testados em 29/11, com 5 falhas (MAN-01 a MAN-05) |
| Documentação técnica (API, banco e deploy) | A API não está documentada; o Manual do Banco aponta para arquivo removido |
| Credenciais e segredos | Expostos no histórico público do GitHub (DEF-11); troca pendente (Q-A) |
| Domínio, hospedagem, HTTPS, logs e backup | Não definidos ou não demonstrados |
| Massa de homologação | Só o seed de desenvolvimento; não há massa permanente (QL-05) |
| Carga do catálogo e do estoque | Não demonstrada; faltam os dados reais |
| Treinamento da equipe da loja e canal de feedback | Não demonstrados |
| Evidências dos testes de 29/11 | Pasta `evidencias-testes` (`20261129-153020` e `20261129-160745`) |
| Medição do 1º e do 3º mês | Definida no Termo de Aceite; sem data de início, porque não há lançamento |

---

## 7. Lições aprendidas

### Negativas

**LA-01 — Registros de gestão não foram mantidos desde o início**
- **Fato:** o SR1 (05/10) já registrava que versões, riscos, mudanças, orçamento e atas não tinham evidência; no SR4 (29/11) o grupo 1.1 continua não demonstrado.
- **Causa (hipótese):** sem rotina semanal nem dono nominal para cada registro.
- **Resolução e uso futuro:** os registros passaram a ser consolidados nos status reports. Em novos projetos, definir dono e rotina semanal para riscos, mudanças, custo e comunicações antes do primeiro marco.

**LA-02 — A disponibilidade da equipe de desenvolvimento ficou muito abaixo do planejado**
- **Fato:** o SR2 reportou cerca de 1,3 h por semana por pessoa contra 40 h planejadas e 0 h na semana de 26/10 a 01/11; entre 17/11 e 28/11 os commits se concentram em dois integrantes.
- **Causa (hipótese):** o plano assumiu capacidade integral num projeto acadêmico que corre junto com outras disciplinas.
- **Resolução e uso futuro:** a redistribuição de 1.5 (MUD-04) nunca ocorreu. Estimar a capacidade real com a equipe antes de fixar as linhas de base e exigir apontamento semanal de horas.

**LA-03 — Credenciais foram versionadas no repositório**
- **Fato:** em 23/11 um arquivo de ambiente preenchido foi enviado (`34bb702`); os valores foram esvaziados e o arquivo removido (`cec07b2`, `52bea33`), mas continuam no histórico, que é público no GitHub (DEF-11).
- **Causa (hipótese):** não havia checklist de segurança nem revisão de pull request antes da integração.
- **Resolução e uso futuro:** revogar e trocar os segredos (Q-A). Pôr o arquivo de ambiente no `.gitignore` desde o primeiro commit, usar varredura de segredos e exigir revisão antes de integrar.

**LA-04 — O back-end real foi integrado e testado tarde**
- **Fato:** o plano previa o back-end real até 10/11. Ele ficou pronto na `dev` em 12/11 e entrou na `main` em 23/11; o primeiro teste do sistema em funcionamento foi em 29/11, um dia antes do encerramento, e encontrou 11 defeitos e 5 falhas nos manuais.
- **Causa (hipótese):** a sequência do plano deixou o maior risco técnico (banco, segurança, pagamento) para o fim, e o `test:http` era só um teste de fumaça, sem regressão.
- **Resolução e uso futuro:** integrar e testar o fluxo principal de ponta a ponta cedo, mesmo que simples, e manter um roteiro de regressão que rode a cada integração.

**LA-05 — Merges sem rastreabilidade quebraram a instalação**
- **Fato:** em 28/11 o merge `5c7d320` levou 29 commits à `main` e, em seguida, o commit `60cb5b8` apagou o esquema-base (169 linhas) sem motivo registrado; os testes precisaram de uma versão recuperada do histórico, e o Manual de Instalação ficou com comandos quebrados.
- **Causa (hipótese):** ausência de estratégia de branches e de revisão obrigatória.
- **Resolução e uso futuro:** restabelecer o esquema-base (Q-F). Usar pull request com revisão, mensagens de commit descritivas e instalação limpa como teste automático antes do merge.

**LA-06 — A solicitação de mudança veio no fim do projeto**
- **Fato:** as retiradas de escopo foram determinadas em 28/11, depois de vencidos o Marco 3 (30/10), o fim de 1.5 no Dicionário (10/11) e o lançamento (25/11); a autorização do patrocinador continua pendente.
- **Causa (hipótese):** não houve reavaliação de prioridades quando os primeiros marcos venceram.
- **Resolução e uso futuro:** acionar o controle de mudanças no primeiro marco vencido e priorizar o fluxo principal desde o início.

**LA-07 — Dependência de insumos da loja**
- **Fato:** textos legais, dados da empresa, tabela de frete, catálogo e estoque reais e dados para a linha de base não chegaram (prazo de 06/11).
- **Causa (hipótese):** sem cobrança formal nem dono do lado da loja.
- **Resolução e uso futuro:** registrar o prazo dos insumos com data e dono, cobrar por escrito e prever alternativa se não chegarem.

**LA-08 — Conta de homologação do pagamento não foi providenciada**
- **Fato:** Pix, cartão e estorno não foram testados por falta de conta de homologação do Mercado Pago; o risco R-7 ocorreu e o `test:mercado-pago` aprova sempre o item manual (DEF-10).
- **Causa (hipótese):** a conta de teste não foi tratada como pré-requisito de 1.5.6 e a decisão do intermediador atrasou (prazo de 16/10).
- **Resolução e uso futuro:** abrir a conta de homologação do provedor junto com a escolha do intermediador e registrar o resultado dos testes.

**LA-12 — Sem apontamento de horas, o custo real não pôde ser apurado**
- **Fato:** o apontamento só começou em 12/10 (média de 4 h por integrante no total), foi 0 h na semana de 26/10 a 01/11 e não foi retomado; a decisão D4 não foi implantada, e o custo real ficou sem apuração no encerramento, restando uma estimativa por premissas (seção 4.3).
- **Causa (hipótese):** o plano previa horas por pessoa, mas não definiu quem registrava, onde nem com que frequência.
- **Resolução e uso futuro:** definir desde o início uma planilha única de horas por pessoa e atividade, com dono e fechamento semanal, e usar o histórico do repositório só como evidência complementar.

### Positivas

**LA-09 — EAP com Dicionário e aceite observável**
- **Fato:** o SR1 classificou cada pacote como verificado, pendente ou não demonstrado, e os SR3 e SR4 conferiram a evolução item por item.
- **Causa:** cada pacote tinha critério de aceite observável.
- **Uso futuro:** repetir esse formato de Dicionário.

**LA-10 — Decisões de segurança e de estoque no back-end**
- **Fato:** os testes de 29/11 comprovaram bcrypt, cookie `HttpOnly`, isolamento entre clientes, rotas do painel recusando cliente (403), role restrita do banco, recusa de total adulterado e reserva e devolução de estoque.
- **Causa:** o registro dos riscos de estoque e de vazamento levou a respostas técnicas concretas.
- **Uso futuro:** reaproveitar esses padrões e o checklist de segurança.

**LA-11 — Status reports que separam "não demonstrado" de "não feito" e testes independentes da gerência**
- **Fato:** os relatórios registraram a evidência de cada afirmação, e a gerência executou duas rodadas de teste com evidências guardadas, que encontraram defeitos antes de qualquer aceite.
- **Uso futuro:** manter essa transparência e os testes feitos por quem não escreveu o código.

---

## 8. Documentos atualizados antes do encerramento

O professor exige que os documentos vivos fiquem com o estado final: cronograma, orçamento (custo real não apurado, seção 4.3), registro de riscos (seção 4.5), registro de mudanças (seção 5.1), comunicações e evidências. O Termo de Aceite foi revisado em 29/11 e o Dicionário da EAP em 28/11. O grupo confirmou que todos estão atualizados e versionados no repositório antes da entrega.

---

## 9. Índice de documentos finais e evidências

| Documento | Local | Situação |
|---|---|---|
| Termo de Abertura e Business Case | [TERMO_E_BUSINESS_CASE_ADORNATTA_GRUPO_A.md](TERMO_E_BUSINESS_CASE_ADORNATTA_GRUPO_A.md) | Versão final, assinado |
| Plano de projeto | [plano-de-projeto-adornatta-v2.md](plano-de-projeto-adornatta-v2.md) | Versão 2.0; linhas de base sem mudança aprovada |
| Declaração de escopo revisada | [Declaração de escopo revisada](Declaracao%20de%20escopo%20%28Plano%20de%20projeto%29%20-%20Adornatta%20-%20revisado.md) | Revisada; retiradas aguardam autorização |
| Dicionário da EAP revisado | [Dicionário da EAP revisado](Dicionario%20EAP%20-%20Adornatta%20-%20revisado.md) | Revisado em 28/11, com responsável nominal proposto |
| Status Report 1 (corte 05/10) | [status_report1.md](status_report1.md) | Final |
| Status Report 2 (corte 02/11) | [status_report2.md](status_report2.md) | Final |
| Status Report 3 (corte 16/11) | [status-report-3-revisado.md](status-report-3-revisado.md) | Revisado |
| Status Report 4 — final (corte 29/11) | [status-report-4.md](status-report-4.md) | Final |
| Termo de Aceite (revisado em 29/11) | [Termo de Aceite - Adornatta - revisado.md](Termo%20de%20Aceite%20-%20Adornatta%20-%20revisado.md) | **Sem assinatura** |
| Resultado dos testes de 29/11 | [resultado_testes.md](resultado_testes.md) | Final |
| Evidências dos testes | [`20261129-153020`](../evidencias-testes/20261129-153020/) e [`20261129-160745`](../evidencias-testes/20261129-160745/) | Final |
| Manual do Usuário e roteiro de testes revisados | [Manual do Usuário revisado](../Manuais/MANUAL_USUARIO%20-%20revisado.md) e [roteiro de testes revisado](../Manuais/MANUAL_BANCO_TESTE_ADMIN%20-%20revisado.md) | Revisados, com falhas (MAN-01 a MAN-05) |
| Registro de riscos | Seção 4.5 deste termo e SR4, seção 6 | Atualizado em 29/11 |
| Registro de mudanças e decisões | Seção 5 deste termo e SR4, seção 5 | Decisões pendentes |
| Controle de valor agregado | SR2 (seções 6 a 9), SR3 (seção 4) e SR4 (seção 4.2) | Último cálculo: IDP 0,62 em 29/11 |
| Código-fonte e histórico | <https://github.com/TamiresMusafir/adornatta> | `main` no commit `60cb5b8` |

---

## 10. Aceite formal e assinatura

Este termo registra o encerramento do projeto Loja Virtual Adornatta, conforme o tipo selecionado na seção 1, com as pendências, solicitações de mudança e decisões das seções 3 e 5. **Ao assinar abaixo, o patrocinador declara o projeto oficialmente encerrado.** Sem esta assinatura, o projeto não está encerrado. A demonstração do produto não substitui o aceite formal, e este termo não substitui o Termo de Aceite dos proprietários da Adornatta. Assinaturas simbólicas, para fins da disciplina.

| Papel | Nome | Assinatura | Data |
|---|---|---|---|
| **Patrocinador — assino aqui para encerrar o projeto** | Prof. Diogo Silveira Mendonça | | |
| Gerente de projeto (GPTI) | Fernando Lira Barbosa | | |
| Gerente de projeto (GPTI) | Gabriel Felipe Martins da Silva | | |
| Gerente de projeto (GPTI) | Igor Roberto da Silva Tabelini | | |
| Gerente de projeto (GPTI) | Matheus Dinis Francellino | | |
| Representante da equipe PSW | Vinicius da Silva Mendes | | |
