# Sistema de Gestão para ONG "Patas com Futuro"
Trabalho acadêmico de SQL utilizando DDL, DML e consultas relacionais.  
O objetivo é implementar um banco de dados funcional baseado no minimundo desenvolvido na etapa anterior.

---

## 📌 1. Estrutura do Projeto
Este repositório contém:

- Script de criação das tabelas (DDL)
- Script de inserção dos dados (DML - INSERT)
- Script de consultas (SELECT)
- Script de atualização e exclusão de dados (UPDATE / DELETE)
- Modelo conceitual fornecido na etapa anterior

---

## 📌 2. Como executar
1. Abra o SQLiteStudio, DB Browser ou similar.  
2. Crie um banco de dados novo chamado `entrega4_final.db`.  
3. Rode o arquivo `create_tables.sql`.  
4. Em seguida, rode `insert_data.sql`.  
5. Teste os comandos nos arquivos `selects.sql` e `updates_deletes.sql`.

---

## 📌 3. Resumo do Minimundo
A ONG “Patas com Futuro” realiza resgate e adoção de animais.  
O sistema gerencia:

- Animais (status, espécie etc.)  
- Adotantes  
- Funcionários  
- Voluntários  
- Projetos (feiras e eventos de adoção)  
- Participação de voluntários  
- Registros de adoção

---

## 📌 4. Scripts incluídos

### ✔️ `create_tables.sql`  
Criação das tabelas com chaves primárias e estrangeiras.

### ✔️ `insert_data.sql`  
Inclusão de dados reais para testes.

### ✔️ `selects.sql`  
Consultas com:
- SELECT simples  
- WHERE  
- ORDER BY  
- JOIN  
- LIMIT  
- GROUP BY  

### ✔️ `updates_deletes.sql`  
Contém:
- 3 comandos UPDATE  
- 3 comandos DELETE (sem violar Foreign Keys)

---

## 📌 5. Autor
Gustavo Henrique – Trabalho acadêmico de Banco de Dados  
