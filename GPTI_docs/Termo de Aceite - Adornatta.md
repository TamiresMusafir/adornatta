# Termo de Aceite — Loja Virtual Adornatta (revisado)

**Revisão:** 29/11/2026
**Referências:**
- [declaração de escopo revisada](Declaracao%20de%20escopo%20%28Plano%20de%20projeto%29%20-%20Adornatta%20-%20revisado.md);
- [Dicionário da EAP revisado](Dicionario%20EAP%20-%20Adornatta%20-%20revisado.md);
- [Manual do Usuário revisado](../Manuais/MANUAL_USUARIO%20-%20revisado.md);
- [roteiro de testes revisado](../Manuais/MANUAL_BANCO_TESTE_ADMIN%20-%20revisado.md);
- [resultado dos testes de 29/11](resultado_testes.md);
- [Status Report 4](status-report-4.md).

**Situação:** não assinado. Este documento não registra aceite nem aprovação enquanto os campos da seção 6 não forem preenchidos por quem decide. As retiradas da seção 2 dependem de autorização do patrocinador.

## 1. Partes

- **Projeto:** Loja Virtual Adornatta.
- **Cliente:** proprietários da Adornatta.
- **Patrocinador:** Diogo Silveira Mendonça.
- **Gerentes (GPTI):** Fernando Lira Barbosa, Gabriel Felipe Martins da Silva, Igor Roberto da Silva Tabelini e Matheus Dinis Francellino.
- **Desenvolvimento (PSW):** João Henrique Lima Gualberto, Pedro Pimentel Nunes, Tamires Barbosa dos Santos e Vinicius da Silva Mendes.

## 2. Itens retirados das condições deste Termo

Motivo de todas as retiradas: **falta de tempo**. Nenhum dos itens é declarado como feito.

| Item | Situação | Efeito |
|---|---|---|
| Cálculo de frete e prazo por região | Não implementado | Fora do escopo e do Termo. A confirmação do pedido mostra itens e valor |
| Lista de desejos persistente | Não implementada | Fora do escopo e do Termo. Ver limitação 3.1 |
| Textos legais e dados da empresa | Não localizados no código | Fora das condições do Termo; continuam no escopo, em aberto |
| Pix e cartão reais | Sem comprovação | Fora das condições do Termo; o pagamento continua no escopo, não homologado |
| Evidências de treinamento e lançamento | Não demonstradas | Fora das condições do Termo; 1.8.3 e 1.8.4 continuam em aberto |

Este Termo não atesta conformidade legal, funcionamento de pagamento real, equipe treinada nem loja lançada. A retirada não elimina obrigações legais: a LGPD, o Código de Defesa do Consumidor e o Decreto nº 7.962/2013, que exige informação clara sobre frete e prazos. Recomenda-se não vender nem receber pagamento real antes de validação jurídica e da homologação do pagamento.

## 3. Limitações conhecidas

1. A lista de desejos e o carrinho ficam só na memória do navegador e se perdem ao recarregar ou fechar a página. O comportamento foi confirmado em teste em 29/11.
2. O sistema não calcula frete nem informa prazo por região. O valor do pedido não inclui envio.
3. Não há integração com transportadoras nem código de rastreio.
4. As vendas são derivadas dos pagamentos aprovados pelo Mercado Pago, e não há registro manual de venda. É uma divergência em relação ao Dicionário, ainda sem decisão (ver seção 4).
5. O pagamento por Pix e cartão não foi exercitado: falta conta de homologação do Mercado Pago.
6. Os contatos exibidos no rodapé (`contato@adornatta.com` e `(21) 99999-9999`) parecem fictícios e precisam ser substituídos pelos dados reais da loja.

## 4. Condições de aceite

Cada condição só é marcada como atendida com evidência anexada. Os resultados possíveis são: atende, não atende ou não testado (inclusive quando bloqueado por falta de insumo).

**Verificação de 29/11/2026:** foram feitas duas rodadas técnicas pela gerência, com o sistema em execução local:
- **Base testada:** commit `60cb5b8` da `main`, back-end e banco reais (PostgreSQL) e seed de desenvolvimento.
- **Rodada 1:** roteiro revisado completo.
- **Rodada 2:** instalação seguindo os manuais, Manual do Usuário, segurança, webhook, responsividade em 360 e 1440 px e Firefox.
- **Pagamento:** o Mercado Pago real não foi usado (sem conta de homologação), e a aprovação de pagamento foi simulada, como prevê o roteiro.

Os detalhes estão em [Resultado dos testes](resultado_testes.md). As evidências estão nas pastas [`20261129-153020`](../evidencias-testes/20261129-153020/) e [`20261129-160745`](../evidencias-testes/20261129-160745/).

