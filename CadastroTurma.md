# **Sistema Acadêmico**

### Nome
Cadastro de Turma

### Descrição
Efetuar o cadastro de turmas no sistema

### Atores
* Funcionário Secretaria

### Pré Condições
* Disciplina Cadastrada
* Curso Cadastrado
* Deverá ter o cadastro no mínimo de 1 aluno

### Fluxo Principal
* Usuário acessa o cadastro de turma
* Sistema exibe turmas cadastradas
* Usuário seleciona opção incluir
* Sistema mostra tela de cadastro(Nome, Turno, Curso, Disciplina)
* Usuário preenche campos e clica em salvar
* Sistema valida informações de acordo com regras:
* Sistema exibe retorno

### Fluxo Alternativo

1. Editar cadastro
* Secretária solicita ao administrador a opção para editar o cadastro
* Administrador entra no sistema com o seu login e senha
* Sistema mostra o cadastro de turma e as opções visíveis apenas para o Administrador: Alterar, incluir, excluir, visualizar.
* Administrador escolhe a opção editar
* Sistema exibe o cadastro de turma
* Administrador realizada as alterações necessárias
* Sistema exibe a opção: "Salvar Alterações"
* Administrador escolhe a opção "Salvar Alterações"
* Sistema emite mensagem que a alteração foi realizada

### Estrutura de Dados
* Nome
* Turno
* Curso
* Disciplina

### Regras de Negócio
**RN1** Validar o nome da turma
O sistema deve possuir somente um nome de turma, não podendo ter nomes repetidos

**RN2** Validar cadastro da turma
O sistema deve validar cadastros iguais, não podendo ter turmas iguais