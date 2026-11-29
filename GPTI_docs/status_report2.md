# Status Report 2 — Loja Virtual Adornatta

## 0. Legendas

**Cores da situação geral** (seção 2)

| Cor | Escopo | Prazo | Custo |
|---|---|---|---|
| 🟢 Verde | ≥ 95% dos pacotes com janela encerrada estão verificados | Marco 2 previsto até a data planejada **e** IDP ≥ 0,95 | Custo previsto dentro do orçamento liberado (R$ 52.280), sem usar a reserva |
| 🟡 Amarelo | De 80% a 94% | Atraso do Marco 2 até a folga da linha de base (15 dias) **ou** IDP entre 0,80 e 0,94 | Custo previsto cabe no orçamento somente com a reserva de contingência (R$ 5.228) |
| 🔴 Vermelho | Abaixo de 80% | Atraso maior que 15 dias **ou** IDP abaixo de 0,80 | Custo previsto ultrapassa o orçamento total (R$ 57.508), mesmo com a reserva |

**Situação dos pacotes** (seção 3)

| Rótulo | Significado |
|---|---|
| ✅ Verificado | O critério de aceite do dicionário foi verificado com evidência: teste da correção da PSW ou documento |
| 🔶 Pendente — iniciado | Há trabalho no repositório ou em documento, mas o critério ainda não foi verificado |
| ⬜ Pendente — não iniciado | Não há evidência de trabalho no repositório nem em documento |
| ❌ Não demonstrado | O pacote de gestão existe, mas não tem o registro que o critério exige |

**Situação das atividades** (seção 4)

| Ícone | Significado |
|---|---|
| ✅ Concluída no prazo | Critério verificado e entregue até o M1 (06/10). Pela premissa do grupo, tudo o que foi entregue está dentro do prazo |
| 🔶 Em andamento | Iniciada, ainda sem o critério verificado |
| 🟥 Atrasada | A janela planejada já terminou e a atividade não está concluída |
| 🔴 Crítica | Está no caminho crítico do Marco 2 |
| ⬜ Não iniciada | A janela já começou e não há evidência de início |
| ⏳ Futura | A janela começa depois de 02/11 |

**Siglas e convenções**

| Sigla | Significado |
|---|---|
| VP, VA, CR | Valor planejado, valor agregado e custo real, todos em horas |
| VPr, VC | Variação de prazo (VA − VP) e variação de custo (VA − CR) |
| IDP, IDC | Índice de desempenho de prazo (VA ÷ VP) e de custo (VA ÷ CR) |
| ENT, EPT | Estimativa no término e estimativa para terminar |
| BAC | Orçamento no término, em horas: 2.500 h |
| d.u. | Dias úteis (segunda a sexta, sem os feriados nacionais de 20/11, 25/12 e 01/01), a 8 h por dia |
| A definir (PSW) | Responsável PSW ainda não definido pela equipe de desenvolvimento (questão Q-10 e decisão D2) |
| (proposta) | Nome sugerido pela GPTI: em PSW, a partir da autoria nos commits (atividades concluídas); em GPTI, onde o dicionário não define uma pessoa. A equipe precisa confirmar |
| -P / -G | Parte da atividade executada por PSW ou por GPTI. O pacote foi dividido para que cada atividade tenha uma única pessoa |
| M1 / M2 | Marco 1 (entrega PSW da AV1, 06/10/2026) e Marco 2 (entrega PSW do back-end e do banco reais, 30/11/2026) |
| Janelas A a I | Períodos planejados da linha de base, descritos na seção 6 |
| n.a. | Não apontado. Não existe apontamento de horas por atividade |
| n.i. | Não informado. A equipe não informou as horas daquela semana |
| n.d. | Não definido. A linha de base não define a capacidade da GPTI, e o valor por desenvolvedor depende dos responsáveis de PSW |

## 1. Identificação, data de status e período

