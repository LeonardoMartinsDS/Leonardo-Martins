# SQL introduction

In this file, I plan to organize every step of the learning process of SQL, considering I already have some degree of knowledge in programming languages and logic. In this fist breath, I'll be utilizing [SQLZoo](https://sqlzoo.net/wiki/SQL_Tutorial) and [W3 School's Tutorial](https://www.w3schools.com/sql/).
I also plan to add progressively the sources I utilize to study, beyond this first steps. 

# Learning reflections of the day 

Today, I've learned the very basics of the SQL logic, such as the syntax and main statements. Here's the markdown file imported from Notion, in a mix of Portuguese and English:

# SQL - Introdução

## Syntax and Statements

Statements são as linhas de código, que contém as keywords essenciais, fáceis de entender.

As database tables (tabelas) são como planilhas, com linhas e colunas, que contém informações. **As keywords não são case sensitive,** ou seja, *select* é igual a *SELECT*. É interessante, no entanto, tratar as keywords sempre em upper-case e os nomes das tabelas em lowercase. Ex.: SELECT Country FROM Customers (onde Country é uma coluna da tabela Customers).

Algumas sistemas de database requerem “;” após cada statement, para organizá-los de maneira melhor. 

## Main commands

- `SELECT` - extracts data from a database
- `UPDATE` - updates data in a database
- `DELETE` - deletes data from a database
- `INSERT INTO` - inserts new data into a database
- `CREATE DATABASE` - creates a new database
- `ALTER DATABASE` - modifies a database
- `CREATE TABLE` - creates a new table
- `ALTER TABLE` - modifies a table
- `DROP TABLE` - deletes a table
- `CREATE INDEX` - creates an index (search key)
- `DROP INDEX` - deletes an index

## SELECT Syntax

Geralmente vem no formato

```sql
SELECT *column1*, *column2, ...
FROM table_name;*
```

onde *column1, column2* são os **nomes das colunas** as quais queremos selecionar os dados, e *table_name* é o **nome da tabela** que queremos selecionar o dado. **ATENÇÃO!** É de bom grado utilizar “,” e não *AND* para selecionar diferentes colunas no código. Para selecionar todas as colunas de uma tabela, por exemplo:

```sql
SELECT * FROM Customers;
```

Esse comando selecionará todas as colunas da tabela **Customers** e apresentará todos os dados relacionados à ela.

## SELECT DISTINCT Statement

O *SELECT DISTINCT* retorna valores únicos (distintos) de uma coluna, ou seja, numa tabela com valores duplicados, utilizamos o *DISTINCT* para obter apenas os únicos.

```sql
SELECT DISTINCT column1, column2, ...
FROM table_name;
```

Nessa tabela de **Customers** por exemplo, onde há vários clientes do mesmo país, se fizermos 

```sql
SELECT DISTINCT Country FROM Customers;
```

obteremos cada país único, em ordem alfabética.

Podemos, ainda, utilizar a função *COUNT()* para contar a quanitdade de países únicos, por exemplo

```sql
SELECT COUNT(DISTINCT Country) FROM Customers;
```

**!** No entanto, em databases do Microsoft Access, essa index não funciona. Há workarounds como 

```sql
SELECT Count(*) AS DistinctCountries
FROM (SELECT DISTINCT Country FROM Customers);
```

## WHERE Clause

Utilizada para filtrar registros, extrai apenas os que satisfazerem uma condição específica. Se aplica tanto para *SELECT* quanto para *UPDATE*, *DELETE* e etc.

```sql
SELECT * FROM Customers
WHERE Country = 'Brazil';
```

A sintaxe fica então

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

### Campos de texto vs. Numéricos

Para selecionar texto (strings), utiliza-se single quote (’texto’), ou mesmo double quotes em grande parte das databases. Campos numéricos não devem utilizar os quotes.

```sql
SELECT * FROM Customers
WHERE CustomerID = 1;
```

### Operadores no WHERE Clause

Diversos operadores podem ser utilizados para filtrar a busca:

| Operator | Description | Note |
| --- | --- | --- |
| = | Equal |  |
| > | Greater than |  |
| < | Less than |  |
| >= | Greater than or equal |  |
| <= | Less than or equal |  |
| <> | Not equal. | Pode ser escrito como != em algumas versões |
| BETWEEN | Between a certain range | Utiliza-se o AND para separar os limites inferior e superior |
| LIKE | Search for a pattern | WHERE City LIKE 's%'; retornará dados para todas as cidades que iniciam com S |
| IN | To specify multiple possible values for a column | WHERE City IN ('Paris','London'); retornará dados em ambas as cidades |

```sql
SELECT * FROM Customers
WHERE CustomerID > 80;
```

## ORDER BY Keyword ([https://www.w3schools.com/sql/sql_orderby.asp](https://www.w3schools.com/sql/sql_orderby.asp))
