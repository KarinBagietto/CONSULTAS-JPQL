Consulta Derivada & Estoque – Spring Boot + PostgreSQL
Projeto Java com Spring Boot demonstrando:

Consulta derivada avançada

Consulta nativa com agregação

API REST retornando JSON

Criação automática de tabelas via JPA/Hibernate


- Tecnologias

Java 17+

Spring Boot 3

Spring Data JPA

PostgreSQL 16

Hibernate

✔️ Consulta Derivada — Produto por categoria + preço máximo
Repository:
List<Produto> findByCategoriaNomeAndPrecoLessThan(String nomeCategoria, BigDecimal valorMaximo);

Endpoint:
GET /api/produtos/por-categoria-preco?categoria=Eletrônicos&maxPreco=200

✔️ Consulta Nativa — Soma das quantidades no estoque
Repository:
@Query(value = "SELECT COALESCE(SUM(e.quantidade), 0) FROM estoque e", nativeQuery = true)
int findTotalItensEmEstoque();

Endpoint:
GET /api/estoque/total-itens

- Endpoints REST Principais
EndpointDescriçãoGET /api/produtosLista todos os produtosGET /api/estoqueLista o estoqueGET /api/produtos/por-categoria-precoConsulta derivadaGET /api/estoque/total-itensConsulta nativa

- Configuração do Banco (application.properties)
