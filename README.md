<div align="center">

# Banco de Dados — Tipos e Regras de Modelagem

**Anotações de estudo sobre tipos de dados e regras de integridade em SQL.**

![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Database](https://img.shields.io/badge/Database-4DB33D?style=for-the-badge&logo=databricks&logoColor=white)

</div>

## Sobre

Este repositório reúne anotações de estudo sobre **tipos de dados** e **regras de modelagem** em bancos de dados relacionais. O conteúdo aborda como escolher tipos adequados e como aplicar integridade de entidade, unicidade e integridade referencial.

> Apesar do nome do repositório (`NoSQL`), o material é sobre **SQL relacional**.

## Conteúdo

- O que é SQL.
- Tipos de dados: números, textos, datas e booleanos.
- Integridade da entidade (chave primária).
- Integridade de chave (valores únicos).
- Integridade referencial (chave estrangeira).
- `ON DELETE CASCADE` e coerência entre tabelas.
- Exemplo de modelagem com clientes e pedidos.

## Exemplo de modelagem

```sql
CREATE TABLE clientes (
    id_cliente INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE
);

CREATE TABLE pedidos (
    id_pedido INT PRIMARY KEY,
    cliente_id INT NOT NULL,
    data_pedido DATE NOT NULL,
    valor_total DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (cliente_id)
        REFERENCES clientes(id_cliente)
        ON DELETE CASCADE
);
```

### Regras aplicadas

| Regra | Onde aparece | O que garante |
|---|---|---|
| Integridade da entidade | `PRIMARY KEY` | Cada registro é único e não nulo |
| Integridade de chave | `email UNIQUE` | Não permite e-mails duplicados |
| Integridade referencial | `FOREIGN KEY` | Todo pedido pertence a um cliente existente |
| Exclusão em cascata | `ON DELETE CASCADE` | Remove pedidos quando o cliente é excluído |

## Como usar

Este repositório é material de leitura e consulta. Não há aplicação para executar.

Para praticar:

1. Abra o MySQL Workbench ou outro cliente SQL.
2. Crie um banco de testes.
3. Execute os exemplos e experimente variações.
4. Teste violações de integridade para entender os erros.

## Referências de estudo

- Documentação do MySQL: tipos de dados e constraints.
- Materiais das aulas de Banco de Dados — Senac.
- W3Schools SQL Tutorial.

## Observações

- O conteúdo é didático e não substitui a documentação oficial.
- Tipos e comportamentos podem variar entre MySQL, PostgreSQL, SQL Server e Oracle.

---

Anotações de **João Guilherme Oliveira**.
