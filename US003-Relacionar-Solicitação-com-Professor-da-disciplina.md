**Nome do Caso de Uso:** Relacionar Solicitação com professor de disciplina adequada

**Resumo :** O Funcionário do CRE poderá relacionar uma solicitação já aprovada a um professor da disciplina correspondente

**Atores Primários:** Funcionário do CRE

**Atores Secundários:** Professor

**Pré-condições**

Estar logado
Solicitação previamente aprovada pelo funcionário do CRE
Professores relacionados a disciplina

**Fluxo Principal:**

P1. O ator acessa a página de "Solicitações aguardando avaliação"

P2. O sistema mostra a tela com as solicitações aguardando avaliação

P3. O ator aprova a solicitação

P4. O sistema mostra uma lista de professores relacionados a disciplina disponíveis para avaliação 

P5. O ator seleciona um professor

P6. O ator pressiona o botão "Ok"

P7. O sistema mostra uma mensagem de sucesso

**Fluxo Alternativo:**

FA1: No P6, quando o ator não selecionou um professor

a) O sistema mostra uma mensagem “Deve ser selecionado um professor”.

b) O sistema retorna a P4.

**Pós-condições:**

Solicitação deve estar aprovada a um professor
Solicitação não deve ser mostrada na lista do funcionário do CRE

**Regras de Negócio**

N/A
Requisitos Não Funcionais

N/A
**Autor:** Bruno Scheltzke

**Data:** 30/05/2016

**Regras de Validação**

**Observações**
Versão 1.0.0
