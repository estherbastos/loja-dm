# DM Distribuidor — Projeto Final (T-Burguer adaptado)

> Projeto Final (N2) — adaptação do **T-Burguer** (iniciado em sala) para um novo negócio: a **DM Distribuidor** (@dm_shopstore), loja de eletrônicos, receptores, acessórios e variedades com preço de atacado, em Brasília/DF.

**Aluno(a):** [SEU NOME]

🔗 **Site publicado (Vercel):** [COLE AQUI O LINK DO VERCEL]
🔗 **API publicada (json-server):** [COLE AQUI O LINK DO VERCEL]/api/menu

---

## 1. Objetivo

Finalizar e melhorar o projeto T-Burguer (Vue 3 + Vue Router + json-server), trocando o tema para outro negócio, melhorando a usabilidade e publicando o site e a API na internet.

O projeto **não foi criado do zero**: o histórico do Git começa com a estrutura base do T-Burguer e as alterações vieram em cima dela.

## 2. O que foi feito (item a item)

### Item 1 — Troca de tema (T-Burger → DM Distribuidor)

- **Visual e cores:** paleta azul extraída da logo oficial da DM (`#004aad` → `#0066e6`) na navbar, banner, botões, badges e cards.
- **Logo e identidade:** logo oficial (lobo azul) na navbar e como favicon; título da aba, idioma (`pt-BR`) e rodapé atualizados.
- **Imagens:** fotos de produtos de eletrônicos no catálogo, nos opcionais e no banner. Quando uma foto não carrega, aparece a logo da DM no lugar (evento `@error`).
- **Campos e banco/API:** `banco_mock/db.json` totalmente reescrito para o novo negócio:
  - `menu.produtos` e `menu.limitado` (catálogo da loja);
  - `opcionais.acessorios` e `opcionais.cabos_energia` (itens extras do pedido);
  - `tipos_entrega` (retirada na loja, motoboy DF/Entorno, atacado, transportadora);
  - `status_pedido` (aguardando pagamento, separando no estoque, saiu para entrega…);
  - `pedidos` já com um pedido de exemplo.
- **Textos:** todos os rótulos, mensagens, placeholders e títulos foram reescritos (ex.: "Catálogo Atacado", "Montar Pedido", "Garantir o meu agora").
- **Limpeza:** arquivos do tema antigo (logo e banner do T-Burger, ícones não usados) foram removidos do repositório.
- **1.2 — Itens "limitado" em destaque:** os itens de `menu.limitado` aparecem em uma seção própria no topo do `/menu`, com borda azul, fundo em gradiente, selo **"★ EDIÇÃO LIMITADA • ATACADO"**, selo "Últimas Unidades" e efeito de elevação ao passar o mouse. Produtos com `eh_novidade: true` ganham também o selo **NOVO**.

### Item 2 — Usabilidade

| Subitem | Como foi feito |
|---|---|
| **2.1 Loading** | `LoadingComponent` (spinner + mensagem) exibido enquanto o catálogo, a lista de pedidos e as opções do pedido são consultados. O botão de finalizar pedido também fica desabilitado ("Enviando...") durante o `POST`. |
| **2.2 Alerta dinâmico** | `AlertaComponent` com três layouts por tipo: **erro** (vermelho ⛔), **alerta** (amarelo ⚠️) e **info** (azul ℹ️). Aceita título, mensagem e uma lista de itens, e pode ser fechado. |
| **2.3 Campos obrigatórios** | Ao finalizar o pedido, se faltar produto, nome do cliente ou forma de entrega, o `AlertaComponent` lista exatamente quais campos faltam. Os rótulos obrigatórios têm `*`. |
| **2.4 Notificações de CRUD** | Notificação ao **criar** (pedido realizado), **alterar** (mudança de status) e **excluir** (pedido cancelado) um pedido, além de alerta de erro se a API falhar. A exclusão pede confirmação antes de apagar. |
| **2.5 Redirecionamento** | Após criar um pedido, o usuário é levado para `/pedidos`, onde aparece a notificação de sucesso. |

### Item 3 — Deploy

- **Site:** publicado no **Vercel** (link no topo deste README).
- **API (json-server):** publicada **no mesmo projeto do Vercel**, como função serverless em `api/index.js`, acessível publicamente em `/api/...` (ex.: `/api/menu`, `/api/pedidos`).
- `vercel.json` encaminha `/api/*` para a função e faz o *fallback* das demais rotas para `index.html`, para que atualizar a página (F5) em `/pedidos` funcione com o Vue Router em modo `history`.

### Item 4 — README + Pull Request

Este documento. O mesmo texto é usado como descrição do Pull Request.

### Item 5 — Desafio (backend próprio)

**Não realizado.** A API continua sendo o json-server.

