# Status Report 3 — Loja Virtual Adornatta

## 0. Identificação e base do relatório

- **Projeto:** Loja Virtual Adornatta.
- **Patrocinador:** Diogo Silveira Mendonça.
- **Gerentes (GPTI):** Fernando Lira Barbosa, Gabriel Felipe Martins da Silva, Igor Roberto da Silva Tabelini e Matheus Dinis Francellino.
- **Data de status/corte:** 16/11/2026.
- **Período coberto:** 03/11/2026 a 16/11/2026, continuidade do Status Report 2 (corte em 02/11/2026).
- **Marco acompanhado:** Marco 2 (entrega PSW do back-end e do banco reais, planejado para **30/11/2026**, conforme o SR2), integração, homologação e preparação para a entrega final.
- **Base de comparação e critérios:** Status Report 2 (corte em 02/11/2026). As cores da seção 1 seguem os critérios da seção 0 do SR2, e o valor agregado segue o método da seção 6 do SR2 (valor planejado linear por janela; crédito de 50% à atividade iniciada e de 100% à verificada).

### Evidências do repositório até o corte

- [PR #8 — base inicial do backend](https://github.com/TamiresMusafir/adornatta/pull/8)
- [PR #9 — cadastro de usuário](https://github.com/TamiresMusafir/adornatta/pull/9)
- [PR #10 — atualização do backend e segurança](https://github.com/TamiresMusafir/adornatta/pull/10)
- [PR #11 — integração Mercado Pago](https://github.com/TamiresMusafir/adornatta/pull/11)
- [Snapshot do repositório no commit de 12/11](https://github.com/TamiresMusafir/adornatta/tree/caa3214d01353cf7ce1121d49c132f9706b9e7f4)


## 1. Situação geral

**Situação geral: VERMELHA para escopo, prazo e custo; AMARELA para qualidade.**

| Dimensão | Situação | Fato que sustenta a classificação |
|---|---|---|
| Escopo | 🔴 Vermelho | Pelo critério do SR2 (vermelho abaixo de 80% dos pacotes com janela encerrada verificados), em 16/11 há 22 pacotes com janela encerrada (os 15 do SR2, mais 1.3.7 e 1.5.1 a 1.5.6) e 12 estão verificados (55%). Há backend real, APIs, PostgreSQL, autenticação e pagamento implementados na `dev`, mas isso coloca os pacotes de 1.5 em "iniciado", não em "verificado": faltam persistência da lista de desejos, frete/prazo por região, homologação integrada e aceite formal. |
| Prazo | 🔴 Vermelho | Pelo critério do SR2 (vermelho com IDP abaixo de 0,80), o IDP reestimado em 16/11 é 0,64 (seção 4). O Marco 2 (entrega do back-end e do banco reais) está planejado para 30/11 e ainda não venceu; a previsão do SR2 (05/01/2027, atraso de 36 dias) não foi recalculada. O Dicionário e o SR1 traziam 10/11 para o fim de 1.5 (risco 11 do SR2): o PR #11, que integra o Mercado Pago, entrou na `dev` em 12/11, dois dias depois dessa data e 18 dias antes do Marco 2. Não foi apresentado aceite do marco nem nova linha de base. |
| Custo | 🔴 Vermelho em previsão, não recalculado | O último cálculo, no SR2 (seção 9), previa excedente de 301 h (R$ 6.114) frente à capacidade orçada, maior que a reserva de R$ 5.228; mesmo com a reserva, faltariam 44 h (R$ 886). Não há apontamentos novos para calcular custo real ou atualizar a previsão. |
| Qualidade | 🟡 Amarelo | O PR #10 relata aprovação do teste de segurança de banco. Existem scripts de teste HTTP e Mercado Pago no snapshot de 12/11, mas não há resultados de execução anexados. O PR #11 informa testes positivos de pagamento, sem identificar o ambiente; reembolso segue sem teste. |

O critério de cor do SR2 mede pacotes verificados e IDP, não progresso técnico. O repositório evidencia progresso concreto no backend, mas isso não equivale a aceite: faltam evidências de execução repetível dos testes, integração do frontend ao backend, homologação e decisões do patrocinador. A qualidade não tem critério numérico no SR2 e permanece em amarelo pelos fatos da seção 7.

## 2. Cumprimento das partes interessadas

“Não demonstrado” significa que não foi apresentada evidência suficiente nos documentos e registros consultados; não afirma que a pessoa não realizou o trabalho.

Posição pelos níveis da aula 10: **desinformado**, **resistente**, **neutro** e **apoiador**. Sem registro de envio e recebimento, a posição atual é "não avaliável". A posição planejada é a proposta pela gerência para o projeto.

| Parte interessada | Papel esperado | Posição planejada | Posição atual (16/11) | Evidência disponível até 16/11 | Avaliação |
|---|---|---|---|---|---|
| **Patrocinador — Diogo Silveira Mendonça** | Aprovar mudanças de escopo, prazo e orçamento; autorizar reserva; registrar aceite dos marcos | Apoiador | Não avaliável | Não foi fornecida ata ou decisão para MUD-01 a MUD-04/D1 a D5, nem aceite formal da AV1 ou do Marco 2 | **Não demonstrado.** Anexar decisões, datas e seus impactos. |
| **Adornatta/gerência da loja** | Fornecer fotos, descrições, dados da empresa, tabela de frete e textos legais; validar protótipo, operação e aceite | Apoiador | Apoiador em parte | O Plano prevê esses insumos até 06/11; alguns itens como fotos e descrições de produtos foram entregues, restam os demais elementos. | **Parcial.** A data prevista passou; foi feita a entrega parcial. |
| **GPTI — Fernando** | Coordenar riscos, mudanças, comunicação, requisitos, textos legais e apontamento | Apoiador | Não avaliável | O SR2 lista ações atribuídas, mas não foram fornecidos registro atualizado de riscos, horas, textos legais ou validação da loja | **Parcial/não demonstrado no período.** Anexar registro e evidências. |
| **GPTI — Gabriel** | Orçamento, prestação de contas, aceite dos marcos e verificação de integração | Apoiador | Não avaliável | O SR2 lista questões e ações, mas não há atualização de custos, ata de decisão ou homologação assinada | **Parcial/não demonstrado no período.** Anexar controle financeiro, atas e resultados. |
| **GPTI — Igor** | Validar requisitos/protótipo e executar testes independentes dos manuais | Apoiador | Não avaliável | Testes de 1.2.3, 1.7.2 e 1.7.3 estavam pendentes no SR2; não foram fornecidos resultados posteriores | **Não demonstrado.** Anexar entrevistas, validação e roteiros/resultados dos testes. |
| **GPTI — Matheus** | Instalação independente e apoio à documentação | Apoiador | Não avaliável | O SR2 planejava instalação independente; não foi apresentado registro de conclusão | **Não demonstrado.** Anexar log ou relato do teste independente. |
| **PSW — Vinicius da Silva Mendes** | Desenvolvimento backend e integração, conforme tarefas acordadas | Apoiador | Apoiador no código | PRs #8–#11, commits entre 02 e 12/11 e arquivos de API, banco, autenticação, pedidos, estoque e pagamento na `dev` | **Demonstrado para a contribuição registrada.** A atribuição formal, horas e aceite individual ainda precisam de comprovação. |
| **PSW — João Henrique Lima Gualberto** | Desenvolvimento conforme alocação individual | Apoiador | Não avaliável | O SR2 (questão Q-10) já registrava João sem commits, e a alocação por pessoa na PSW segue em aberto (responsáveis "a definir" no SR2, decisão D2); não há evidência individual de commits ou horas no conjunto consultado | **Não demonstrado.** Informar tarefas, commits, horas ou impedimentos. |
| **PSW — Pedro Pimentel Nunes** | Desenvolvimento frontend/checkout e atividades atribuídas | Apoiador | Não avaliável | O SR2 relata contribuições anteriores, mas não há evidência individualizada do período 03–16/11 | **Não demonstrado no período.** Atualizar com commits, tarefas e horas. |
| **PSW — Tamires Barbosa dos Santos** | Desenvolvimento/protótipo e atividades atribuídas | Apoiador | Não avaliável | O SR2 relata trabalho anterior em `legacy`; não há evidência individualizada do período 03–16/11 no material consultado | **Não demonstrado no período.** Atualizar com commits, tarefas e horas. |
| **Funcionários da loja** | Participar do treinamento (18 a 24/11) | Apoiador no treinamento | Não avaliável | Treinamento ainda não começou no corte | **Não aplicável ainda.** |
| **Clientes finais** | Receber a divulgação no lançamento | Informados no lançamento | Não aplicável ainda | Sem lançamento | **Não aplicável ainda.** |
| **Fornecedores** | Ser informados sobre a loja virtual | Informados | Não avaliável | Sem registro de contato | **Não demonstrado.** |
| **Provedores de hospedagem e pagamento** | Prover a infraestrutura e o intermediador | Monitorados | Não avaliável | Mercado Pago integrado na `dev` (PR #11, 12/11); hospedagem não definida | **Parcial.** Confirmar sandbox e hospedagem. |

### 2.1 Comunicações (plano 8.1)

| Mensagem prevista | Envio | Recebimento e efeito |
|---|---|---|
| Andamento, riscos e decisões às equipes PSW e GPTI (SR2, corte em 02/11) | SR2 elaborado; envio às equipes sem registro | Sem registro |
| Prestação de contas e decisões D1 a D5 ao patrocinador (ação do SR2, Gabriel, até 05/11) | Sem registro | Nenhuma resposta registrada; prazo vencido |
| Cobrança de textos legais, tabela de frete, fotos e descrições à Adornatta (ação do SR2, Fernando, até 06/11) | Feita; data não registrada | Fotos e descrições recebidas; textos legais, dados da empresa e tabela de frete não chegaram |
| Validações e demonstrações à Adornatta | Sem registro | Sem registro |


### Síntese

A evidência de desenvolvimento do backend está concentrada nos PRs de Vinicius Mendes na branch `dev`. Isso demonstra entrega técnica individualizada, mas não comprova a distribuição de trabalho prevista em MUD-04 nem a participação de todos os integrantes. O SR2 já registrava essa divergência entre os commits e o Dicionário (questão Q-10) e a ausência de horas apontadas pela PSW na semana de 26/10 a 01/11 (0 h por integrante); nenhum apontamento posterior foi fornecido.


## 3. Evolução do escopo por pacote

Legenda do SR2: ✅ Verificado · 🔶 Pendente — iniciado (há trabalho no repositório ou em documento, critério ainda não verificado) · ⬜ Pendente — não iniciado · ❌ Não demonstrado (pacote de gestão sem o registro exigido).

| Pacote | Situação em 02/11 (SR2) | Situação em 16/11 | Evidência e ressalva |
|---|---|---|---|
| 1.1.1 a 1.1.4 — Gestão | ❌ Não demonstrado (🔶 iniciado) | ❌ Não demonstrado (🔶 iniciado) | Sem registro vivo de versões, gasto nem atas. Este SR3 atualiza o registro de riscos (seção 6). |
| 1.2.1 | 🔶 Pendente — iniciado | 🔶 Sem evidência nova | Entrevistas e origens dos requisitos não anexadas. |
| 1.2.2 e 1.2.4 | ✅ Verificado | ✅ Verificado | Sem alteração. |
| 1.2.3 | 🔶 Pendente — iniciado | 🔶 Sem evidência nova | Falta o teste "cliente não executa ação do painel"; o backend descrito inclui autorização por perfil (1.5.5). |
| 1.2.5 | ⬜ Pendente — não iniciado | ⬜ Sem evidência nova | Não há validação do protótipo pela Adornatta. |
| 1.3.1 a 1.3.6 | ✅ Verificado (servidor simulado) | ✅ Mantido, sem nova verificação | O SR2 verificou com o `json-server`. Com a integração ao back-end real, é preciso verificar de novo (QL-02). |
| 1.3.7 — Informações legais e frete | ⬜ Pendente — não iniciado | ⬜ Pendente — não iniciado | ViaCEP valida CEP/endereço; não comprova políticas, dados da empresa, tabela de frete e prazo por região ou confirmação completa do pedido. |
| 1.4.1 a 1.4.4 — Painel | ✅ Verificado (servidor simulado) | ✅ Mantido, sem nova verificação | Idem 1.3. O critério de 1.4.4 (venda com baixa de estoque) deve ser reverificado com a API real (ver 1.5.3). |
| 1.5.1 — API de produtos e estoque | ⬜ Pendente — não iniciado | 🔶 Iniciado (implementado na `dev`, aceite pendente) | PR #10 e snapshot de 12/11 apresentam API Express/PostgreSQL e acesso administrativo a produtos. Falta evidência de teste funcional de todas as operações e integração com o frontend. |
| 1.5.2 — API de pedidos | ⬜ Pendente — não iniciado | 🔶 Iniciado (implementado na `dev`, aceite pendente) | Criar/consultar pedidos, status, cálculo a partir do preço no banco e reserva/liberação de estoque foram descritos. Falta demonstrar os critérios completos (inclusive frete e prazo) e os fluxos integrados. |
| 1.5.3 — API de vendas e baixa | ⬜ Pendente — não iniciado | 🔶 Iniciado (parcial); decisão de critério pendente | A rota de vendas apresenta pedidos com pagamento aprovado; não há entidade/tabela separada de vendas. A EAP pede registro da venda, baixa na mesma operação e faturamento conferível. O patrocinador deve aceitar essa interpretação ou aprovar mudança. |
| 1.5.4 — API da lista de desejos | ⬜ Pendente — não iniciado | ⬜ Pendente — não iniciado | A árvore de rotas no snapshot de 12/11 não lista rota de lista de desejos; a descrição do backend não confirma persistência por cliente. |
| 1.5.5 — Autenticação e controle de acesso | ⬜ Pendente — não iniciado | 🔶 Iniciado (implementado na `dev`, aceite parcial) | bcrypt, JWT em cookie HttpOnly, autorização por usuário/admin, validações e role restrita foram descritos. O teste de segurança de banco foi relatado aprovado no PR #10; HTTPS e configuração de produção não foram comprovados. |
| 1.5.6 — Pagamento por intermediador | ⬜ Pendente — não iniciado | 🔶 Iniciado (implementado, homologação parcial) | Checkout Pro, criação de preferência/order, webhook assinado e consulta ao gateway estão descritos. O PR #11 relata testes positivos de pagamento e diz que reembolso ainda precisa ser testado; o ambiente dos testes não está identificado. |
| 1.6.1 a 1.6.3 — Integração e homologação | ⬜ Pendente — não iniciado | ⬜ Pendente — não iniciado | Há script de smoke test HTTP, mas não foram apresentados resultados de execução, E2E completo, regressão ou teste responsivo. A rodada 1 (até 30/10) não foi executada (Q-06 do SR2). |
| 1.6.4 — Defeitos tratados | 🔶 Pendente — iniciado | 🔶 Em andamento | Há commits de correções e melhorias de fluxo/estoque; falta lista de defeitos, severidade, teste de regressão e limitações aceitas. |
| 1.6.5 — Homologação aceita | ⬜ Pendente — não iniciado | ⬜ Pendente — não iniciado | Não foi fornecida ata de aceite/recusa do marco. |
| 1.7.1 a 1.7.3 — Manuais | 🔶 Pendente — iniciado | 🔶 Sem evidência nova | Falta o teste independente (instalação, operação e uso) previsto na questão Q-09 do SR2. |
| 1.7.4 — Documentação técnica | 🔶 Pendente — iniciado | 🔶 Parcial | README no snapshot descreve configuração, banco, roles e testes; não há evidência de validação independente nem de aderência completa ao critério da EAP. |
| 1.8.1 a 1.8.5 — Verificação e encerramento | ⬜ Pendente — não iniciado | ⬜ Pendente — não iniciado no corte | Não foram fornecidas provas de carga final, indicadores, treinamento, produção ou termo de aceite. |

**Contagem em 16/11 (critério do SR2).** São 12 pacotes verificados (sem mudança desde 02/11), 24 pendentes (12 iniciados e 12 não iniciados) e 4 não demonstrados, de 40 pacotes. Cinco pacotes de 1.5 (1.5.1, 1.5.2, 1.5.3, 1.5.5 e 1.5.6) passaram de ⬜ para 🔶; nenhum pacote subiu para ✅, porque os critérios de aceite dependem de teste e de integração.

### Banco de dados no snapshot

O PR #10 descreve o banco local como contendo quatro categorias e onze produtos, sem usuários ou pedidos. Esse estado é compatível com ambiente de desenvolvimento, não com comprovação de carga final ou jornada completa de homologação.

## 4. Cronograma, valor agregado e custo

### 4.1 Datas

- O **Marco 2** é a entrega PSW do back-end e do banco reais, planejada para **30/11/2026** (SR2, seção 1). A data de 10/11 vem do Dicionário e do SR1, para o fim das atividades de 1.5 e para a data-base do back-end real; o SR2 registrou a diferença como risco 11 e propôs ajustar o Dicionário. Por isso, 10/11 não é a data do Marco 2.
- O PR #11 foi integrado à `dev` em **12/11/2026**: dois dias depois da data de 10/11 do Dicionário e 18 dias antes do Marco 2. Não há evidência de aceite do marco.
- O PR #10, integrado em 06/11, já descrevia a base funcional de backend; a conclusão de 12/11 não deve ser interpretada como se todo o pacote 1.5 só tivesse começado nessa data.
- A previsão do SR2 (Marco 2 em 05/01/2027, pelo caminho 1.5.2 → 1.5.4 → 1.5.5 → 1.5.6 feito por uma só pessoa) não foi recalculada, porque a alocação por pessoa continua indefinida (decisão D2 do SR2). A rodada 1 de homologação, prevista até 30/10, não tem registro (Q-06 do SR2).

### 4.2 Valor agregado em 16/11 (reestimativa pelo método do SR2)

| Medida | 02/11 (SR2) | 16/11 | Como se chega |
|---|---:|---:|---|
| VP (valor planejado) | 1.922,2 h | ≈ 2.256 h | Linear por janela. Entram por inteiro 1.3.7 (86 h) e 1.5 (490 h); as janelas de 1.6 (31 de 32 dias), 1.7 (22 de 26), 1.8.2 (22 de 30) e 1.8.1 (6 de 10) avançam. |
| VA (valor agregado) | 1.227 h | 1.452 h | +225 h: 50% de 1.5.1 (80 h), 1.5.2 (80 h), 1.5.3 (70 h), 1.5.5 (110 h) e 1.5.6 (110 h). 1.5.4 e 1.3.7 seguem em 0. |
| VPr (VA − VP) | −695,2 h | ≈ −804 h | |
| IDP (VA ÷ VP) | 0,64 | **0,64** (0,644) | Pelo critério do SR2, IDP abaixo de 0,80 é vermelho. |

Valores arredondados. A reestimativa assume que os cinco pacotes de 1.5 estão "iniciados" (há trabalho no repositório e o critério de aceite não foi verificado); o grupo precisa confirmar. CR, VC, IDC, ENT e EPT **não foram recalculados**, porque dependem de apontamento de horas.

### 4.3 Custo

- Não há apontamento novo. No SR2, a PSW apontou 16 h desde 12/10 (média de 4 h por integrante, sem detalhe por semana), **0 h** na semana de 26/10 a 01/11, e a GPTI 2 h por integrante nessa semana; as demais semanas da GPTI não foram informadas. A decisão D4 do SR2 (apontamento semanal por pessoa e atividade desde 03/11) não tem evidência de implantação.
- A estimativa de excedente de **301 h (R$ 6.114)** é a **previsão do SR2** (EPT da PSW de 909 h menos 608 h de capacidade orçada até 30/11), não custo real apurado em 16/11. Com a reserva de R$ 5.228 (257 h), faltariam 44 h (R$ 886). A reserva não está comprovadamente autorizada.

## 5. Propostas de mudança e decisões

As propostas abaixo foram registradas no SR2 em 02/11 (seções 11.2 e 12). A existência de implementação no backend não substitui aprovação da mudança de escopo, custo ou prazo.

### 5.1 Pedidos de mudança

| ID | Proposta | Dono | Efeito esperado | Situação em 16/11 |
|---|---|---|---|---|
| MUD-01 | Retirar os pacotes 1.8.1–1.8.5 e ajustar o Termo para alinhar a linha de base ao protótipo da disciplina (decisão D1) | Gabriel (solicitante: Matheus) | Reduz 228 h estimadas (108 PSW, 120 GPTI); retira lançamento comercial como marco | **Pendente de decisão formal.** Não alterar a linha de base sem aprovação. |
| MUD-02 | Vincular R$ 5.228 de contingência (257 h) ao risco 6 e criar reserva gerencial separada (decisão D3) | Gabriel | Liberação de contingência depende do patrocinador; o SR2 propõe reserva gerencial de R$ 2.614 (5% de R$ 52.280, a confirmar) | **Pendente.** Não há autorização de uso nem valor da reserva gerencial confirmados. |
| MUD-03 | Atualizar o Dicionário da EAP com responsáveis nominais e responsabilidade de 1.3.7 | Fernando | Mudança documental, estimada em 4 h de GPTI no SR2 | **Pendente de atualização/aceite.** |
| MUD-04 | Redistribuir o pacote 1.5 entre os desenvolvedores (decisão D2) | Gabriel | Pretendia reduzir concentração e antecipar o término: no SR2, o Marco 2 passaria de 05/01/2027 para 27/11/2026, mas só com trabalho em paralelo | **Pendente de confirmação da alocação.** PRs de backend de Vinicius na `dev` comprovam trabalho técnico, mas não comprovam redistribuição por quatro pessoas. |

### 5.2 Decisões pedidas ao patrocinador no SR2

O prazo-base para apresentar o SR2 e obter as decisões era 05/11/2026; em 16/11 está vencido. As recomendações abaixo são as propostas do SR2.

| # | Decisão | Dono | Opções (recomendada do SR2 em destaque) | Situação em 16/11 |
|---|---|---|---|---|
| D1 | Linha de base (MUD-01) | Gabriel | A) manter a implantação comercial; **B) retirar 1.8 (−228 h)**; C) refazer a linha de base com o esforço de protótipo | Sem decisão registrada |
| D2 | Alocação de 1.5 (MUD-04) | Gabriel | A) manter o Dicionário (340 h em uma pessoa); **B) 140 h por desenvolvedor, com commits no nome de cada um** | Sem decisão; os PRs de backend estão concentrados em Vinicius |
| D3 | Reserva (MUD-02) | Gabriel | A) liberar a reserva vinculada ao risco 6 (+257 h; ainda faltam 44 h); B) não liberar | Sem decisão registrada |
| D4 | Apontamento (Q-02) | Fernando | **A) apontamento semanal por pessoa e atividade desde 03/11**; B) manter só o total por equipe | Sem evidência de implantação |
| D5 | Escopo de 1.5.6 | Gabriel | A) manter o pagamento real; B) retirar e manter o checkout simulado | Sem decisão; o Mercado Pago foi integrado em 12/11 sem decisão registrada |

