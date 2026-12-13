# Anthony Casaril

Aprendiz em tecnologia com foco em dados, automação e inteligência artificial. Fundador da Cognifica.

## Minha história

Comecei a programar aos 11 anos, com Python, e foi ali que construí a base de lógica e de resolução de problemas que uso até hoje. O que me puxou para a tecnologia foi a cibersegurança: escrevia meus próprios scripts de ataque a redes Wi-Fi para entender como elas funcionavam. Dessa curiosidade vieram os estudos em pentest, OSINT e, principalmente, sistemas Linux, onde passei muito tempo aprendendo como as máquinas e as redes realmente operam.

Com o tempo, ampliei a atuação para ferramentas low-code, automação de processos e aplicações práticas de IA.

Atuei como menor aprendiz em uma startup de análise de dados, trabalhando com SQL, Pentaho e Power BI. Participei de todo o caminho da informação: extração, organização e visualização em dashboards.

Também desenvolvi experiência em marketing digital e na construção de landing pages, o que me levou a criar meu próprio curso introdutório sobre geração de imagens com inteligência artificial.

Hoje sou fundador da Cognifica, empresa de tecnologia que criei para levar soluções a negócios não apenas por meio da IA, mas com o auxílio dela. Na parte técnica, desenvolvo painéis e sistemas de dados sob medida e automações de processos, e cuido de tudo sozinho: da ideia e do banco de dados até a tela, a hospedagem, o backup e a manutenção.

Aos 18 anos, busco oportunidades para aprender com profissionais experientes, contribuir com dedicação e evoluir em projetos voltados a dados e inteligência artificial.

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
