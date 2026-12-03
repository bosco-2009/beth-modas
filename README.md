# Beth Modas — site da loja

Site da Beth Modas: https://bethmodas.com (hospedado no HostGator).
Uma cópia continua em https://bosco-2009.github.io/beth-modas/.

- Página inicial com a logo, as cores da marca (pink, branco e dourado) e o carrossel de fotos.
- `produtos.html`: produtos com preço, filtros por categoria e botão de colocar no carrinho.
- `carrinho.html` e `finalizar.html`: carrinho e finalização da compra (Pix, boleto, cartão de crédito ou débito).
- `pedido.html`: situação do pedido depois do pagamento.

O pagamento online usa o Mercado Pago e roda no próprio HostGator (`api/pagamento.php`).
Para ativar, siga o [PAGAMENTO.md](PAGAMENTO.md); enquanto não estiver ativado, a finalização envia o pedido
para a loja pelo WhatsApp (21) 96595-9409.

Produtos e preços ficam em `dados/produtos.json`. A cliente acrescenta produtos e promoções pelo celular,
no painel da Área do cliente do Portfólio BR, que grava as mudanças direto no `main`.
A cada mudança no `main`, a publicação gera as páginas sozinha. Para conferir no computador antes,
rode `python3 ferramentas/gerar_paginas.py`.

Cada produto tem:
- `"fotos"`: os arquivos em `assets/img/produtos/` (3:4, de preferência 900 × 1200). A primeira aparece na vitrine.
- `"cores"` (opcional): por exemplo, `[{"nome": "Azul", "foto": 0}, {"nome": "Preta"}]`. O número é a posição
  da foto daquela cor em `"fotos"`, e escolher a cor mostra essa foto. Sem o número, a cor não tem foto própria.
- `"tamanhos"` (opcional): por exemplo, `["M", "G"]`.

O site pede a escolha da cor e do tamanho antes de pôr no carrinho, e o pagamento confere as duas.
`"antigas"` guarda as referências de quando cada cor era um produto separado
(`{"BM-05": "Verde"}`): o link antigo `produtos.html#BM-05` abre o produto já na cor verde.

Promoção: acrescente `"promocao": 59.99` (o preço promocional) ao produto; o `"preco"` vira o "De" riscado.
O site mostra o desconto, o filtro e a seção "Promoções", e o pagamento cobra o promocional. Para encerrar, apague o campo.

## Publicação no bethmodas.com

Cada mudança aprovada no `main` é enviada sozinha para o HostGator pelo GitHub Actions
(`.github/workflows/publicar-hostgator.yml`). Para isso funcionar, é preciso cadastrar o acesso FTP uma vez:

1. No cPanel do HostGator, abra **Contas de FTP** e crie uma conta (por exemplo, `publicar`).
   No campo **Diretório**, apague o que vier preenchido e deixe só `public_html`.
   Crie uma senha forte e anote. Na mesma tela, em **Configurar cliente FTP**, anote o **Servidor FTP**.
2. No GitHub, abra o repositório **beth-modas → Settings → Secrets and variables → Actions → New repository secret**
   e crie três segredos:
   - `FTP_SERVIDOR`: o servidor FTP (por exemplo, `ftp.bethmodas.com`)
   - `FTP_USUARIO`: o usuário completo (por exemplo, `publicar@bethmodas.com`)
   - `FTP_SENHA`: a senha da conta FTP
3. Em **Actions → Publicar no bethmodas.com → Run workflow**, rode a primeira publicação.

A senha fica guardada só no GitHub, criptografada: não aparece no site nem no código.
Só os arquivos do site vão para o servidor (a pasta `ferramentas/` e a documentação ficam fora).
Se o segredo `MP_ACCESS_TOKEN` estiver cadastrado, a publicação também grava a chave do Mercado Pago no servidor
(veja o [PAGAMENTO.md](PAGAMENTO.md)).

O `.htaccess` (gerado pelo `ferramentas/gerar_paginas.py`) mostra a página 404 da loja e leva
`http://` e `www.` para `https://bethmodas.com`.