## 6. Registro de riscos

Legenda: **Em aberto** = risco ainda pode ocorrer ou resposta não foi verificada; **Ocorrido** = condição/evento de risco materializou-se; **Fechado** = resposta concluída e evidência suficiente de estabilização. “Código implementado” sozinho não fecha risco.

| ID | Risco conforme Plano | Situação em 16/11 | Evidência até o corte | Contingência/resposta realizada e situação |
|---|---|---|---|---|
| R-1 | Indisponibilidade do gerente da loja | **Em aberto** | Não há ata de reuniões, agenda de validação ou indicação de substituto | Agenda fixa e substituto eram respostas planejadas; execução não demonstrada.  |
| R-2 | Baixa adesão de clientes que continuam usando direct/WhatsApp | **Em aberto** | Não há evidência de lançamento em produção ou medição de adesão | Link e divulgação estavam planejados para o lançamento. |
| R-3 | Estoque desatualizado/venda de item esgotado | **Em aberto** | PR/descrição de backend informa reserva ao criar pedido e liberação em remoção/cancelamento; não há teste E2E ou concorrência documentados | Reserva/liberação e fluxo de estoque no backend. |
| R-4 | Vazamento de dados de clientes ou da loja | **Ocorrido no protótipo (armazenamento inseguro)** | O `db.json` do protótipo continha senhas em texto puro; não há evidência de exfiltração ou incidente real | Mitigação implementada na `dev`: bcrypt, JWT HttpOnly, controle de acesso e role restrita; PR #10 relata teste de segurança de banco aprovado. HTTPS, secrets e operação de produção ainda não demonstrados. |
| R-5 | Atraso de catálogo por falta de imagens/descrições | **Fechado** | Prazo proposto para insumos da loja era 06/11; imagens e descrições dos produtos foram entregues | Checklist/padrão e cobrança.  |
| R-6 | Backend simulado (`json-server`) chegar à produção | **Em aberto, em mitigação** (no SR2, ocorrendo: 1.5 não iniciado) | Backend real passou a existir na `dev` via PRs #8–#11; não há prova de deploy/produção nem merge à `main` até o corte | Contingência iniciada: Express/PostgreSQL, migrations, seeds, role `adornatta_app` e variáveis de configuração. Falta integração acordada, deploy e aceite. |
| R-7 | Falha ou atraso da integração de pagamento | **Ocorrido (atraso na definição do intermediador); mitigação parcial** | O SR2 registrou o intermediador como não definido (Q-04; prazo de 16/10, vencido). O Mercado Pago foi usado, e o PR #11 foi integrado em 12/11, depois do fim de 1.5 no Dicionário (10/11); a decisão do patrocinador (questão Q-04 e decisão D5 do SR2) não está registrada. O PR relata testes positivos; reembolso permanece sem teste e sandbox não está comprovado | Resposta: Checkout Pro, webhook assinado e consulta da Order ao gateway; testes positivos relatados. Falta evidência de sandbox e teste de estorno/reembolso. |
| R-8 | Perda de integrante ou sobrecarga | **Ocorrido (sobrecarga)** | O SR2 registrou como ocorrendo: 340 h de 1.5 concentradas em uma só pessoa na distribuição do Dicionário e commits concentrados em Vinicius (Q-10); os PRs #8 a #11 confirmam a concentração. Não há prova de perda efetiva de integrante nem da distribuição atual | Documentação/revisão e redistribuição foram propostas; a autoria dos PRs backend está concentrada em um usuário. Alocação e carga total não estão disponíveis.  |
| R-9 | Estouro de custo ou prazo | **Ocorrido (previsão de prazo e de custo)** | O SR2 previu o Marco 2 em 05/01/2027 (atraso de 36 dias; Q-01) e excedente de 301 h (R$ 6.114; Q-03), acima da reserva. Não há nova medição de custo, e a previsão de prazo não foi recalculada | Resposta proposta: replanejamento D1/D2, reserva D3 e acompanhamento D4. Não há aprovação, cronograma rebaselined ou novos apontamentos comprovados. |
| R-10 | Crescimento de escopo | **Em aberto** | Não há mudança aprovada apresentada; MUD-01 propõe retirar 1.8.1–1.8.5 | Controle de mudanças foi definido no Plano; decisões de MUD-01 a MUD-04 não foram comprovadas.  |
| R-11 | Datas de referência do backend (10/11) e do aceite (30/11) sem confirmação do patrocinador | **Em aberto** | O SR2 fixou o Marco 2 em 30/11, que não venceu em 16/11; o Dicionário ainda traz 10/11 para o fim de 1.5, e não há ata de confirmação das datas | Ajustar as datas de 1.5 no Dicionário e justificar a diferença na próxima versão da linha de base (resposta do SR2) |
| R-12 | Disponibilidade menor que a planejada | **Ocorrido** | SR2 reportou média aproximada de 1,3 h/semana por pessoa, muito abaixo das 40 h/semana planejadas; não há novo apontamento até o corte | D4 propunha apontamento semanal e ajuste de prioridades; não há evidência de que o registro tenha começado ou que a capacidade tenha sido recomposta. |


