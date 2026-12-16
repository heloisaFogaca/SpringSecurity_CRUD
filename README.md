# CRUD com Spring Security e JWT

API REST de usuários com autenticação por **JWT armazenado em cookie**, usando Spring Security. Além do CRUD, permite trocar senha, ativar ou desativar usuários e anexar arquivos ao cadastro.

## Tecnologias

![Java](https://img.shields.io/badge/Java_17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.1-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

- Java 17 e Spring Boot 3
- Spring Security com filtro de autenticação próprio
- `java-jwt` (Auth0) para gerar e validar tokens
- Spring Data JPA, MySQL, Lombok e ModelMapper

## Como funciona a autenticação

1. `POST /auth/login` recebe usuário e senha e valida com o `AuthenticationManager`
2. Se estiver tudo certo, gera um JWT e devolve num cookie `JWT` (válido por 5 minutos)
3. O `FiltroAutenticacao` lê esse cookie em cada requisição e autentica o usuário no contexto do Spring Security
4. `POST /logout` remove o cookie

Apenas `POST /auth/login` é público. Todas as outras rotas exigem estar autenticado, e a sessão é stateless.

Classes principais: `SecurityConfig`, `FiltroAutenticacao`, `JwtUtil`, `CookieUtil`, `AutenticacaoService` e `UserDetailsEntity`.

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/auth/login` | Faz login e gera o cookie com o JWT |
| `POST` | `/logout` | Encerra a sessão |
| `POST` | `/user` | Cria usuário |
| `PUT` | `/user` | Edita usuário |
| `GET` | `/user` | Lista usuários |
| `GET` | `/user/{id}` | Busca usuário (404 se não existir) |
| `DELETE` | `/user/{id}` | Exclui usuário |
| `POST` | `/user/password/{id}?password=` | Altera a senha (guardada com BCrypt) |
| `POST` | `/user/status/{id}?status=` | Ativa ou desativa o usuário |
| `POST` | `/user/cadastrar` | Atualiza usuário enviando um arquivo (multipart) |

## Como rodar

Pré-requisitos: Java 17 e MySQL rodando em `localhost:3306` (usuário e senha `root`, ou ajuste em `application.properties`).

Se você tiver Docker, dá para subir o MySQL com um comando:

```bash
docker compose up -d
```

Depois, rode a aplicação:

```bash
./mvnw spring-boot:run
```

O banco `db_sistemaCRUD` é criado automaticamente e a API sobe em `http://localhost:8086`.

---

Desenvolvido por [Heloísa Fogaça](https://github.com/heloisaFogaca).
