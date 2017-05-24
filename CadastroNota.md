# **Sistema Acadêmico**

### Nome
Cadastro de Notas

### Descrição
Efetuar o cadastro de notas dos alunos

### Atores
1. Professores

### Pré Condições
* Professor Cadastrado
* Curso Cadastrado
* Aluno Cadastrado
* Aluno alocado em turma
* Aluno alocado em disciplina

### Fluxo Principal
* Usuário acessa o cadastro de notas
* Sistema exibe alunos da disciplina
* Usuário seleciona aluno
* Sistema mostra tela de cadastro(Nota, regra de media)
* Usuário preenche campos e clica em salvar
* Sistema valida informações de acordo com regras:
* Sistema exibe retorno

### Fluxo Alternativo

1.  Editar cadastro

* Professor entra no sistema com o seu login e senha
* Sistema mostra o cadastro de notas e as opções visíveis apenas para o Professor: Alterar, incluir, excluir, visualizar.
* Professor escolhe a opção editar
* Sistema exibe o cadastro de notas
* Professor realizada as alterações necessárias
* Sistema exibe a opção: "Salvar Alterações"
* Professor escolhe a opção "Salvar Alterações"
* Sistema emite mensagem que a alteração foi realizada

### Estrutura de Dados
* Aluno
* Nota
* Regra de media

### Regras de Negócio
**RN1** Validar nota
O sistema deve validar se nota digitada é valida

**RN2** Validar media
O sistema deve realizar média do aluno de acordo com o cadastrado pelo professor