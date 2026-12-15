# 🏥 Sistema de Gerenciamento Hospitalar

Projeto acadêmico de Banco de Dados Relacional desenvolvido utilizando **MySQL 8.0** e **MySQL Workbench**, com foco na organização, no armazenamento e no gerenciamento de informações hospitalares.

O sistema foi planejado para representar os principais processos de uma instituição de saúde, reunindo informações sobre pacientes, médicos, quartos, internações, consultas e prescrições médicas.

Por meio de uma estrutura relacional, o projeto estabelece conexões entre as diferentes entidades, utilizando chaves primárias, chaves estrangeiras e restrições de integridade para garantir a consistência dos registros.

Além da modelagem, foram elaboradas consultas SQL para demonstrar como os dados podem ser utilizados na geração de informações administrativas, clínicas e financeiras.

---

## 📌 Sumário

- Contextualização
- Proposta e objetivos
- Tecnologias utilizadas
- Modelagem do banco de dados
- Estrutura das tabelas
- Relacionamentos e cardinalidade
- Configuração e execução
- Consultas SQL
- Recursos e conceitos aplicados
- Autora

---

## 📖 Contextualização

O funcionamento de uma instituição hospitalar depende da organização de diferentes informações, desde o cadastro de pacientes até o acompanhamento de consultas, internações e tratamentos.

Esses processos envolvem diversos setores que precisam acessar informações relacionadas entre si. Quando os registros não possuem uma estrutura organizada e integrada, podem surgir dificuldades no controle das atividades e na recuperação dos dados.

Entre os principais desafios identificados nesse cenário, destacam-se:

- Dificuldade na localização e atualização dos dados dos pacientes.
- Falta de integração entre os registros de consultas e médicos.
- Controle inadequado das internações e dos quartos disponíveis.
- Dificuldade no acompanhamento das prescrições médicas.
- Ocorrência de informações duplicadas ou inconsistentes.
- Limitações na elaboração de relatórios financeiros e administrativos.

Diante dessas necessidades, o projeto propõe uma estrutura de banco de dados capaz de representar os processos hospitalares de maneira organizada, estabelecendo relações entre as informações e facilitando seu gerenciamento.

## 🎯 Proposta e objetivos

A proposta consiste no desenvolvimento de um banco de dados relacional que centralize as principais informações de um ambiente hospitalar, permitindo o armazenamento estruturado e a consulta dos registros.

A modelagem foi construída considerando a relação entre pacientes, profissionais, atendimentos, acomodações e prescrições.

### Objetivos específicos

- Estruturar os dados cadastrais dos pacientes e médicos.
- Registrar os atendimentos e identificar os profissionais responsáveis.
- Organizar o controle de quartos e internações.
- Vincular prescrições médicas aos respectivos atendimentos.
- Estabelecer relacionamentos entre as tabelas.
- Aplicar comandos SQL para consultar, filtrar e agrupar informações.
- Desenvolver relatórios que auxiliem na análise de dados hospitalares.

**Resultado esperado:** desenvolver uma estrutura relacional funcional que represente os principais registros de uma instituição hospitalar e permita explorar informações por meio de consultas SQL.

---

## ⚙️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| MySQL 8.0 | Gerenciamento e armazenamento dos dados. |
| MySQL Workbench | Modelagem, administração e execução dos scripts SQL. |
| SQL | Criação das estruturas, manipulação e consulta dos registros. |

---

## 🗄️ Modelagem do banco de dados

O banco de dados foi denominado `hospital_db` e possui seis tabelas relacionadas, responsáveis por representar as principais áreas do sistema.

### Entidades e suas responsabilidades

| Tabela | Descrição |
|---|---|
| pacientes | Armazena informações pessoais e dados dos convênios. |
| medicos | Contém os dados dos profissionais e suas especialidades. |
| quartos | Registra a identificação, localização, categoria e situação dos quartos. |
| internacoes | Relaciona pacientes aos quartos utilizados durante as internações. |
| consultas | Armazena os atendimentos, valores, datas e médicos responsáveis. |
| prescricoes | Registra os medicamentos, as dosagens e as quantidades prescritas. |

