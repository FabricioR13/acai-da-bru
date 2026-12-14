# Açaí da Bru

Catálogo online com pedido pelo WhatsApp para o **Açaí da Bru** — desenvolvido pela TF Solutions.

## Arquivos

- `index.html`, `script.js`, `style.css` — a loja (categorias, produtos, carrinho e envio do pedido pelo WhatsApp)
- `admin.html` — painel da loja (produtos, categorias, cupons, PDV, relatório e configurações)
- Páginas de manutenção (cadastro inicial e atualizações em lote) foram tiradas do site por segurança em 04/11/2026 — estão no histórico do Git se precisar.
- `CNAME` — endereço do site: acaidabru.tfsolutions.com.br
- `regras.md` — regras de segurança do Firestore
- `assets/` — fotos dos produtos (recortes das artes da loja) e logo da TF Solutions

## Plano Gestão (admin)

- **Pedidos** — pedidos do site ao vivo (som + contador), etapas Recebido → Em preparo → Saiu para entrega → Entregue, aviso ao cliente pelo WhatsApp em cada etapa, marcar como pago.
- **Painel** — vendas, despesas, lucro do mês (caixa), lucro nas vendas (custo × preço), ticket médio, comparação com o mês anterior, mais vendidos e margem do cardápio. Botão **Relatório do mês (PDF)** com comentários automáticos.
- **Entradas e saídas** — despesas e outras entradas lançadas à mão; vendas do PDV e pedidos pagos entram sozinhos; exportação para planilha (CSV).
  - Guia **Transporte escolar** (renda à parte da Bru): ganhos (mensalidades, viagens extras) e custos do carro (combustível, manutenção, desgaste…), com "Sobrou no transporte" e "Renda total da Bru" (açaí + transporte). Fica na coleção `caixa` com `area: "transporte"` e **não entra** no lucro do açaí, no Painel nem no Relatório.
- **Avaliações** — link de avaliação vai na mensagem de "Entregue" (`avaliar.html`, uma avaliação por pedido); a dona aprova quais aparecem na loja.
- **Ingredientes** — lista única de complementos e adicionais (preço, custo, liga/desliga).
- **Estoque** — itens separados por grupo (Copos e tampas, Açaí, Mantimentos, Sorvetes, Bebidas). Botão **Lista da loja** confere o estoque com todos os itens que a Bru trabalha (`estoque-loja.js`), sem perder quantidade nem histórico. Mantimento ligado a um ingrediente: zerou (botão **Acabou**) → o ingrediente sai da loja; repôs → volta sozinho.
- **Post do dia** — escolhe os produtos (promoções, açaís ou cardápio todo) e gera a imagem para grupos (4:5) e status (9:16) com "Hoje tem" (complementos disponíveis), mais o texto com o link da loja (`post-do-dia.js`).
- **Relatório** — vendas por dia, pedidos por horário e mapa dia da semana × horário.

Coleções do Firestore: `produtos`, `categorias`, `cupons`, `configuracoes`, `vendas` (PDV), `pedidos` (site), `caixa`, `avaliacoes`, `contadores`. Regras em `regras.md`.

## Colocar no ar

1. Criar o projeto no Firebase, ativar Firestore e Authentication (e-mail/senha) e criar o usuário admin.
2. O `firebaseConfig` (projeto `acai-da-bru-41a8d`) já está em `script.js` e `admin.html`.
3. Publicar as regras do `regras.md`.
4. Cadastrar os produtos pelo painel (a página de cadastro inicial está no histórico do Git).
5. Publicar no GitHub Pages.
