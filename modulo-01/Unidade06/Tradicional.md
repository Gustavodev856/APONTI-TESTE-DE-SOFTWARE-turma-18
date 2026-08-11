# ATIVIDADE AVALIATIVA — TESTES TRADICIONAIS

## Sistema de Gestão para Clínica de Psiquiatria

### Módulo: Convênios

---

## 1. Introdução

Este documento apresenta os testes funcionais do módulo de **Convênios** de um sistema de gestão para uma clínica de psiquiatria.

Diferentemente do BDD, os testes são descritos utilizando um formato tradicional, baseado em **casos de teste**, contendo informações como:

* ID do teste;
* Requisito relacionado;
* Objetivo;
* Pré-condições;
* Passos para execução;
* Resultado esperado.

O objetivo é verificar se as principais funcionalidades do módulo de Convênios apresentam o comportamento esperado durante sua utilização.

---

# 2. Casos de Teste

## CT01 — Cadastrar convênio

**Requisito:** RF01 — Cadastrar convênio

**Objetivo:** Verificar se o sistema permite cadastrar um novo convênio com dados válidos.

**Pré-condição:** Funcionário autenticado e com acesso à tela de cadastro de convênios.

**Passos:**

1. Acessar a tela de cadastro de convênios.
2. Informar o nome do convênio.
3. Informar o código.
4. Preencher os demais dados obrigatórios.
5. Confirmar o cadastro.

**Resultado esperado:** O sistema deve cadastrar o convênio e apresentar uma mensagem informando que o cadastro foi realizado com sucesso.

---

## CT02 — Consultar convênios cadastrados

**Requisito:** RF02 — Consultar convênios

**Objetivo:** Verificar se o sistema apresenta os convênios cadastrados.

**Pré-condição:** Funcionário autenticado e existência de convênios cadastrados.

**Passos:**

1. Acessar a tela de consulta de convênios.

**Resultado esperado:** O sistema deve apresentar a lista de convênios cadastrados e suas principais informações.

---

## CT03 — Pesquisar convênio existente

**Requisito:** RF03 — Pesquisar convênio

**Objetivo:** Verificar se é possível localizar um convênio pelo nome.

**Pré-condição:** Existência de um convênio cadastrado.

**Passos:**

1. Acessar a tela de consulta de convênios.
2. Informar o nome do convênio no campo de pesquisa.
3. Executar a pesquisa.

**Resultado esperado:** O sistema deve apresentar o convênio correspondente ao termo pesquisado.

---

## CT04 — Pesquisar convênio inexistente

**Requisito:** RF03 — Pesquisar convênio

**Objetivo:** Verificar o comportamento do sistema quando nenhum convênio corresponde à pesquisa.

**Pré-condição:** Funcionário autenticado e acesso à tela de consulta.

**Passos:**

1. Acessar a tela de consulta de convênios.
2. Informar um nome de convênio que não esteja cadastrado.
3. Executar a pesquisa.

**Resultado esperado:** O sistema deve informar que nenhum convênio foi encontrado.

---

## CT05 — Alterar dados do convênio

**Requisito:** RF04 — Alterar dados de um convênio

**Objetivo:** Verificar se o funcionário consegue alterar os dados de um convênio cadastrado.

**Pré-condição:** Funcionário autenticado e existência de um convênio cadastrado.

**Passos:**

1. Localizar um convênio cadastrado.
2. Selecionar a opção de alteração.
3. Modificar os dados desejados.
4. Confirmar a alteração.

**Resultado esperado:** O sistema deve atualizar os dados do convênio e apresentar uma mensagem de confirmação.

---

## CT06 — Inativar convênio

**Requisito:** RF05 — Inativar convênio

**Objetivo:** Verificar se o sistema permite inativar um convênio ativo.

**Pré-condição:** Funcionário autenticado e existência de um convênio ativo.

**Passos:**

1. Localizar o convênio ativo.
2. Selecionar a opção de inativação.
3. Confirmar a operação.

**Resultado esperado:** O sistema deve alterar o status do convênio para inativo e impedir sua utilização em novos cadastros ou vínculos.

---

## CT07 — Vincular convênio ativo ao paciente

**Requisito:** RF06 — Vincular convênio ao paciente

**Objetivo:** Verificar se um convênio ativo pode ser vinculado ao cadastro de um paciente.

**Pré-condição:** Funcionário autenticado, paciente cadastrado e existência de convênio ativo.

**Passos:**

