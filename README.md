# Documentação Técnica — Loja de Eletrônicos Tech (SENAI)

## 1. Visão Geral do Projeto
Aplicação web para gerenciamento e exibição de catálogo de produtos eletrônicos, desenvolvida com foco em arquitetura MVC, persistência de dados, deploy em nuvem e **Qualidade de Software** por meio da **Pirâmide de Testes**.

* **Aplicação em Produção (Google Cloud Run):** https://loja-eletronicos-919023882201.southamerica-east1.run.app/
* **Catálogo Online:** https://loja-eletronicos-919023882201.southamerica-east1.run.app/catalogo
* **Repositório GitHub:** https://github.com/cassinhobelfort-dotcom/loja-eletronicos

### Tecnologias Utilizadas (Stack)
* **Linguagem:** Java 17
* **Framework Backend:** Spring Boot 3.3.5 (Spring Web, Spring Data JPA)
* **Frontend / Template Engine:** Thymeleaf + Bootstrap 5
* **Banco de Dados:** H2 Database (em memória)
* **Infraestrutura / Deploy:** Google Cloud Run (`southamerica-east1`)
* **Build e Dependências:** Apache Maven
* **Testes Automatizados:** JUnit 5, Mockito, AssertJ e Spring Boot Test (`@DataJpaTest`, `@WebMvcTest`, `MockMvc`)
* **Controle de Versão:** Git e GitHub

---

## 2. Arquitetura e Estrutura do Projeto
* `model/Produto.java`: Entidade JPA que representa os produtos do catálogo.
* `repository/ProdutoRepository.java`: Interface `JpaRepository` com consulta de busca por nome (`findByNomeContainingIgnoreCase`).
* `controller/ProdutoController.java`: Controlador MVC responsável pela rota `GET /catalogo`, processamento do filtro de busca, envio de `novoProduto` ao `Model` e renderização do template.
* `DataInitializer.java`: Popula o banco H2 na inicialização com produtos eletrônicos para testes e demonstração.
* `resources/templates/`: Templates Thymeleaf (`index.html` e `catalogo.html`).

---

## 3. Funcionalidades Implementadas
* **Carga Inicial de Dados:** População automática do catálogo ao iniciar a aplicação.
* **Listagem e Cadastro no Catálogo (`/catalogo`):** Exibição responsiva com Bootstrap 5 e formulário vinculado a `novoProduto`.
* **Busca e Filtro:** Pesquisa por nome ignorando maiúsculas/minúsculas via `@RequestParam(name = "busca", required = false)` e limpeza rápida do filtro.
* **Deploy em Nuvem:** Disponibilização contínua no Google Cloud Run para acesso direto via navegador.

---

## 4. Qualidade de Software — Pirâmide de Testes

| Camada da Pirâmide | Classe de Teste | Recursos / Anotações | Cenário Validado |
| :--- | :--- | :--- | :--- |
| **Base (Unitário)** | `ProdutoTest` | JUnit 5 | Validação isolada da entidade `Produto` e seus atributos/construtor. |
| **Meio (Integração)** | `ProdutoRepositoryTest` | `@DataJpaTest` + H2 + AssertJ | Persistência e consulta de `Produto` via `ProdutoRepository` no banco em memória. |
| **Topo (Camada Web)** | `ProdutoControllerTest` | `@WebMvcTest` + `MockMvc` + `@MockBean` | Requisições HTTP na camada web com dependência mockada e validação de resposta/model. |
| **Contexto Geral** | `LojaEletronicosApplicationTests` | `@SpringBootTest` | Inicialização do contexto da aplicação Spring Boot sem conflitos. |

**Decisão sobre Testes E2E:** Priorizarei os testes unitários, de integração e de camada Web (`MockMvc`) pela rapidez de execução e feedback imediato, mantendo testes E2E em navegador fora do escopo atual do projeto.

---

## 5. Como Acessar e Executar o Projeto

### Acesso Direto (Google Cloud Run)
* **Página Inicial:** https://loja-eletronicos-919023882201.southamerica-east1.run.app/
* **Catálogo:** https://loja-eletronicos-919023882201.southamerica-east1.run.app/catalogo

### Execução Local
1. Clone o repositório:
   ```bash
   git clone https://github.com/cassinhobelfort-dotcom/loja-eletronicos.git
   cd loja-eletronicos
   
   ```

2. Execute a aplicação localmente:
   ```bash
   mvn spring-boot:run


### Execução dos Testes Automatizados

Execute a suíte de testes com o Maven:

```bash
mvn clean test

```

**Resultado validado:** `Tests run: 4, Failures: 0, Errors: 0, Skipped: 0` — `BUILD SUCCESS`.