### Diagrama Entidade-Relacionamento (DER)

O Diagrama Entidade-Relacionamento representa visualmente as entidades do sistema e as conexões existentes entre elas.

**Modelo lógico do banco de dados:**

<img width="1093" height="734" alt="Captura de tela 2026-11-19 103453" src="https://github.com/user-attachments/assets/4045a8d5-55c2-41b2-9837-b584d1a7686a" />

O modelo apresenta os atributos de cada tabela, seus tipos de dados e as respectivas chaves primárias (PK) e estrangeiras (FK).

---

## 📋 Estrutura das tabelas

A organização do banco foi dividida em seis tabelas, cada uma responsável por armazenar um conjunto específico de informações.

### 1. Pacientes

Responsável pelo armazenamento dos dados cadastrais dos pacientes.

| Campo | Tipo | Descrição |
|---|---|---|
| id_paciente | INT | Chave primária. |
| nome_paciente | VARCHAR(100) | Nome completo. |
| cpf | CHAR(14) | Documento de identificação único. |
| data_nascimento | DATE | Data de nascimento. |
| telefone_paciente | CHAR(15) | Telefone para contato. |
| convenio | CHAR(50) | Convênio médico. |

*Insira aqui a captura da tabela pacientes.*

### 2. Médicos

Armazena as informações dos profissionais responsáveis pelos atendimentos hospitalares.

| Campo | Tipo | Descrição |
|---|---|---|
| id_medico | INT | Chave primária. |
| nome_medico | CHAR(100) | Nome do profissional. |
| crm | CHAR(12) | Registro profissional único. |
| especialidade | CHAR(50) | Área de atuação médica. |

*Insira aqui a captura da tabela medicos.*

### 3. Quartos

Registra as informações referentes às acomodações hospitalares.

| Campo | Tipo | Descrição |
|---|---|---|
| id_quarto | INT | Chave primária. |
| numero_quarto | CHAR(3) | Identificação única do quarto. |
| andar | CHAR(3) | Andar em que está localizado. |
| tipo_quarto | CHAR(30) | Categoria da acomodação. |
| status_quarto | CHAR(20) | Situação atual do quarto. |

*Insira aqui a captura da tabela quartos.*

### 4. Internações

Responsável pelo registro das internações e pela associação entre pacientes e quartos.

| Campo | Tipo | Descrição |
|---|---|---|
| id_internacao | INT | Chave primária. |
| id_paciente | INT | Chave estrangeira. |
| id_quarto | INT | Chave estrangeira. |
| data_entrada | DATE | Data de entrada. |
| data_saida | DATE | Data de saída. |
| valor_diaria | DECIMAL(10,2) | Valor da diária hospitalar. |

*Insira aqui a captura da tabela internacoes.*

### 5. Consultas

Armazena os registros dos atendimentos médicos e seus respectivos valores.

| Campo | Tipo | Descrição |
|---|---|---|
| id_consulta | INT | Chave primária. |
| data_consulta | DATETIME | Data e horário do atendimento. |
| status_consulta | CHAR(20) | Situação da consulta. |
| valor_consulta | DECIMAL(10,2) | Valor do atendimento. |
| id_paciente | INT | Chave estrangeira. |
| id_medico | INT | Chave estrangeira. |

*Insira aqui a captura da tabela consultas.*

### 6. Prescrições

Registra os medicamentos e as orientações vinculadas aos atendimentos médicos.

| Campo | Tipo | Descrição |
|---|---|---|
| id_prescricao | INT | Chave primária. |
| id_consulta | INT | Chave estrangeira. |
| medicamento | CHAR(100) | Nome do medicamento. |
| dosagem | CHAR(50) | Orientação de utilização. |
| quantidade | CHAR(30) | Quantidade prescrita. |

*Insira aqui a captura da tabela prescricoes.*

---

## 🔗 Relacionamentos e cardinalidade

A estrutura utiliza relacionamentos do tipo **1:N (um para muitos)** para estabelecer a ligação entre as entidades.