1. Acessar o cadastro do paciente.
2. Selecionar a opção de convênio.
3. Selecionar um convênio ativo.
4. Informar os dados do beneficiário.
5. Confirmar o vínculo.

**Resultado esperado:** O sistema deve vincular o convênio ao paciente e apresentar as informações do convênio em seu cadastro.

---

## CT08 — Impedir vínculo com convênio inativo

**Requisito:** RF07 — Impedir vínculo com convênio inativo

**Objetivo:** Verificar se o sistema impede a utilização de um convênio inativo.

**Pré-condição:** Funcionário autenticado, paciente cadastrado e existência de um convênio inativo.

**Passos:**

1. Acessar o cadastro do paciente.
2. Selecionar a opção de convênio.
3. Tentar selecionar o convênio inativo.
4. Tentar confirmar o vínculo.

**Resultado esperado:** O sistema deve informar que o convênio está inativo e impedir a realização do vínculo.

---

## CT09 — Consultar convênio do paciente

**Requisito:** RF08 — Consultar convênio do paciente

**Objetivo:** Verificar se as informações do convênio vinculado ao paciente são apresentadas corretamente.

**Pré-condição:** Paciente cadastrado e com convênio vinculado.

**Passos:**

1. Acessar o cadastro do paciente.
2. Consultar a seção de convênio.

**Resultado esperado:** O sistema deve apresentar as informações do convênio vinculado ao paciente.

---

# 3. Resumo dos Casos de Teste

| ID   | Caso de Teste                  | Resultado Esperado              |
| ---- | ------------------------------ | ------------------------------- |
| CT01 | Cadastrar convênio             | Convênio cadastrado com sucesso |
| CT02 | Consultar convênios            | Lista de convênios exibida      |
| CT03 | Pesquisar convênio existente   | Convênio correspondente exibido |
| CT04 | Pesquisar convênio inexistente | Mensagem de nenhum resultado    |
| CT05 | Alterar convênio               | Dados atualizados com sucesso   |
| CT06 | Inativar convênio              | Convênio alterado para inativo  |
| CT07 | Vincular convênio ativo        | Convênio associado ao paciente  |
| CT08 | Vincular convênio inativo      | Sistema impede o vínculo        |
| CT09 | Consultar convênio do paciente | Dados do convênio exibidos      |

---

# 4. Comparação entre BDD e Formato Tradicional

## 4.1 Qual formato é mais fácil de escrever?

Para testes funcionais simples, o **formato tradicional tende a ser mais fácil de escrever**, pois utiliza uma estrutura direta composta por pré-condição, passos e resultado esperado.

O testador não precisa transformar cada comportamento em uma estrutura específica de **Given, When e Then**.

**Resposta:** Formato tradicional.

---

## 4.2 Qual formato comunica melhor esse comportamento?

O **BDD comunica melhor o comportamento esperado do sistema**, principalmente quando é necessário que desenvolvedores, testadores, analistas e pessoas do negócio tenham uma visão comum sobre uma funcionalidade.

Por utilizar uma linguagem próxima da linguagem natural, o BDD facilita a compreensão do comportamento esperado.

**Resposta:** BDD.

---

## 4.3 Qual formato seria mais fácil de manter?

Para uma equipe que utiliza testes manuais tradicionais, o **formato tradicional pode ser mais simples de manter**, principalmente quando existem muitos casos de teste com vários passos.

Entretanto, em projetos que utilizam BDD de forma estruturada e automatizada, os cenários BDD podem facilitar a manutenção dos requisitos e dos testes automatizados.

**Resposta:** Para este contexto de testes manuais, formato tradicional.

---

# 5. Conclusão

Para o módulo de **Convênios**, o formato tradicional apresenta uma estrutura mais direta para documentar e executar os testes manuais.

O BDD possui uma vantagem importante na comunicação do comportamento do sistema, pois utiliza uma linguagem mais próxima da linguagem de negócio. Entretanto, para a execução e documentação de testes manuais, o formato tradicional permite registrar de maneira objetiva as pré-condições, os passos executados e os resultados esperados.

Dessa forma:

| Pergunta                                    | Resposta        |
| ------------------------------------------- | --------------- |
| Qual é mais fácil de escrever?              | **Tradicional** |
| Qual comunica melhor o comportamento?       | **BDD**         |
| Qual é mais fácil de manter neste contexto? | **Tradicional** |

**Conclusão final:** considerando que a atividade está voltada para **testes manuais funcionais**, o formato tradicional é mais adequado para documentar e executar os casos de teste do módulo de Convênios.
