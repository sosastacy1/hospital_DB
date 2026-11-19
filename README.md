# 🏥 Sistema de Gerenciamento Hospitalar

Projeto acadêmico de Banco de Dados Relacional desenvolvido utilizando **MySQL**, com o objetivo de organizar e gerenciar informações de um hospital.

O banco de dados permite armazenar e relacionar informações de pacientes, médicos, quartos, internações, consultas e prescrições médicas, utilizando chaves primárias e estrangeiras para manter a integridade dos dados.

## 📌 Sumário

- [Contextualização](#contextualização)
- [Proposta](#proposta)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Modelagem do banco de dados](#modelagem-do-banco-de-dados)
- [Relacionamentos e cardinalidade](#relacionamentos-e-cardinalidade)
- [Criação do banco de dados](#criação-do-banco-de-dados)
- [Consultas SQL](#consultas-sql)
- [Autora](#autora)

---

## 📖 Contextualização

A administração de um hospital envolve diversas informações que precisam ser armazenadas, organizadas e consultadas frequentemente.

O gerenciamento de pacientes, médicos, consultas, internações, quartos e prescrições é essencial para o funcionamento da instituição.

Quando esses dados são armazenados separadamente, podem ocorrer problemas como:

- Dificuldade para localizar informações dos pacientes.
- Falta de organização dos registros médicos.
- Dificuldade no acompanhamento das internações.
- Falta de controle sobre os quartos hospitalares.
- Dificuldade para consultar prescrições médicas.
- Duplicidade e inconsistência de informações.

## 🎯 Proposta

Desenvolver um banco de dados relacional utilizando **MySQL**, com a finalidade de centralizar e organizar as informações hospitalares.

A proposta consiste em estruturar tabelas relacionadas entre si, permitindo cadastrar pacientes e médicos, registrar consultas e prescrições, controlar internações e acompanhar a utilização dos quartos.

Com isso, será possível realizar consultas SQL para obter informações administrativas e financeiras, facilitando o acesso aos dados e contribuindo para uma gestão mais organizada.

## ⚙️ Tecnologias utilizadas

- **MySQL 8.0:** Sistema de gerenciamento de banco de dados.
- **MySQL Workbench:** Ferramenta utilizada para criação, modelagem e administração do banco de dados.

---

## 🗄️ Modelagem do banco de dados

O banco de dados possui o nome `hospital_db` e é composto por seis tabelas:

1. `pacientes`
2. `medicos`
3. `quartos`
4. `internacoes`
5. `consultas`
6. `prescricoes`

### Diagrama Entidade-Relacionamento (DER)

A modelagem apresenta as tabelas, seus atributos, chaves primárias, chaves estrangeiras e relacionamentos.

**Diagrama lógico do banco de dados:**

<img width="1093" height="734" alt="Captura de tela 2026-11-19 103453" src="https://github.com/user-attachments/assets/8e56c33e-c6c8-41cb-b8a1-6ca41832f5ce" />


---

## 🔗 Relacionamentos e cardinalidade

O banco utiliza relacionamentos do tipo **1:N (um para muitos)** para conectar suas tabelas.

| Relacionamento | Cardinalidade | Descrição |
|---|---|---|
| Pacientes → Consultas | 1:N | Um paciente pode realizar várias consultas, mas cada consulta pertence a um único paciente. |
| Médicos → Consultas | 1:N | Um médico pode realizar várias consultas, mas cada consulta possui um único médico responsável. |
| Pacientes → Internações | 1:N | Um paciente pode possuir várias internações, mas cada internação pertence a um único paciente. |
| Quartos → Internações | 1:N | Um quarto pode estar associado a várias internações ao longo do tempo, mas cada internação utiliza um único quarto. |
| Consultas → Prescrições | 1:N | Uma consulta pode possuir várias prescrições, mas cada prescrição pertence a uma única consulta. |

### Chaves primárias e estrangeiras

- **PK (Primary Key):** Identifica exclusivamente cada registro de uma tabela.
- **FK (Foreign Key):** Conecta uma tabela a outra, garantindo a integridade dos relacionamentos.

---

## 💻 Criação do banco de dados

Para iniciar o projeto, abra o MySQL Workbench e execute o seguinte comando para criar o banco de dados:

```sql
CREATE DATABASE IF NOT EXISTS hospital_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_0900_ai_ci;

USE hospital_db;
```

### Executando os arquivos SQL

Após criar o banco de dados, execute os scripts responsáveis pela criação das tabelas e inserção dos registros.

No MySQL Workbench:

1. Abra sua conexão com o MySQL.
2. Acesse **File → Open SQL Script**.
3. Selecione o arquivo SQL desejado.
4. Execute o script pelo botão de raio.
5. Repita o procedimento para os demais arquivos, respeitando a ordem de criação das tabelas e suas dependências.

Para verificar se as tabelas foram criadas corretamente, execute:

```sql
USE hospital_db;

SHOW TABLES;
```

---

## 📊 Consultas SQL

Foram desenvolvidas dez consultas SQL para atender às necessidades administrativas, clínicas e financeiras do hospital.

As consultas utilizam recursos como `INNER JOIN`, `WHERE`, `LIKE`, `GROUP BY`, `ORDER BY`, `BETWEEN`, `SUM`, `AVG` e `COUNT`.

### 1. Faturamento Total de Consultas por Convênio

**Contextualização:** O setor financeiro necessita identificar o valor total arrecadado em consultas para os convênios que possuem "Saúde" no nome, permitindo acompanhar o faturamento por parceiro.

```sql
<img width="335" height="170" alt="image" src="https://github.com/user-attachments/assets/0a4b33ce-f8ef-431a-b001-ea5ba300113c" />

```

### 2. Média do Valor de Consulta por Especialidade Médica

**Contextualização:** A coordenação clínica deseja verificar a média dos valores das consultas realizadas nas especialidades relacionadas à Cardiologia.

```sql
SELECT medicos.especialidade,
       ROUND(AVG(consultas.valor_consulta), 2) AS media_valor_consulta
FROM consultas
INNER JOIN medicos
ON consultas.id_medico = medicos.id_medico
WHERE medicos.especialidade LIKE '%Cardiologia%'
GROUP BY medicos.especialidade;
```

### 3. Valor Médio das Diárias por Tipo de Quarto

**Contextualização:** A gerência de infraestrutura precisa analisar o valor médio das diárias de internação em quartos classificados como Apartamento ou UTI.

```sql
SELECT quartos.tipo_quarto,
       ROUND(AVG(internacoes.valor_diaria), 2) AS media_diaria
FROM quartos
INNER JOIN internacoes
ON quartos.id_quarto = internacoes.id_quarto
WHERE quartos.tipo_quarto IN ('Apartamento', 'UTI')
GROUP BY quartos.tipo_quarto;
```

### 4. Total de Consultas Realizadas por Médico

**Contextualização:** A diretoria de atendimento deseja identificar o valor total das consultas realizadas por cada médico, considerando somente os atendimentos com status Realizada ou Finalizada.

```sql
SELECT medicos.nome_medico,
       SUM(consultas.valor_consulta) AS total_consultas
FROM medicos
INNER JOIN consultas
ON medicos.id_medico = consultas.id_medico
WHERE consultas.status_consulta IN ('Realizada', 'Finalizada')
GROUP BY medicos.nome_medico
ORDER BY total_consultas DESC;
```

### 5. Soma de Diárias por Paciente com Sobrenome Silva

**Contextualização:** O setor de cobrança precisa identificar o valor acumulado das diárias de internação dos pacientes que possuem o sobrenome Silva.

```sql
SELECT pacientes.nome_paciente,
       SUM(internacoes.valor_diaria) AS total_diarias
FROM pacientes
INNER JOIN internacoes
ON pacientes.id_paciente = internacoes.id_paciente
WHERE pacientes.nome_paciente LIKE '%Silva%'
GROUP BY pacientes.nome_paciente
ORDER BY total_diarias DESC;
```

### 6. Contagem de Prescrições por Status da Consulta

**Contextualização:** A farmácia hospitalar necessita identificar a quantidade de medicamentos prescritos, agrupada pelo status da consulta, considerando medicamentos que contenham Dipirona ou Paracetamol no nome.

```sql
SELECT consultas.status_consulta,
       COUNT(prescricoes.id_prescricao) AS total_prescricoes
FROM consultas
INNER JOIN prescricoes
ON consultas.id_consulta = prescricoes.id_consulta
WHERE prescricoes.medicamento LIKE '%Dipirona%'
   OR prescricoes.medicamento LIKE '%Paracetamol%'
GROUP BY consultas.status_consulta;
```

### 7. Média de Valor de Consultas por Convênio e Especialidade

**Contextualização:** A auditoria hospitalar deseja analisar o valor médio das consultas vinculadas aos convênios que possuem "Unimed" no nome, considerando também a especialidade médica responsável pelo atendimento.

```sql
SELECT pacientes.convenio,
       medicos.especialidade,
       ROUND(AVG(consultas.valor_consulta), 2) AS media_consulta
FROM consultas
INNER JOIN pacientes
ON consultas.id_paciente = pacientes.id_paciente
INNER JOIN medicos
ON consultas.id_medico = medicos.id_medico
WHERE pacientes.convenio LIKE '%Unimed%'
GROUP BY pacientes.convenio, medicos.especialidade
ORDER BY pacientes.convenio;
```

### 8. Média de Diária de Internação por Convênio em Quartos de UTI

**Contextualização:** A regulação hospitalar precisa calcular o valor médio das diárias de internação por convênio, considerando exclusivamente os pacientes internados em quartos classificados como UTI.

```sql
SELECT pacientes.convenio,
       ROUND(AVG(internacoes.valor_diaria), 2) AS media_diaria
FROM pacientes
INNER JOIN internacoes
ON pacientes.id_paciente = internacoes.id_paciente
INNER JOIN quartos
ON internacoes.id_quarto = quartos.id_quarto
WHERE quartos.tipo_quarto = 'UTI'
GROUP BY pacientes.convenio
ORDER BY media_diaria DESC;
```

### 9. Medicamentos Prescritos por Médico em Consultas Realizadas

**Contextualização:** A comissão de farmácia e terapêutica deseja identificar a quantidade de itens prescritos por médico, considerando somente consultas com status Realizada.

```sql
SELECT medicos.nome_medico,
       COUNT(prescricoes.id_prescricao) AS total_prescricoes
FROM medicos
INNER JOIN consultas
ON medicos.id_medico = consultas.id_medico
INNER JOIN prescricoes
ON consultas.id_consulta = prescricoes.id_consulta
WHERE consultas.status_consulta = 'Realizada'
GROUP BY medicos.nome_medico
ORDER BY total_prescricoes DESC;
```

### 10. Valor Total e Média de Consultas por Paciente

**Contextualização:** O setor de atendimento deseja obter um levantamento financeiro contendo a soma e a média dos valores das consultas dos pacientes cujos nomes começam com a letra M.

```sql
SELECT pacientes.nome_paciente,
       SUM(consultas.valor_consulta) AS valor_total,
       ROUND(AVG(consultas.valor_consulta), 2) AS valor_medio
FROM pacientes
INNER JOIN consultas
ON pacientes.id_paciente = consultas.id_paciente
WHERE pacientes.nome_paciente LIKE 'M%'
GROUP BY pacientes.nome_paciente
ORDER BY valor_total DESC;
```

---

## Autora

**Stacy Sosa Moreira**

Projeto desenvolvido como atividade acadêmica de Banco de Dados Relacional, utilizando MySQL para criação, modelagem e consultas de um sistema hospitalar.

---

*Projeto desenvolvido para fins educacionais, utilizando dados fictícios para demonstração e aprendizado.*