- **Projeto:** Loja Virtual Adornatta.
- **Patrocinador:** Diogo Silveira Mendonça.
- **Gerentes (GPTI):** Fernando Lira Barbosa, Gabriel Felipe Martins da Silva, Igor Roberto da Silva Tabelini e Matheus Dinis Francellino.
- **Data de status:** 02/11/2026. Todos os números valem até este dia.
- **Período coberto:** 25/08/2026 a 02/11/2026, continuando o Status Report 1 (corte em 05/10/2026).
- **Marco 2 avaliado:** entrega PSW do back-end e do banco reais (pacote 1.5), com data planejada de **30/11/2026**, confirmada pela equipe. O SR1 e o Dicionário traziam 10/11/2026 para o back-end real e para o fim das atividades de 1.5 (seção 4); neste SR o marco passa a ser a data final, 30/11/2026, o que é registrado em R-11.
- **Linha de base:** a aprovada na AV1, composta por Plano de Projeto e Dicionário da EAP de 04/10/2026, Termo de Abertura e Business Case. O BAC é de 2.500 h (1.980 h de PSW e 520 h de GPTI, Plano seção 5.4).
- **Mudanças aprovadas:** nenhuma. As mudanças MUD-01 a MUD-04 aguardam decisão e, até lá, vale o plano original.
- **Base de verificação:** a branch `main` do repositório, consultada em 02/11/2026 (25 commits): `package.json`, `db.json`, `MANUAL_INSTALACAO.md` e estrutura de `src/`. Também a devolutiva da PSW (PR #6, `avaliacao/av1-psw.md`, revisão de 26/10) e a devolutiva da GPTI (`av1-gpti.md`).
- **Premissas do grupo para este relatório:**
  1. Não existe apontamento de horas por funcionalidade. Por isso, **tudo o que foi entregue até 02/11 é considerado dentro do prazo**: o início e o fim reais das atividades concluídas são iguais aos planejados, com fim no M1 (06/10).
  2. A regra de crédito é **50/50** (seção 6).
- **Apontamento de horas (CR):** a PSW mede desde a semana de **12/10/2026**, com 16 h no total (média de 4 h por integrante, sem separação por atividade e sem detalhe por semana). Na semana de **26/10 a 01/11**, a PSW informa **0 h**: nenhum integrante trabalhou, e o repositório não tem commits nela. Por isso, as 16 h (se confirmadas) estão nas semanas de 12–18/10, 19–25/10 e em 02/11. As semanas de 25/08 a 11/10 **não foram medidas e não serão reconstituídas**, porque não há registro de horas por funcionalidade. A GPTI informa **2 h por integrante (8 h no total)** na semana de **26/10 a 01/11**; as demais semanas da GPTI não têm apontamento.

### 1.1 Correções da AV1 incorporadas

| Desconto da AV1 | Correção | Onde |
|---|---|---|
| Cronograma sem pessoa, predecessora e duração (−12) | Cada atividade tem predecessora, duração e datas. As atividades de GPTI têm uma única pessoa. As de PSW têm o campo de responsável reservado ("a definir") para a equipe de desenvolvimento preencher com uma pessoa por atividade. A coluna "Executor" mostra quem fez o trabalho já entregue, segundo os commits | Seção 4 |
| Sem tabela semanal de pessoa, tarefa e horas (−7) | Apontamento semanal e plano semanal até o M2, por pessoa | Seção 10.2 |
| Protótipo × implantação comercial (−2, −2, −1) | Aberta a mudança MUD-01. Até a decisão, vale a linha de base da AV1 | Seções 11 e 12 |
| Contingência sem risco e sem reserva gerencial (−2) | MUD-02: reserva vinculada ao risco 6 (257 h) e reserva gerencial separada | Seções 11 e 12 |
| Nenhuma oportunidade (−1) | Registrada a oportunidade O-1 | Seção 11.3 |
| Donos de risco e comunicação eram equipes (−1) | Uma pessoa por risco, questão e ação | Seções 11 e 13 |
| Coluna A do dicionário por equipe; 1.3.7 sem pessoa (−3, −1) | Uma pessoa por atividade no cronograma. A atualização do dicionário é a MUD-03 | Seções 4 e 11 |

## 2. Situação geral

| Dimensão | Cor | Número | Justificativa (critério na seção 0) |
|---|---|---|---|
| Escopo | 🟡 **Amarelo** | 12 de 15 pacotes com janela encerrada estão verificados (80%). No total, 12 de 40 (30%) | Faltam 1.2.1, 1.2.3 e 1.2.5. Não houve mudança de escopo. |
| Prazo | 🔴 **Vermelho** | IDP = 0,64. M2 previsto para 05/01/2027, com atraso de 36 dias sobre 30/11/2026 | No repositório, 1.5 não foi iniciado (a `main` ainda usa `json-server`). Faltam 560 h críticas (1.3.7-P + 1.5) para 608 h de capacidade da PSW até 30/11, e elas só cabem se forem divididas entre os quatro. |
| Custo | 🔴 **Vermelho (previsão)** | EPT de PSW = 909 h, contra 608 h de capacidade orçada até 30/11. Excedente de 301 h (R$ 6.114), maior que a reserva (R$ 5.228) | Mesmo com a reserva, faltam 44 h (R$ 886). O IDC acumulado não pode ser calculado (seção 8). |

### Respostas às três perguntas

1. **O caminho crítico ainda entrega o M2 em 30/11?** Não. A previsão é **05/01/2027**, com atraso de 36 dias. Redistribuindo o pacote 1.5 entre os quatro desenvolvedores, a previsão seria 27/11/2026, três dias antes de 30/11, mas só se o trabalho for feito em paralelo: pela precedência da seção 4, a cadeia de 340 h dura 43 d.u. mesmo com pessoas diferentes (seção 5).
2. **O valor agregado mostra trabalho no ritmo e no custo planejados?** No ritmo, não. O VA é de 1.227 h contra um VP de 1.922,2 h, o que dá **IDP = 0,64**. O front-end da AV1 rende 956 h, e as atividades iniciadas, a 50%, rendem 271 h. No custo, o IDC acumulado não pode ser calculado porque o CR só existe a partir de 12/10. No período medido, o IDC é de 1,69 (27 h ÷ 16 h), um valor inflado pelo crédito de 50% dado ao início de duas tarefas pequenas.
3. **As horas que faltam cabem na capacidade até o M2?** Só em parte. As 560 h do caminho crítico (1.3.7-P + 1.5) cabem nas 608 h de capacidade da PSW até 30/11 (4 × 8 h × 19 d.u.) se forem divididas entre os quatro (140 h cada, para 152 h por pessoa). Na distribuição do dicionário não cabem, porque uma pessoa fica com 340 h. Somando todas as 720,7 h de PSW previstas até 10/11, o total passa de 608 h. Na GPTI faltam 171,1 h, e a linha de base não define a capacidade da GPTI.

## 3. Escopo desde o Status Report 1

Não houve mudança de escopo. A situação foi conferida no repositório, e quatro pacotes foram reclassificados em relação ao SR1, porque um pacote só conta como concluído quando o critério do dicionário foi verificado.

| Pacote | SR1 (05/10) | 02/11 | Evidência no repositório ou em documento |
|---|---|---|---|
| 1.1.1 a 1.1.4 | Não demonstrado | ❌ Não demonstrado (🔶 iniciado) | O plano e o SR1 existem, mas não há histórico de versões, registro vivo, controle de gasto nem ata. Este SR inicia esses registros. |
| 1.2.1 | Pendente | 🔶 Pendente — iniciado | Os requisitos estão no plano. As entrevistas não estão anexadas. |
| 1.2.2 | Verificado | ✅ Verificado | A declaração de escopo lista o que está fora. |
| 1.2.3 | Verificado | 🔶 **Pendente — iniciado** | Há perfil `admin` e `cliente` em `db.json/usuarios` e rotas separadas. O teste "cliente não executa ação do painel" não foi registrado. |
| 1.2.4 | Verificado | ✅ Verificado | Protótipo estático em `legacy/` (Tamires), com os fluxos percorridos na correção da PSW. |
| 1.2.5 | Pendente | ⬜ Pendente — não iniciado | Não há validação pela Adornatta. |
| 1.3.1 a 1.3.5 | Verificado | ✅ Verificado | Páginas `Home`, `Sobre`, `Contato`, `Login`, `Cadastro`, `Produtos`, `ProdutoDetalhes`, `ListaDesejo` e `Checkout` em `src/pages/`. Testadas na correção da PSW. |
| 1.3.6 | Pendente | ✅ **Verificado** | Página `AcompanharPedido`. Na correção da PSW, o pedido `ZtVSEawUuOA` mudou no painel e a cliente viu os status Enviado e Entregue. |
| 1.3.7 | Pendente | ⬜ Pendente — não iniciado | Não há páginas de políticas em `src/pages/` nem tabela de frete em `db.json`. |
| 1.4.1 a 1.4.4 | Verificado | ✅ Verificado | `Admin/Dashboard`, `Estoque`, `Pedidos` e `Vendas`. Na correção da PSW, foram feitos CRUD, baixa de estoque e cálculo de faturamento. |
| 1.5.1 a 1.5.6 | Pendente | ⬜ Pendente — não iniciado | O `package.json` só tem `json-server`. Em `db.json`, as senhas estão em texto puro e não existe coleção de lista de desejos. Não há intermediador de pagamento. |
| 1.6.1 a 1.6.3 e 1.6.5 | Pendente | ⬜ Pendente — não iniciado | Não há roteiro nem resultados da rodada 1. |
| 1.6.4 | Pendente | 🔶 Pendente — iniciado | O defeito do `gsap` foi tratado no manual (`cde4f42`, 13/10) e no `package.json` da branch `Mendes-Vinicius/Frontend` (`d282a36`, 16/10). A `main` ainda não declara o `gsap`. |
| 1.7.1 | Verificado | 🔶 **Pendente — iniciado** | O manual da `main` foi corrigido: não cita mais `front-end-2` e inclui `npm install gsap`. Falta a instalação feita por quem não escreveu o manual. |
| 1.7.2 e 1.7.3 | Verificado | 🔶 **Pendente — iniciado** | Os manuais estão entregues. Falta o teste independente que o critério exige. |
| 1.7.4 | Pendente | 🔶 Pendente — iniciado | O README e a seção 9 do manual descrevem tecnologias e estrutura. Falta descrever a API e o banco. |
| 1.8.1 a 1.8.5 | Pendente | ⬜ Pendente — não iniciado | Pacotes com janela posterior ao fim planejado de 1.5 (10/11). |

**Contagem.** No SR1 eram 15 verificados, 21 pendentes e 4 não demonstrados. Em 02/11 são **12 verificados, 24 pendentes (7 iniciados e 17 não iniciados) e 4 não demonstrados**, de 40 pacotes. A redução para 12 vem de uma reclassificação para cima (1.3.6) e quatro para baixo (1.2.3, 1.7.1, 1.7.2 e 1.7.3).

**Trabalho fora da EAP:** nenhum foi encontrado no repositório. As animações com `gsap` fazem parte de 1.3.3, e a coleção `formasPagamento` faz parte do checkout simulado de 1.3.5.

## 4. Cronograma

As datas planejadas são as janelas da linha de base (Plano, seção 5.4). A duração restante é calculada como (esforço − VA) ÷ 8 h, arredondada para cima. Nas atividades de GPTI, os responsáveis seguem o dicionário ou são uma proposta da GPTI. Nas atividades de PSW, o responsável está **a definir**: a equipe de desenvolvimento indica uma pessoa por atividade. O dicionário traz apenas uma distribuição proposta (PSW-1 a PSW-4), que não corresponde aos commits. A coluna "Executor" vem dos commits citados na devolutiva da PSW. As datas reais das atividades concluídas seguem a premissa 1 da seção 1.

| ID | Atividade | Responsável | Executor (commits/evidência) | Pred. | Esforço (h) | Início plan. | Fim plan. | Início real | Fim real | Dur. rest. (d.u.) | Situação |
|---|---|---|---|---|---:|---|---|---|---|---:|---|
| 1.1.1-G | Termo, BC e plano mantidos | Fernando (proposta) | GPTI | — | 30 | 25/08 | 30/11 | 25/08 | — | 2 | 🔶 Em andamento |
| 1.1.2-G | Registro de decisões, riscos e mudanças | Fernando (proposta) | GPTI | — | 60 | 25/08 | 30/11 | 25/08 | — | 4 | 🔶 Em andamento |
| 1.1.2-P1 | Reuniões de riscos/decisões (PSW) | A definir (PSW) | — | — | 21 | 25/08 | 30/11 | 25/08 | — | 2 | 🔶 Em andamento |
| 1.1.2-P2 | Reuniões de riscos/decisões (PSW) | A definir (PSW) | — | — | 21 | 25/08 | 30/11 | 25/08 | — | 2 | 🔶 Em andamento |
| 1.1.2-P3 | Reuniões de riscos/decisões (PSW) | A definir (PSW) | — | — | 21 | 25/08 | 30/11 | 25/08 | — | 2 | 🔶 Em andamento |
| 1.1.2-P4 | Reuniões de riscos/decisões (PSW) | A definir (PSW) | — | — | 21 | 25/08 | 30/11 | 25/08 | — | 2 | 🔶 Em andamento |
| 1.1.3-G | Orçamento e reserva acompanhados | Gabriel | GPTI | — | 40 | 25/08 | 30/11 | 05/10 | — | 3 | 🔶 Em andamento (SR1 e SR2) |
| 1.1.4-G | Prestação de contas e aceites | Gabriel | GPTI | — | 50 | 25/08 | 30/11 | 05/10 | — | 4 | 🔶 Em andamento (SR1 e SR2) |
| 1.2.1-P | Levantar requisitos | A definir (PSW) | — | — | 40 | 25/08 | 30/09 | 25/08 | — | 3 | 🟥 Atrasada |
| 1.2.1-G | Validar requisitos (entrevistas) | Igor | GPTI | 1.2.1-P | 30 | 25/08 | 30/09 | 25/08 | — | 2 | 🟥 Atrasada |
| 1.2.2-G | Escopo e limites registrados | Igor | GPTI | 1.2.1-G | 16 | 25/08 | 30/09 | 25/08 | 30/09 | 0 | ✅ Concluída no prazo |
| 1.2.3-P | Atores e fluxos (perfis e rotas) | Vinicius (proposta) | Vinicius | 1.2.1-P | 24 | 25/08 | 30/09 | 25/08 | — | 2 | 🟥 Atrasada (falta teste) |
| 1.2.4-P | Protótipo interativo | Tamires (proposta) | Tamires (`legacy/`) | 1.2.3-P | 120 | 25/08 | 30/09 | 25/08 | 30/09 | 0 | ✅ Concluída no prazo |
| 1.2.5-G | Validar protótipo com a Adornatta | Igor | — | 1.2.4-P | 16 | 25/08 | 30/09 | — | — | 2 | 🟥 Atrasada (não iniciada) |
| 1.3.1 | Início, Sobre e Contato | Vinicius (proposta) | Vinicius (Home, Sobre, Contato); Pedro (cabeçalho/rodapé) | 1.2.4-P | 40 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.3.2 | Cadastro, login e logout | Vinicius (proposta) | Vinicius | 1.2.4-P | 60 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.3.3 | Catálogo, busca e detalhes | A definir (PSW) | Pedro e Vinicius | 1.2.4-P | 160 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.3.4 | Lista de desejos (sessão) | Vinicius (proposta) | Vinicius (`b36f367`, 02/10) | 1.3.3 | 40 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.3.5 | Carrinho e checkout | Vinicius (proposta) | Vinicius | 1.3.3 | 120 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.3.6 | Acompanhamento do pedido | Vinicius (proposta) | Vinicius | 1.3.5 | 60 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.4.1 | Dashboard | Vinicius (proposta) | Vinicius | 1.4.2 | 50 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.4.2 | Estoque e cadastro de produtos | Vinicius (proposta) | Vinicius | 1.2.4-P | 130 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.4.3 | Controle de pedidos | Vinicius (proposta) | Vinicius | 1.3.5 | 80 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.4.4 | Registro de vendas | Vinicius (proposta) | Vinicius | 1.4.2 | 80 | 01/09 | 05/10 | 01/09 | 06/10 | 0 | ✅ Concluída no prazo |
| 1.3.7-G | Redigir textos legais com a Adornatta | Fernando (proposta) | — | Insumos Adornatta | 16 | 06/10 | 06/11 | — | — | 2 | ⬜ Não iniciada |
| 1.3.7-P | Páginas legais e frete por região | A definir (PSW) | — | 1.3.7-G | 70 | 06/10 | 06/11 | — | — | 9 | ⬜ Não iniciada |
| 1.5.1 | API de produtos e estoque | A definir (PSW) | — | O-1 (contrato REST) | 80 | 06/10 | 10/11 | — | — | 10 | 🔴 **Crítica** — não iniciada |
| 1.5.3 | API de vendas e baixa de estoque | A definir (PSW) | — | 1.5.1 | 70 | 06/10 | 10/11 | — | — | 9 | 🔴 **Crítica** — não iniciada |
| 1.5.2 | API de pedidos (frete e prazo) | A definir (PSW) | — | O-1; 1.3.7-P | 80 | 06/10 | 10/11 | — | — | 10 | 🔴 **Crítica** — não iniciada |
| 1.5.4 | API da lista de desejos | A definir (PSW) | — | 1.5.2 | 40 | 06/10 | 10/11 | — | — | 5 | 🔴 **Crítica** — não iniciada |
| 1.5.5 | Autenticação e controle de acesso | A definir (PSW) | — | 1.5.4 | 110 | 06/10 | 10/11 | — | — | 14 | 🔴 **Crítica** — não iniciada |
| 1.5.6 | Pagamento por intermediador | A definir (PSW) | — | 1.5.5; intermediador | 110 | 06/10 | 10/11 | — | — | 14 | 🔴 **Crítica** — bloqueada |
| 1.6.1-P | Executar os 4 fluxos (rodadas 1 e 2) | A definir (PSW) | — | 1.3, 1.4; depois 1.5 | 40 | 06/10 | 17/11 | — | — | 5 | ⬜ Rodada 1 atrasada |
| 1.6.1-G | Verificar os fluxos | Gabriel | — | 1.6.1-P | 20 | 06/10 | 17/11 | — | — | 3 | ⬜ Rodada 1 atrasada |
| 1.6.2-P | Testar compra e estoque | A definir (PSW) | — | 1.3.5, 1.4.4 | 40 | 06/10 | 17/11 | — | — | 5 | ⬜ Rodada 1 atrasada |
| 1.6.2-G | Verificar compra e estoque | Gabriel | — | 1.6.2-P | 20 | 06/10 | 17/11 | — | — | 3 | ⬜ Rodada 1 atrasada |
| 1.6.3-P | Testar computador e celular | A definir (PSW) | — | 1.3, 1.4 | 30 | 06/10 | 17/11 | — | — | 4 | ⬜ Rodada 1 atrasada |
| 1.6.3-G | Verificar responsividade | Gabriel | — | 1.6.3-P | 10 | 06/10 | 17/11 | — | — | 2 | ⬜ Rodada 1 atrasada |
| 1.6.4 | Tratar defeitos | A definir (PSW) | Pedro `cde4f42` (13/10); Vinicius `d282a36` (16/10) | 1.6.1-P a 1.6.3-P | 30 | 06/10 | 17/11 | 13/10 | — | 2 | 🔶 Em andamento |
| 1.6.5-G | Registrar aceite do Marco 3 | Gabriel | — | 1.6.4 | 10 | 06/10 | 17/11 | — | — | 2 | ⬜ Não iniciada |
| 1.7.1-P | Corrigir manual de instalação | Pedro (proposta) | Pedro `cde4f42` e `07b6f9f` (13/10) | — | 24 | 26/10 | 20/11 | 13/10 | — | 2 | 🔶 Em andamento |
| 1.7.1-G | Instalação independente só com o texto | Matheus | — | 1.7.1-P | 6 | 26/10 | 20/11 | — | — | 1 | ⬜ Não iniciada |
| 1.7.2-G | Manual de operação + teste independente | Igor | GPTI | 1.4 | 30 | 26/10 | 20/11 | ≤ 06/10 | — | 2 | 🔶 Em andamento (falta teste) |
| 1.7.3-G | Manual do usuário + teste independente | Igor | GPTI | 1.3 | 40 | 26/10 | 20/11 | ≤ 06/10 | — | 3 | 🔶 Em andamento (falta teste) |
| 1.7.4-P | Documentação técnica (API, banco, estrutura) | A definir (PSW) | Tamires (README) | 1.5 | 60 | 26/10 | 20/11 | ≤ 06/10 | — | 4 | 🔶 Em andamento |
| 1.7.4-G | Revisar documentação técnica | Matheus | — | 1.7.4-P | 6 | 26/10 | 20/11 | — | — | 1 | ⬜ Não iniciada |
| 1.8.1-P | Carga do catálogo e estoque | A definir (PSW) | — | 1.5; fotos Adornatta | 40 | 11/11 | 20/11 | — | — | 5 | ⏳ Futura |
| 1.8.1-G | Conferir a carga | Matheus | — | 1.8.1-P | 30 | 11/11 | 20/11 | — | — | 4 | ⏳ Futura |
| 1.8.2-G | Linha de base dos indicadores | Fernando | — | — | 16 | 26/10 | 24/11 | — | — | 2 | 🟥 Atrasada (não iniciada) |
| 1.8.3-P | Apoio técnico ao treinamento | A definir (PSW) | — | 1.7.2-G; 1.8.1 | 8 | 18/11 | 24/11 | — | — | 1 | ⏳ Futura |
| 1.8.3-G | Treinamento da equipe da loja | Matheus | — | 1.8.3-P | 20 | 18/11 | 24/11 | — | — | 3 | ⏳ Futura |
| 1.8.4-P | Implantação em produção | A definir (PSW) | — | 1.6 r2; 1.8.1; 1.8.3 | 60 | 25/11 | 25/11 | — | — | 8 | ⏳ Futura |
| 1.8.4-G | Hospedagem, domínio e divulgação | Matheus | — | 1.8.4-P | 30 | 25/11 | 25/11 | — | — | 4 | ⏳ Futura |
| 1.8.5-G | Termo de Aceite | Fernando | — | 1.8.4-G | 24 | 26/11 | 30/11 | — | — | 3 | ⏳ Futura |

**O que o cronograma mostra sobre as pessoas.** Os commits não batem com o dicionário. Pela devolutiva da PSW, quase todo o `src/` (autenticação, checkout, estoque, pedidos e vendas) foi feito por **Vinicius**. **Pedro** fez cabeçalho, rodapé, card e lista de produtos (a lista de desejos e o `WishlistContext` são do Vinicius). **Tamires** fez o protótipo em `legacy/` e o README. **João** não tem commits. Por isso os responsáveis de PSW ficaram em aberto ("a definir"). Isso está registrado como questão Q-10, e a alocação do back-end está na decisão D2.

## 5. Caminho crítico e data prevista do M2

O caminho crítico da linha de base é **1.5 → 1.6 (rodada 2) → 1.8.1 / 1.8.4 → 1.8.5**. O M2 corresponde ao fim de 1.5, e nenhuma atividade de 1.5 foi iniciada (seção 3).

| Cadeia de 1.5 (uma pessoa) | Atividades | Esforço restante | d.u. a 8 h | Fim previsto (início em 03/11) |
|---|---|---:|---:|---|
| Cadeia 1 — responsável a definir | 1.5.1 → 1.5.3 | 150 h | 19 | 30/11/2026 |
| 🔴 **Cadeia 2 (crítica) — responsável a definir** | 1.5.2 → 1.5.4 → 1.5.5 → 1.5.6 | **340 h** | **43** | **05/01/2027** |

- **M2 previsto: 05/01/2027.** O M2 planejado é 30/11/2026, o que dá **atraso de 36 dias**. A data vem da cadeia mais longa, e não do IDP.
- **Premissas:** cada cadeia é executada por uma única pessoa, como no dicionário da linha de base. A capacidade é a da linha de base (8 h por d.u.) e o esforço restante é igual ao planejado, porque nenhuma atividade foi iniciada. Quando a PSW definir os responsáveis, a data deve ser recalculada pela cadeia mais longa de cada pessoa.
- **Efeito no restante do caminho:** a rodada 2 (5 d.u.), a carga e o lançamento passam a cair depois da AV2 (30/11). A folga de 15 dias da linha de base já foi consumida.
- **Bloqueio:** 1.5.6 depende da escolha do intermediador de pagamento, que deveria ter sido feita até 16/10 e não tem decisão registrada até 02/11.
- **Cenário com a decisão D2:** distribuindo 560 h (1.3.7-P + 1.5) entre os quatro desenvolvedores, cada um fica com 140 h, ou 18 d.u., e o M2 termina em **27/11/2026**, três dias antes de 30/11. **Essa data vale só com trabalho em paralelo:** 340 h de cadeia em 19 d.u. exigem 17,9 h por dia útil, ou seja, pelo menos três pessoas a 8 h por dia dentro das atividades de 1.5. Pela precedência da seção 4 (1.5.2 → 1.5.4 → 1.5.5 → 1.5.6), com uma só pessoa por atividade, a cadeia dura 43 d.u. mesmo com nomes diferentes, e o M2 continua em 05/01/2027.

O atraso está registrado na questão Q-01.

## 6. Valor agregado por atividade

**Regras do grupo**

- **Crédito 50/50.** Uma atividade iniciada recebe **50%** do esforço planejado. Ela recebe **100%** quando o critério do dicionário é verificado. Uma atividade não iniciada recebe **0%**. O grupo adotou essa regra porque o projeto tem duas entregas (AV1 e AV2): uma atividade começada em uma entrega é concluída na outra.
- **O que conta como "iniciada":** existe evidência no repositório (commit, arquivo ou página) ou em documento (plano, SR1, SR2). Isso foi conferido na seção 3.
- **VP:** a linha de base é distribuída linearmente pelos dias corridos de cada janela. **VP = esforço × (dias decorridos até 02/11 ÷ dias totais da janela)**, contando de forma inclusiva.
- **Esforço restante:** esforço planejado − VA.
- **CR:** não existe por atividade. Só o total do período é conhecido: 16 h da PSW desde 12/10.

| Janela | Período | Dias decorridos ÷ total | Atividades |
|---|---|---|---|
| A | 25/08 a 30/11 | 70 ÷ 98 | 1.1.x |
| B | 25/08 a 30/09 | 37 ÷ 37 | 1.2.x |
| C | 01/09 a 05/10 | 35 ÷ 35 | 1.3.1 a 1.3.6 e 1.4.x |
| D | 06/10 a 06/11 | 28 ÷ 32 | 1.3.7 |
| E | 06/10 a 10/11 | 28 ÷ 36 | 1.5.x |
| F | 06/10 a 30/10 e 11/11 a 17/11 | 25 ÷ 32 | 1.6.x (soma das duas rodadas) |
| G | 26/10 a 20/11 | 8 ÷ 26 | 1.7.x |
| H | 26/10 a 24/11 | 8 ÷ 30 | 1.8.2 |
| I | começa em 11/11 ou depois | 0 | 1.8.1, 1.8.3, 1.8.4 e 1.8.5 |

Ícones de situação: ✅ concluída (100%), 🔶 iniciada (50%), ⬜ não iniciada (0%).

| ID | Responsável | Esforço plan. (h) | Janela | Dias decorr. ÷ total | VP (h) | Situação | Crédito (%) | VA (h) | Esforço restante (h) | CR (h) |
|---|---|---:|---|---|---:|---|---|---:|---:|---:|
| 1.1.1-G | Fernando | 30 | A | 70 ÷ 98 | 21,4 | 🔶 | 50 | 15 | 15 | n.a. |
| 1.1.2-G | Fernando | 60 | A | 70 ÷ 98 | 42,9 | 🔶 | 50 | 30 | 30 | n.a. |
| 1.1.2-P1 | A definir (PSW) | 21 | A | 70 ÷ 98 | 15 | 🔶 | 50 | 10,5 | 10,5 | n.a. |
| 1.1.2-P2 | A definir (PSW) | 21 | A | 70 ÷ 98 | 15 | 🔶 | 50 | 10,5 | 10,5 | n.a. |
| 1.1.2-P3 | A definir (PSW) | 21 | A | 70 ÷ 98 | 15 | 🔶 | 50 | 10,5 | 10,5 | n.a. |
| 1.1.2-P4 | A definir (PSW) | 21 | A | 70 ÷ 98 | 15 | 🔶 | 50 | 10,5 | 10,5 | n.a. |
| 1.1.3-G | Gabriel | 40 | A | 70 ÷ 98 | 28,6 | 🔶 | 50 | 20 | 20 | n.a. |
| 1.1.4-G | Gabriel | 50 | A | 70 ÷ 98 | 35,7 | 🔶 | 50 | 25 | 25 | n.a. |
| 1.2.1-P | A definir (PSW) | 40 | B | 37 ÷ 37 | 40 | 🔶 | 50 | 20 | 20 | n.a. |
| 1.2.1-G | Igor | 30 | B | 37 ÷ 37 | 30 | 🔶 | 50 | 15 | 15 | n.a. |
| 1.2.2-G | Igor | 16 | B | 37 ÷ 37 | 16 | ✅ | 100 | 16 | 0 | n.a. |
| 1.2.3-P | Vinicius (proposta) | 24 | B | 37 ÷ 37 | 24 | 🔶 | 50 | 12 | 12 | n.a. |
| 1.2.4-P | Tamires (proposta) | 120 | B | 37 ÷ 37 | 120 | ✅ | 100 | 120 | 0 | n.a. |
| 1.2.5-G | Igor | 16 | B | 37 ÷ 37 | 16 | ⬜ | 0 | 0 | 16 | n.a. |
| 1.3.1 | Vinicius (proposta) | 40 | C | 35 ÷ 35 | 40 | ✅ | 100 | 40 | 0 | n.a. |
| 1.3.2 | Vinicius (proposta) | 60 | C | 35 ÷ 35 | 60 | ✅ | 100 | 60 | 0 | n.a. |
| 1.3.3 | A definir (PSW) | 160 | C | 35 ÷ 35 | 160 | ✅ | 100 | 160 | 0 | n.a. |
| 1.3.4 | Vinicius (proposta) | 40 | C | 35 ÷ 35 | 40 | ✅ | 100 | 40 | 0 | n.a. |
| 1.3.5 | Vinicius (proposta) | 120 | C | 35 ÷ 35 | 120 | ✅ | 100 | 120 | 0 | n.a. |
| 1.3.6 | Vinicius (proposta) | 60 | C | 35 ÷ 35 | 60 | ✅ | 100 | 60 | 0 | n.a. |
| 1.4.1 | Vinicius (proposta) | 50 | C | 35 ÷ 35 | 50 | ✅ | 100 | 50 | 0 | n.a. |
| 1.4.2 | Vinicius (proposta) | 130 | C | 35 ÷ 35 | 130 | ✅ | 100 | 130 | 0 | n.a. |
| 1.4.3 | Vinicius (proposta) | 80 | C | 35 ÷ 35 | 80 | ✅ | 100 | 80 | 0 | n.a. |
| 1.4.4 | Vinicius (proposta) | 80 | C | 35 ÷ 35 | 80 | ✅ | 100 | 80 | 0 | n.a. |
| 1.3.7-G | Fernando | 16 | D | 28 ÷ 32 | 14 | ⬜ | 0 | 0 | 16 | n.a. |
| 1.3.7-P | A definir (PSW) | 70 | D | 28 ÷ 32 | 61,2 | ⬜ | 0 | 0 | 70 | n.a. |
| 1.5.1 | A definir (PSW) | 80 | E | 28 ÷ 36 | 62,2 | ⬜ | 0 | 0 | 80 | n.a. |
| 1.5.3 | A definir (PSW) | 70 | E | 28 ÷ 36 | 54,4 | ⬜ | 0 | 0 | 70 | n.a. |
| 1.5.2 | A definir (PSW) | 80 | E | 28 ÷ 36 | 62,2 | ⬜ | 0 | 0 | 80 | n.a. |
| 1.5.4 | A definir (PSW) | 40 | E | 28 ÷ 36 | 31,1 | ⬜ | 0 | 0 | 40 | n.a. |
| 1.5.5 | A definir (PSW) | 110 | E | 28 ÷ 36 | 85,6 | ⬜ | 0 | 0 | 110 | n.a. |
| 1.5.6 | A definir (PSW) | 110 | E | 28 ÷ 36 | 85,6 | ⬜ | 0 | 0 | 110 | n.a. |
| 1.6.1-P | A definir (PSW) | 40 | F | 25 ÷ 32 | 31,2 | ⬜ | 0 | 0 | 40 | n.a. |
| 1.6.1-G | Gabriel | 20 | F | 25 ÷ 32 | 15,6 | ⬜ | 0 | 0 | 20 | n.a. |
| 1.6.2-P | A definir (PSW) | 40 | F | 25 ÷ 32 | 31,2 | ⬜ | 0 | 0 | 40 | n.a. |
| 1.6.2-G | Gabriel | 20 | F | 25 ÷ 32 | 15,6 | ⬜ | 0 | 0 | 20 | n.a. |
| 1.6.3-P | A definir (PSW) | 30 | F | 25 ÷ 32 | 23,4 | ⬜ | 0 | 0 | 30 | n.a. |
| 1.6.3-G | Gabriel | 10 | F | 25 ÷ 32 | 7,8 | ⬜ | 0 | 0 | 10 | n.a. |
| 1.6.4 | A definir (PSW) | 30 | F | 25 ÷ 32 | 23,4 | 🔶 | 50 | 15 | 15 | n.a. |
| 1.6.5-G | Gabriel | 10 | F | 25 ÷ 32 | 7,8 | ⬜ | 0 | 0 | 10 | n.a. |
| 1.7.1-P | Pedro (proposta) | 24 | G | 8 ÷ 26 | 7,4 | 🔶 | 50 | 12 | 12 | n.a. |
| 1.7.1-G | Matheus | 6 | G | 8 ÷ 26 | 1,8 | ⬜ | 0 | 0 | 6 | n.a. |
| 1.7.2-G | Igor | 30 | G | 8 ÷ 26 | 9,2 | 🔶 | 50 | 15 | 15 | n.a. |
| 1.7.3-G | Igor | 40 | G | 8 ÷ 26 | 12,3 | 🔶 | 50 | 20 | 20 | n.a. |
| 1.7.4-P | A definir (PSW) | 60 | G | 8 ÷ 26 | 18,5 | 🔶 | 50 | 30 | 30 | n.a. |
| 1.7.4-G | Matheus | 6 | G | 8 ÷ 26 | 1,8 | ⬜ | 0 | 0 | 6 | n.a. |
| 1.8.1-P | A definir (PSW) | 40 | I | 0 ÷ 10 | 0 | ⬜ | 0 | 0 | 40 | n.a. |
| 1.8.1-G | Matheus | 30 | I | 0 ÷ 10 | 0 | ⬜ | 0 | 0 | 30 | n.a. |
| 1.8.2-G | Fernando | 16 | H | 8 ÷ 30 | 4,3 | ⬜ | 0 | 0 | 16 | n.a. |
| 1.8.3-P | A definir (PSW) | 8 | I | 0 ÷ 7 | 0 | ⬜ | 0 | 0 | 8 | n.a. |
| 1.8.3-G | Matheus | 20 | I | 0 ÷ 7 | 0 | ⬜ | 0 | 0 | 20 | n.a. |
| 1.8.4-P | A definir (PSW) | 60 | I | 0 ÷ 1 | 0 | ⬜ | 0 | 0 | 60 | n.a. |
| 1.8.4-G | Matheus | 30 | I | 0 ÷ 1 | 0 | ⬜ | 0 | 0 | 30 | n.a. |
| 1.8.5-G | Fernando | 24 | I | 0 ÷ 5 | 0 | ⬜ | 0 | 0 | 24 | n.a. |
| **Total** | | **2.500** | | | **1.922,2** | | | **1.227** | **1.273** | **16 (só total do período)** |
Exemplos de conta: em 1.5.5, VP = 110 × 28 ÷ 36 = 85,6 h e VA = 110 × 0 = 0. Em 1.7.3-G, VP = 40 × 8 ÷ 26 = 12,3 h e VA = 40 × 50% = 20 h.

## 7. Totais de VP, VA e CR

| Medida | De onde sai | Conta | Valor |
|---|---|---|---:|
| BAC | Plano, seção 5.4 | 1.980 + 520 | 2.500 h |
| VP | Soma da coluna VP da seção 6, por janela | A 188,6 + B 246 + C 820 + D 75,2 + E 381,1 + F 156,0 + G 51,0 + H 4,3 + I 0 | **1.922,2 h** |
| VA — concluídas (100%) | 12 atividades ✅ | 16 (1.2.2) + 120 (1.2.4) + 480 (1.3.1 a 1.3.6) + 340 (1.4) | 956 h |
| VA — iniciadas (50%) | 16 atividades 🔶 | 50% × (30 + 60 + 4×21 + 40 + 50 + 40 + 30 + 24 + 30 + 24 + 30 + 40 + 60) = 50% × 542 | 271 h |
| **VA** | Soma | 956 + 271 | **1.227 h** |
| CR do período | Apontamento PSW desde 12/10 | 4 pessoas × 4 h (média) | 16 h |
| CR acumulado | Período + semanas anteriores + GPTI | 16 + não medido + GPTI não informado | Não calculável (as semanas de 25/08 a 11/10 não foram reconstituídas) |
| ΔVA do período | Atividades iniciadas entre 12/10 e 02/11 | 1.6.4 (30 × 50%) + 1.7.1-P (24 × 50%) | 27 h |
| CR da semana 26/10–01/11 | Apontamento PSW e GPTI (informado pelas equipes) | PSW 4 × 0 h + GPTI 4 × 2 h | 8 h |
| ΔVA da semana 26/10–01/11 | Nenhuma atividade mudou de estado na semana (regra 50/50) | — | 0 h |

## 8. Variações e índices

| Índice | Fórmula | Conta | Resultado | Leitura do grupo |
|---|---|---|---:|---|
| VPr | VA − VP | 1.227 − 1.922,2 | **−695,2 h** | O trabalho agregado está 695 h abaixo do planejado. Quase todo o déficit está em 1.5 (381 h sem VA), na rodada 1 de 1.6 (141 h), em 1.3.7 (75 h) e em 1.1 (57 h). |
| IDP | VA ÷ VP | 1.227 ÷ 1.922,2 | **0,64** | Para cada hora planejada até 02/11, foram agregadas 0,64 h. Desde o M1, o avanço se limita a atividades pequenas. |
| VC | VA − CR | 1.227 − CR acumulado | Não calculável | O CR acumulado não existe (seção 7). |
| IDC | VA ÷ CR | 1.227 ÷ CR acumulado | Não calculável | O mesmo motivo. |
| IDC do período | ΔVA ÷ CR do período | 27 ÷ 16 | **1,69** | A regra 50/50 dá 50% já no início de duas tarefas pequenas. Esse valor não mostra eficiência real e não é usado na previsão. |
| IDC da semana 26/10–01/11 | ΔVA ÷ CR da semana | 0 ÷ 8 | **0,00** | A regra 50/50 só conta uma atividade quando ela inicia ou termina. As 8 h da GPTI não mudaram o estado de nenhuma atividade, então o índice sai 0,00 sem mostrar eficiência real e não é usado na previsão |

## 9. Previsão (ENT e EPT)

| Medida | Fórmula | Premissa | Conta | Resultado |
|---|---|---|---|---:|
| EPT | BAC − VA | O restante custa o que a linha de base estimou (IDC futuro = 1). O grupo não usa BAC ÷ IDC porque não existe IDC acumulado. | 2.500 − 1.227 | **1.273 h** (PSW 909 h; GPTI 364 h) |
| ENT | CR acumulado + EPT | A mesma premissa | CR acumulado (não calculável) + 1.273 | Não calculável; no mínimo 16 + 1.273 = **1.289 h** |
| Custo do EPT de PSW | EPT PSW × R$ 20,31 por hora, sendo R$ 52.000 ÷ 2.560 h = R$ 20,3125 | Taxa da linha de base | 909 × 20,3125 | R$ 18.464 |
| Capacidade orçada de PSW até 30/11 | 4 × 8 h × 19 d.u. (03/11 a 30/11, sem 20/11) | Linha de base | 4 × 8 × 19 | 608 h (R$ 12.350) |
| **Excedente** | EPT PSW − capacidade | — | 909 − 608 | **301 h = R$ 6.114** |

**O M2 cabe no orçamento?** Não. O excedente de R$ 6.114 é maior que a reserva de R$ 5.228, que equivale a 257 h. Com toda a reserva, ainda faltam 44 h (R$ 886). Além disso, a reserva compra horas, mas não compra dias no calendário: dentro do prazo da AV2, ela só ajuda com horas extras ou com mais pessoas.

## 10. Recursos

### 10.1 Horas por pessoa

Pela linha de base (160 h/mês), a capacidade até 10/11 (fim planejado das atividades de 1.5) é de **6 d.u. × 8 h = 48 h por desenvolvedor**. Até o M2, em 30/11, é de **19 d.u. × 8 h = 152 h por desenvolvedor** (608 h na PSW). A linha de base não define capacidade para a GPTI. As horas que faltam até 10/11 são calculadas como VP da pessoa em 10/11 − VA da pessoa, considerando as atividades em que ela é responsável. Na PSW, só o subtotal da equipe pode ser calculado. Os valores por desenvolvedor dependem da definição dos responsáveis de PSW (Q-10 e D2): quando ela existir, basta somar as linhas de cada pessoa nas tabelas das seções 4 e 6.

| Pessoa | Equipe | Plan. total (h) | Plan. até 02/11 (h) | CR apontado (h) | Falta até 10/11 (h) | Capacidade até 10/11 (h) | Saldo (h) |
|---|---|---:|---:|---:|---:|---:|---:|
| João Henrique Lima Gualberto | PSW | n.d. | n.d. | 4 (média) | n.d. | 48 | n.d. |
| Pedro Pimentel Nunes | PSW | n.d. | n.d. | 4 (média) | n.d. | 48 | n.d. |
| Tamires Barbosa dos Santos | PSW | n.d. | n.d. | 4 (média) | n.d. | 48 | n.d. |
| Vinicius da Silva Mendes | PSW | n.d. | n.d. | 4 (média) | n.d. | 48 | n.d. |
| **Subtotal PSW** | | **1.980** | **1.641,4** | **16** | **720,7** | **192** | **−528,7** |
| Fernando Lira Barbosa | GPTI | 146 | 82,6 | n.i. | 51,2 | n.d. | n.d. |
| Gabriel Felipe Martins da Silva | GPTI | 150 | 111,1 | n.i. | 73,4 | n.d. | n.d. |
| Igor Roberto da Silva Tabelini | GPTI | 132 | 83,5 | n.i. | 39,1 | n.d. | n.d. |
| Matheus Dinis Francellino | GPTI | 92 | 3,6 | n.i. | 7,4 | n.d. | n.d. |
| **Subtotal GPTI** | | **520** | **280,8** | n.i. | **171,1** | n.d. | n.d. |
| **Total** | | **2.500** | **1.922,2** | **16** + n.i. | **891,8** | **192** + n.d. | — |

- **Leitura:** a PSW precisa de 720,7 h até 10/11 e tem 192 h de capacidade até essa data (608 h até o M2, em 30/11), um saldo de −528,7 h na janela de 10/11. Na distribuição do dicionário, uma única pessoa ficaria com 340 h do back-end (ver D2). Pelos commits, a maior parte do que foi entregue está com um integrante, e há integrantes sem commits no aplicativo, que é o critério de nota do PSW na AV2.
- **Pessoas sem hora apontada:** os quatro gerentes, e todos os desenvolvedores no nível de atividade. Registrado como questão Q-02.

### 10.2 Tabela semanal

**Apontamento realizado** (por pessoa, por semana e por atividade; medido desde 12/10)

| Pessoa | 12–18/10 | 19–25/10 | 26/10–01/11 | 02/11 | Total | Atividades |
|---|---:|---:|---:|---:|---:|---|
| João | n.i. | n.i. | **0** | n.i. | 4 (média) | n.a. |
| Pedro | n.i. | n.i. | **0** | n.i. | 4 (média) | n.a. |
| Tamires | n.i. | n.i. | **0** | n.i. | 4 (média) | n.a. |
| Vinicius | n.i. | n.i. | **0** | n.i. | 4 (média) | n.a. (commit `d282a36` em 16/10) |
| Fernando | n.i. | n.i. | **2** | n.i. | n.i. | 1.1.1-G, 1.1.2-G |
| Gabriel | n.i. | n.i. | **2** | n.i. | n.i. | 1.1.3-G, 1.1.4-G |
| Igor | n.i. | n.i. | **2** | n.i. | n.i. | 1.2.1-G |
| Matheus | n.i. | n.i. | **2** | n.i. | n.i. | — |

**Semana de 26/10 a 01/11 (PSW):** nenhum integrante trabalhou, então o apontamento é **0 h** por pessoa. O repositório confirma: não há commits em nenhuma branch nessa semana (o anterior é de 16/10 e o seguinte, de 02/11 às 20:46). **Semana de 26/10 a 01/11 (GPTI):** cada integrante apontou **2 h** (8 h no total), sem separação por atividade. As demais semanas da PSW e da GPTI continuam sem informação.

**Plano até 10/11** (03/11 a 10/11; 48 h por desenvolvedor; o caminho crítico tem prioridade; uma linha por desenvolvedor)

| Pessoa | Tarefa (ID) | Horas |
|---|---|---:|
| A definir (PSW) | 1.6.1-P rodada 1 (40 h) + 1.6.3-P (8 h) | 48 |
| A definir (PSW) | 1.3.7-P páginas legais e frete | 48 |
| A definir (PSW) | 1.5.1 API de produtos e estoque | 48 |
| A definir (PSW) | 1.5.2 API de pedidos | 48 |
| Fernando | 1.1.2-G registro de riscos e mudanças; 1.3.7-G textos legais | n.d. |
| Gabriel | 1.1.4-G ata do SR2; 1.6.1-G verificação | n.d. |
| Igor | 1.2.1-G entrevistas; 1.2.5-G validação; testes de 1.7.2-G e 1.7.3-G | n.d. |
| Matheus | 1.7.1-G instalação independente | n.d. |

## 11. Questões, mudanças e riscos

### 11.1 Questões

| ID | Questão | Dono | Data | Escopo | Prazo | Custo/horas | Situação |
|---|---|---|---|---|---|---|---|
| Q-01 | Atraso no caminho crítico: M2 previsto para 05/01/2027 | Gabriel | 02/11 | — | +36 dias | 560 h críticas para 608 h de capacidade (só cabem se divididas entre os quatro) | Aberta → D1, D2 |
| Q-02 | Sem horas por atividade; GPTI sem apontamento; semanas de 25/08 a 11/10 não medidas | Fernando | 02/11 | — | — | Impede calcular VC, IDC e ENT | Aberta → D4 |
| Q-03 | Custo previsto acima do orçamento total: excedente de 301 h (R$ 6.114) | Gabriel | 02/11 | — | — | R$ 886 além da reserva | Aberta → D3 |
| Q-04 | Intermediador não definido; o prazo era 16/10 (o SR1 pediu a decisão ao Patrocinador e à Adornatta) | Gabriel | 16/10 | 1.5.6 bloqueado | Fim de 1.5 sem data | 110 h paradas | Aberta → D5 (sem decisão registrada) |
| Q-05 | A `main` não declara o `gsap` no `package.json`. O manual contorna com `npm install gsap`, e a correção está só na branch `Mendes-Vinicius/Frontend` | A definir (PSW) | 06/10 | 1.6.4 e 1.7.1 em andamento | 1 d.u. (merge) | ~2 h | Aberta |
| Q-06 | A rodada 1 de homologação não foi executada; a janela terminou em 30/10 | Gabriel | 30/10 | 1.6 | VP de 141 h sem VA | — | Aberta |
| Q-07 | Aceite da AV1 pelo patrocinador sem registro; estava previsto para 12/10 (o SR1 pediu o aceite ao Patrocinador e à GPTI) | Gabriel | 12/10 | 1.1.4 | — | — | Aberta (sem registro de aceite) |
| Q-08 | Data da AV1: 05/10 no plano e 06/10 na correção da PSW. O relatório usa o M1 de 06/10 | Igor | 02/11 | — | — | — | Fechada (adotado 06/10) |
| Q-09 | Testes independentes de 1.2.3, 1.7.2 e 1.7.3 não registrados | Igor | 02/11 | 3 pacotes pendentes | 7 d.u. | +47 h de VA quando concluídos | Aberta |
| Q-10 | Os executores reais (commits) divergem do dicionário: João sem commits e Tamires só em `legacy/`. Na AV2, o PSW é avaliado pelos commits | Gabriel | 26/10 (revisão PR #6) | — | Pode concentrar 1.5 em uma pessoa | Ver D2 | Aberta |

### 11.2 Mudanças

| ID | Mudança | Solicitante | Data | Escopo | Prazo | Custo/horas | Decisão |
|---|---|---|---|---|---|---|---|
| MUD-01 | Alinhar a linha de base ao protótipo da disciplina: retirar 1.8.1 a 1.8.5 e ajustar o Termo | Matheus (proposta) | 02/11 | −5 pacotes | Retira o lançamento de 25/11 | −228 h (PSW 108; GPTI 120) | Aguarda → D1 |
| MUD-02 | Vincular a reserva (R$ 5.228 = 257 h) ao risco 6 e criar uma reserva gerencial | Gabriel | 02/11 | — | — | Reserva gerencial: R$ 2.614 (proposta) (5% de R$ 52.280, a confirmar) | Aguarda → D3 |
| MUD-03 | Atualizar o dicionário: uma pessoa na coluna A e o R nominal em 1.3.7, conforme a seção 4 | Fernando | 02/11 | Documental | — | 4 h de GPTI | Aguarda |
| MUD-04 | Redistribuir os responsáveis de 1.5 | Gabriel | 02/11 | — | M2 de 05/01/2027 para 27/11/2026 (com trabalho em paralelo) | 0 h | Aguarda → D2 |

Trabalho fora da EAP sem pedido de mudança: nenhum encontrado no repositório (seção 3).

### 11.3 Riscos com dono e oportunidade

| ID | Risco / oportunidade | Situação | Resposta | Dono |
|---|---|---|---|---|
| R-4 | Vazamento de dados (LGPD) | 🔴 **Ocorrendo no protótipo**: senhas em texto puro em `db.json` | 1.5.5 com senha criptografada; não usar `db.json` em produção | A definir (PSW) |
| R-6 | Back-end simulado chegar à produção | 🔴 **Ocorrendo**: 1.5 não iniciado | D1 a D3; reserva vinculada (MUD-02) | A definir (PSW) |
| R-7 | Integração de pagamento falhar ou atrasar | 🔴 **Ocorrendo**: intermediador não definido | Definir o intermediador (prazo de 16/10 vencido) ou retirar 1.5.6 (D5) | A definir (PSW) |
| R-8 | Sobrecarga de um integrante | 🔴 **Ocorrendo**: na distribuição do dicionário, 340 h de 1.5 ficam com uma só pessoa | D2 (MUD-04) | Gabriel |
| R-11 | O SR1 e o Dicionário põem o back-end real e o fim de 1.5 em 10/11, e o M2 confirmado é 30/11: ajustar as datas de 1.5 no Dicionário e justificar a diferença na próxima versão da linha de base | 🟡 Aberto | Confirmar na reunião do SR2 | Gabriel |
| R-12 | Disponibilidade menor que a planejada | 🔴 **Ocorrendo**: cerca de 1,3 h por semana por pessoa, contra 40 h na linha de base | D1 e D4 | Fernando |
| **O-1** (oportunidade) | Manter no back-end real o mesmo contrato REST do `json-server` (`/produtos`, `/pedidos`, `/vendas`, `/usuarios`, `/itensPedido`), para que as telas de 1.3 e 1.4 continuem funcionando sem reescrita | 🟢 Aberta | **Explorar**: documentar o contrato atual antes de 1.5.1 | A definir (PSW) |

## 12. Decisões pedidas ao patrocinador

| # | Decisão | Opção | Efeito em horas | Efeito no M2 e no prazo | Recomendação da GPTI |
|---|---|---|---|---|---|
| D1 | Linha de base (MUD-01) | A) Manter a implantação comercial | Restante de 1.273 h; excedente de PSW de 301 h | M2 em 05/01/2027 | — |
| | | B) Retirar 1.8 | −228 h; restante de PSW 801 h contra 608 h; excedente de 193 h, coberto pela reserva (257 h) | Lançamento deixa de ser marco | **Recomendada** |
| | | C) Refazer a linha de base com o esforço do protótipo (5 h por semana por aluno (proposta)) | BAC = 5 × 4 × 14 semanas = 280 h (proposta); com 4 h por semana seriam 224 h (14 semanas = 25/08 a 30/11) | Exige novo cronograma | Avaliar |
| D2 | Alocação de 1.5 (MUD-04) | A) Manter a distribuição do dicionário | 340 h com uma só pessoa | 05/01/2027 | — |
| | | B) 140 h por desenvolvedor (1.3.7-P + 1.5), com commits no nome de cada um | 0 h a mais | 27/11/2026, só com trabalho em paralelo (3 dias antes do M2 e 39 dias antes que a opção A) | **Recomendada** |
| D3 | Reserva (MUD-02) | A) Liberar a reserva vinculada ao R-6 | +257 h; ainda faltam 44 h (R$ 886) | Só antecipa com horas extras ou mais pessoas | Com D1-B, cobre o excedente |
| | | B) Não liberar | 301 h sem cobertura | Atraso mantido | — |
| D4 | Apontamento (Q-02) | A) Começar o apontamento semanal por pessoa e atividade a partir de 03/11 | ~1 h de GPTI por semana | Permite calcular o IDC do período no SR3 | **Recomendada** |
| | | B) Manter só o total por equipe | 0 h | IDC continua sem cálculo | — |
| D5 | Escopo de 1.5.6 | A) Manter o pagamento real | 110 h na cadeia crítica | Depende da definição do intermediador | — |
| | | B) Retirar 1.5.6 e manter o checkout simulado | −110 h; com D1-B, o restante de PSW é 691 h e o excedente cai para 83 h | Cadeia 2 −14 d.u. | Avaliar |

