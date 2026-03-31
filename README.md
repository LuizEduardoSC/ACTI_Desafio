# 💻 Projeto Full Stack — Gerenciamento de Parceiros (React, Spring Boot e SQL)

Este repositório contém uma solução robusta e moderna para o cadastro de parceiros comerciais, integrando tecnologias de ponta no frontend e backend, com foco em usabilidade e automação.

- **Frontend**: SPA desenvolvida em React 19 com Vite, utilizando Bootstrap 5 para um design responsivo e `react-imask` para formatação dinâmica de campos.
- **Backend**: API REST de alta performance construída com Java 17 e Spring Boot 3.5, seguindo as melhores práticas de arquitetura.
- **Banco de Dados**: MySQL 8.0 com lógica de persistência otimizada via Stored Procedures.
- **Infraestrutura**: Configuração completa com Docker e Docker Compose para orquestração simplificada de todos os serviços.

---

## 📁 Estrutura do Projeto

```text
projeto-parceiros/
├── frontend/         → Interface web em React + Vite
├── backend/          → API REST em Spring Boot
├── banco/            → Scripts SQL (Tabelas e Procedures)
├── docker-compose.yml → Orquestração de containers (DB, API, Web)
├── README.md         → Documentação completa
└── .gitignore        → Arquivos ignorados pelo Git
```

---

## 🚀 Como Executar o Projeto

Você pode rodar o projeto de duas formas: utilizando **Docker** (recomendado para testes rápidos) ou **Manualmente** (ideal para desenvolvimento).

### 🐋 Via Docker (Recomendado)

Certifique-se de ter o **Docker** e o **Docker Compose** instalados.

1. Na raiz do projeto, execute:
   ```bash
   docker-compose up --build
   ```
2. O Docker irá subir:
   - **Banco de Dados**: MySQL (porta 3306)
   - **Backend**: API (porta 8080)
   - **Frontend**: Web (porta 5173)
3. Acesse a aplicação em: `http://localhost:5173/`

### 🔧 Manualmente (Desenvolvimento)

#### 🗃 1. Banco de Dados — MySQL
1. Inicie seu MySQL local (ou container isolado).
2. Execute os scripts na ordem:
   - `banco/criar_tabelas.sql`
   - `banco/procedures.sql`
3. Configure o banco `parceiros_db` no `backend/src/main/resources/application.properties`.

#### ☕ 2. Backend — Spring Boot
1. Navegue até `backend/`.
2. Compile e execute:
   ```bash
   ./mvnw spring-boot:run
   ```
3. A API estará em `http://localhost:8080`.

#### ⚛ 3. Frontend — React
1. Navegue até `frontend/`.
2. Instale e execute:
   ```bash
   npm install
   npm run dev
   ```
3. Acesse `http://localhost:5173/`.

---

## 📌 Funcionalidades em Destaque

- **✨ Automação de Dados**:
  - **Consulta de CEP**: Digite o CEP e os campos de endereço (Logradouro, Bairro, Município, UF) são preenchidos automaticamente via integração com ViaCEP.
  - **Consulta de CNPJ**: Ao digitar um CNPJ completo, o sistema consulta a API do ReceitaWS (através do backend) para preencher a Razão Social e Nome Fantasia automaticamente.
- **🛡 Validação e Segurança**:
  - Máscaras dinâmicas aplicadas em tempo real para CPF/CNPJ, CEP e Telefones.
  - Validação rigorosa no frontend com **React Hook Form** e **Yup**.
  - Tratamento de exceções customizado no backend para erros de integridade.
- **⚡ Performance e Arquitetura**:
  - **Stored Procedures**: Lógica de inserção delegada ao banco para garantir atomicidade e performance.
  - **CORS Configurado**: Comunicação segura e permitida entre frontend e backend.
  - **DTOs**: Camada de transferência de dados limpa e desacoplada da persistência.

---

## 🧠 Tecnologias Utilizadas

| Camada       | Tecnologias                                      |
|--------------|--------------------------------------------------|
| **Frontend** | React 19, Vite, Axios, Bootstrap 5, React Hook Form, Yup, React IMask |
| **Backend**  | Java 17, Spring Boot 3.5, Spring Data JPA, Java HTTP Client, Maven |
| **Banco**    | MySQL 8.0, Stored Procedures                         |
| **DevOps**   | Docker, Docker Compose                           |
| **Outros**   | Lombok, Git, GitHub                              |

---

## 👤 Autor

**Luiz Eduardo**  
📍 São José dos Campos, SP — Brasil  
💬 Desenvolvedor apaixonado por soluções completas e bem estruturadas.

---

## 📬 Contato

- **LinkedIn**: [https://www.linkedin.com/in/luiz-eduardosc/](https://www.linkedin.com/in/luiz-eduardosc/)
- **Email**: [luizeduardoedd1@gmail.com](mailto:luizeduardoedd1@gmail.com)

---
