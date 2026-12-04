# Cardápio pelo link e ficha da cliente

Data: 2026-12-03. Pedido do Matheus, decisões dele marcadas como "Matheus"; propostas minhas marcadas como "decisão do Claude".

## Por que

A dona quer um link do cardápio para colar no Instagram, no Facebook e no WhatsApp, que abra bonito e fácil no celular de qualquer lugar, e quer conhecer cada cliente (o que gosta, o que compra) para sugerir e estimular novas compras depois (Matheus: "precisamos conhecer nosso cliente o melhor possível para depois sugerir e atiçar a sua vontade de comprar").

## Objetivos

1. Cardápio pelo link, pensado primeiro para celular, com cada categoria (fatias, bolos, doces...) numa faixa que arrasta para o lado com cartões de foto grande (Matheus).
2. Pedir ali mesmo, usando a sacola e o fechamento que já existem (entrega por bairro ou retirada, pagar na entrega) (Matheus: opção 1).
3. Ficha da cliente sem senha, ligada ao WhatsApp, com gostos declarados e histórico de compras (Matheus: opção 1).
4. Equipe e dona veem as clientes no painel, para ajudar a dona a se comunicar (Matheus).

## Não objetivos (agora)

1. QR code e cardápio na mesa (Matheus: "por enquanto a ideia não é utilizar o qrcode").
2. Login da cliente. Vem depois, com código pelo WhatsApp, sobre a mesma ficha (Matheus: "ter a chance de logar"; "vamos vendo isso para melhorar").
3. Envio automático de mensagens e promoções.
4. Pagamento online (fase 2, Pagar.me).

## Anti-objetivos

1. Mostrar produto sem estoque (Matheus: "O produto que acaba não precisa aparecer").
2. Qualquer pessoa ver dados de uma cliente digitando o número dela no site.
3. Visual diferente da loja: seguir cores, fontes (Caprasimo e Hanken Grotesk), cartões e padrão de vovós já usados (Matheus).

## Abordagens consideradas

Cardápio: (a) endereço próprio `/cardapio` que abre direto nas faixas, e a home passa a usar os mesmos componentes; (b) só redesenhar a seção da home e compartilhar `/#cardapio`; (c) página separada com componentes próprios. Escolhido (a) (decisão do Claude): link curto que cai direto nos produtos, sem a apresentação da home, e um componente só para manter os dois iguais. (b) obriga a cliente a passar pela apresentação; (c) duplica código e os dois se separam com o tempo.

Cadastro: (1) ficha sem senha pelo WhatsApp; (2) conta com código pelo WhatsApp; (3) e-mail e senha. Escolhido (1) pelo Matheus, guardando os mesmos dados que (2) vai usar. (2) depende do número de WhatsApp da loja ligado a um serviço pago, ainda pendente; (3) tende a ficar vazia.

## Cardápio

1. Rota pública `/cardapio`. Topo fixo com a marca, situação "Aberto até 19h" ou "Fechado agora" (mesmo cálculo de horário da loja), e uma fileira de atalhos por categoria que destaca a categoria visível enquanto a cliente rola e leva até ela ao tocar.
2. Uma faixa por categoria ativa com pelo menos um produto em estoque, na ordem de posição das categorias. A faixa rola na horizontal com encaixe por cartão (scroll snap), mostrando parte do próximo cartão para indicar que há mais. No computador, setas nas pontas além do arrasto.
3. Cartão: foto grande, nome, preço e botão "+" para adicionar direto à sacola. O cartão mostra quantos já estão na sacola.
4. Tocar no cartão abre um painel que sobe de baixo (folha) com foto grande, descrição, preço, seletor de quantidade e "Adicionar", limitado ao estoque disponível. Fecha arrastando para baixo, tocando fora ou no X, e pelo botão voltar do celular.
5. "Ver todos" no fim de cada faixa abre a categoria inteira em grade de duas colunas.
6. Só produtos com estoque disponível (estoque menos reservado), exatamente como o cardápio do site hoje (`getMenu`).
7. Barra fixa embaixo quando a sacola tem itens: quantidade, total e "Ver sacola", que leva ao fechamento existente. Loja fechada segue a regra atual do site.
8. Botão "Quero receber novidades" no fim da página leva ao cadastro (seção Ficha).
9. Prévia ao colar o link no WhatsApp, Instagram e Facebook: título "Cardápio · Jeitinho de Vó", descrição curta e imagem fixa da marca (Open Graph).
10. Leve no 4G: fotos no tamanho do cartão, carregadas conforme aparecem; sem bibliotecas novas de carrossel (CSS de rolagem nativa).
11. Acessível: faixas navegáveis por teclado, botões com rótulo, respeitar "reduzir movimento".
12. A home troca a lista atual pelo mesmo componente de faixas.

