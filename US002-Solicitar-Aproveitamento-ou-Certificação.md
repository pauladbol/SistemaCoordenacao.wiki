**Nome do Caso de Uso**
Solicitar aproveitamento de estudos / Certificação de conhecimentos

**Resumo (Objetivo)**
O aluno poderá solicitar aproveitamento de estudos e/ou certificação de conhecimentos de diferentes matérias

**Atores Primários**
Aluno

**Atores Secundários**


**Pré-condições**
- Estar logado
- O período de solicitações deve estar aberto

**Fluxo Principal**
P1. O ator acessa a pagina de solicitações.
P2. O sistema mostra a tela do formulário de solicitações
P3. O ator informa o tipo de solicitação e a matéria solicitada.
P4. O ator seleciona a opção anexar documentos.
P5. O sistema permite que o ator selecione os documentos a serem anexados.
P6. O sistema valida os dados.
P7. O sistema mostra uma mensagem de confirmação.
P8. O sistema salva os dados da solicitação.

**Fluxo Alternativo**
FA1. No P6, quando o ator não preenche algum dos campos.
a) O sistema mostra uma mensagem “Todos os campos devem ser preenchidos”.
b) O sistema retorna a P2.

**Pós-condições**
A solicitação é enviada ao CRE

**Regras de Negócio**
- Solicitações só pode ser feitas dentro do período de solicitações 

**Requisitos Não Funcionais**
- O tempo de resposta dessa funcionalidade devera ser
de 3 segundos.
- O sistema possuíra tempo de sessão de 30 minutos.

**Autor**
Thiago Mazuhim, Paula Bol

**Data**
02/04/2016

**Regras de Validação**
- Todos os campos são obrigatórios 

**Observações**
