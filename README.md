<img width="815" height="701" alt="esquema_ecommerce" src="https://github.com/user-attachments/assets/2e9dfbbf-fa72-42f7-9a78-4bcfedeab495" />
# Modelagem de Banco de Dados - E-commerce (Desafio DIO)

Este repositório contém o esquema conceitual de banco de dados para um cenário de E-commerce, desenvolvido como parte de um desafio de projeto da [Digital Innovation One (DIO)].

## 📌 Descrição do Desafio

O objetivo deste projeto foi refinar um modelo de E-commerce inicial, aplicando conceitos de modelagem de dados (Entidade-Relacionamento) utilizando o MySQL Workbench. As seguintes regras de negócio foram implementadas:

- **Cliente PJ e PF:** Uma conta pode ser Pessoa Jurídica (PJ) ou Pessoa Física (PF), mas não ambas. Isso foi resolvido através de herança/especialização, criando tabelas filhas ligadas à entidade principal `Cliente`.
- **Pagamentos:** Um cliente pode ter mais de uma forma de pagamento cadastrada. Criada uma relação de 1:N entre `Cliente` e `Pagamento`.
- **Entregas:** A entrega está associada a um pedido e possui atributos essenciais como `status` e `código de rastreio`.

## 🛠️ Ferramentas Utilizadas

- **MySQL Workbench:** Utilizado para a criação do Diagrama Entidade-Relacionamento (DER) e modelagem física com definição de Primary Keys (PK) e Foreign Keys (FK).

## 🗂️ Esquema do Banco de Dados

Abaixo está o diagrama final gerado pelo Workbench contemplando todas as entidades, atributos e relacionamentos:

![Esquema do Banco de Dados](esquema_ecommerce.png)
*(Nota: Lembre-se de certificar que o nome do arquivo da imagem no repositório seja exatamente igual ao referenciado aqui).*
