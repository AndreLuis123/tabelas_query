# StackX - Módulo Back-End II

## Tarefa Tabelas em Query

## Objetivo

- Criar uma query com 3 alunos.
- Criar uma matéria e um professor.
- Criar uma prova para cada aluno nessa matéria e dizer que nota eles tiraram.

## Rotina para criar

- Inseriu 3 alunos
INSERT INTO aluno (id, nome, data_nascimento) VALUES
(1, 'Ana Silva', '2000-10-12'),
(2, 'Bruno Souza', '1980-05-20'),
(3, 'Carla Mendes', '1968-03-13');

- Inseriu professor
INSERT INTO professor (id, nome, data_nascimento) VALUES
(1, 'Marcos Lima', 20101970);

- Inseriu matéria relacionada ao professor
INSERT INTO materia (id, nome, id_professor) VALUES
(1, 'Matemática', 1);

- Inseriu provas (uma para cada aluno na matéria de Matemática e sua nota)
INSERT INTO provas (id_aluno, id_materia, nota, data_da_prova) VALUES
(1, 1, 8.5, '2025-09-20'),
(2, 1, 7.0, '2025-09-20'),
(3, 1, 9.2, '2025-09-20');

## Recursos utilizados

- `Git:` Sistema de controle de versões
- `Github:` Plataforma para hospedagem de código-fonte
- `Visual Studio Code:` Editor de código-fonte

## Documentações

- [Git](https://git-scm.com/doc)
- [GitHub](https://docs.github.com/pt)
- [Visual Studio Code](https://code.visualstudio.com/docs)

## Licença

- Esse projeto está sob a licença MIT.
# tabelas_query
