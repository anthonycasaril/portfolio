# Borto Advogados

Cliente: Borto Advogados. Sob contrato. Sistema interno de gestão de escritório de advocacia, em uso pelos sócios.

## O que faz
- Processos, prazos, contratos (mensalistas e avulsos, com limite de processos) e documentos.
- Cronômetro e lançamento de horas por advogado.
- Financeiro: recebimentos e rentabilidade.
- Equipe, com perfil de cada advogado.
- Chat interno e cobranças com texto pronto.
- Cada pessoa vê o sistema como ela mesma: o login é o e-mail do advogado e o que ela faz sai em nome dela.

## Como foi montado
- Mesma base dos demais: React, servidor próprio e Postgres próprio.
- Regras de acesso no banco: cada um lê só as conversas que são suas.
- Anexos em armazenamento próprio. Sigilo profissional tratado como requisito do projeto.
- Hospedagem na VPS com backup diário.

## Prints

Sistema sob sigilo profissional: todo o conteúdo (clientes, processos, advogados e números) está borrado. Aparecem só a estrutura e a navegação das telas.

![Geral](prints/geral.png)

![Processos](prints/processos.png)

![Equipe](prints/equipe.png)