## 3. Decisões técnicas (e por quê)

- **Vue 3 + Vue Router (base da sala):** mantidos porque o projeto precisava partir do T-Burguer.
- **Bootstrap 5 via CDN:** já usado na base; acelera o layout responsivo (grid, cards, badges) e mantém o código focado na lógica.
- **Um único arquivo de configuração da API (`src/config.js`):** antes havia `http://localhost:3000` escrito em 8 lugares do código, o que impedia o deploy. Agora a URL vem de um só lugar:
  - desenvolvimento → `http://localhost:3000` (json-server local);
  - produção → `/api` (mesma origem do site no Vercel, sem problemas de CORS ou *mixed content*);
  - pode ser sobrescrita com a variável `VUE_APP_API_URL`.
- **json-server como função serverless:** permite publicar site e API em um único deploy gratuito. Como o Vercel não permite gravar arquivos, o `db.json` é carregado em memória: criar, alterar e excluir pedidos funciona normalmente, mas os dados podem voltar ao estado inicial quando a função é reiniciada. Para um mock de API isso é aceitável.
- **`AlertaComponent` e `LoadingComponent` reutilizáveis:** um único componente de alerta com `props` (`tipo`, `titulo`, `mensagem`, `listaItens`) atende erros, avisos e informações em todas as telas, em vez de repetir HTML de alerta em cada view.
- **Notificação após redirecionamento via query string:** ao criar um pedido, a tela de pedidos recebe `?notificacao=criado` para exibir o alerta e limpa a URL logo em seguida.
- **Confirmação antes de excluir** e **tratamento de erro no `JSON.parse`** da URL de configuração do pedido, para evitar exclusões acidentais e tela em branco.

## 4. Arquitetura

```
t-burguer/
├── api/
│   └── index.js            # json-server como função serverless (Vercel)
├── banco_mock/
│   └── db.json             # banco do mock (menu, opcionais, entregas, status, pedidos)
├── public/
│   ├── index.html          # título, idioma e CDNs do Bootstrap
│   ├── favicon.ico
│   └── img/logo_dm.png     # logo oficial da DM
├── src/
│   ├── config.js           # URL base da API + imagem de fallback
│   ├── main.js
│   ├── App.vue             # layout: navbar + banner + <router-view> + rodapé
│   ├── router/index.js     # /, /menu, /config-pedido, /pedidos
│   ├── views/
│   │   ├── MenuView.vue               # catálogo + destaque dos itens limitados
│   │   ├── ConfiguracaoPedidoView.vue # tela de montagem do pedido
│   │   └── PedidosView.vue            # lista, alteração de status e exclusão
│   └── components/
│       ├── NavBarComponent.vue
│       ├── BannerComponent.vue
│       ├── PedidoComponent.vue        # formulário do pedido + validação
│       ├── AlertaComponent.vue        # alerta dinâmico (erro / alerta / info)
│       └── LoadingComponent.vue       # spinner de carregamento
├── vercel.json             # rewrites: /api/* → função; demais rotas → index.html
└── package.json
```

**Fluxo:** `/menu` (escolhe o produto) → `/config-pedido` (nome, entrega, acessórios, cabos) → `POST /pedidos` → redireciona para `/pedidos` (lista, muda status, cancela).

### Endpoints da API

| Método | Rota | Uso |
|---|---|---|
| GET | `/menu` | `{ limitado: [...], produtos: [...] }` |
| GET | `/opcionais` | `{ acessorios: [...], cabos_energia: [...] }` |
| GET | `/tipos_entrega` | formas de entrega/retirada |
| GET | `/status_pedido` | status possíveis do pedido |
| GET / POST | `/pedidos` | listar / criar pedido |
| PATCH / DELETE | `/pedidos/:id` | alterar status / excluir pedido |

## 5. Como executar localmente

Pré-requisito: Node.js 18 ou superior.

```bash
# 1. instalar dependências
npm install

# 2. terminal 1 — subir a API (json-server em http://localhost:3000)
npm run bancojson

# 3. terminal 2 — subir o site (http://localhost:8080)
npm run serve
```

Build de produção: `npm run build` (gera a pasta `dist/`).

## 6. Como publicar (Vercel)

1. Importar o repositório no Vercel e, em **Root Directory**, selecionar a pasta do projeto (`Projeto Final/t-burguer`).
2. O Vercel detecta o Vue CLI automaticamente (build `npm run build`, saída `dist`). Não é necessário configurar variáveis de ambiente.
3. Após o deploy, o site fica em `https://<projeto>.vercel.app` e a API em `https://<projeto>.vercel.app/api/menu`.

## 7. Declaração de uso de IA

[PREENCHER COM HONESTIDADE: informe se usou IA e para quê. Se não usou, escreva "Não utilizei IA neste projeto".]
