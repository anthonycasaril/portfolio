# Brasitália (Empório Conecta)

Cliente: Brasitália. Sob contrato. Sistema de relacionamento e clube de fidelidade de uma loja de cafés.

## O que faz
- O atendente digita telefone e valor da compra; o sistema encontra o cliente e soma os pontos (R$ 50 = 1 ponto).
- Alimenta o ranking do Clube Espresso Conecta.
- Mensagens automáticas por WhatsApp (agradecimento pós-compra e lembretes), em horário comercial e com trava de segurança.
- Descadastro com registro de quem fez e quando.

## Como foi montado
- Vite, React 19, react-router, Tailwind v4 e shadcn/ui.
- Servidor próprio e Postgres 17 em Docker. As regras de pontuação e cadastro vivem no banco (função `lancar_compra`), não no front.
- Leitura dos cupons do ponto de venda (Questor) em modo somente leitura.
- Deploy automático por GitHub Actions para a VPS, com chave restrita a um único comando.

## Prints
Em `prints/`. Só com clientes fictícios.
