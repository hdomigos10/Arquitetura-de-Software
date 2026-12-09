# 🏛️ Arquitetura de Software

Repositório dedicado aos estudos, diagramas e implementações práticas da disciplina de **Arquitetura de Software**, utilizando **Java**, **Spring Boot** e modelagem visual com **Mermaid / C4 Model**.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Java (JDK 25 no projeto MVC)
- **Framework:** Spring Boot 4 (Web MVC, Spring Data JPA, Thymeleaf, Actuator, Lombok)
- **Banco de Dados:** H2 Database (em arquivo/memória)
- **Modelagem:** Mermaid (`C4 Model`, diagramas de sequência, estados e atividades)
- **Build:** Maven (`mvnw`)

---

## 📁 Estrutura do Repositório

| Pasta / Módulo | Conteúdo Principal |
| :--- | :--- |
| **`Aula02/`** | Exemplos iniciais de modelagem arquitetural com **C4 Model** (`Context`, `Container`, `Component`, `Code`) em Mermaid. |
| **`Aula03/`** | Análise comparativa de estilos arquiteturais (`analise_estilos_arquiteturais.md`). |
| **`Aula04/`** | Diagramas C4 aplicados a arquitetura em camadas (`c1-context`, `c2-container`, `c3-container-camadas`). |
| **`Aula05/mvc/`** | Aplicação web **Spring Boot MVC** completa com Thymeleaf, JPA, H2, testes automatizados e páginas de erro/home. |
| **`Aula06/`** | Modelagem comportamental em Mermaid (atividades, estados do produto e sequência) + camadas `model`, `service` e `controller` de estoque. |
| **`Aula07/`** | Implementação de **Arquitetura Hexagonal (Ports & Adapters)** aplicada ao domínio de faturamento (`domain`, `application/usecase`, `adapters/in` e `adapters/out`). |
| **`Aula08/`** | Análise e implementação de integração de sistemas (`VendaController`, `VendaService`, `HubFaturamentoClient`). |
| **`db/`** | Arquivos locais do banco de dados H2 utilizado nos exercícios. |

---

## ▶️ Como Executar o Projeto MVC (`Aula05/mvc`)

1. Acesse a pasta do projeto Spring Boot:
   ```bash
   cd Aula05/mvc
   ```
2. Execute a aplicação utilizando o Maven Wrapper:
   - **Windows (PowerShell/CMD):**
     ```cmd
     mvnw.cmd spring-boot:run
     ```
   - **Linux/macOS:**
     ```bash
     ./mvnw spring-boot:run
     ```
3. Para rodar os testes automatizados:
   ```bash
   ./mvnw test
   ```
