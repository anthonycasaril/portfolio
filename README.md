# Portfólio

Anthony Casaril. Construo sistemas completos do banco de dados à tela: produtos próprios e sistemas sob medida para clientes, que eu mesmo hospedo e mantenho.

Este repositório é o meu portfólio. Não tem código, só a explicação de cada sistema e prints com dados fictícios.

## Sobre a Cognifica

A Cognifica foi fundada por Anthony Casaril, que começou a programar aos 11 anos, em Python. Cresceu brincando com scripts de cibersegurança e testes em redes e Wi-Fi, e foi daí que veio o interesse por tecnologia. Com o tempo, passou a usar o que aprendeu para resolver problemas de negócio: hoje a Cognifica desenvolve, hospeda e mantém sistemas sob medida para pequenos negócios e constrói produtos próprios.

## Projetos próprios

| Projeto | O que é | Situação |
|---|---|---|
| [Redafy](redafy/) | Ecossistema para alunos de escola pública melhorarem suas redações, com cronograma e rotina preditiva personalizados | Pausado desde 21/11/2026 |
| [Apuração ao vivo, Eleições 2026](apuracao-eleicoes-2026/) | Painel em tempo real do 2º turno, lendo os boletins de urna publicados pelo TSE | Encerrado após o 2º turno |
| [Painel Anthony](painel-anthony/) | Painel pessoal que reúne frentes, pendências, segurança e automações | Em uso |

## Sistemas para clientes (sob contrato)

Desenvolvidos, hospedados e mantidos por mim, dentro da Cognifica. O código é do cliente e fica privado. Os prints usam dados fictícios.

| Sistema | Cliente | O que faz |
|---|---|---|
| [Cognisales](cognisales/) | Brasitália | Pedidos B2B para celular, integrado ao ERP Questor |
| [Brasitália (Empório Conecta)](brasitalia/) | Brasitália | Clube de fidelidade e mensagens automáticas por WhatsApp |
| [Attuale](attuale/) | Attuale (construtora) | Gestão de obras, medições, estoque e contratos |
| [Borto Advogados](borto/) | Borto Advogados | Gestão de escritório: processos, prazos, horas e financeiro |

## Base técnica em comum

- Design system próprio (`@cognifica/ui`) reaproveitado em todos os sistemas.
- Um banco Postgres isolado por cliente, com regras de acesso aplicadas no próprio banco.
- Hospedagem em VPS própria com Docker, backup criptografado diário e monitoramento a cada 5 minutos.

Cada pasta tem a descrição do sistema, como foi montado e os prints.
