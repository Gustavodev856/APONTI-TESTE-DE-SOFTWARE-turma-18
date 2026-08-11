# Atividade Avaliativa — Cenários BDD

## Sistema de Gestão para Clínica de Psiquiatria

### Módulo: Convênios

## 1. Introdução

Este documento apresenta os requisitos funcionais relacionados ao módulo de **Convênios** de um sistema de gestão para uma clínica de psiquiatria.

Os requisitos foram transformados em **cenários BDD (Behavior-Driven Development)**, utilizando a estrutura:

- **Given (Dado):** estado inicial do sistema;
- **When (Quando):** ação realizada pelo ator;
- **Then (Então):** comportamento esperado e observável do sistema.

Para cada cenário, foram consideradas as seguintes perguntas:

- Quem é o ator?
- Qual é o estado inicial?
- Qual ação realmente importa?
- Qual é o resultado observável?

---

# 2. Requisitos Funcionais

## RF01 — Cadastrar convênio

**Descrição:**  
O sistema deve permitir que um funcionário cadastre um novo convênio.

### Cenário: Cadastro de convênio com dados válidos

**Ator:** Funcionário

**Given:** que o funcionário está autenticado no sistema e está na tela de cadastro de convênios.

**When:** o funcionário informa o nome, código e dados necessários do convênio e confirma o cadastro.

**Then:** o sistema deve cadastrar o convênio e exibir uma mensagem informando que o cadastro foi realizado com sucesso.

---

## RF02 — Consultar convênios

**Descrição:**  
O sistema deve permitir que o funcionário consulte os convênios cadastrados na clínica.

### Cenário: Consulta de convênios cadastrados

**Ator:** Funcionário

**Given:** que o funcionário está autenticado no sistema e existem convênios cadastrados.

**When:** o funcionário acessa a tela de consulta de convênios.

**Then:** o sistema deve exibir a lista de convênios cadastrados, apresentando suas informações principais.

---

## RF03 — Pesquisar convênio

**Descrição:**  
O sistema deve permitir que o funcionário pesquise um convênio pelo nome.

### Cenário: Pesquisa de convênio existente

**Ator:** Funcionário

**Given:** que o funcionário está na tela de consulta de convênios e existe um convênio cadastrado.

**When:** o funcionário informa o nome do convênio no campo de pesquisa.

**Then:** o sistema deve exibir o convênio correspondente ao termo pesquisado.

### Cenário: Pesquisa de convênio inexistente

**Ator:** Funcionário

**Given:** que o funcionário está na tela de consulta de convênios.

**When:** o funcionário pesquisa por um convênio que não está cadastrado.

**Then:** o sistema deve informar que nenhum convênio foi encontrado.

---

## RF04 — Alterar dados de um convênio

**Descrição:**  
O sistema deve permitir que o funcionário altere os dados de um convênio cadastrado.

### Cenário: Alteração de dados do convênio

**Ator:** Funcionário

**Given:** que o funcionário está autenticado e existe um convênio cadastrado no sistema.

**When:** o funcionário altera os dados do convênio e confirma a alteração.

**Then:** o sistema deve atualizar as informações do convênio e exibir uma mensagem de confirmação.

---

## RF05 — Inativar convênio

**Descrição:**  
O sistema deve permitir que o funcionário inative um convênio que não esteja mais sendo utilizado pela clínica.

### Cenário: Inativação de convênio

**Ator:** Funcionário

**Given:** que o funcionário está autenticado e existe um convênio ativo cadastrado.

**When:** o funcionário seleciona o convênio e solicita sua inativação.

**Then:** o sistema deve alterar o status do convênio para inativo e impedir que ele seja utilizado em novos cadastros ou vínculos.

---

## RF06 — Vincular convênio ao paciente

**Descrição:**  
O sistema deve permitir que o funcionário vincule um convênio ao cadastro de um paciente.

### Cenário: Vincular convênio ativo ao paciente

**Ator:** Funcionário

**Given:** que o funcionário está autenticado, existe um paciente cadastrado e existem convênios ativos disponíveis.

**When:** o funcionário seleciona um convênio ativo e informa os dados do beneficiário.

**Then:** o sistema deve vincular o convênio ao paciente e exibir as informações do convênio no cadastro do paciente.

---

## RF07 — Impedir vínculo com convênio inativo

**Descrição:**  
O sistema não deve permitir que um convênio inativo seja vinculado a um paciente.

### Cenário: Tentativa de vincular convênio inativo

**Ator:** Funcionário

**Given:** que o funcionário está cadastrando ou editando os dados de um paciente e o convênio selecionado está inativo.

**When:** o funcionário tenta vincular o convênio ao paciente.

**Then:** o sistema deve informar que o convênio está inativo e não deve permitir o vínculo.

---

## RF08 — Consultar convênio do paciente

**Descrição:**  
O sistema deve permitir que o funcionário consulte as informações do convênio vinculado ao paciente.

### Cenário: Consulta do convênio vinculado ao paciente

**Ator:** Funcionário

**Given:** que o paciente possui um convênio cadastrado em seu perfil.

**When:** o funcionário acessa o cadastro do paciente.

**Then:** o sistema deve exibir as informações do convênio vinculado ao paciente.

---

# 3. Resumo dos Cenários BDD

| Requisito | Ator | Ação principal | Resultado esperado |
|---|---|---|---|
| RF01 — Cadastrar convênio | Funcionário | Cadastrar um novo convênio | Convênio é cadastrado |
| RF02 — Consultar convênios | Funcionário | Acessar a consulta | Lista de convênios é exibida |
| RF03 — Pesquisar convênio | Funcionário | Pesquisar pelo nome | Convênio correspondente é exibido |
| RF04 — Alterar convênio | Funcionário | Alterar dados | Informações são atualizadas |
| RF05 — Inativar convênio | Funcionário | Inativar convênio | Convênio fica inativo |
| RF06 — Vincular convênio | Funcionário | Vincular convênio ao paciente | Convênio é associado ao paciente |
| RF07 — Impedir vínculo inativo | Funcionário | Tentar usar convênio inativo | Sistema bloqueia o vínculo |
| RF08 — Consultar convênio do paciente | Funcionário | Acessar cadastro do paciente | Convênio vinculado é exibido |

---

# 4. Conclusão

A utilização do BDD permite descrever os requisitos funcionais de forma clara, destacando o comportamento esperado do sistema.

No módulo de **Convênios**, os principais comportamentos identificados são o cadastro, consulta, pesquisa, alteração e inativação de convênios, além do vínculo entre convênio e paciente.

Os cenários também consideram situações de sucesso e de erro, como a tentativa de utilizar um convênio inativo. Dessa forma, é possível verificar se o sistema apresenta os resultados esperados para cada ação realizada pelo usuário.