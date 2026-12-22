# Adega Santa Inês — Delivery

Aplicação web/PWA de catálogo e recebimento de pedidos pelo WhatsApp. Esta versão é a **V3.7**, uma atualização técnica da V3.6 que corrige a organização dos arquivos de imagem e o pré-cache do aplicativo.

## Publicação no GitHub Pages

1. Extraia o ZIP mantendo a estrutura de pastas.
2. Envie **todo o conteúdo de `delivey-main/`** para a raiz (`/`) do repositório GitHub — não envie a pasta externa `delivey-main` como uma subpasta.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**, branch `main` e pasta `/(root)`.
5. Salve e aguarde a publicação. Abra a URL HTTPS do GitHub Pages.

O arquivo `index.html` deve ficar diretamente na raiz publicada, junto de `manifest.webmanifest`, `sw.js`, `assets/` e `icons/`.

## Estrutura importante

- `index.html`: catálogo, carrinho, checkout e envio do pedido.
- `assets/imagens/`: imagens locais dos produtos e banners.
- `icons/`: ícones do PWA.
- `manifest.webmanifest`: metadados de instalação.
- `sw.js`: cache dos arquivos para acesso offline ao catálogo.
- `LEIA-ME.txt`: instruções operacionais, limites atuais e histórico de versões.
- `INTEGRACAO-FUTURA.md`: proposta técnica para integração futura com a Adega Gestão.

## O que está ativo nesta versão

- Catálogo local com 161 registros e busca por produto.
- Carrinho com quantidades, opções de sabores e personalização dos combos de whisky.
- Checkout para entrega ou retirada, resumo de valores e taxa fixa configurada no código.
- Consulta de CEP pelo ViaCEP, com preenchimento automático e possibilidade de completar o endereço manualmente.
- Montagem do pedido e abertura do WhatsApp da adega.
- PWA instalável em ambiente HTTPS e cache dos arquivos listados no service worker.

## Limites e configurações atuais

- O catálogo é estático/local. Não há API de catálogo, painel administrativo, banco de pedidos ou integração ativa com a Adega Gestão.
- O campo `catalogEndpoint` está vazio e é apenas uma configuração reservada; não existe consumo de API implementado nesta versão.
- Pix está sem chave/nome configurados. O cliente deve combinar o pagamento pelo WhatsApp ou no recebimento, conforme orientação da adega. Não há cobrança ou confirmação automática de pagamento.
- A taxa de entrega está configurada como R$ 5,00. Confirme com a adega se esse valor e a área de atendimento continuam corretos antes de publicar.
- Cigarros e tabacos permanecem desativados. Não reative sem implementar verificação etária adequada e validar os requisitos legais aplicáveis.
- Consulta de CEP e envio pelo WhatsApp dependem de internet. O cache offline não torna esses serviços externos disponíveis sem conexão.

## Segurança

Não coloque senhas, tokens privados, chaves de serviço do Supabase ou credenciais administrativas em `index.html`, `sw.js` ou qualquer arquivo público. Qualquer valor enviado ao navegador é público. A integração futura deve passar por backend/API com autenticação e validação no servidor.
