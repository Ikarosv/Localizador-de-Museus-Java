# 🏛️ Localizador de Museus (Java)

API em Java e Spring Boot para localizar museus e consultar tipos de acervo.

## Por onde começar

- [src/main/java/com/betrybe/museumfinder/controller/MuseumController.java](./src/main/java/com/betrybe/museumfinder/controller/MuseumController.java)
- [src/main/java/com/betrybe/museumfinder/controller/CollectionTypeController.java](./src/main/java/com/betrybe/museumfinder/controller/CollectionTypeController.java)

## Sugestão de validação

Mostrar uma consulta por localização e a resposta quando nenhum museu é encontrado.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)

Este projeto é uma **API REST** desenvolvida em Java com Spring Boot que facilita a busca por museus baseada em sua localização. A aplicação permite encontrar museus próximos utilizando coordenadas geográficas ou consultas por cidade, utilizando dados históricos do Cadastro Nacional de Museus.

## 📋 Índice

- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Pré-requisitos](#-pré-requisitos)
- [Como Executar o Projeto](#-como-executar-o-projeto)
  - [Via Maven (Local)](#via-maven-local)
  - [Via Docker](#via-docker)
- [Endpoints da API](#-endpoints-da-api)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Contribuição](#-contribuição)

## 🚀 Funcionalidades

- **Cadastro de Museus:** Criação e gerenciamento de registros de museus.
- **Busca por Localização:** Encontrar museus mais próximos com base em latitude e longitude.
- **Consulta por Cidade:** Listar museus disponíveis em uma cidade específica.
- **Validação de Dados:** Tratamento de erros e exceções para garantir a integridade das consultas.

## 🛠 Tecnologias Utilizadas

- **Java 17+**: Linguagem principal do projeto.
- **Spring Boot 3**: Framework para criação da API REST.
  - *Spring Web*: Para construção dos endpoints.
  - *Spring Boot Actuator*: Para monitoramento (opcional).
- **Maven**: Gerenciador de dependências e build.
- **Docker**: Para containerização da aplicação.

## 📦 Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:

* [Java JDK 17+](https://adoptium.net/)
* [Maven](https://maven.apache.org/)
* [Docker](https://www.docker.com/) (Opcional, caso queira rodar via container)

## 🏃 Como Executar o Projeto

### Passo 1: Clonar o repositório

```bash
git clone [https://github.com/Ikarosv/Localizador-de-Museus-Java.git](https://github.com/Ikarosv/Localizador-de-Museus-Java.git)
cd Localizador-de-Museus-Java
```

### Via Maven (Local)
Para rodar a aplicação diretamente no seu terminal:
1. Compile o projeto:
   ```bash
   ./mvnw clean package
   ```
2. Execute a aplicação:
   ```bash
   ./mvnw spring-boot:run
   ```
A aplicação estará disponível em ```http://localhost:8080```.
### Via Docker
Como o projeto já possui um Dockerfile, você pode executá-lo em um container isolado:
1. Construa a imagem Docker:
   ```bash
   docker build -t localizador-museus .
   ```
2. Execute o container:
   ```bash
   docker run -p 8080:8080 localizador-museus
   ```
### 📍 Endpoints da API
Aqui estão os principais exemplos de rotas disponíveis:
| Método | Enpoint                        | Descrição                                             | Retorno                        |
|--------|--------------------------------|-------------------------------------------------------|--------------------------------|
| POST   | /museums                       | Cria um Museu                                         | Museu criado                   |
| GET    | /museums/closest               | Pega o museu mais próximo                             | O museu mais próximo           |
| GET    | /collections/count/{typesList} | Conta o número de museus com um certo tipo de coleção | O número de museus encontrados |

Dica: Utilize ferramentas como Postman ou Insomnia para testar as requisições.

### 📂 Estrutura do Projeto
A estrutura de diretórios segue o padrão Maven/Spring Boot:

```
Localizador-de-Museus-Java/
├── src/
│   ├── main/
│   │   ├── java/com/betrybe/museumfinder    # Código fonte (Controllers, Services, Models)
│   └── └── resources/                       # MockDB
├── Dockerfile                               # Configuração da imagem Docker
├── pom.xml                                  # Dependências do Maven
└── README.md                                # Documentação do projeto
```

### 🤝 Contribuição
Contribuições são bem-vindas! Siga os passos abaixo:
1. Faça um fork do projeto.
2. Crie uma nova branch (git checkout -b feature/minha-feature).
3. Commit suas mudanças (git commit -m 'Adiciona nova feature').
4. Faça o push para a branch (git push origin feature/minha-feature).
5. Abra um Pull Request.