| Relacionamento | Cardinalidade | Funcionamento |
|---|---|---|
| Pacientes → Consultas | 1:N | Um paciente pode possuir várias consultas, mas cada consulta pertence a um único paciente. |
| Médicos → Consultas | 1:N | Um médico pode realizar diversas consultas, mas cada consulta possui um único médico responsável. |
| Pacientes → Internações | 1:N | Um paciente pode possuir diferentes internações, mas cada internação pertence a um único paciente. |
| Quartos → Internações | 1:N | Um quarto pode ser utilizado em diferentes internações ao longo do tempo, mas cada internação está vinculada a um único quarto. |
| Consultas → Prescrições | 1:N | Uma consulta pode possuir várias prescrições, mas cada prescrição está associada a uma única consulta. |

### Integridade referencial

Para manter a consistência das informações, foram utilizados recursos de integridade relacional:

- **PRIMARY KEY (PK):** identifica individualmente cada registro.
- **FOREIGN KEY (FK):** estabelece conexões entre tabelas.
- **UNIQUE:** impede a repetição de valores em campos que exigem identificação exclusiva.

Essas restrições ajudam a evitar referências inválidas e garantem maior organização dos registros relacionados.

---

## 💻 Configuração e execução do projeto

### Pré-requisitos

Para executar o banco de dados, é necessário possuir:

- MySQL 8.0 ou superior.
- MySQL Workbench ou ferramenta compatível.
- Arquivos SQL disponibilizados neste repositório.

### 1. Criar o banco de dados

Inicialmente, abra o MySQL Workbench, conecte-se ao servidor e execute o seguinte comando:

```sql
CREATE DATABASE IF NOT EXISTS hospital_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_0900_ai_ci;

USE hospital_db;
```

Esse procedimento cria o banco de dados, caso ainda não exista, e seleciona sua estrutura para a execução dos próximos comandos.

### 2. Executar os scripts SQL

Após a criação do banco, execute os arquivos responsáveis pela estruturação das tabelas e inserção dos registros.

No MySQL Workbench:

1. Abra sua conexão com o servidor MySQL.
2. Acesse **File → Open SQL Script**.
3. Selecione o arquivo SQL desejado.
4. Execute o conteúdo utilizando o botão de raio.
5. Repita o processo para os demais arquivos, respeitando a ordem de dependência das tabelas.

**Atenção:** os scripts devem ser executados considerando as dependências entre as entidades. Tabelas que possuem chaves estrangeiras precisam ser criadas após suas respectivas tabelas de referência.

Caso os arquivos contenham comandos `DROP TABLE IF EXISTS`, sua execução poderá excluir e recriar tabelas existentes, removendo os registros anteriormente armazenados.

### 3. Conferir as tabelas criadas

Para verificar se a estrutura foi criada corretamente, execute:

```sql
USE hospital_db;

SHOW TABLES;
```

O resultado deverá apresentar as seguintes tabelas:

- pacientes
- medicos
- quartos
- internacoes
- consultas
- prescricoes

### 4. Visualizar os registros

Para consultar os dados armazenados, utilize:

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

Foram desenvolvidas **dez consultas SQL** para demonstrar a aplicação dos comandos e funções da linguagem em situações relacionadas à administração hospitalar.

Cada consulta foi elaborada a partir de uma necessidade específica, envolvendo análises financeiras, acompanhamento de atendimentos, controle de internações e informações sobre prescrições.

### 1. Faturamento Total de Consultas por Convênio

**Contextualização e Situação-Problema:** O setor financeiro necessita de um levantamento simples do valor total arrecadado em consultas para os convênios que possuem "Saúde" no nome, visando acompanhar o faturamento por parceiro.

**Objetivo:** Somar os valores das consultas e apresentar o faturamento total correspondente a cada convênio.

<img width="671" height="341" alt="Captura de tela 2026-11-19 103811" src="https://github.com/user-attachments/assets/0d13c285-0143-433f-b55f-c5ad4720492a" />

<img width="222" height="49" alt="image" src="https://github.com/user-attachments/assets/0485791a-3104-42ce-87fd-927b46e04e2f" />

### 2. Média do Valor de Consulta por Especialidade Médica

**Contextualização e Situação-Problema:** A coordenação clínica deseja verificar a média do valor das consultas realizadas apenas nas especialidades ligadas à Cardiologia.

