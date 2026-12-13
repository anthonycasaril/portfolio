# Portfólio

Anthony Casaril. Construo sistemas completos do banco de dados à tela: produtos próprios e sistemas sob medida para clientes, que eu mesmo hospedo e mantenho.

Este repositório é o meu portfólio. Não tem código, só a explicação de cada sistema e prints com dados fictícios.

## Sobre a Cognifica

A Cognifica foi fundada por Anthony Casaril, que começou a programar aos 11 anos, em Python. Cresceu brincando com scripts de cibersegurança e testes em redes e Wi-Fi, e foi daí que veio o interesse por tecnologia. Com o tempo, passou a usar o que aprendeu para resolver problemas de negócio: hoje a Cognifica desenvolve, hospeda e mantém sistemas sob medida para pequenos negócios e constrói produtos próprios.

## Projetos

Os três primeiros são meus. Os demais são sistemas sob medida para clientes, sob contrato, que desenvolvo, hospedo e mantenho. O código dos clientes é privado e os prints usam dados fictícios.

| # | Projeto | O que é | Tipo | Situação |
|---|---|---|---|---|
| 1 | [Sistema de Gestão Pessoal](01-sistema-gestao-pessoal/) | Painel que reúne frentes, pendências, segurança e automações | Próprio | Em uso |
| 2 | [Apuração Eleições 2026](02-apuracao-eleicoes-2026/) | Painel em tempo real do 2º turno, lendo os boletins de urna do TSE | Próprio | Encerrado após o 2º turno |
| 3 | [Redafy](03-redafy/) | Ecossistema para alunos de escola pública melhorarem suas redações, com cronograma e rotina preditiva personalizados | Próprio | Pausado desde 21/11/2026 |
| 4 | [Attuale](04-attuale/) | Gestão de obras, medições, estoque e contratos | Cliente (Attuale Engenharia) | Em uso |
| 5 | [Brasitália (Empório Conecta)](05-brasitalia/) | Clube de fidelidade e mensagens automáticas por WhatsApp | Cliente (Brasitália) | Em uso |
| 6 | [Borto Advogados](06-borto/) | Gestão de escritório: processos, prazos, horas e financeiro | Cliente (Borto Advogados) | Em uso |
| 7 | [Cognisales](07-cognisales/) | Pedidos B2B para celular, integrado ao ERP Questor | Cliente (Brasitália) | Em desenvolvimento |

## Base técnica em comum

- Design system próprio (`@cognifica/ui`) reaproveitado em todos os sistemas.
- Um banco Postgres isolado por cliente, com regras de acesso aplicadas no próprio banco.
- Hospedagem em VPS própria com Docker, backup criptografado diário e monitoramento a cada 5 minutos.

Cada pasta tem a descrição do sistema, como foi montado e os prints.
