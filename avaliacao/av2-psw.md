# AV2 de PSW — Adornatta

Repositório `TamiresMusafir/adornatta`, branch `main`, commit `6bdf5e54`.

A nota do produto é a do grupo. Quem não tem commit em código da aplicação de 07/10 até 08/12 às 18:30 recebe 60% dessa nota.

| Aluno | Nota | Observação |
| --- | ---: | --- |
| Vinicius da Silva Mendes | 85 |  |
| Pedro Pimentel Nunes | 51 | Commits do período só em documentação |
| Tamires Barbosa dos Santos | 85 |  |
| João Henrique Lima Gualberto | 51 | Sem commit no repositório no período |

## Nota do produto: 85/100

| Bloco | Pontos |
| --- | ---: |
| API e persistência | 25 / 25 |
| Validação | 8 / 15 |
| JWT | 22 / 30 |
| Acesso ao dado | 30 / 30 |

## Pontos e arquivos

| Item | Pontos | Arquivo | O que foi visto |
| --- | ---: | --- | --- |
| Express no lugar do json-server | 8 / 8 | `backend/src/app.js`, `routes/` | Usuários, catálogo, pedidos, pagamentos |
| Dado continua após reiniciar | 12 / 12 | `database/connection.js`, `services/` | PostgreSQL com `pg` |
| Frontend chama a API | 5 / 5 | `frontend/src/services/api.js` | |
| Zod no front | 5 / 5 | Login, Cadastro, Checkout, MinhaConta, Estoque | |
| Zod no back | 0 / 7 | `backend/package.json`, `services/` | Não há Zod; a validação é escrita à mão |
| Erro de validação na resposta | 3 / 3 | `middlewares/errorHandler.js` | 400 com mensagem |
| Telas e rotas de login e registro | 8 / 8 | `pages/Login`, `pages/Cadastro`, `usuarioRoutes.js` | |
| Senha com hash | 6 / 6 | `services/usuarioService.js` | bcrypt, custo 12 |
| Token, reenvio e saída | 8 / 8 | `controllers/usuarioController.js` | Cookie `httpOnly`; sair apaga |
| Renovação | 0 / 8 | `usuarioRoutes.js` | Não há rota. O token vence em 1 h; `/sessao` não emite outro |
| Dono sai do token, lista filtrada | 10 / 10 | `services/pedidoService.js`, `formaPagamentoService.js` | |
| Sem token, 401 | 5 / 5 | `middlewares/authMiddleware.js` | |
| Recurso de outra pessoa | 10 / 10 | idem | 403 ou 404 |
| Perfil administrador com telas | 5 / 5 | `pages/Admin/` | Painel, Estoque, Pedidos e Vendas |

## O que foi executado

PostgreSQL 16 em Docker; API e frontend em Node 20 (o README pede 22.12 ou superior). Mercado Pago bloqueado, com credencial falsa. A validação de CEP consultou o ViaCEP.

| Execução | Resultado |
| --- | --- |
| `db:migrate` num banco vazio | **Falhou**: "Schema Adornatta nao instalado" |
| Esquema-base recuperado do commit `89ed990`, depois `db:migrate` e `db:seed` | 3 migrações e catálogo aplicados |
| Cadastro e login de dois clientes | 201 e 200; senha errada, 401; hash `$2b$12$…` |
| Renovação | Não existe: três caminhos prováveis dão 404 |
| Reinício da API | Pedido, endereço e forma de pagamento continuaram |
| Segundo cliente no pedido do primeiro: ler, itens, incluir, remover, checkout, status | 403 nos seis |
| Segundo cliente no cadastro e nas formas de pagamento do primeiro | 403 ou 404 |
| `usuarioId` do outro ao criar pedido | Ignorado |
| Cliente nas rotas de administrador | 403 |
| Rotas protegidas sem cookie | 401 |
| Tela: cadastro, carrinho, checkout, minha conta, pagamento salvo, sair | Funcionaram; o pagamento falhou como esperado, pelo bloqueio |
| Tela: telas de administrador | Abriram; produto novo gravado |
| Tela: dois cliques (70 ms) em finalizar pedido e em salvar produto | Um registro cada |
| `npm run build` do frontend | Compilou |

## Observações

- Instalação a partir do repositório: o commit `60cb5b8` (28/11) removeu `esquema_base_reconstruido.sql`, e `BancoDadosAdornatta.sql` não está no repositório. O manual de banco ainda manda executar o primeiro. Sem esse arquivo, as tabelas não são criadas.
- Dois `POST /pedidos` iguais por requisição direta criam dois pedidos.
- `POST /formasPagamento` aceita `{"tipo":"x"}`.
- O pagamento real, o webhook e a tela de vendas com pagamento aprovado não foram exercitados.
