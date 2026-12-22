# Integração futura — Delivery e Adega Gestão

Este documento registra uma arquitetura proposta. **Nada aqui representa uma integração já ativa.** A versão V3.7 continua sendo um frontend estático que monta o pedido no navegador e o encaminha ao WhatsApp.

## Estado atual

- Catálogo armazenado em `window.CATALOG`, dentro de `index.html`.
- Configurações públicas em `window.STORE`.
- `window.STORE.catalogEndpoint` está vazio e não é utilizado pelo código atual.
- Carrinho armazenado localmente no navegador.
- O pedido é composto no cliente e enviado por link do WhatsApp.
- Não há persistência central, reserva de estoque, status de pedido ou autenticação administrativa.

## Arquitetura recomendada

1. **Delivery (frontend público):** consulta catálogo publicado pela API; mantém carrinho apenas como rascunho; envia o pedido para a API.
2. **API/backend:** valida produtos, preços, disponibilidade, quantidades, área de entrega e totais; gera identificador único; grava o pedido; aplica proteção contra duplicidade e abuso.
3. **Adega Gestão (área privada):** autenticação no servidor, permissões por usuário, painel de pedidos e atualização de status.
4. **Banco de dados:** catálogo, variações, preços, disponibilidade, pedidos e histórico de alterações. Estoque deve ser debitado uma única vez, em transação, conforme regra operacional definida.
5. **WhatsApp:** continua como canal de comunicação/aviso, não como única fonte de registro do pedido quando a API estiver ativa.

## Contrato inicial sugerido

### `GET /api/catalog`

Retorna apenas produtos publicáveis, com campos explícitos: `id`, `category`, `name`, `price`, `detail`, `image`, `active`, `variants` e `options`. A API deve ser a fonte de verdade para preço e disponibilidade.

### `POST /api/orders`

Recebe `customer`, `fulfillment` (entrega/retirada), `address` quando aplicável, `items` com IDs/quantidades/opções, `paymentMethod` e `notes`. O backend recalcula subtotal, taxa e total; nunca confia nos valores calculados pelo navegador. Deve validar idade/itens restritos conforme regras legais e operacionais antes de aceitar o pedido.

Resposta sugerida: `orderId`, `status`, `acceptedAt`, `subtotal`, `deliveryFee`, `total` e uma mensagem de confirmação. Não devolver segredos.

### `PATCH /api/orders/{orderId}/status`

Endpoint privado para gestão, protegido por autenticação e autorização. Deve registrar usuário, data/hora, status anterior e novo status. Não deve ser acessível anonimamente pelo delivery.

## Segurança obrigatória

- Nunca colocar `service_role`, senha, token privado ou segredo de API em JavaScript, HTML, manifesto, service worker ou repositório público.
- Chaves públicas de cliente também não são segredos: restringir por domínio e permissões mínimas, quando aplicável.
- Validar preço, estoque, taxa, área, idade e conteúdo do pedido no backend.
- Aplicar autenticação, autorização por função, rate limit, proteção contra replay/duplicidade e logs sem dados sensíveis desnecessários.
- Não confiar no preço, total, status ou disponibilidade enviados pelo navegador.
- Manter credenciais em variáveis de ambiente/secret manager do backend.

## Etapas de implementação quando a Gestão for retomada

1. Definir o modelo de dados e a fonte oficial do catálogo.
2. Criar API e regras de autenticação/autorização.
3. Implementar leitura do catálogo no delivery, com fallback controlado para indisponibilidade.
4. Implementar criação idempotente de pedidos e painel de acompanhamento.
5. Definir o momento exato do débito de estoque e implementar transação/estorno.
6. Testar concorrência, duplicidade, pedidos inválidos, indisponibilidade e segurança antes de publicar.

Até essas etapas serem concluídas, manter `catalogEndpoint` vazio e não inserir credenciais no frontend.
