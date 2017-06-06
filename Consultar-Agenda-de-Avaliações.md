# **Sistema Acadêmico**

### Nome
Consultar Agenda de Avaliações

### Descrição
Consultar agenda de avaliações

### Atores

* Alunos
* Professor

### Pré Condições

 [Cadastrar Aluno](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroAluno)

 [Cadastrar Turma](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroTurma)

 [Enturmar Aluno](https://github.com/Georgia-Spirandeli/ERPS/wiki/Enturmar-Aluno)

 [Cadastrar Disciplina](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroDisciplina)
  
 [Cadastrar Professor] (https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroProfessor)

 [Cadastrar Professor](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroProfessor)

### Fluxo Principal

Aluno acessa a tela de avaliações
Sistema mostra tela de disciplinas 
Aluno seleciona disciplina desejada
Sistema exibe disciplinas e boletim
Aluno acessa o desejado (Podendo ver nota por disciplina ou o boletim geral)
Validar RN1 (Validar aluno enturmado)
Validar RN2 (Validar Disciplina existente)
Validar RN3 (Validar Nota existente)
Sistema fecha a tela de notas


### Fluxo Alternativo

Aluno seleciona disciplina cujo não possui avaliações marcadas.


### Estrutura de Dados

Consultar 

* TURMA
* ALUNO
* DATA
* DISCIPLINA
* AVALIAÇÕES

### Regras de Negócio

**RN1** Sistema deve consultar se o aluno está ativo
Sistema deve validar se professor fez agendamento de avaliação
**RN2** Sistema deve validar se a disciplina é existente e ativa
**RN3** Sistema deve validar se a nota é existente 