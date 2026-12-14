# Redafy

Produto próprio. Ecossistema para alunos, principalmente de escola pública, melhorarem a redação do ENEM a partir dos próprios erros, com cronograma e rotina preditiva personalizados para cada um.

**Situação:** pausado desde 21/11/2026. Operou com usuários e assinaturas pagas. Código privado.

## Como funciona
- O aluno escreve a redação no sistema (ou envia a foto) e recebe a análise feita com IA.
- O sistema guarda o histórico de cada aluno e identifica os erros que se repetem.
- Com isso monta um plano de evolução semanal e uma rotina preditiva: o que treinar, e quando, para aquela pessoa.
- Lembretes automáticos mantêm a sequência de estudo: pós-correção, alerta de sequência e lembretes semanais.
- Acesso por assinatura mensal.

## Como foi montado
- **Front e servidor:** TanStack Start com React 19.
- **Dados:** Postgres com autenticação, regras de acesso no banco e armazenamento de fotos das redações.
- **IA:** API da Anthropic para analisar o texto.
- **Pagamento:** assinaturas mensais com Stripe.
- **E-mail:** Resend, com 6 tarefas agendadas e 11 funções no banco.
- **Qualidade:** 50 testes automatizados; um clone limpo instala, compila e passa nos testes.
- Pesquisa de mercado, PRD e roadmap escritos junto com o produto.

## Prints

![Dashboard com nota atual, plano semanal e meta](prints/dashboard.png)

![Evolução por competência](prints/evolucao-competencia.png)

![Avaliação da redação, versão para celular](prints/avaliacao-celular.png)

![Como cada competência foi avaliada](prints/avaliacao-por-competencia.png)
