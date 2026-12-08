# FOXHOUND // COMMAND CENTER

> Uma interface de comando tático inspirada no universo de Metal Gear, desenvolvida como projeto pessoal para aprofundar meus conhecimentos em React e TypeScript, explorando arquitetura frontend e integração com backend.

---

## Sobre o Projeto

**FOXHOUND // COMMAND CENTER** é um projeto de desenvolvimento pessoal inspirado na identidade visual e na atmosfera da franquia Metal Gear.

A proposta é criar um centro de comando militar fictício, no qual os usuários podem acessar diferentes seções, como registros de agentes, operações, inteligência e equipamentos.

Mais do que reproduzir uma interface, o principal objetivo do projeto é aprimorar meus conhecimentos práticos em **React e TypeScript**, trabalhando com arquitetura baseada em componentes, gerenciamento de estado, componentes reutilizáveis, roteamento, comunicação com APIs e manipulação de arquivos.

O projeto também conta com um backend desenvolvido em Java e Spring Boot, integrado a um banco de dados MySQL.

## Objetivos

- Aprofundar meus conhecimentos em React e sua arquitetura baseada em componentes.
- Praticar TypeScript e desenvolvimento com tipagem estática.
- Trabalhar com componentes reutilizáveis e estruturas organizadas no frontend.
- Compreender o gerenciamento de estado e o fluxo de dados entre componentes.
- Implementar a comunicação entre um frontend React e uma API REST.
- Praticar operações CRUD e integração com banco de dados.
- Trabalhar com upload de imagens e manipulação de arquivos.
- Desenvolver uma interface consistente e responsiva.

## Tecnologias

### Frontend

- **React** — desenvolvimento de interfaces baseadas em componentes.
- **TypeScript** — tipagem estática e melhor organização do código.
- **Vite** — ambiente de desenvolvimento e ferramenta de build.
- **React Router DOM** — navegação e gerenciamento de rotas.
- **Lucide React** — ícones da interface.
- **CSS** — estilização personalizada e efeitos visuais.

### Backend

- **Java** — desenvolvimento do backend.
- **Spring Boot** — desenvolvimento da API REST.
- **Spring Data JPA** — persistência de dados.
- **MySQL** — banco de dados relacional.
- **Gradle** — gerenciamento de dependências e automação de build.

## Principais Funcionalidades

### Centro de Comando

A interface principal funciona como o painel central do projeto, seguindo a identidade visual de um sistema de comando tático.

### Gerenciamento de Agentes

A seção Personnel permite o gerenciamento de agentes fictícios e suas respectivas informações.

As funcionalidades implementadas incluem:

- Listagem de registros de agentes.
- Cadastro de novos agentes.
- Edição de registros existentes.
- Exclusão de registros.
- Pesquisa e filtragem de agentes.
- Upload de imagens de perfil e detalhes.
- Exibição de informações dos agentes em uma tela de detalhes.
- Validação de formulários e pré-visualização de imagens.

### Integração com o Backend

O frontend se comunica com uma API REST desenvolvida em Spring Boot.

O backend é responsável pelo processamento dos dados dos agentes, execução das operações CRUD, armazenamento das informações no MySQL e gerenciamento das imagens enviadas.

### Outras Seções

A interface é organizada em diferentes módulos do centro de comando:

- Operations
- Personnel
- Intelligence
- Equipment
- Codec

Essas seções seguem a mesma identidade visual e oferecem espaço para futuras expansões do projeto.

## Identidade Visual

A interface utiliza como referência os terminais táticos e as telas de comunicação da franquia Metal Gear.

Algumas das principais escolhas visuais incluem:

- Fundos escuros.
- Paleta de cores monocromática em tons de verde.
- Tipografia monoespaçada.
- Elementos inspirados em terminais.
- Efeitos sutis de scanlines e CRT.
- Bordas finas e layouts geométricos.
- Elementos minimalistas na interface.