### Conclusão dos riscos

R-4, R-7, R-8, R-9 e R-12 estão ocorridos (R-8, R-9 e R-12 já constavam como ocorrendo no SR2); R-11 não materializou atraso, porque o Marco 2 é 30/11. R-4 não deve ser descrito como vazamento confirmado: houve armazenamento inseguro no protótipo, mas nenhum incidente de exfiltração foi apresentado. Para R-3, R-4 e R-6 há respostas técnicas iniciadas, ainda sem homologação/produção que permitam fechamento.

## 7. Problemas de qualidade

### 7.1 Evidências positivas

- O PR #10 relata que `npm run test:security` passou em banco temporário, verificando migrations/seeds repetidos, acesso com a role `adornatta_app`, entradas SQL-like e impedimento de criar administrador pela aplicação.
- O snapshot do PR #11 contém scripts `test:http`, `test:mercado-pago` e `test:security`.
- O script HTTP verifica endpoint de saúde, rotas públicas, exigência de autenticação, bloqueio de operação administrativa para cliente e alguns comportamentos de webhook.
- O script Mercado Pago testa localmente payload, mapeamento de status e assinatura de webhook. O README explicita que ele não cria Orders reais nem substitui sandbox.
- O PR #11 afirma que houve testes positivos relacionados ao pagamento, mas não identifica o ambiente e informa que o tratamento de reembolso ainda não foi testado.
- O backend descrito recalcula total usando preço do banco, reserva estoque e consulta o gateway antes de atualizar pedido, reduzindo confiança em dados enviados pelo navegador.

