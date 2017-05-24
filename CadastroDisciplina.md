# **Sistema Acadêmico**

### Nome
Cadastro de Disciplinas

### Descrição
Efetuar o cadastro de disciplinas no sistema

### Atores
* Funcionário Secretária

### Pré Condições
* Curso Cadastrado

### Fluxo Principal
* Usuário acessa o cadastro de disciplinas
* Sistema exibe disciplinas cadastradas
* Usuário seleciona opção incluir
* Sistema mostra tela de cadastro(Nome, Curso)
* Usuário preenche campos e clica em salvar
* Sistema valida informações de acordo com regras:
* Sistema exibe retorno

### Fluxo Alternativo

1.  Editar cadastro

* Secretária solicita ao administrador a opção para editar o cadastro
* Administrador entra no sistema com o seu login e senha
* Sistema mostra o cadastro da disciplina e as opções visíveis apenas para o Administrador: Alterar, incluir, excluir, visualizar.
* Administrador escolhe a opção editar
* Sistema exibe o cadastro da disciplina
* Administrador realizada as alterações necessárias
* Sistema exibe a opção: "Salvar Alterações"
* Administrador escolhe a opção "Salvar Alterações"
* Sistema emite mensagem que a alteração foi realizada

### Estrutura de Dados
* Nome
* Sigla
* Curso
* Horários
* Descrição da Disciplina


### Regras de Negócio
**RN1** Validar o nome da disciplina
O sistema deve possuir somente um nome de disciplina, não podendo ter nomes repetidos

**RN2** Validar cadastro da disciplinas
O sistema deve validar cadastros iguais, não podendo ter disciplinas iguais