O objetivo foi criar uma interface que transmitisse a sensação de um verdadeiro sistema de comando, em vez de um painel administrativo convencional.

## Estrutura do Projeto

O projeto está dividido em duas aplicações: frontend e backend.

```text
FOXHOUND-COMMAND-CENTER/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── types/
│   │   └── ...
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
└── backend/
    ├── src/
    │   └── main/
    │       ├── java/
    │       └── resources/
    ├── build.gradle
    └── ...
```

*Observação: A estrutura acima representa a organização principal da aplicação. Os nomes das pastas podem variar de acordo com a implementação atual.*

## Como Executar o Projeto

### Requisitos

Certifique-se de ter instalado:

- Node.js e npm.
- Java 17 ou versão compatível configurada para o backend.
- MySQL.
- Git.

### 1. Clone o repositório

```bash
git clone https://github.com/abevitor/metalgear.git
cd metalgear
```

### 2. Configure o banco de dados

Crie um banco de dados MySQL:

```sql
CREATE DATABASE foxhound_db;
```

Configure a conexão com o banco de dados nas configurações da aplicação backend.

O backend utiliza as seguintes variáveis de ambiente para as credenciais do banco:

```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "SUA_SENHA_MYSQL"
```

Substitua os valores pelas suas credenciais locais do MySQL.

### 3. Execute o backend

Abra um terminal na pasta do backend:

```powershell
cd backend
.\gradlew bootRun
```

O backend será executado em:

```text
http://localhost:8081
```

### 4. Execute o frontend

Abra outro terminal na pasta do frontend:

```bash
npm install
npm run dev
```

O Vite exibirá o endereço local de desenvolvimento no terminal, geralmente:

```text
http://localhost:5173
```

## API

O módulo de gerenciamento de agentes se comunica com o seguinte endpoint base:

```text
/api/personnel
```

A API oferece suporte às principais operações CRUD:

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/personnel` | Recuperar todos os registros de agentes |
| GET | `/api/personnel/{id}` | Recuperar um registro específico |
| POST | `/api/personnel` | Cadastrar um novo agente |
| PUT | `/api/personnel/{id}` | Atualizar um registro existente |
| DELETE | `/api/personnel/{id}` | Excluir um registro |

O upload de imagens é realizado pelo backend, e os arquivos são disponibilizados por meio do endpoint:

```text
/api/uploads/personnel/
```

## O que Aprendi

Este projeto tem sido uma oportunidade de ir além dos exemplos básicos de React e trabalhar no desenvolvimento de uma aplicação mais completa.

Entre os principais conceitos que venho praticando estão:

- Desenvolvimento de componentes reutilizáveis.
- Organização de aplicações React em páginas, layouts e componentes.
- Utilização de TypeScript para definir estruturas de dados e propriedades de componentes.
- Gerenciamento de estados e interações com o usuário.
- Trabalho com formulários, validações e envio de arquivos.
- Comunicação com APIs REST.
- Tratamento de requisições assíncronas e estados de carregamento.
- Integração de aplicações frontend com um backend Java.
- Persistência de dados utilizando Spring Boot, JPA e MySQL.

## Melhorias Futuras

O projeto continua em desenvolvimento. Algumas das melhorias e funcionalidades que pretendo explorar incluem:

- Exibir informações dinâmicas no painel principal do centro de comando.
- Expandir as funcionalidades dos módulos Operations e Intelligence.
- Melhorar a responsividade em diferentes tamanhos de tela.
- Adicionar testes automatizados.
- Aprimorar as validações da API e o tratamento de erros.
- Melhorar a documentação e implementar o deploy da aplicação.

## Autor

**Vitor Abe Prates**

- GitHub: [@abevitor](https://github.com/abevitor)
- LinkedIn: [linkedin.com/in/abevitor](https://linkedin.com/in/abevitor)

---

Este projeto está sendo desenvolvido para fins educacionais e de aprendizado pessoal. Metal Gear e toda a sua propriedade intelectual relacionada pertencem aos seus respectivos proprietários.
