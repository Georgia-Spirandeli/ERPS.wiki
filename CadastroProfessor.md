# **Sistema Acadêmico**

### Nome
Cadastro de Professores

### Descrição
Efetuar o cadastro de professores no sistema

### Atores
1. Funcionário Secretaria
2. Professor

### Pré Condições
1. Disciplina Cadastrada
2. Documentos:

* Carteira de Identidade (Rg, cpf)
* Carteira de Vacinação
* Comprovante de Residência
* Histórico escolar do Ensino Médio
* Diploma de conclusão da graduação
* Certificações referente a pós-graduação, mestrado, dourado e afins (se houver)

### Fluxo Principal
1. Usuário acessa o cadastro de professores
1. Sistema mostra tela de cadastro(Nome, CPF, Disciplina)
1. Usuário preenche campos e clica em salvar
1. Sistema valida informações de acordo com regras:
1. Sistema exibe retorno

### Fluxo Alternativo

1. Editar cadastro

* Secretária solicita ao administrador a opção para editar o cadastro
* Administrador entra no sistema com o seu login e senha
* Sistema mostra o cadastro do professor e as opções visíveis apenas para o Administrador: Alterar, incluir, excluir, visualizar.
* Administrador escolhe a opção editar
* Sistema exibe o cadastro do professor
* Administrador realizada as alterações necessárias
* Sistema exibe a opção: "Salvar Alterações"
* Administrador escolhe a opção "Salvar Alterações"
* Sistema emite mensagem que a alteração foi realizada

### Estrutura de Dados

Informações 

* Nome
* Sexo: Feminino ou Masculino
* CPF
* RG
* Data de Nascimento
* Endereço
* Telefone/Celular
* E-mail
* Formação
* Turno
* Ano/Semestre
* Certificado de Conclusão de Ensino Médio
* Histórico Escolar
* Disciplinas que dará aula
* Cursos que dará aula
* Turnos que dará aula

### Regras de Negócio

**RN1** Validar cadastro de professor
O sistema deve validar cadastros iguais, não podendo se repetir o CPF