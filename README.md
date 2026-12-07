# 👕 API Loja de Roupas

Esta é uma API REST moderna desenvolvida para o gerenciamento de inventário de uma loja de roupas, focada em **integridade de dados** e **regras de negócio robustas**. O projeto utiliza as melhores práticas do ecossistema **Java 21** e **Spring Boot**.

## 🛠 Tecnologias Utilizadas

* **Linguagem:** Java 21 (Long Term Support)
* **Framework:** Spring Boot 3
* **Persistência:** Spring Data JPA
* **Produtividade:** Lombok
* **Banco de Dados:** PostgreSQL

## 🚀 Endpoints da API

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| **POST** | `/produtos` | Cadastra novo produto com validação de nome e preço. |
| **GET** | `/produtos` | Retorna todos os produtos **ordenados por ID**. |
| **PUT** | `/produtos/{id}` | Atualiza dados com **Proteção de Identidade** (ID imutável). |
| **DELETE** | `/produtos/{id}` | Remove um produto do catálogo pelo seu ID. |

## 🛡 Regras de Negócio Implementadas

1.  **Validação de Preço**: Bloqueio de valores negativos ou zerados.
2.  **Unicidade de Nome**: Impede duplicidade de nomes no inventário.
3.  **Proteção de ID no Update**: O ID da URL sempre prevalece sobre o ID do corpo da requisição.
4.  **Ordenação Nativa**: Listagem otimizada direto pelo banco de dados.

## Arquitetura

```mermaid
flowchart LR
    C([Cliente]) -->|"HTTP /produtos"| CT["ProdutoController"]
    CT --> SV["ProdutoService<br/>preço &gt; 0 · nome único · ID da URL prevalece"]
    SV --> RP["ProdutoRepository<br/>(Spring Data JPA)"]
    RP --> DB[("PostgreSQL")]
```

## Decisões de projeto (e por quê)

| Decisão | Motivo |
|---|---|
| **Validar preço e nome no service** | Regra de negócio fica numa camada só, protegida de qualquer controller. |
| **ID da URL prevalece no `PUT`** | Impede alterar o ID de um registro mandando outro valor no corpo. |
| **Ordenação feita pelo banco** | O PostgreSQL ordena melhor e mais barato que a aplicação em memória. |
| **Camadas `controller → business → infraestructure`** | HTTP, regra e persistência isolados. |

## Como rodar localmente

Pré-requisitos: **JDK 21** e **PostgreSQL** (ou Docker). A senha do banco vem de variável de ambiente; nada de segredo fica no código.

```bash
docker run -d --name pg-api-loja-roupas -p 5432:5432 -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=db_loja_roupas postgres:16

git clone https://github.com/moronioliveira/api-loja-roupas.git
cd api-loja-roupas

export DB_PASSWORD=postgres        # obrigatória
# opcionais: DB_URL (padrão jdbc:postgresql://localhost:5432/db_loja_roupas) e DB_USER (padrão postgres)

./mvnw spring-boot:run             # http://localhost:8080
```

O Hibernate cria as tabelas na primeira execução (`ddl-auto=update`).

## Próximos passos

- [ ] **Spring Security**: Implementar autenticação e autorização via JWT.
- [ ] **Perfis de Acesso**: Diferenciar permissões entre utilizadores comuns e administradores.
- [ ] **Swagger UI**: Adicionar documentação interativa para os endpoints.