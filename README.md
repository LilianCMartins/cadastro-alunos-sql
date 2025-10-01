# 🎓 Projeto: Cadastro de Alunos com MariaDB


## 🧪 Descrição

Projeto prático de banco de dados relacional utilizando **MariaDB** via **XAMPP**, com foco em comandos SQL fundamentais para gerenciar uma tabela de alunos.

---

## 🛠️ Tecnologias utilizadas

- XAMPP
- MariaDB
- phpMyAdmin
- SQL

---

## 📦 Como importar o banco via phpMyAdmin

1. Acesse: [http://localhost/phpmyadmin](http://localhost/phpmyadmin)
2. Clique em **"Novo"** e crie um banco chamado `escola`
3. Selecione o banco `escola` e vá para a aba **SQL**
4. Cole e execute os comandos abaixo para criar a tabela e inserir os dados:

```sql
-- Criação da tabela
CREATE TABLE alunos (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100),
    email VARCHAR(100),
    data_nascimento DATE,
    curso VARCHAR(50),
    ativo BOOLEAN
);

-- Inserção de dados
INSERT INTO alunos (nome, email, data_nascimento, curso, ativo) VALUES
('João Silva', 'joao@email.com', '2001-04-25', 'Engenharia', 1),
('Ana Costa', 'ana@email.com', '2002-06-15', 'Sistemas de Informação', 1),
('Carlos Pereira', 'carlos@email.com', '2000-03-10', 'Medicina', 0),
('Lúcia Rocha', 'lucia@email.com', '1999-09-28', 'Direito', 1),
('Marina Dias', 'marina@email.com', '2001-11-11', 'Arquitetura', 0);

🔍 Consultas
-- Listar todos os alunos
SELECT * FROM alunos;

-- Listar apenas alunos ativos
SELECT * FROM alunos WHERE ativo = TRUE;

-- Buscar alunos por curso
SELECT * FROM alunos WHERE curso = 'Engenharia';

-- Ordenar alunos por nome
SELECT * FROM alunos ORDER BY nome;

✏️ Atualização de dados

-- Alterar o curso de um aluno (exemplo: id = 2)
UPDATE alunos SET curso = 'Enfermagem' WHERE id = 2;

❌ Exclusão de dados

-- Remover um aluno pelo ID (exemplo: id = 5)
DELETE FROM alunos WHERE id = 5;


👩‍💻Autor

Lilian Martins