**Objetivo:** Calcular a média dos valores das consultas, considerando a especialidade médica correspondente.

<img width="759" height="283" alt="Captura de tela 2026-11-19 103831" src="https://github.com/user-attachments/assets/80f3d56e-0f0f-4f3a-ad4f-3840cb428d10" />

<img width="222" height="58" alt="image" src="https://github.com/user-attachments/assets/c8cef7ad-b6ee-430f-86a1-30e40018b414" />

### 3. Valor Médio das Diárias por Tipo de Quarto

**Contextualização e Situação-Problema:** A gerência de infraestrutura hospitalar precisa analisar o valor médio da diária praticado nas internações em acomodações do tipo "Apartamento" ou "UTI".
**Objetivo:** Calcular a média dos valores das diárias e agrupar os resultados conforme o tipo de quarto.

<img width="713" height="307" alt="Captura de tela 2026-11-19 103852" src="https://github.com/user-attachments/assets/590a9cee-7d32-4d8d-b229-79ec382a82a4" />

<img width="222" height="57" alt="image" src="https://github.com/user-attachments/assets/018d4153-d140-491e-a320-d6fd010da160" />

### 4. Faturamento de Consultas por Médico

**Contextualização e Situação-Problema:** A diretoria de atendimento quer um relatório que liste o nome dos médicos e a soma total dos valores de suas consultas, filtrando apenas consultas com status de "Realizada" ou "Finalizada".

**Objetivo:** Somar os valores das consultas por médico e organizar os resultados do maior para o menor faturamento.

<img width="680" height="362" alt="Captura de tela 2026-11-19 103916" src="https://github.com/user-attachments/assets/51521341-93b7-436a-b82e-30f1f2ed85c2" />

<img width="247" height="128" alt="image" src="https://github.com/user-attachments/assets/fc933c64-1c86-4103-8c07-5df8ac2eef1b" />

### 5. Soma de Diárias por Paciente com Sobrenome Silva

**Contextualização e Situação-Problema:** O setor de cobrança precisa identificar a soma acumulada do valor das diárias de internação para todos os pacientes que tenham o sobrenome "Silva".

**Objetivo:** Agrupar os valores das internações por paciente e calcular o total correspondente às diárias.

<img width="683" height="342" alt="Captura de tela 2026-11-19 103939" src="https://github.com/user-attachments/assets/f16f935a-a8ea-4a14-923c-f85974d8894c" />

<img width="223" height="54" alt="image" src="https://github.com/user-attachments/assets/d7e315c4-0023-40ca-9eaf-210bd4838f02" />

### 6. Contagem de Prescrições por Status da Consulta

**Contextualização e Situação-Problema:** A farmácia hospitalar solicita a quantidade total de medicamentos prescritos agrupada pelo status da consulta correspondente, considerando apenas prescrições onde o medicamento contenha "Dipirona" ou "Paracetamol".

**Objetivo:** Contabilizar as prescrições que correspondem aos medicamentos selecionados e agrupar os resultados pelo status dos atendimentos.

<img width="697" height="376" alt="Captura de tela 2026-11-19 104003" src="https://github.com/user-attachments/assets/f0fe85ae-04df-4a5b-af88-948235f2ed60" />

<img width="221" height="56" alt="image" src="https://github.com/user-attachments/assets/c895c963-1883-445f-b512-3699da181c7c" />

### 7. Média de Valor de Consultas por Convênio e Especialidade

**Contextualização e Situação-Problema:** Em negociação contratual, a auditoria do hospital quer saber o valor médio pago por consulta cruzando os convênios que contêm "Unimed" com a especialidade do médico.

**Objetivo:** Calcular a média dos valores das consultas, agrupando os resultados por convênio e especialidade.

<img width="777" height="405" alt="Captura de tela 2026-11-19 104021" src="https://github.com/user-attachments/assets/f82e9301-ad77-40ff-97b6-b57ae0b468a1" />

<img width="280" height="85" alt="image" src="https://github.com/user-attachments/assets/819d671d-b589-4624-b72a-2b0bd1933390" />

### 8. Média de Diária de Internação por Convênio em Quartos de UTI

