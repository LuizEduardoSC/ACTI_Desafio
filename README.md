# 💻 Projeto Full Stack — React, Spring Boot e SQL

Este repositório contém um projeto completo com:

- **Frontend**: Aplicação web desenvolvida em React com Vite, utilizando Bootstrap para o design.
- **Backend**: API REST construída com Java 17 e Spring Boot 3.5.4.
- **Banco de Dados**: Scripts SQL para criação de tabelas e procedures no MySQL.

---

## 📁 Estrutura do Projeto

```text
projeto/
├── frontend/         → Interface web (React + Vite)
├── backend/          → API REST (Spring Boot)
├── banco/            → Scripts SQL para o banco de dados
├── README.md         → Documentação do projeto
└── .gitignore        → Arquivos ignorados pelo Git
```

---

## 🚀 Como Executar o Projeto

### 🔧 Backend — Spring Boot

1. Certifique-se de ter o **JDK 17** e o **Maven** instalados.
2. Navegue até a pasta `backend`.
3. Configure a conexão com o banco de dados no arquivo `src/main/resources/application.properties`:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/db_acti
   spring.datasource.username=seu_usuario
   spring.datasource.password=sua_senha
   spring.jpa.hibernate.ddl-auto=update
   ```

4. Execute o projeto usando o Maven ou sua IDE de preferência:
   ```bash
   ./mvnw spring-boot:run
   ```
5. A API estará disponível em `http://localhost:8080`.

### 🌐 Frontend — React

1. Certifique-se de ter o **Node.js** instalado.
2. Navegue até a pasta `frontend`.
3. Instale as dependências:
   ```bash
   npm install
   ```
4. Inicie o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```
5. A aplicação estará disponível em `http://localhost:5173/`.

### 🗃 Banco de Dados — MySQL

1. Abra seu cliente SQL (ex: MySQL Workbench).
2. Execute primeiro o script de criação das tabelas em `banco/criar_tabelas.sql`.
3. Em seguida, execute o script de procedures em `banco/procedures.sql`.

O banco de dados configurado por padrão é o `db_acti`.

---

## 📌 Funcionalidades

- Cadastro e gerenciamento de parceiros.
- Validação de formulários no frontend com **React Hook Form** e **Yup**.
- Integração completa via API REST com **Axios**.
- Persistência de dados segura com **MySQL** e **Spring Data JPA**.
- Uso de **Stored Procedures** para inserção otimizada de dados.

---

## 🧠 Tecnologias Utilizadas

| Camada       | Tecnologias                                      |
|--------------|--------------------------------------------------|
| **Frontend** | React 19, Vite, Axios, Bootstrap, React Hook Form |
| **Backend**  | Java 17, Spring Boot 3.5, Spring Data JPA, Maven |
| **Banco**    | MySQL, Stored Procedures                         |
| **Outros**   | Git, GitHub, Lombok                              |

---

## 👤 Autor

**Luiz Eduardo**  
📍 São José dos Campos, SP — Brasil  
💬 Desenvolvedor apaixonado por soluções completas e bem estruturadas.

---

## 📬 Contato

Se quiser trocar ideias ou colaborar:

- **LinkedIn**: [https://www.linkedin.com/in/luiz-eduardosc/](https://www.linkedin.com/in/luiz-eduardosc/)
- **Email**: [luizeduardoedd1@gmail.com](mailto:luizeduardoedd1@gmail.com)

---
