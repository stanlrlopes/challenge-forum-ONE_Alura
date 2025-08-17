# Fórum Hub - Challenge Back End ONE

## 📌 Sobre o Projeto
O **Fórum Hub** é uma aplicação desenvolvida em **Java 21** utilizando **Spring Boot** e **PostgreSQL**, proposta no Challenge Back End da formação **Oracle Next Education (ONE/Alura)**.  
O sistema simula um **fórum de discussão**, permitindo que usuários criem, consultem, atualizem e excluam tópicos relacionados a cursos de tecnologia.

O projeto implementa autenticação com **Spring Security + JWT**, persistência de dados com **Spring Data JPA**, além de documentar a API com **Swagger/OpenAPI**.

---

## 🎯 Objetivos
- Criar uma API REST para gerenciar tópicos de um fórum.  
- Implementar autenticação e autorização com **JWT**.  
- Persistir dados em um banco relacional (**PostgreSQL**).  
- Aplicar boas práticas de **Java Orientado a Objetos**, **DTOs** e **validações**.  
- Documentar os endpoints com **Swagger**.  

---

## 🛠️ Tecnologias Utilizadas
- **Java JDK 21**
- **Spring Boot 3**
- **Spring Data JPA**
- **Spring Security**
- **JWT (JSON Web Token)**
- **PostgreSQL**
- **Maven**
- **Swagger / Springdoc OpenAPI**
- **IDE**: IntelliJ IDEA (ou qualquer IDE de sua preferência)

---

## ⚙️ Pré-requisitos

Antes de rodar o projeto, verifique se você possui instalado:

1. **Java JDK 21** configurado no PATH:
   ```bash
   java -version
   ```
   Deve retornar algo como:
   ```
   openjdk version "21"
   ```

2. **PostgreSQL** instalado e em execução.

3. **Banco de dados criado**:
   ```sql
   CREATE DATABASE forum;
   ```

4. Configuração do **application.properties**:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/forum
   spring.datasource.username=seu_usuario
   spring.datasource.password=sua_senha
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   ```

---

## ▶️ Como Executar o Projeto Localmente

1. **Clone ou extraia** o projeto no seu computador.  

2. Abra o projeto no **IntelliJ IDEA** (ou outra IDE).  

3. Certifique-se de que o **SDK do projeto** está configurado para o **Java 21**.  

4. Configure corretamente o **PostgreSQL** e o arquivo `application.properties`.  

5. No terminal, dentro da pasta do projeto, rode:
   ```bash
   ./mvnw spring-boot:run
   ```
   ou execute diretamente pela IDE a classe principal (`ForumApplication`).

6. A aplicação será iniciada em:
   ```
   http://localhost:8080
   ```

---

## 🔑 Autenticação (JWT)

1. Crie um **usuário inicial** no banco (caso não haja endpoint público de cadastro):
   ```sql
   INSERT INTO usuarios (nome, email, senha) 
   VALUES ('Admin', 'admin@email.com', 
   '$2a$10$D9FzjH7NKn8sVJpYFJ7u6.5bk8vA39LxK3d6h3Pt6j4xG4ZtYh1gC');
   ```
   > A senha acima é `123456` já criptografada com BCrypt.

2. Realize o login:
   - **POST** `/login`
   - Body:
     ```json
     {
       "email": "admin@email.com",
       "senha": "123456"
     }
     ```
   - Resposta:
     ```json
     {
       "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6..."
     }
     ```

3. Use o token no header em todas as requisições protegidas:
   ```
   Authorization: Bearer SEU_TOKEN_AQUI
   ```

---

## 📚 Endpoints Principais

### ➕ Criar tópico
```
POST /topicos
```
Body:
```json
{
  "titulo": "Problema com Spring Boot",
  "mensagem": "Estou com dúvida na configuração do application.properties",
  "curso": "Spring Boot"
}
```

### 📋 Listar tópicos
```
GET /topicos
```

### 🔎 Detalhar tópico
```
GET /topicos/{id}
```

### ✏️ Atualizar tópico
```
PUT /topicos/{id}
```
Body:
```json
{
  "titulo": "Erro no Spring",
  "mensagem": "Consegui resolver parte da dúvida mas ainda preciso de ajuda"
}
```

### ❌ Deletar tópico
```
DELETE /topicos/{id}
```

---

## 📖 Documentação Swagger
Se configurado corretamente, acesse:
```
http://localhost:8080/swagger-ui.html
```
ou  
```
http://localhost:8080/swagger-ui/index.html
```

---

## 👨‍💻 Autor
**Stanlr Lopes**  
Projeto desenvolvido como parte do Challenge Back End da formação **Oracle Next Education (ONE/Alura)**.