### 7.2 Pendências/defeitos de qualidade

| ID | Problema de qualidade | Impacto/critério | Situação e ação |
|---|---|---|---|
| QL-01 | Não há evidência de execução do `test:http` | Autorização, respostas e endpoints podem falhar apesar de o script existir | Executar no ambiente controlado e anexar log; ampliar para os fluxos requeridos pela EAP. |
| QL-02 | Não há prova de teste ponta a ponta frontend–API–PostgreSQL | Não comprova cadastro, compra, status e estoque integrados | Criar/registrar os quatro fluxos de 1.6.1 e compra/estoque de 1.6.2. |
| QL-03 | Sandbox e reembolso do Mercado Pago não estão comprovados | O pagamento pode não fechar todos os estados de pedido | Confirmar ambiente de teste; testar aprovação, recusa/cancelamento, webhook repetido e estorno/reembolso. |
| QL-04 | Segurança operacional de produção não comprovada | Hash/JWT não bastam sem configuração segura de HTTPS, segredos, CORS, cookies, logs e backup | Executar checklist de produção e registrar evidências; não usar credenciais de teste/segredos em produção. |
| QL-05 | Banco local sem usuários e pedidos | Não há massa para demonstrar jornada real completa | Criar dados de teste sanitizados e registrar execução dos cenários. |
| QL-06 | Lista de desejos persistida por cliente não demonstrada | Critério de 1.5.4 exige persistência | Confirmar implementação no backend/frontend; caso ausente, estimar/corrigir ou solicitar mudança aprovada. |
| QL-07 | Vendas aparecem como pedidos pagos, sem entidade separada | Pode divergir do aceite de 1.5.3 (registro de venda e conferência de faturamento) | Validar interpretação com patrocinador; executar teste de baixa e faturamento; formalizar eventual mudança. |
| QL-08 | Frete, prazo e transporte não estão completos/demonstrados | 1.3.7/1.5.2 exigem frete e prazo por região no pedido; não há transportadora no escopo | Obter tabela e textos da loja e testar exibição/gravação antes da confirmação. |
| QL-09 | Cobertura de rotas HTTP é de smoke test, não prova completa do contrato | Casos de erro, validação e fluxos de todas as APIs podem faltar | Manter teste existente e complementar CRUD/status/ownership/limites/transações. |
| QL-10 | Teste de regressão e lista de defeitos não foram fornecidos | Correções podem quebrar frontend ou backend | Registrar defeitos, severidade, resolução/limitação e resultado de regressão conforme 1.6.4. |
| QL-11 | Documentação de implantação/uso não foi validada por terceiro | Reprodutibilidade do ambiente e operação não demonstradas | Executar instalação independente conforme 1.7.1–1.7.3 e atualizar documentação técnica 1.7.4. |

