# Anthony Casaril

Construo soluções de inteligência artificial e sistemas completos, do banco de dados à tela. Fundador da Cognifica.

## Minha história

Comecei a programar aos 11 anos, em Python. O que me puxou para a tecnologia foi a cibersegurança: escrevia meus próprios scripts de ataque a redes Wi-Fi para entender como elas funcionavam, e passei muito tempo dentro do Linux, aprendendo como as máquinas e as redes realmente operam.

Com o tempo, essa curiosidade virou um jeito de resolver problemas reais. Fundei a Cognifica para levar soluções de IA a negócios e a pessoas: sistemas que entendem o contexto de quem os usa, automatizam o trabalho repetitivo e viram rotina no dia a dia. Cuido de tudo sozinho, da ideia e do banco de dados até a tela, a hospedagem, o backup e a manutenção.

## O que construí

| # | Projeto | O que é | Situação |
|---|---|---|---|
| 1 | [Sistema de Gestão Pessoal](01-sistema-gestao-pessoal/) | Painel que reúne minhas frentes, pendências, segurança e automações | Em operação |
| 2 | [Apuração Eleições 2026](02-apuracao-eleicoes-2026/) | Painel em tempo real do 2º turno, a partir dos boletins de urna do TSE | Encerrado após a eleição |
| 3 | [Redafy](03-redafy/) | Ecossistema para alunos de escola pública melhorarem suas redações, com cronograma e rotina preditiva personalizados | Pausado desde 21/11/2026 |
| 4 | [Attuale](04-attuale/) | Gestão de obras, medições, estoque e contratos | Em operação |
| 5 | [Brasitália (Empório Conecta)](05-brasitalia/) | Clube de fidelidade e mensagens automáticas por WhatsApp | Em operação |
| 6 | [Borto Advogados](06-borto/) | Gestão de escritório: processos, prazos, horas e financeiro | Em operação |
| 7 | [Cognisales](07-cognisales/) | Pedidos B2B para celular, integrado ao ERP Questor | Em operação |

Os sistemas dos clientes foram desenvolvidos sob contrato. Por isso o código e os dados ficam privados, e os prints usam apenas informações fictícias.

## Base técnica

- Design system próprio (`@cognifica/ui`), reaproveitado em todos os sistemas.
- Um banco Postgres isolado por cliente, com as regras de acesso aplicadas no próprio banco.
- Hospedagem em servidor próprio com Docker, backup criptografado diário e monitoramento a cada 5 minutos.
- IA aplicada ao produto: análise de texto, previsão personalizada e automação de mensagens.