**Contextualização e Situação-Problema:** A regulação hospitalar precisa calcular o valor médio gasto em diárias de internação agrupado por convênio, considerando unicamente os quartos classificados como "UTI".

**Objetivo:** Calcular a média dos valores das diárias, agrupando os registros por convênio e considerando apenas quartos classificados como UTI.

<img width="808" height="375" alt="Captura de tela 2026-11-19 104038" src="https://github.com/user-attachments/assets/df09ee23-9024-4266-af06-6dc09dd02d55" />

<img width="262" height="68" alt="image" src="https://github.com/user-attachments/assets/71977fcf-4232-40c4-ba77-8f0c045e5c32" />

### 9. Medicamentos Prescritos por Médico em Consultas Realizadas

**Contextualização e Situação-Problema:** A comissão de farmácia e terapêutica deseja saber a quantidade total de itens prescritos por médico nas consultas que foram marcadas como "Realizada".

**Objetivo:** Contabilizar as prescrições vinculadas a cada profissional, considerando somente as consultas realizadas.

<img width="808" height="375" alt="Captura de tela 2026-11-19 104038" src="https://github.com/user-attachments/assets/afa54d5f-60bf-43b6-9d20-6ac7ac5996b7" />

<img width="275" height="114" alt="image" src="https://github.com/user-attachments/assets/d6a34789-4f08-430b-aad2-7552afb4a97c" />

### 10. Valor Total e Média de Consultas por Paciente

**Contextualização e Situação-Problema:** O atendimento ao cliente precisa de um extrato financeiro simples mostrando a soma e a média dos valores gastos em consultas por pacientes cujo nome começa com a letra "M".

**Objetivo:** Calcular a soma e a média dos valores dos atendimentos por paciente, organizando os resultados pelo maior valor total.

<img width="793" height="371" alt="Captura de tela 2026-11-19 104115" src="https://github.com/user-attachments/assets/2c23fa13-76c0-4ac3-a375-f3977c940855" />

<img width="302" height="53" alt="image" src="https://github.com/user-attachments/assets/332f9466-f1cf-422c-b481-50ba9e776c05" />

---

## 🧠 Recursos e conceitos aplicados

Durante a construção do projeto, foram utilizados diferentes comandos e funções do SQL para estruturar, relacionar e consultar as informações armazenadas.

| Recurso | Aplicação |
|---|---|
| CREATE DATABASE | Criação do banco de dados. |
| CREATE TABLE | Definição da estrutura das tabelas. |
| PRIMARY KEY | Identificação única dos registros. |
| FOREIGN KEY | Estabelecimento dos relacionamentos. |
| UNIQUE | Restrição contra valores duplicados. |
| INNER JOIN | Associação de informações entre tabelas. |
| WHERE | Aplicação de condições de filtragem. |
| LIKE | Pesquisa de padrões em campos textuais. |
| GROUP BY | Agrupamento dos registros. |
| ORDER BY | Ordenação dos resultados. |
| BETWEEN | Seleção de valores dentro de intervalos. |
| SUM() | Soma de valores numéricos. |
| AVG() | Cálculo de médias. |
| COUNT() | Contagem de registros. |
| ROUND() | Arredondamento de resultados numéricos. |

### Aprendizados obtidos

O desenvolvimento do sistema proporcionou a aplicação prática dos fundamentos de bancos de dados relacionais, desde a elaboração da modelagem até a criação e execução de consultas SQL.

Também permitiu compreender a importância da organização das entidades, da definição de relacionamentos e da utilização de restrições para manter a integridade das informações.

As consultas desenvolvidas demonstram como os dados armazenados podem ser transformados em informações úteis para diferentes setores de uma instituição hospitalar.

---

## 👩‍💻 Autora

**Stacy Sosa Moreira**

Projeto desenvolvido como atividade acadêmica de Banco de Dados Relacional, com o propósito de aplicar conceitos de modelagem, estruturação, relacionamentos e consultas utilizando MySQL.

---

<sub>Projeto desenvolvido para fins educacionais. Todos os dados utilizados são fictícios e destinados exclusivamente a testes, demonstrações e aprendizado.</sub>
