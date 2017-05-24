# **Sistema Acadêmico**

### Nome
Cadastro de Responsáveis

### Descrição
Efetuar o cadastro de responsáveis no sistema

### Atores
* Funcionário Secretária
* Administrador
* Responsável

### Pré Condições
1. Definir um administrador para o sistema

2. Documentação:
* Identidade (Rg, Cpf)
* Comprovante de Residência

### Fluxo Principal
* Usuário acessa o cadastro de responsáveis
* Sistema mostra tela de cadastro(Nome, CPF)
* Usuário preenche campos e clica em salvar
* Sistema valida informações de acordo com regras:
* Sistema exibe retorno

### Fluxo Alternativo
1.Editar cadastro

* Secretária solicita ao administrador a opção para editar o cadastro
* Administrador entra no sistema com o seu login e senha
* Sistema mostra o cadastro do responsável e as opções visíveis apenas para o Administrador: Alterar, incluir, excluir, visualizar.
* Administrador escolhe a opção editar
* Sistema exibe o cadastro do responsável
* Administrador realizada as alterações necessárias
* Sistema exibe a opção: "Salvar Alterações"
* Administrador escolhe a opção "Salvar Alterações"
* Sistema emite mensagem que a alteração foi realizada

### Estrutura de Dados
1. Nome
1. CPF

### Regras de Negócio
**RN1** Validar o responsável
O sistema deve possuir somente um responsável com o mesmo CPF