**Classificação de qualidade: AMARELA.** Há controles técnicos e teste de segurança com resultado positivo reportado; os scripts HTTP e Mercado Pago estão no repositório. Contudo, não foram apresentados logs de execução dos scripts, E2E completo, confirmação de sandbox, teste de reembolso ou checklist operacional. O backend não está pronto para ser declarado homologado para produção.

## 8. Ações do SR2 e próximas ações

### 8.1 Acompanhamento das ações do SR2 (seção 13 do SR2)

"Não demonstrado" significa que não foi apresentada evidência nos documentos consultados; não afirma que a ação não foi feita.

| Ação do SR2 | Responsável | Prazo no SR2 | Situação em 16/11 |
|---|---|---:|---|
| Apresentar o SR2 e obter as decisões D1 a D5 | Gabriel | 05/11 | Sem ata ou decisão; prazo vencido |
| Merge do `gsap` no `package.json` da `main` (Q-05) | PSW | 04/11 | Não demonstrado |
| Instalação independente pelo manual (1.7.1) | Matheus | 05/11 | Não demonstrado |
| Documentar o contrato REST atual (O-1) | PSW | 05/11 | Não demonstrado |
| Definir o intermediador ou pedir a retirada de 1.5.6 (Q-04) | Gabriel, com o patrocinador | 05/11 | Mercado Pago adotado no PR #11 (12/11); decisão do patrocinador não registrada |
| Cobrar textos legais e tabela de frete | Fernando | 06/11 | Parcial: fotos e descrições entregues; faltam textos legais, dados da empresa e tabela de frete |
| Rodada 1 de homologação (1.6.1 a 1.6.3) | PSW; Gabriel verifica | 10/11 | Não demonstrada |
| Testes independentes de 1.2.3, 1.7.2 e 1.7.3 (Q-09) | Igor | 10/11 | Não demonstrados |
| Apontamento semanal por pessoa e atividade (D4) | Fernando | 09/11 | Nenhum apontamento fornecido |
| Registro vivo de riscos, mudanças e orçamento | Fernando e Gabriel | 06/11 | Parcial: riscos atualizados neste SR3; mudanças sem decisão; orçamento sem controle de gasto |

