# **Sistema Acadêmico**

### Nome
Consultar Notas

### Descrição
Consultar notas dos alunos no sistema.

### Atores

* Alunos

### Pré Condições

 [Cadastrar Aluno](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroAluno)

 [Cadastrar Turma](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroTurma)

 [Enturmar Aluno](https://github.com/Georgia-Spirandeli/ERPS/wiki/Enturmar-Aluno)

 [Cadastrar Disciplina](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroDisciplina)



### Fluxo Principal

Aluno acessa a tela de notas
Sistema mostra tela do aluno
Aluno seleciona turma desejada
Sistema vai exibir disciplinas  
Aluno seleciona a disciplina desejada
Sistema exibe tela de notas (boletim)
Validar RN1 (Validar aluno enturmado)
Sistema fecha a tela de notas


### Fluxo Alternativo

Aluno seleciona disciplina cujo não possui nota.
Deve esperar o lançamento de notas


### Estrutura de Dados

Consultar 

* TURMA
* ALUNO
* DATA
* DISCIPLINA

### Regras de Negócio

**RN1** Sistema deve consultar se o aluno está ativo
Sistema deve validar se professor fez lançamento de nota