# Modelagem-de-Banco-de-Dados-trabalho-4-
Modelagem de Banco de Dados trabalho 4 
/BarberTime-SQL
│
├── README.md
├── 01_create_tables.sql
├── 02_insert_data.sql
├── 03_select_queries.sql
├── 04_update.sql
└── 05_delete.sql
CREATE TABLE Cliente (
    id_cliente INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(20) NOT NULL
);

CREATE TABLE Barbeiro (
    id_barbeiro INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    especialidade VARCHAR(50)
);

CREATE TABLE Servico (
    id_servico INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    valor DECIMAL(10,2) NOT NULL
);

CREATE TABLE Agendamento (
    id_agendamento INT PRIMARY KEY AUTO_INCREMENT,
    data_hora DATETIME NOT NULL,
    id_cliente INT NOT NULL,
    id_barbeiro INT NOT NULL,
    id_servico INT NOT NULL,
    
    FOREIGN KEY (id_cliente) REFERENCES Cliente(id_cliente),
    FOREIGN KEY (id_barbeiro) REFERENCES Barbeiro(id_barbeiro),
    FOREIGN KEY (id_servico) REFERENCES Servico(id_servico)
);
INSERT INTO Cliente (nome, telefone) VALUES
('João da Silva', '11988887777'),
('Carlos Mendes', '11999994444'),
('Pedro Rocha', '11977776666');

INSERT INTO Barbeiro (nome, especialidade) VALUES
('Rafael Souza', 'Corte Degradê'),
('Lucas Alves', 'Barba'),
('Caio Lima', 'Corte Social');

INSERT INTO Servico (nome, valor) VALUES
('Corte Degradê', 45.00),
('Corte Social', 35.00),
('Barba Completa', 30.00);

INSERT INTO Agendamento (data_hora, id_cliente, id_barbeiro, id_servico) VALUES
('2025-01-10 14:00:00', 1, 1, 1),
('2025-01-10 15:00:00', 2, 2, 3),
('2025-01-11 10:00:00', 3, 3, 2);
-- 1. Lista todos os clientes ordenados por nome
SELECT * FROM Cliente
ORDER BY nome ASC;

-- 2. Agenda detalhada com JOIN
SELECT 
    A.id_agendamento,
    A.data_hora,
    C.nome AS cliente,
    B.nome AS barbeiro,
    S.nome AS servico,
    S.valor
FROM Agendamento A
JOIN Cliente C ON A.id_cliente = C.id_cliente
JOIN Barbeiro B ON A.id_barbeiro = B.id_barbeiro
JOIN Servico S ON A.id_servico = S.id_servico
ORDER BY A.data_hora;

-- 3. Serviços acima de R$ 30
SELECT nome, valor
FROM Servico
WHERE valor > 30
ORDER BY valor DESC;

-- 4. Últimos 2 agendamentos
SELECT * FROM Agendamento
ORDER BY id_agendamento DESC
LIMIT 2;
-- Atualiza o telefone de um cliente
UPDATE Cliente
SET telefone = '11955554444'
WHERE id_cliente = 1;

-- Altera o valor de um serviço
UPDATE Servico
SET valor = 40.00
WHERE id_servico = 3;

-- Atualiza um barbeiro
UPDATE Barbeiro
SET especialidade = 'Barba e Acabamento'
WHERE id_barbeiro = 2;
-- Remove um agendamento específico
DELETE FROM Agendamento
WHERE id_agendamento = 3;

-- Remove clientes que não têm agendamentos
DELETE FROM Cliente
WHERE id_cliente NOT IN (SELECT id_cliente FROM Agendamento);

-- Remove um serviço (somente se não houver agendamentos associados)
DELETE FROM Servico
WHERE id_servico = 2;
# BarberTime – Scripts SQL (Experiência Prática 4)

Este repositório contém os scripts SQL utilizados na criação, povoamento e manipulação do banco de dados do sistema BarberTime, desenvolvido ao longo das Experiências Práticas da disciplina de Modelagem de Banco de Dados.

---

## Conteúdo do Repositório

- **01_create_tables.sql**  
  Criação das tabelas Cliente, Barbeiro, Serviço e Agendamento com chaves primárias e estrangeiras.

- **02_insert_data.sql**  
  Inserção de dados iniciais para testes.

- **03_select_queries.sql**  
  Consultas SELECT com uso de JOIN, WHERE, ORDER BY e LIMIT.

- **04_update.sql**  
  Três comandos UPDATE aplicados em diferentes tabelas.

- **05_delete.sql**  
  Três comandos DELETE com condições.

---

##  Requisitos

- MySQL Workbench **ou** PostgreSQL + PGAdmin  
- Executar os scripts na ordem numérica

---

##  Como Executar

1. Crie o banco de dados:
   ```sql
   CREATE DATABASE barbertime;
   USE barbertime;
