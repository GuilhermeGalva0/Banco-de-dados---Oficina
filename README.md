# Modelagem de Dados: Oficina Mecânica

Esquema conceitual de um sistema de controle e gerenciamento da execução de ordens de serviço (OS) em uma oficina mecânica, criado no MySQL Workbench a partir de uma narrativa fornecida.

## Contexto

Clientes levam seus veículos à oficina para conserto ou revisão periódica. Cada veículo é designado a uma equipe de mecânicos, que identifica os serviços necessários e preenche uma OS com a data de entrega. O valor da OS é calculado a partir dos serviços (com base em uma tabela de referência de mão de obra) e das peças utilizadas. A execução dos serviços só acontece após a autorização do cliente. A mesma equipe avalia e executa os serviços.

## Entidades e atributos

- **Clientes**: id, nome, CPF
- **Veículos**: id, nome do veículo, placa, cliente (FK)
- **Equipe de mecânicos**: id, nome, descrição
- **Mecânicos**: id, nome, CPF, código, endereço, especialidade, equipe (FK)
- **Ordem de Serviço**: número (id), data de emissão, data de entrega, valor, status, autorização, tipo, veículo (FK), equipe (FK)
- **Serviço**: id, descrição, valor da mão de obra (tabela de referência)
- **Peça**: id, nome, valor
- **Serviços_para_OS**: liga a OS aos serviços executados
- **Peças_para_OS**: liga a OS às peças utilizadas, com a quantidade

## Relacionamentos

- Um cliente possui vários veículos (1:N).
- Um veículo pode ter várias OS ao longo do tempo (1:N).
- Uma equipe possui vários mecânicos (1:N).
- Uma equipe é responsável por várias OS, e cada OS pertence a uma única equipe (1:N).
- Uma OS pode ter vários serviços, e um serviço pode estar em várias OS (N:M, resolvido por `Serviços_para_OS`).
- Uma OS pode ter várias peças, e uma peça pode estar em várias OS (N:M, resolvido por `Peças_para_OS`).

## Suposições adotadas

Pontos que a narrativa não definia e que foram decididos no projeto:

- A **data de entrega** representa também a data para conclusão dos trabalhos, por isso não existe um campo separado.
- O campo **tipo** da OS indica o motivo da visita: "conserto" ou "revisão".
- O **número da OS** é o próprio identificador (`idOrdem de Serviço`).
- O campo **autorização** indica se o cliente autorizou a execução (1 = autorizada, 0 = não autorizada).
- O **valor da OS** corresponde à soma dos valores de mão de obra dos serviços com o valor das peças multiplicado pela quantidade.
- O campo **status** indica a situação da OS (por exemplo: aberta, em execução, concluída).
- Cada mecânico pertence a uma única equipe.

## Arquivos

- `oficina.mwb`: modelo do MySQL Workbench
- `diagrama.png`: imagem do diagrama
