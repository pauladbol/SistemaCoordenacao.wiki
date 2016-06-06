**Nome do Caso de Uso**
Avaliar Solicitação /Coordenador

**Resumo (Objetivo)**
O Coordenador avalia a solicitação e pode indeferir ou aceita-la.

**Atores Primários**
Coordenador

**Atores Secundários**
N/A

**Pré-condições**
- Estar logado
- Ter um Perfil de Coordenador

**Fluxo Principal**
- P1. O ator acessa uma solicitação
- P2. O sistema mostra a solicitação detalhada
- P3. O ator verifica de há alguma observação.
- P4. O ator faz o download dos documentos.
- P5. O ator aceita ou indefere a solicitação.
- P6. O sistema mostra uma tela com os professores da disciplina.
- P7. O ator seleciona um professor
- P8. O sistema salva os dados.
- P9. O sistema mostra uma mensagem de dados salvos com sucesso.
- P10. O sistema muda o estado da solicitação.

**Fluxo Alternativo**
- FA1. No P5 quando o ator indeferir a solicitação.
- O sistema retorna uma tela com um campo para justificativa.
- O ator preenche com a justificativa.
- O sistema retorna ao P8.

**Pós-condições**
A solicitação é salva.

**Regras de Negócio**
- Quando o ator aceitar a solicitação o sistema deve mudar o estão para “em analise”
- Quando o ator indeferir uma solicitação o sistema deve mudar o estado para “Indeferido”

**Requisitos Não Funcionais**
N/A

**Autor**
Thiago Mazuhim, Paula Bol

**Data**
29/05/2016

**Regras de Validação**
N/A

**Observações**
N/A
