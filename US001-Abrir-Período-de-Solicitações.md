**Nome do Caso de Uso:** Abrir Período de Solicitação para Certificação de Conhecimento e Aproveitamento de Estudo

**Resumo (Objetivo):** O Funcionário do CRE poderá criar um período para solicitação de Certificação de Conhecimento e Aproveitamento de Estudo

**Atores Primários:** Funcionário do CRE

**Atores Secundários:** N/A

**Pré-condições**

* Estar logado

**Fluxo Principal:** 

* P1. O ator acessa a pagina de abertura de solicitação para provas de conhecimento e aproveitamentos de estudo. 

* P2. O sistema mostra a tela do formulário de abertura 

* P3. O ator informa a data de início e fim do período de solicitação. 

* P4. O sistema valida se a data é valida. 

* P5. O sistema mostra uma mensagem de confirmação. 

* P6. O sistema salva os dados da abertura.

**Fluxo Alternativo:** 

* FA1. No P4, quando o ator não preenche algum dos campos ou informar uma data inválida. 

* * a) O sistema mostra uma mensagem “Deve ser informado uma data válida!”. 

* * b) O sistema retorna a P2. 

* FA2. No P4, quando tiver um período de solicitações aberto com 1 ou mais dias iguais ao do período informado. 

* * a) O sistema mostra uma mensagem “Já existe um período para solicitações aberto.” 

* * b)  O sistema retorna a P2.

**Pós-condições:** 

* Estar registrado no banco um novo período de solicitações.

**Regras de Negócio**

* N/A

**Requisitos Não Funcionais**

* N/A

**Autor:** Andrei Andrade

**Data:** 04/04/2016

**Regras de Validação**

* Todos os campos são obrigatórios;
* A data de início do período de solicitações deve ser superior ou igual a data atual;
* A data de fim do período de solicitações  deve ser superior a data de início do período.

**Observações**

* N/A