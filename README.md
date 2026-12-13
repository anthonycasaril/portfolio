# Anthony Casaril

Construo soluções de inteligência artificial e sistemas completos, do banco de dados à tela. Fundador da Cognifica.

## Minha história

Comecei a programar aos 11 anos, em Python. O que me puxou para a tecnologia foi a cibersegurança: escrevia meus próprios scripts de ataque a redes Wi-Fi para entender como elas funcionavam, e passei muito tempo dentro do Linux, aprendendo como as máquinas e as redes realmente operam.

Com o tempo, essa curiosidade virou um jeito de resolver problemas reais. Fundei a Cognifica para levar soluções de IA a negócios e a pessoas: sistemas que entendem o contexto de quem os usa, automatizam o trabalho repetitivo e viram rotina no dia a dia. Cuido de tudo sozinho, da ideia e do banco de dados até a tela, a hospedagem, o backup e a manutenção.

## O que construí

| # | Projeto | O que é | Situação |
|---|---|---|---|
| 1 | [Gestão Pessoal](01-gestao-pessoal/) | Painéis que reúnem minhas frentes, pendências, segurança e automações. Dão uma visão única de tudo o que toco, com alertas e rotinas automáticas desenhadas para o meu jeito de trabalhar. | Em operação |
| 2 | [Apuração 2026](02-apuracao-2026/) | Painel em tempo real das eleições, do Brasil inteiro até as cidades. Lê e decodifica os boletins de urna publicados pelo TSE e atualiza o resultado a cada 10 segundos. | Encerrado após a eleição |
| 3 | [Redafy](03-redafy/) | Ecossistema para alunos de escola pública melhorarem suas redações. Usa IA para entender os erros de cada aluno e monta um cronograma e uma rotina preditiva personalizados. | Pausado desde 21/11/2026 |
| 4 | [Attuale Engenharia](04-attuale/) | Gestão de obras e loteamentos: cronograma, medições, contratos e estoque de materiais. Inclui orçamentos, fornecedores, diário de obra com fotos e notas fiscais. | Em operação |
| 5 | [Brasitália Cafés](05-brasitalia/) | Clube de fidelidade de uma loja de cafés, integrado ao ERP Questor: a compra vira pontos e ranking para o cliente. Envia mensagens automáticas pela API do WhatsApp. | Em operação |
| 6 | [Borto Advogados](06-borto/) | Gestão de um escritório de advocacia: processos, prazos, contratos, horas e financeiro. Reúne também o chat da equipe, as cobranças e os documentos de cada caso. | Em operação |
| 7 | [Cognisales](07-cognisales/) | Pedidos B2B feitos pelo celular e integrados ao ERP da empresa. Transforma os dados em venda: ciclo de compra de cada cliente, rotas por região e o que oferecer. | Em operação |

Os sistemas dos clientes foram desenvolvidos sob contrato. Por isso o código e os dados ficam privados, e os prints usam apenas informações fictícias.

## Base técnica

- Design system próprio (`@cognifica/ui`), reaproveitado em todos os sistemas.
- Um banco Postgres isolado por cliente, com as regras de acesso aplicadas no próprio banco.
- Hospedagem em servidor próprio com Docker, backup criptografado diário e monitoramento a cada 5 minutos.
- IA aplicada ao produto: análise de texto, previsão personalizada e automação de mensagens.
