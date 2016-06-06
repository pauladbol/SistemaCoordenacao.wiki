
**Nome do Caso de Uso**
Avaliar Solicitação /Professor

**Resumo (Objetivo)**
O Professor avalia a solicitação e aprova ou rejeita a solicitação.

**Atores Primários**
Professor

**Atores Secundários**
N/A

**Pré-condições**
 – Estar logado
 – Ter um Perfil de Professor

**Fluxo Principal**
- P1. O ator acessa uma solicitação
- P2. O sistema mostra a solicitação detalhada
- P3. O ator verifica de há alguma observação.
- P4. O ator faz o download dos documentos.
- P5. O ator aceita a solicitação.
- P6. O sistema salva os dados.
- P7. O sistema mostra uma mensagem de dados salvos com sucesso.
- P8. O sistema muda o estado da solicitação

**Fluxo Alternativo**
- FA1. No P5 quando o ator rejeitar a solicitação.
- O sistema retorna uma tela com um campo para justificativa.
- O ator preenche com a justificativa.
- O sistema volta para o P6.

- FA2. No P5 quando for uma solicitação de certificação.
- O ator Seleciona dias e horários disponíveis para prova.
- O sistema volta para o P6.

**Pós-condições**
A solicitação é enviada ao Coordenador

**Regras de Negócio**
- Quando o ator aceitar uma solicitação de aproveitamento de estudos o sistema muda o estado para “aprovado”.
- Quando o ator aceitar uma solicitação de certificação de conhecimentos o sistema mantem o estado “aguardando prova” até que saia o resultado da prova.
-Quando a qualquer tipo de solicitação for rejeitada o sistema muda o estado para “rejeitado”

**Requisitos Não Funcionais**
N/A

**Autor**
Thiago Mazuhim/ Paula Bol

**Data**
30/05/2016

**Regras de Validação**
N/A

**Observações**
N/A
