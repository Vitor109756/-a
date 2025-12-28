# Como sincronizar HTML e CSS (rápido)

Recomendações rápidas para este projeto:

1. Instale a extensão **Live Server** no VS Code (Ritwick Dey).
2. Abra `index.backup.html` e clique em **Go Live** na barra de status — o navegador será aberto e recarregará automaticamente ao salvar HTML/CSS.
3. Se mudar o nome do arquivo CSS, atualize o `<link rel="stylesheet" href="...">` no `<head>`.
4. Para evitar cache durante testes, você pode adicionar um querystring como `style.css?v=1.0`.

Dica: coloque imagens em uma pasta `images/` (ex.: `images/hero.jpg`) e use `img src="images/nome.jpg" alt="..."` ou `background-image: url('images/hero.jpg')`.

## Fluxo de compra (teste local)

1. Adicione produtos ao carrinho usando os botões **Comprar** na página.
2. Clique no ícone do carrinho (🛒) para abrir o modal e editar quantidades.
3. Clique em **Finalizar Compra** para ser redirecionado ao `checkout.html` com o resumo do pedido. Preencha os dados de entrega (nome, telefone, rua, número, bairro, cidade, estado) no formulário e clique em **Finalizar compra**.
4. Após preencher e finalizar, você pode escolher **Pagar (Cartão)** ou **Pagar com PIX** para simular pagamento, ou apenas utilizar **Finalizar compra** para concluir o pedido diretamente (simulação).

Os dados do carrinho são mantidos em `localStorage` — isso facilita testes locais sem backend.

## Pagamento por PIX (simulado)

- O botão **Pagar com PIX** cria um pagamento temporário e redireciona para `pix-payment.html` com a chave PIX (simulação). A chave é exibida somente após gerar o pagamento na página de checkout.

- A página de pagamento PIX agora exibe **apenas a chave PIX em destaque** (sem QR) e oferece um botão para copiar a chave. Use a chave no seu app bancário para pagar e depois clique em **Já paguei** para confirmar.

Observação sobre finalização e segurança:
- É necessário clicar em **Finalizar compra** (salva os dados de entrega) antes de pagar. O sistema só aceita a conclusão do pedido depois que o pagamento for realizado e confirmado no site (botão **Já paguei** no fluxo PIX ou o fluxo de cartão).  
- A chave do PIX expira em **30 minutos** após a geração; se expirar, gere um novo pagamento no checkout.

Comportamento de expiração:
- Quando o prazo de 30 minutos expirar a página exibirá um aviso em destaque, o botão **Já paguei** será desabilitado e o botão **Copiar chave** também ficará inativo; será mostrado um link para **Gerar novo pagamento** no checkout.

Entrega e confirmação:
- Após confirmação do pagamento, exibimos a confirmação do pagamento e a **data prevista de entrega (até 7 dias úteis)** na página de confirmação de pedido. Se desejar, podemos adicionar um sistema de rastreamento simulado para atualizar o status ao longo dos 7 dias.

Histórico de pedidos:
- Os pedidos confirmados são gravados no histórico local em `localStorage` (chave `orders`) e ficam acessíveis na página **Meus Pedidos** (link no menu). Há um **badge** no menu que mostra o número de pedidos no histórico.
- Na página **Meus Pedidos** você pode **Limpar histórico** ou **Exportar JSON** para baixar todos os pedidos em um arquivo `orders.json`. Um contador ao lado do título mostra quantas vezes você já exportou os pedidos (armazenado localmente).
- Após realizar o pagamento no app do banco, clique em **Já paguei** para simular a confirmação e ver a página de confirmação do pedido.
- Observação: este fluxo é uma simulação para testes locais; para um processamento PIX real é necessário integrar com um PSP (ex.: Gerencianet, Mercado Pago) e validar pagamentos no backend.