## Ficha da cliente

1. Identificada pelo WhatsApp normalizado (mesma regra de telefone dos pedidos). Um número, uma ficha.
2. Campos: nome, WhatsApp, dia e mês do aniversário (opcional, sem ano), bairro (lista de bairros de entrega, opcional), gostos (categorias marcadas em botões, opcional), aceite de promoções.
3. Onde se cadastra: (a) no fechamento do pedido, caixa "Quero receber novidades e guardar meus dados", desmarcada por padrão, que mostra aniversário e gostos; (b) página `/cadastro` aberta pelo botão do cardápio.
4. Cadastro com um número que já tem ficha: só completa o que falta (preenche campos vazios e soma gostos declarados), nunca apaga nem troca o que existe; cada envio fica registrado com data, hora e IP para a dona conferir; a mensagem é igual nos dois casos, para não revelar se o número já existia (Matheus: "Utilize o recomendado").
5. Pedidos: todo pedido do site com o mesmo número entra na ficha, inclusive os anteriores ao cadastro. Pedidos de quem não se cadastrou continuam sem ficha.
6. Gostos pelo comportamento, calculados a partir dos pedidos: produtos e categorias mais comprados, dia da semana e horário em que costuma pedir, entrega ou retirada, último pedido e número de pedidos. O que ela compra pesa junto com o que ela declara (Matheus: "não é somente a escolha da pessoa, mas o que ela comprar entre na somatória").
7. "Gostos mais fortes" de cada cliente (Matheus pediu "uma machine learning simples" que mostre os gostos mais populares de cada cliente): uma pontuação por categoria e por produto que soma as compras, com peso maior para as recentes (decaimento por tempo, meia-vida de 60 dias), mais um bônus para o que ela declarou. Mostra o top 3 na ficha com a explicação ("comprou 6 vezes nos últimos 2 meses"). Segunda etapa, quando houver pedidos suficientes: "quem compra X também compra Y" por coocorrência nos pedidos, para sugerir o que oferecer. Sem serviço externo de IA: tudo calculado no próprio banco, com explicação que a dona entende.
8. Ficha e aceite são uma coisa só: uma caixa "Guardar meus dados e receber novidades". "Não quero mais receber" pede o número e apaga a ficha como a exclusão da dona (decisão do Claude: o Matheus não respondeu; é a opção mais simples e mais segura para a LGPD).
9. Exclusão: ficha apagada não traz os pedidos antigos de volta se a pessoa se cadastrar de novo; o vínculo pedido-ficha é guardado no pedido e desfeito na exclusão, e o novo cadastro só junta pedidos feitos a partir dele (decisão do Claude).
10. LGPD: aceite com data, hora e versão do texto exibido; texto curto dizendo para que os dados servem; descadastro pelo link "Não quero mais receber" e exclusão pela dona no painel (os pedidos ficam, porque são registro de venda, mas sem ligação com a ficha).
11. Sem login, o site nunca mostra dados de uma ficha.
12. Proteção: limite de cadastros por IP por hora, campo escondido contra robôs, tamanho máximo dos campos.

## Painel: tela Clientes

1. Dona e equipe acessam (Matheus).
2. Lista com busca por nome ou telefone e filtros: aniversariantes do mês, por gosto, por bairro, sem pedir há mais de 30 dias.
3. Ficha de cada uma: dados, gostos declarados, gostos pelo comportamento, últimos pedidos, botão para abrir conversa no WhatsApp com o número.
4. Equipe não vê valores em reais (quanto a cliente gastou), mantendo a regra da fase 1 de que funcionária não vê relatórios nem dinheiro fora das mesas; vê quantidade de pedidos e o que compra (decisão do Claude: o Matheus não respondeu; mantém a regra da fase 1).
5. Só a dona exporta a lista para Excel e exclui ficha (decisão do Claude: exportação em massa de dados pessoais fica com a responsável).

## Restrições

Stack atual (Next.js 16, Postgres com Drizzle, Vitest), CSP atual sem domínios externos, MFA obrigatório para a dona, critérios ONP com teste `@spec`, regra de nunca enviar segredos por chat.

## O que fica com quem constrói

Detalhes de animação, tamanhos exatos dos cartões, texto final dos rótulos (seguindo o tom da loja), estrutura das tabelas e índices, e como calcular os gostos pelo comportamento (consulta na hora ou resumo guardado).
