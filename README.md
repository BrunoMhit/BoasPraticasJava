# 🐾 Adopet API

<p align="center">

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

</p>

---

## 🎬 Demonstração

<p align="center">
  <img src="docs/BoasPraticasGif.gif" alt="Demonstração da aplicação" width="950">
</p>

---

## 📖 Sobre o projeto

O **Adopet API** foi desenvolvido como parte dos meus estudos em **Java** e **Spring Boot**, com o principal objetivo de praticar conceitos fundamentais para o desenvolvimento de aplicações backend.

Ao longo do projeto, apliquei conceitos de  **Clean Code**, **princípios SOLID**, **padrões de projeto** e **testes automatizados**, refatorando o código sempre que necessário para torná-lo mais legível, organizado e de fácil manutenção.

Além disso, o projeto contribuiu para aprofundar conhecimentos em arquitetura em camadas, validações, tratamento de exceções e boas práticas para a construção de APIs REST.

---

## 🚀 Tecnologias utilizadas

- Java
- Spring Boot
- Spring Data JPA
- Maven
- MySQL
- Jackson
- JUnit 5
- Mockito
- MockMvc
- Postman

---

## 💡 Conceitos aplicados

Durante o desenvolvimento foram aplicadas diversas boas práticas, entre elas:

- Refatoração de código
- Clean Code
- SOLID
- Arquitetura em camadas
- DTO (Data Transfer Object)
- Command Pattern
- Strategy Pattern
- Chain of Responsibility
- Separação de responsabilidades
- Validações desacopladas
- Otimização de consultas com JPA
- Redução de código duplicado
- Baixo acoplamento e alta coesão

---

## 🧪 Testes automatizados

Os testes foram desenvolvidos utilizando **JUnit 5** e **Mockito**, contemplando diferentes camadas da aplicação.

Foram desenvolvidos testes para:

- regras de negócio;
- Services;
- Controllers;
- Validadores;
- MockMvc;
- Mockito;
- ArgumentCaptor;
- JacksonTester.

Também foram aplicadas boas práticas como o padrão **AAA (Arrange, Act e Assert)** para a correta organização dos cenários de teste.

---

## ⚙️ Configuração

Antes de executar o projeto, verifique e configure o arquivo `application.properties` com as suas variáveis de ambiente.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/adopet?createDatabaseIfNotExist=true
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.mail.host=smtp.example.com
spring.mail.port=587
spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_PASSWORD}
```

---

## ▶️ Executando a aplicação

```bash
git clone https://github.com/seu-usuario/adopet.git

cd adopet

./mvnw spring-boot:run
```

---

## 🧪 Executando os testes

```bash
./mvnw test
```

---

## 🎯 Objetivo do projeto

Este projeto foi desenvolvido para consolidar conhecimentos em Java e Spring Boot, colocando em prática técnicas voltadas à qualidade de software, organização do código e testes automatizados.

---

⭐ Se achou o projeto útil, deixe uma estrela no repositório!