### 8.2 Próximas ações e decisões solicitadas

Os prazos abaixo são marcos planejados na linha de base, não afirmações de que a atividade foi concluída. O corte do relatório continua em 16/11.

| Ação/decisão | Responsável proposto | Prazo planejado | Evidência de conclusão |
|---|---|---:|---|
| Executar testes HTTP e E2E dos fluxos principais | PSW; GPTI verifica | 17/11/2026  | Logs, roteiro, defeitos e aceite/recusa |
| Confirmar Mercado Pago em sandbox e testar reembolso | PSW/Adornatta | 30/11/2026 | Evidência do ambiente, pedido, webhook, estado e reembolso |
| Validar conteúdo legal, frete e prazo por região | Adornatta/GPTI | 06/11/2026 — prazo-base vencido | Conteúdo/tabela recebidos e aprovados ou mudança registrada |
| Aprovar MUD-01 a MUD-04 e D1–D5, com impactos (prazo-base do SR2: 05/11/2026, vencido) | Patrocinador/GPTI | 30/11/2026 | Ata/decisão, dono e linha de base atualizada |
| Atualizar o registro de riscos e apontamentos por pessoa/atividade | GPTI/PSW | 30/11/2026 | Registro de riscos, horas, capacidade, custo e cronograma |
| Completar documentação técnica e instalação independente | PSW/GPTI | 20/11/2026 | Manual testado por pessoa diferente do autor |
| Confirmar carga do catálogo e do estoque | Adornatta/PSW/GPTI | 20/11/2026  | 100% do catálogo ativo verificado |
| Realizar treinamento | GPTI/PSW/Adornatta |  24/11/2026  | Lista de presença e execução dos procedimentos |
| Preparar produção e canal de feedback | PSW/GPTI/Adornatta | 25/11/2026 | URL, checklist de produção e canal disponível |
| Formalizar Termo de Aceite/encerramento | Patrocinador/proprietários/GPTI |  30/11/2026  | Termo assinado com pendências e exclusões registradas |