| # | Condição | Pacote | Resultado | Evidência |
|---|---|---|---|---|
| 1 | Consultar catálogo, adicionar ao carrinho, cadastrar produto e atualizar status do pedido sem erro crítico, com o back-end real | 1.6.1 | **Atende** | Itens 7.1, 7.5, 3.3 e 4.11 do roteiro aprovados; cadastro de produto também aprovado pela API (13.3) |
| 2 | Compra (sem exigir Pix ou cartão reais) e gestão de estoque sem falha grave, incluindo a baixa de estoque | 1.5.3, 1.6.2 | **Não atende** | A compra, a baixa e a devolução de estoque funcionam (7.6, 7.7, 4.6). Mas, quando o pagamento falha, o pedido não pode ser cancelado e o estoque fica reservado indefinidamente (DEF-01) |
| 3 | Confirmação do pedido com itens, subtotal e valor | 1.3.5, 1.3.7 | **Não atende** | A confirmação mostra itens, quantidades, preços e total, mas nenhum subtotal identificado (item 7.6, DEF-04) |
| 4 | Uso em computador e celular sem rolagem horizontal | 1.6.3 | **Não atende** | Sem rolagem no computador (1366 e 1440 px). No celular, 12–13 px de rolagem em todas as páginas, no Chromium e no Firefox (DEF-02); o botão "Adicionar ao carrinho" do catálogo fica invisível (DEF-09) |
| 5 | Lista de desejos adiciona e remove itens em memória | 1.3.4 | **Atende** | Itens 7.2 a 7.4 aprovados |
| 6 | Defeitos corrigidos ou listados como limitação | 1.6.4 | **Não atende** | Onze defeitos listados (DEF-01 a DEF-11); nenhum corrigido nem aceito como limitação |
| 7 | Manuais testados por quem não os escreveu | 1.7.1 a 1.7.3 | **Não atende** | Os manuais foram seguidos ao pé da letra pela gerência, que não os escreveu. Comandos e links quebrados e o esquema-base ausente impedem a instalação só com os manuais (MAN-01 a MAN-03, DEF-07). O Manual do Usuário diverge da tela em 4 pontos |
| 8 | Carga do catálogo e do estoque | 1.8.1 | Não testado (bloqueado) | Depende do catálogo e do estoque reais da Adornatta, não fornecidos; só existe o seed de desenvolvimento |
| 9 | Linha de base dos indicadores | 1.8.2 | Não testado (bloqueado) | Depende de dados de vendas e pedidos da loja, não fornecidos |
| 10 | Registro escrito das mudanças e das decisões | 1.1.2 | **Não atende** | As retiradas estão escritas neste Termo e no SR4, mas faltam as decisões de quem aprova |

**Resumo:** 2 condições atendem, 6 não atendem e 2 estão bloqueadas por falta de insumo da Adornatta. **Nas condições atuais, o aceite sem ressalvas não se sustenta.**

**Principais defeitos encontrados (os de severidade alta e os que impedem as condições 2, 3 e 4):**

| ID | Severidade | Defeito |
|---|---|---|
| DEF-01 | Alta | Pedido com falha no pagamento não pode ser cancelado e mantém o estoque reservado |
| DEF-07 | Alta | Instalação do zero impossível: o esquema-base não está na `main` |
| DEF-11 | Alta | Credenciais de desenvolvimento no histórico público do GitHub (devem ser revogadas) |
| DEF-02 | Média | Rolagem horizontal no celular, causada pelo rodapé |
| DEF-03 | Média | O status "Confirmado" aparece como "Em preparação" |
| DEF-09 | Média | No celular, o botão "Adicionar ao carrinho" do catálogo é invisível |
| DEF-04 | Baixa | Confirmação sem subtotal identificado |

Os demais (DEF-05, DEF-06, DEF-08 e DEF-10) e as falhas dos manuais (MAN-01 a MAN-05) estão no [Resultado dos testes](resultado_testes.md).

As demais entregas do escopo seguem o Dicionário revisado. Divergências abertas, como as vendas derivadas do pagamento e o status "Confirmado", **não são aceitas por este Termo** sem ressalva escrita na coluna "Condições" da seção 6 ou em anexo assinado.

O lançamento até 25/11 não está demonstrado. A condição 8 está definida no Dicionário em relação ao lançamento; sem lançamento, a data de conferência da carga precisa ser registrada na evidência da própria condição.

## 5. Medição após o lançamento

| Quando | O que medir | Responsável |
|---|---|---|
| 1º mês após o lançamento | Pedidos pelo site (meta de 60%) e erros de pedido | Gerente da loja |
| 3º mês após o lançamento | Vendas pelo site (meta de 70%), redução de 80% dos erros e benefício líquido real | Gerente da loja e patrocinador |

A medição usa a linha de base dos 30 dias anteriores ao lançamento. Como não há lançamento demonstrado, os prazos ainda não têm data de início.

## 6. Decisão e assinaturas

| Papel | Nome | Decisão (aceito / aceito com ressalvas / recuso) | Data | Assinatura |
|---|---|---|---|---|
| Proprietário(a) da Adornatta | | | | |
| Proprietário(a) da Adornatta | | | | |
| Gerente do projeto | Fernando Lira Barbosa | | | |
| Gerente do projeto | Gabriel Felipe Martins da Silva | | | |
| Gerente do projeto | Igor Roberto da Silva Tabelini | | | |
| Gerente do projeto | Matheus Dinis Francellino | | | |

Quem aceitar com ressalvas deve escrevê-las em anexo assinado, citando os defeitos (DEF) e as condições da seção 4 aceitos como limitação.

### Aprovação final do patrocinador

| Nome | Autoriza as retiradas? | Aprova o aceite? | Condições | Data |
|---|---|---|---|---|
| Diogo Silveira Mendonça | | | | |

&nbsp;

**Assinatura do patrocinador (assine aqui):**

&nbsp;

______________________________________________

Diogo Silveira Mendonça
