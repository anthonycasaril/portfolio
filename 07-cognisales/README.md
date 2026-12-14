# Cognisales

Cliente: Brasitália. Sob contrato. Produto de pedidos e inteligência de vendas B2B, feito para celular.

## O que faz
- O vendedor registra o pedido pelo celular.
- O sistema transforma os dados em venda: ciclo de compra de cada cliente, rotas por região, o que oferecer.
- Substitui o Mercos e tira os vendedores da tela de pedidos do ERP.
- Perfis: administrador, vendedor e convidado.

## Como foi montado
- Servidor em Bun com login, API própria e Postgres 17 próprio.
- Sincronizador com o ERP Questor, **só leitura**: cópia das tabelas liberadas, estoque a cada 10 minutos e por produto na hora. Tela de integração para acompanhar.
- Rotas pelas ruas calculadas em um servidor próprio (OSRM, com o mapa do Sul do Brasil), sem depender de serviço pago. O roteiro do dia mostra o trajeto no mapa, a distância e o tempo total, e abre direto no Waze ou no Google Maps.
- Deploy automático na VPS; backup diário.
- Interface pensada primeiro para celular, com padrões de gesto e componentes documentados para reaproveitar nos outros sistemas.

## Prints

Telas do celular. Clientes, produtos, valores e números de pedido estão borrados, por contrato.

![Hoje: atividades e rota do dia](prints/hoje.png)

![Dashboard](prints/dashboard.png)

![Dashboard de clientes](prints/dashboard-clientes.png)

![Lista de clientes](prints/clientes.png)

![Resumo do cliente](prints/cliente-resumo.png)

![Perfil do cliente e pedidos](prints/cliente-perfil.png)

![Novo pedido](prints/novo-pedido.png)

![Roteiro do dia, com rota pelas ruas](prints/roteiro.png)
