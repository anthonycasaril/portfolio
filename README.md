# Anthony Casaril

Aprendiz em tecnologia com foco em dados, automação e inteligência artificial. Fundador da Cognifica.

## Minha história

Iniciei na programação aos 11 anos, com Python, desenvolvendo uma base em lógica e em resolução de problemas. Meu interesse pela tecnologia nasceu na cibersegurança: elaborava scripts próprios de ataque a redes Wi-Fi com o objetivo de compreender o seu funcionamento. A partir disso, aprofundei meus estudos em pentest, OSINT e sistemas Linux.

Aos 14 anos, atuei como menor aprendiz em uma startup de análise de dados, trabalhando com SQL, Pentaho e Power BI. Nessa experiência, acompanhei o processo de extração, organização e visualização de informações por meio de dashboards.

Ao longo dos anos, ampliei minha atuação para ferramentas low-code, automação de processos e aplicações práticas de inteligência artificial. Também adquiri experiência em marketing digital e na construção de landing pages, o que contribuiu para a criação de um curso introdutório próprio sobre geração de imagens com inteligência artificial.

Aos 16 anos, criei a Cognifica. O nome expressa a ideia que a move: a seleção natural, agora movida pela inteligência. Na próxima era, a seleção não se dará apenas pelo fato de viver, mas por utilizar o que já existe para não ser utilizado. Esse é o sentido de "cognificar": quem emprega a inteligência das máquinas para evoluir é quem permanece.

Hoje, como fundador, atuo nessa proposta: utilizo a inteligência artificial para levar soluções completas de resolução de problemas reais ao mercado B2B, com painéis e sistemas de dados sob medida e automações de processos. Sou responsável por toda a parte técnica, do banco de dados à interface, à hospedagem, ao backup e à manutenção.

Atualmente, busco oportunidades para aprender com profissionais experientes, contribuir com dedicação e evoluir gradualmente em projetos voltados a dados e inteligência artificial.

## O que construí

| # | Projeto | O que é | Situação |
|---|---|---|---|
| 1 | [Gestão Pessoal](01-gestao-pessoal/) | Painéis que reúnem minhas frentes, pendências, segurança e automações. Dão uma visão única de tudo o que toco, com alertas e rotinas automáticas desenhadas para o meu jeito de trabalhar. | Em operação |
| 2 | [Apuração 2026](02-apuracao-2026/) | Painel em tempo real das eleições, do Brasil inteiro até as cidades. Lê e decodifica os boletins de urna publicados pelo TSE e atualiza o resultado a cada 10 segundos. | Encerrado após a eleição |
| 3 | [Redafy](03-redafy/) | Ecossistema para alunos de escola pública melhorarem suas redações. Usa IA para entender os erros de cada aluno e monta um cronograma e uma rotina preditiva personalizados. | Pausado desde 21/11/2026 |
| 4 | [Attuale Engenharia](04-attuale/) | Gestão de obras e loteamentos: cronograma, medições, contratos e estoque de materiais. Inclui orçamentos, fornecedores, diário de obra com fotos e notas fiscais. Também fiz o [site da empresa](https://attualeengenharia.com.br/). | Em operação |
| 5 | [Brasitália Cafés](05-brasitalia/) | Clube de fidelidade de uma loja de cafés, integrado ao ERP Questor: a compra vira pontos e ranking para o cliente. Envia mensagens automáticas pela API do WhatsApp. | Em operação |
| 6 | [Borto Advogados](06-borto/) | Gestão de um escritório de advocacia: processos, prazos, contratos, horas e financeiro. Reúne também o chat da equipe, as cobranças e os documentos de cada caso. | Em operação |
| 7 | [Cognisales](07-cognisales/) | Pedidos B2B feitos pelo celular e integrados ao ERP da empresa. Transforma os dados em venda: ciclo de compra de cada cliente, rotas por região e o que oferecer. | Em operação |

## Projetos na startup de dados

Além dos sistemas acima, como menor aprendiz em uma startup de análise de dados desenvolvi vários microprojetos internos para clientes da empresa, com SQL, Pentaho, Power BI e Python. Por serem trabalhos internos, não exibo nomes nem dados. Um exemplo:

- **Dashboard com atualização automática, para uma transportadora:** montei o dashboard em Power BI e criei um robô em Python que atualizava os dados dele sozinho, sem ninguém precisar carregar planilhas à mão.

Os sistemas dos clientes foram desenvolvidos sob contrato. Por isso o código e os dados ficam privados, e os prints usam apenas informações fictícias.

## Base técnica

- Design system próprio (`@cognifica/ui`), reaproveitado em todos os sistemas.
- Um banco Postgres isolado por cliente, com as regras de acesso aplicadas no próprio banco.
- Hospedagem em servidor próprio com Docker, backup criptografado diário e monitoramento a cada 5 minutos.
- IA aplicada ao produto: análise de texto, previsão personalizada e automação de mensagens.
