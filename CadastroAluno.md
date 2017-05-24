# **Sistema Acadêmico**

### Nome
Cadastro de Alunos

### Descrição
Efetuar o cadastro de alunos no sistema

### Atores
* Funcionário Secretaria

### Pré Condições

Documentação:

* Carteira de Identidade (Rg, cpf), se o aluno for menor de idade (rg, cpf) do responsável
* Carteira de Vacinação
* Comprovante de Residência
* Histórico escolar


### Fluxo Principal

* Usuário acessa o cadastro de alunos
* Sistema exibe tela para cadastro(Nome, CPF, Turno, Curso, Turma)
* Usuário preenche campos e clica em salvar
* Sistema valida informações de acordo com regras: RN1
* Sistema exibe retorno

### Fluxo Alternativo

1.  Editar cadastro

* Secretária solicita ao administrador a opção para editar o cadastro
* Administrador entra no sistema com o seu login e senha
* Sistema mostra o cadastro do aluno e as opções visíveis apenas para o Administrador: Alterar, incluir, excluir, visualizar.
* Administrador escolhe a opção editar
* Sistema exibe o cadastro do aluno
* Administrador realizada as alterações necessárias
* Sistema exibe a opção: "Salvar Alterações"
* Administrador escolhe a opção "Salvar Alterações"
* Sistema emite mensagem que a alteração foi realizada

### Estrutura de Dados

1. Informações Pessoais. 

* Nome
* CPF
* RG
* Data de Nascimento
* Endereço
* Telefone/Celular
* E-mail (caso possua)

2. Informações Acadêmicas

* Nome do Curso
* Turno
* Ano/Semestre
* Bolsas (PROUNI, FIES)
* Histórico Escolar

### Regras de Negócio
**RN1** Validar aluno
O sistema deve possuir validação por CPF de aluno

**RN2**Validar histórico escolar
O sistema não deve permitir o cadastro se não houver o histórico escolar

