# 🏍️ Loja de Motocicletas — Atividade Prática de SQL com INNER JOIN

Este repositório contém uma atividade prática de **Banco de Dados** desenvolvida para estudar comandos SQL, com foco no uso de `SELECT` e `INNER JOIN`.

A proposta simula o banco de dados de uma **loja de motocicletas**, onde são cadastradas informações sobre motos, fabricantes, cores, tipos de motocicleta, clientes e vendas.

---

## 📚 Objetivo da atividade

O objetivo principal é praticar consultas SQL que relacionam informações armazenadas em tabelas diferentes.

Durante a atividade, os alunos irão perceber que uma consulta simples usando apenas `SELECT *` pode trazer apenas os códigos das chaves estrangeiras, como `fabricante_id`, `cor_id` e `tipo_id`.

Com o uso do `INNER JOIN`, essas informações passam a ser exibidas de forma mais clara, mostrando dados como:

* Nome do fabricante
* Cor da motocicleta
* Tipo da motocicleta
* Cilindrada
* Ano
* Preço

---

## 🗂️ Banco de dados

O banco utilizado na atividade se chama:

```sql
loja_motos
```

Ele possui tabelas relacionadas entre si por meio de **chaves primárias** e **chaves estrangeiras**.

Principais tabelas utilizadas:

```text
fabricantes
cores
tipos_motocicleta
motocicletas
clientes
telefones_clientes
enderecos_clientes
vendas
itens_venda_motocicleta
```

---

## 🔗 Conceitos trabalhados

Nesta atividade são praticados conceitos importantes de Banco de Dados, como:

* Criação de banco de dados
* Criação de tabelas
* Chave primária
* Chave estrangeira
* Relacionamento entre tabelas
* Comando `SELECT`
* Consulta com `INNER JOIN`
* Organização de dados em tabelas relacionadas

---

## 💻 Tecnologias utilizadas

* MySQL
* MySQL Workbench
* SQL

---

## 🎯 Finalidade pedagógica

Este material foi criado para uso em aula prática de Banco de Dados, permitindo que os alunos compreendam, de forma simples e aplicada, como as tabelas de um sistema real se relacionam.

O tema escolhido, uma loja de motocicletas, facilita a compreensão dos relacionamentos entre entidades como motocicletas, fabricantes, cores, tipos e vendas.

---

## ✅ Resultado esperado

Ao final da atividade, o aluno deverá ser capaz de:

* Entender por que usamos chaves estrangeiras
* Identificar relacionamentos entre tabelas
* Criar consultas usando `INNER JOIN`
* Interpretar os resultados de uma consulta SQL
* Compreender a importância da modelagem de dados em sistemas reais
