# **Sistema Acadêmico**

### Nome
Lançar Notas de Trabalhos

### Descrição
Efetua o lançamento de notas dos alunos.

### Atores
* Professores

### Pré Condições

 [Cadastrar Aluno](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroAluno)

 [Cadastrar Turma](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroTurma)

 [Enturmar Aluno](https://github.com/Georgia-Spirandeli/ERPS/wiki/Enturmar-Aluno)

 [Cadastrar Disciplina](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroDisciplina)

 [Cadastro de Professor](https://github.com/Georgia-Spirandeli/ERPS/wiki/CadastroProfessor)




### Fluxo Principal

Professor acessa a tela de Lançamento de notas
Sistema mostra a seleção de turmas (apenas do ano letivo atual)
Professor seleciona turma desejada
Sistema vai exibir alunos daquela turma 
Professor seleciona consulta de alunos
Sistema exibe tela de consulta de alunos daquele curso
Professor seleciona aluno(s) para lançamento de notas e clica no botão editar (para editar notas)
Validar RN1 (Validar se aluno ativo)
Sistema fecha a tela de lançamento de notas
Sistema vai atualizar a tela de lançamento
Sistema atualiza as notas por aluno

### Fluxo Alternativo

Professor seleciona um aluno não enturmado
O sistema exibe mensagem "Aluno não encontrado"
O sistema NÃO efetua lançamento de nota


### Estrutura de Dados
Lançamento

* TURMA
* ALUNO
* DATA
* PROFESSOR

### Regras de Negócio

Sistema deve consultar se o aluno está ativo
Se o aluno não estiver ativo, as notas não serão lançadas