## 9. Conclusão

Até 16/11/2026, existe evidência objetiva de que o backend foi desenvolvido e integrado à branch `dev` por meio dos PRs #8–#11. O snapshot inclui Express, PostgreSQL, migrations/seeds, autenticação, pedidos, estoque, integração Mercado Pago e scripts de testes. O teste de segurança de banco foi reportado como aprovado; o PR de pagamento relata testes positivos, mas deixa o reembolso sem teste.

Isso corrige a afirmação anterior de que o backend não podia ser localizado no repositório: ele pode ser localizado na `dev` no snapshot de 12/11. O que continua sem comprovação é sua incorporação à `main`/branch oficial acordada, execução dos scripts HTTP, testes E2E, sandbox, reembolso, validação operacional, aceite formal e decisões de mudança.

Assim, os pacotes 1.5 avançaram para **iniciados na `dev`** (🔶 no critério do SR2), e não para verificados. Não se deve declarar aceito o Marco 2 (entrega do back-end e do banco reais, planejada para 30/11), cumprido o Marco 3 (homologação) nem o backend pronto para produção sem preencher as lacunas de evidência e obter as decisões do patrocinador.

A classificação deste relatório aplica os critérios do SR2: escopo e prazo estão em vermelho porque apenas 55% dos pacotes com janela encerrada estão verificados e o IDP reestimado é 0,64; o custo segue em vermelho pela previsão do SR2, ainda sem apontamento para recalcular.
