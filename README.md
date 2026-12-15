# 🏥 Sistema de Gerenciamento Hospitalar

**Projeto acadêmico de Banco de Dados Relacional desenvolvido com MySQL.**

O Sistema de Gerenciamento Hospitalar foi desenvolvido com o propósito de estruturar e centralizar informações essenciais para a administração de uma instituição de saúde.

A solução contempla o gerenciamento de pacientes, médicos, consultas, internações, quartos e prescrições médicas, utilizando uma estrutura relacional baseada em chaves primárias, chaves estrangeiras e restrições de integridade.

O projeto também apresenta consultas SQL voltadas à extração de informações administrativas, clínicas e financeiras, demonstrando a aplicação prática dos conceitos de modelagem e manipulação de bancos de dados.

---

## 📌 Sumário

- [Contextualização](#-contextualização)
- [Proposta e objetivos](#-proposta-e-objetivos)
- [Tecnologias utilizadas](#-tecnologias-utilizadas)
- [Modelagem do banco de dados](#-modelagem-do-banco-de-dados)
- [Estrutura das tabelas](#-estrutura-das-tabelas)
- [Relacionamentos e cardinalidade](#-relacionamentos-e-cardinalidade)
- [Criação e execução do banco](#-criação-e-execução-do-banco)
- [Consultas SQL](#-consultas-sql)
- [Conceitos e recursos aplicados](#-conceitos-e-recursos-aplicados)
- [Autora](#-autora)

---

## 📖 Contextualização

A administração hospitalar exige o gerenciamento contínuo de informações relacionadas aos pacientes, profissionais de saúde, atendimentos, internações e recursos disponíveis.

A ausência de uma estrutura centralizada para armazenar esses dados pode ocasionar dificuldades na localização de registros, inconsistências cadastrais, duplicidade de informações e limitações na elaboração de relatórios administrativos.

Nesse cenário, a utilização de um banco de dados relacional torna-se fundamental para organizar as informações e estabelecer conexões entre os diferentes setores da instituição.

O projeto surgiu da necessidade de representar esse cenário por meio de uma estrutura de dados organizada, capaz de facilitar o armazenamento, a consulta e o gerenciamento das informações hospitalares.

### Principais problemas identificados

- Dificuldade de acesso aos registros dos pacientes.
- Falta de integração entre consultas e profissionais responsáveis.
- Controle limitado das internações e ocupação dos quartos.
- Dificuldade no acompanhamento das prescrições médicas.
- Inconsistência e duplicidade de informações.
- Limitações na obtenção de indicadores financeiros e administrativos.

---

## 🎯 Proposta e objetivos

Desenvolver um banco de dados relacional utilizando MySQL, com a finalidade de centralizar e organizar as informações de um ambiente hospitalar.

A estrutura foi planejada para conectar diferentes entidades por meio de relacionamentos, permitindo registrar e consultar informações de maneira estruturada.

### Objetivos específicos

- Organizar os registros cadastrais de pacientes e médicos.
- Registrar consultas e seus respectivos responsáveis.
- Gerenciar informações sobre quartos e internações.
- Armazenar prescrições vinculadas aos atendimentos.
- Estabelecer relacionamentos entre as entidades.
- Aplicar consultas SQL para análise de informações administrativas e financeiras.

**Resultado esperado:** uma estrutura relacional capaz de representar os principais processos de gerenciamento hospitalar, facilitando a recuperação e a análise dos dados armazenados.

---

## ⚙️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| MySQL 8.0 | Sistema de gerenciamento do banco de dados. |
| MySQL Workbench | Criação, modelagem, administração e execução de scripts SQL. |
| SQL | Linguagem utilizada para definição, manipulação e consulta dos dados. |

---

## 🗄️ Modelagem do banco de dados

O banco de dados possui o nome `hospital_db` e está estruturado em seis tabelas relacionadas entre si.

### Entidades do sistema

| Tabela | Responsabilidade |
|---|---|
| `pacientes` | Armazenar os dados cadastrais dos pacientes. |
| `medicos` | Registrar os profissionais e suas especialidades. |
| `quartos` | Controlar as informações dos quartos hospitalares. |
| `internacoes` | Registrar as internações e os valores das diárias. |
| `consultas` | Armazenar os atendimentos realizados pelos médicos. |
| `prescricoes` | Registrar os medicamentos e as orientações prescritas. |

### Diagrama Entidade-Relacionamento (DER)

O DER representa as entidades envolvidas no sistema e permite visualizar como as informações se relacionam dentro do contexto hospitalar.

**Diagrama conceitual:**

<!-- Inserir aqui a imagem do DER, caso disponível. -->

### Modelo lógico do banco de dados

O modelo lógico apresenta a estrutura das tabelas, seus respectivos atributos, tipos de dados, chaves primárias (PK) e chaves estrangeiras (FK).

**Diagrama lógico:**

![Diagrama lógico do banco de dados](INSERIR_LINK_DA_IMAGEM)

---

## 📋 Estrutura das tabelas

A organização do banco foi dividida em seis entidades principais:

1. **Pacientes:** informações cadastrais e convênios médicos.
2. **Médicos:** identificação dos profissionais e suas especialidades.
3. **Quartos:** identificação, localização, categoria e situação dos quartos.
4. **Internações:** vínculo entre pacientes e quartos, incluindo datas e valores das diárias.
5. **Consultas:** registros dos atendimentos, datas, valores e profissionais responsáveis.
6. **Prescrições:** medicamentos, dosagens e quantidades vinculadas às consultas.

A divisão das informações em tabelas permite reduzir a repetição de dados e estabelecer referências entre os registros.

---

## 🔗 Relacionamentos e cardinalidade

O banco utiliza relacionamentos do tipo **1:N (um para muitos)**, permitindo conectar as entidades e manter a consistência das informações.

| Relacionamento | Cardinalidade | Descrição |
|---|---|---|
| Pacientes → Consultas | 1:N | Um paciente pode realizar várias consultas, mas cada consulta pertence a um único paciente. |
| Médicos → Consultas | 1:N | Um médico pode realizar várias consultas, mas cada consulta possui um único médico responsável. |
| Pacientes → Internações | 1:N | Um paciente pode possuir várias internações, mas cada internação pertence a um único paciente. |
| Quartos → Internações | 1:N | Um quarto pode estar associado a várias internações ao longo do tempo, mas cada internação utiliza um único quarto. |
| Consultas → Prescrições | 1:N | Uma consulta pode possuir várias prescrições, mas cada prescrição pertence a uma única consulta. |

### Integridade referencial

A integridade dos relacionamentos é estabelecida por meio das chaves primárias e estrangeiras.

- **PK (Primary Key):** identifica exclusivamente cada registro de uma tabela.
- **FK (Foreign Key):** estabelece a ligação entre tabelas, referenciando uma chave primária.
- **UNIQUE:** impede a duplicidade de valores em campos que exigem identificação exclusiva.

Esses recursos contribuem para a consistência e a confiabilidade das informações armazenadas.

---

## 💻 Criação e execução do banco

### Pré-requisitos

Antes de executar o projeto, é necessário possuir:

- MySQL 8.0 ou superior.
- MySQL Workbench ou ferramenta compatível com MySQL.
- Arquivos SQL disponibilizados no repositório.

### 1. Criar o banco de dados

Abra o MySQL Workbench, estabeleça uma conexão com o servidor MySQL e execute:

```sql
CREATE DATABASE IF NOT EXISTS hospital_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_0900_ai_ci;

USE hospital_db;
```

O comando cria o banco de dados `hospital_db`, caso ele ainda não exista, e define a codificação de caracteres `utf8mb4`.

### 2. Executar os arquivos SQL

Após criar o banco, execute os scripts responsáveis pela criação das tabelas e inserção dos registros.

No MySQL Workbench:

1. Abra sua conexão com o MySQL.
2. Acesse **File → Open SQL Script**.
3. Selecione o arquivo SQL desejado.
4. Execute o script utilizando o botão de raio.
5. Repita o procedimento para os demais arquivos, respeitando a ordem de criação das tabelas e suas dependências.

**Atenção:** execute primeiro as tabelas que não dependem de outras entidades. Em seguida, execute aquelas que possuem chaves estrangeiras, respeitando as dependências entre as tabelas.

### 3. Verificar a criação do banco

Após executar os scripts, utilize:

```sql
USE hospital_db;

SHOW TABLES;
```

O resultado deverá apresentar as seis tabelas:

- pacientes
- medicos
- quartos
- internacoes
- consultas
- prescricoes

### 4. Consultar os registros

Para verificar os dados inseridos em cada tabela:

```sql
SELECT * FROM pacientes;
SELECT * FROM medicos;
SELECT * FROM quartos;
SELECT * FROM internacoes;
SELECT * FROM consultas;
SELECT * FROM prescricoes;
```

---

## 📊 Consultas SQL

Foram desenvolvidas dez consultas SQL com o objetivo de demonstrar a aplicação prática da linguagem na obtenção de informações hospitalares.

As consultas foram elaboradas a partir de situações-problema que representam necessidades dos setores financeiro, administrativo, clínico e farmacêutico.

### 1. Faturamento Total de Consultas por Convênio

**Contextualização:** O setor financeiro necessita identificar o valor total arrecadado em consultas para os convênios que possuem "Saúde" no nome, permitindo acompanhar o faturamento por parceiro.

**Objetivo:** Agrupar os valores das consultas por convênio e calcular o faturamento total.

<img width="335" height="170" alt="Resultado da consulta de faturamento por convênio" src="https://github.com/user-attachments/assets/0a4b33ce-f8ef-431a-b001-ea5ba300113c" />

### 2. Média do Valor de Consulta por Especialidade Médica

**Contextualização:** A coordenação clínica deseja verificar a média dos valores das consultas nas especialidades relacionadas à Cardiologia.

**Objetivo:** Calcular a média dos valores das consultas, filtrando os médicos pela especialidade.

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

**Objetivo:** Comparar os valores médios das diárias conforme a categoria dos quartos.

```sql
SELECT quartos.tipo_quarto,
       ROUND(AVG(internacoes.valor_diaria), 2) AS media_diaria
FROM quartos
INNER JOIN internacoes
ON quartos.id_quarto = internacoes.id_quarto
WHERE quartos.tipo_quarto IN ('Apartamento', 'UTI')
GROUP BY quartos.tipo_quarto;
```

### 4. Faturamento de Consultas por Médico

**Contextualização:** A diretoria de atendimento deseja identificar o valor total das consultas de cada médico, considerando somente os atendimentos com status Realizada ou Finalizada.

**Objetivo:** Calcular o faturamento individual dos médicos e organizar os resultados em ordem decrescente.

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

**Objetivo:** Agrupar os valores das diárias por paciente e apresentar o total acumulado.

```sql
SELECT pacientes.nome_paciente,
       SUM(internacoes.valor_diaria) AS total_diarias
FROM pacientes
INNER JOIN internacoes
ON pacientes.id_paciente = internacoes.id_paciente
WHERE pacientes.nome_paciente LIKE '% Silva'
GROUP BY pacientes.nome_paciente
ORDER BY total_diarias DESC;
```

### 6. Contagem de Prescrições por Status da Consulta

**Contextualização:** A farmácia hospitalar necessita identificar a quantidade de prescrições de medicamentos, agrupada pelo status da consulta, considerando medicamentos que contenham Dipirona ou Paracetamol no nome.

**Objetivo:** Contabilizar as prescrições correspondentes aos medicamentos selecionados e agrupá-las pelo status dos atendimentos.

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

**Objetivo:** Relacionar pacientes, consultas e médicos para calcular as médias por convênio e especialidade.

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

**Objetivo:** Relacionar pacientes, internações e quartos para calcular a média das diárias por convênio.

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

**Objetivo:** Contabilizar as prescrições associadas a cada médico, considerando apenas os atendimentos realizados.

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

**Objetivo:** Calcular o valor total e a média dos atendimentos por paciente, organizando os resultados pelo maior valor acumulado.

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

## 🧠 Conceitos e recursos aplicados

Durante o desenvolvimento do projeto, foram utilizados conceitos fundamentais de bancos de dados relacionais e recursos da linguagem SQL.

| Recurso | Aplicação |
|---|---|
| CREATE DATABASE | Criação do banco de dados. |
| CREATE TABLE | Estruturação das tabelas. |
| PRIMARY KEY | Identificação exclusiva dos registros. |
| FOREIGN KEY | Estabelecimento dos relacionamentos. |
| INNER JOIN | Combinação de informações entre tabelas. |
| WHERE | Filtragem dos registros. |
| LIKE | Pesquisa por padrões de texto. |
| GROUP BY | Agrupamento dos resultados. |
| ORDER BY | Ordenação das informações. |
| BETWEEN | Filtragem por intervalos. |
| SUM() | Cálculo de valores acumulados. |
| AVG() | Cálculo de médias. |
| COUNT() | Contagem de registros. |
| ROUND() | Arredondamento de valores numéricos. |

### Aprendizados

O desenvolvimento possibilitou aplicar conhecimentos relacionados à modelagem de dados, estruturação de tabelas, definição de relacionamentos, integridade referencial e elaboração de consultas SQL.

Além disso, permitiu compreender como um banco de dados relacional pode contribuir para a organização de informações e a geração de relatórios em um contexto hospitalar.

---

## 👩‍💻 Autora

**Stacy Sosa Moreira**

Projeto desenvolvido como atividade acadêmica de Banco de Dados Relacional, utilizando MySQL para criação, modelagem, estruturação e consultas de um sistema de gerenciamento hospitalar.

---

<sub>Projeto desenvolvido para fins educacionais. Os dados utilizados são fictícios e destinados exclusivamente a testes, demonstrações e aprendizado.</sub>
