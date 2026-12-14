# Apuração 2026

Projeto próprio. Painel em tempo real da apuração das Eleições Gerais 2026 (2º turno em 25/10/2026), com o Brasil inteiro e mergulho em Santa Catarina, construído sobre os dados públicos do TSE.

**Situação:** encerrado após o 2º turno. Sem banco de dados.

## O que mostra
- Presidente, no Brasil e nos 27 estados. Governador de qualquer estado e as disputas de 2º turno.
- Tela única: faixa do duelo, evolução e números de um lado, mapa no centro, gaveta com detalhes do estado ou da cidade clicada. O globo mostra o exterior.
- Atualiza a cada 10 segundos.

## Como foi montado
- O TSE publica a totalização como arquivos JSON assinados (JWS/EdDSA) e cada boletim de urna como arquivo binário (ASN.1 DER).
- Um servidor em Python consulta a totalização com `If-None-Match`, para que arquivo inalterado custe só um 304.
- Varre os boletins de urna em rodízio, priorizando cidades onde o TSE já totalizou mais seções do que o painel leu, e guarda tudo em cache em disco.
- Decodifica cada boletim com um parser DER escrito à mão, sem dependências.
- Respeita o TSE: no máximo 12 requisições por segundo, em duas filas, e pausa sozinho quando a CDN devolve 429.
- Serve o painel e uma API JSON local, hospedados na VPS própria.

## Prints

Todos os números vêm dos dados públicos do TSE.

![Brasil, presidente](prints/brasil.png)

![Santa Catarina, cidade por cidade](prints/santa-catarina.png)

![Votos no exterior](prints/exterior.png)