## 13. Próximas ações

| Ação | Responsável | Prazo | Resultado esperado |
|---|---|---|---|
| Apresentar o SR2 e obter as decisões D1 a D5 | Gabriel | 05/11/2026 | Decisões registradas (1.1.4) |
| Fazer o merge do `gsap` no `package.json` da `main` | A definir (PSW) | 04/11/2026 | Q-05 fechada |
| Instalação independente usando só o manual | Matheus | 05/11/2026 | 1.7.1 ✅ (+15 h de VA) |
| Documentar o contrato REST atual (O-1) | A definir (PSW) | 05/11/2026 | Base para 1.5.1 e 1.5.2 |
| Definir o intermediador ou pedir a retirada de 1.5.6 | Gabriel (com o patrocinador) | 05/11/2026 | Q-04 fechada |
| Cobrar da Adornatta os textos legais e a tabela de frete | Fernando | 06/11/2026 | Desbloqueia 1.3.7 |
| Rodada 1 de homologação (1.6.1 a 1.6.3) | A definir (PSW) (execução) e Gabriel (verificação) | 10/11/2026 | Evidências e aceite do Marco 3 |
| Testes independentes de 1.2.3, 1.7.2 e 1.7.3 | Igor | 10/11/2026 | +47 h de VA |
| Apontamento semanal por pessoa e atividade | Fernando | 09/11/2026 (1º registro) | CR para o SR3 |
| Registro vivo de riscos, mudanças e orçamento | Fernando e Gabriel | 06/11/2026 | 1.1.2 e 1.1.3 demonstráveis |

