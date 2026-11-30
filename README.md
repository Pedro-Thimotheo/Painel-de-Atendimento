🍔 Painel de Atendimento para Lanchonete

Painel de senhas para lanchonetes, feito em um único arquivo HTML, sem dependências e sem servidor. Reúne o balcão (montagem do pedido), a cozinha (fila de preparo) e o painel do cliente (senha chamada, vídeo e promoções) na mesma tela.

<img width="1642" height="727" alt="image" src="https://github.com/user-attachments/assets/10c8d342-cf5d-4c41-b8da-42090d9d564f" />

Funcionalidades

Pedidos e preços

Cardápio com contador de itens e total em tempo real.
Promoções aplicadas automaticamente ao carrinho, com o desconto detalhado.
Sugestões para o atendente, como "Falta batata frita e refrigerante para o Combo X-Burger".
Selos de promoção nos itens do cardápio.

Fila e chamada

Geração de senhas sequenciais (começam em 101).
Chamada da senha com voz em português do Brasil e sinal sonoro.
Chamada por nome do cliente (opcional).
Atendimento prioritário (idoso, gestante, PcD): vai para o topo da fila.
Indicação do próximo pedido a preparar.
Lista de pedidos prontos, que saem da tela quando retirados.

Painel do cliente

Senha chamada em destaque, com animação.
Vídeo promocional em loop (arquivo próprio ou vídeos escolhidos na hora).
Cartões de promoção que se alternam.
Tempo médio de preparo, calculado com os últimos 10 pedidos concluídos.

Gestão

Resumo do dia: pedidos, faturamento, valor concedido em promoções e preparo médio.
Data e hora no cabeçalho.
Dados salvos no navegador (localStorage), sem perder a fila ao recarregar.
Botão "Zerar o dia" com confirmação em dois cliques.
Tema claro e escuro automático, layout responsivo e suporte a leitores de tela (aria-live na senha chamada).
Como usar
Baixe ou clone o repositório.
Mantenha index.html, style.css, script.js e comercial_boa_chapa.mp4 na mesma pasta.
Abra o index.html no navegador. Não há instalação nem build.
painel-lanchonete/
├── index.html
├── style.css
├── script.js
├── comercial_boa_chapa.mp4
└── README.md
Fluxo de atendimento
Balcão: toque nos itens do cardápio, informe o nome (opcional), marque a prioridade se for o caso e clique em Gerar senha.
Cozinha: quando o pedido estiver pronto, clique em Pedido pronto. A senha é chamada por voz e aparece no painel do cliente.
Retirada: clique no número em "Prontos para retirar" quando o cliente buscar o pedido.

Dica: clique na senha grande para repetir a chamada.

Promoções
Promoção	Regra	Desconto
Combo X-Burger	X-Burger + batata frita + refrigerante por R$ 35 (normal R$ 41)	R$ 6 por combo
Dupla de hot dog	2 hot dogs por R$ 24 (normal R$ 28)	R$ 4 por dupla
Milkshake em dobro	Com qualquer lanche, o 2º milkshake sai por R$ 7,50	R$ 7,50 por par

As regras ficam na função priceCart do script.js. Ao alterar uma promoção, atualize também os textos em PROMOS e os selos em TAGS.

Personalização

O conteúdo fica em script.js (dados e lógica), style.css (visual) e index.html (estrutura):

O que mudar	Onde
Itens e preços do cardápio	array MENU
Regras de desconto	função priceCart
Textos dos cartões de promoção	array PROMOS
Selos nos itens do cardápio	objeto TAGS
Nome da lanchonete	(<h1>) no cabeçalho do index.html
Cores	variáveis CSS no início do style.css (--red, --mustard, --green)
Senha inicial	next:101 no objeto S (aparece em dois lugares)
Vídeos	lista VIDEOS, por exemplo ["comercial_boa_chapa.mp4", "video2.mp4"]
Tempo de troca das promoções	setInterval(promo,6000)

O botão Adicionar vídeos no cabeçalho permite escolher vídeos do computador na hora. Eles tocam depois dos vídeos da lista VIDEOS e não são mantidos ao recarregar a página.

Publicação no GitHub Pages
Envie os arquivos para um repositório.
Em Settings > Pages, escolha a branch principal e a pasta raiz.
Acesse o endereço gerado. Em uma TV ou tablet, basta abrir o link no navegador.
Limitações
Os dados ficam no navegador de um único dispositivo. Não há sincronização entre balcão, cozinha e TV; os três painéis rodam na mesma tela.
A voz usa a síntese de fala do navegador. A qualidade e a disponibilidade de voz em português dependem do sistema operacional.
Navegadores só liberam o som do vídeo depois de um clique. Por isso o vídeo inicia sem áudio, e o botão Ligar som do vídeo ativa o som.
O tempo médio de preparo é a média dos pedidos já concluídos no dia, não uma previsão para cada novo pedido.
Os preços, as promoções e o nome da lanchonete são exemplos e devem ser ajustados antes do uso real.
Tecnologias

HTML, CSS e JavaScript puros. A fonte Bricolage Grotesque é carregada do Google Fonts, com fonte do sistema como alternativa caso esteja offline.
