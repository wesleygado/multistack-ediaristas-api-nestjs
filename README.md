<p align="center">
  <img src="https://nestjs.com/img/logo-small.svg" width="90" alt="NestJS" />
</p>

<h1 align="center">E-Diaristas API · NestJS</h1>

<p align="center">
  API REST da plataforma <strong>E-Diaristas</strong>, que conecta clientes a diaristas para serviços de limpeza residencial,<br/>
  desenvolvida como projeto-base da <strong>Imersão Multi-Stack da TreinaWeb</strong>.
</p>

<p align="center">
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-9-E0234E?logo=nestjs&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-4.7-3178C6?logo=typescript&logoColor=white" />
  <img alt="TypeORM" src="https://img.shields.io/badge/TypeORM-0.3-FE0803" />
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white" />
  <img alt="JWT" src="https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens" />
</p>

---

## 👨‍🏫 Autoria

> **Esta API foi idealizada, desenvolvida e ensinada por [Wesley Gado](https://github.com/wesleygado), docente da TreinaWeb.**
>
> Wesley Gado é o **autor e desenvolvedor** de todo o código deste projeto e o **professor responsável** pelo módulo de NestJS da Imersão Multi-Stack. A API foi construída aula a aula, ao vivo, como material didático para os alunos da imersão. **Não se trata de um projeto de estudante**: é a implementação de referência criada pelo próprio instrutor, que os alunos usam como guia para construir a sua.

| Papel | Responsável |
| --- | --- |
| Autor e desenvolvedor da API | **Wesley Gado** |
| Docente / instrutor do curso | **Wesley Gado** |
| Instituição | [TreinaWeb](https://www.treinaweb.com.br) · Imersão Multi-Stack |

Todos os commits do histórico do projeto (de setembro de 2022 a março de 2023) são de autoria de Wesley Gado.

---

## 📌 Sobre o projeto

O **E-Diaristas** é uma plataforma de contratação de diárias de limpeza. O **cliente** informa o CEP, verifica se há diaristas atendendo a região, escolhe o serviço, agenda e paga a diária. Os **diaristas** cadastram as cidades em que atendem, consultam oportunidades e se candidatam. Um processo automático escolhe o melhor candidato com base em **reputação e distância**. Depois do atendimento, o cliente confirma a presença e as duas partes se avaliam.

Na Imersão Multi-Stack, o mesmo produto é construído em várias tecnologias. Este repositório contém a versão **back-end em Node.js com NestJS**, que é consumida pelos front-ends web e mobile da imersão.

### Principais funcionalidades

- **Cadastro de usuários** (cliente ou diarista), com validação de CPF, e-mail único, idade mínima, força de senha e chave PIX, além de upload de foto de perfil e de documento para a **AWS S3**.
- **Autenticação JWT** com *access token*, *refresh token* e *logout* com blacklist de tokens.
- **Controle de acesso por perfil** (`CLIENTE` / `DIARISTA`) via `RolesGuard` e decorator `@Roles`.
- **Busca de diaristas por CEP** e verificação de disponibilidade de atendimento na região.
- **Consulta de endereço** pelo **ViaCEP** e de cidades pelo **IBGE**.
- **Agendamento de diárias**, com cálculo de valor por cômodo, validação de horário, duração e serviço.
- **Pagamento com cartão** integrado ao **Pagar.me** (transação e estorno).
- **Candidatura de diaristas** e listagem de **oportunidades** compatíveis com as cidades atendidas.
- **Seleção automática do melhor diarista** por um índice que combina reputação e distância (**Google Distance Matrix**).
- **Tarefas agendadas (cron)** para selecionar diaristas e cancelar (com reembolso) diárias sem candidatos.
- **Confirmação de presença**, **avaliações** e atualização de reputação via eventos (`@nestjs/event-emitter`).
- **Recuperação de senha** por e-mail (Mailgun + templates Handlebars).
- Respostas com **HATEOAS**: os recursos retornam os links das ações disponíveis para o usuário.

---

## 🧱 Stack e bibliotecas

| Camada | Tecnologias |
| --- | --- |
| Framework | NestJS 9, TypeScript 4.7 |
| Persistência | TypeORM 0.3, MySQL (`mysql2`), migrations, `SnakeNamingStrategy` |
| Autenticação | `@nestjs/passport`, `passport-jwt`, `@nestjs/jwt`, `bcrypt` |
| Validação | `class-validator`, `class-transformer` e validadores customizados |
| Upload | `multer`, `multer-s3`, AWS SDK (S3) |
| E-mail | `@nestjs-modules/mailer`, `nodemailer`, Handlebars |
| Agendamento e eventos | `@nestjs/schedule`, `@nestjs/event-emitter` |
| HATEOAS | `nestjs-url-generator` |
| Integrações externas | ViaCEP, IBGE, Google Distance Matrix, Pagar.me |
| Qualidade | ESLint, Prettier, Jest, Supertest |

---

## 🗂️ Estrutura do código

```
src/
├── api/                      # Módulos de domínio (controllers, services, DTOs, entities, mappers)
│   ├── usuarios/             # Cadastro, atualização e upload de fotos
│   ├── diaristas/            # Busca por CEP e disponibilidade
│   ├── diarias/              # Agendamento, listagem e cancelamento
│   ├── pagamentos/           # Pagamento e listagem de pagamentos
│   ├── candidaturas/         # Candidatura do diarista a uma diária
│   ├── oportunidades/        # Diárias disponíveis para o diarista
│   ├── confirmacao-presenca/ # Confirmação do atendimento pelo cliente
│   ├── avaliacoes/           # Avaliação entre cliente e diarista
│   ├── cidades-atendidas/    # Cidades atendidas pelo diarista
│   ├── endereco-diarista/    # Endereço do diarista
│   ├── consulta-endereco/    # Consulta de CEP
│   ├── servicos/             # Catálogo de serviços
│   ├── password-reset/       # Recuperação de senha
│   └── me/                   # Dados do usuário autenticado
├── auth/                     # JWT, refresh, logout, guards, decorators e blacklist de tokens
├── core/
│   ├── hateoas/              # Geração de links HATEOAS
│   ├── services/             # IBGE, Distance Matrix, índice do diarista, Pagar.me, e-mail
│   ├── tasks/                # Jobs agendados (cron)
│   ├── events/               # Eventos de domínio (nova avaliação)
│   └── validators/           # Regras de negócio e validadores customizados
├── database/                 # Configuração do TypeORM e migrations
└── main.ts
```

O projeto segue uma arquitetura modular em camadas: **Controller → Service → Repository**, com **DTOs** de entrada e saída, **mappers** para converter entidades em respostas e **validators** isolados para as regras de negócio.

---

## 🔗 Endpoints

`GET /api` é o ponto de entrada e retorna os links HATEOAS iniciais.

| Método | Rota | Acesso | Descrição |
| --- | --- | --- | --- |
| `POST` | `/auth/token` | Público | Login (gera access e refresh token) |
| `POST` | `/auth/refresh` | Público | Renova o access token |
| `POST` | `/auth/logout` | Público | Invalida o refresh token |
| `GET` | `/api/me` | Autenticado | Dados do usuário logado |
| `POST` | `/api/usuarios` | Público | Cadastro de usuário (com documento) |
| `PUT` | `/api/usuarios` | Autenticado | Atualiza os dados do usuário |
| `POST` | `/api/usuarios/foto` | Autenticado | Atualiza a foto de perfil |
| `GET` / `PUT` | `/api/usuarios/endereco` | Diarista | Consulta ou atualiza o endereço do diarista |
| `GET` / `PUT` | `/api/usuarios/cidades-atendidas` | Diarista | Consulta ou atualiza as cidades atendidas |
| `GET` | `/api/diaristas/localidades?cep=` | Público | Diaristas que atendem o CEP |
| `GET` | `/api/diaristas/disponibilidade?cep=` | Público | Verifica se há atendimento no CEP |
| `GET` | `/api/enderecos?cep=` | Público | Consulta de endereço (ViaCEP) |
| `GET` | `/api/servicos` | Público | Lista os serviços disponíveis |
| `POST` | `/api/diarias` | Cliente | Agenda uma diária |
| `GET` | `/api/diarias` | Autenticado | Lista as diárias do usuário |
| `GET` | `/api/diarias/:id` | Autenticado | Detalha uma diária |
| `PATCH` | `/api/diarias/:id/cancelar` | Autenticado | Cancela uma diária |
| `POST` | `/api/diarias/:id/pagar` | Cliente | Paga a diária (Pagar.me) |
| `POST` | `/api/diarias/:id/candidatar` | Diarista | Candidata-se a uma diária |
| `PATCH` | `/api/diarias/:id/confirmar-presenca` | Cliente | Confirma o atendimento |
| `PATCH` | `/api/diarias/:id/avaliacao` | Autenticado | Avalia a diária |
| `GET` | `/api/oportunidades` | Diarista | Oportunidades disponíveis |
| `GET` | `/api/pagamentos` | Diarista | Pagamentos recebidos |
| `POST` | `/api/recuperar-senha` | Público | Solicita a recuperação de senha |
| `POST` | `/api/recuperar-senha/confirm` | Público | Define a nova senha |

### Ciclo de vida de uma diária

```
SEM_PAGAMENTO ─► PAGO ─► CONFIRMADO ─► CONCLUIDO ─► AVALIADO ─► TRANSFERIDO
                   │
                   └──► CANCELADO (sem candidatos ou cancelada; estorno automático se paga)
```

### Seleção automática do diarista

Uma tarefa agendada percorre as diárias pagas que já têm candidatos e calcula, para cada um, o índice:

```
índice = (reputação − distância_em_km / 10) / 2
```

A distância entre o CEP do diarista e o CEP do atendimento vem da **Google Distance Matrix API**. O candidato com o maior índice é escolhido e a diária passa para `CONFIRMADO`. Outra tarefa cancela e estorna as diárias que não receberam candidatos a tempo.

---

## ⚙️ Como executar

### Pré-requisitos

- Node.js 16 ou superior
- MySQL 8
- Credenciais das integrações: AWS S3, Pagar.me, Google Maps e Mailgun

### 1. Obter o código

A branch `main` traz apenas esta documentação. O código está organizado em **branches semanais**. Para a versão final, use a última semana:

```bash
git clone https://github.com/treinaweb/multistack-ediaristas-api-nestjs.git
cd multistack-ediaristas-api-nestjs
git checkout semana28
npm install
```

### 2. Variáveis de ambiente

Crie um arquivo `.env.dev` na raiz do projeto:

```env
PORT=8000

# Banco de dados
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=root
DATABASE_PASS=senha
DATABASE_NAME=ediaristas

# AWS S3 (upload de fotos e documentos)
REGION=
ACCESS_KEY_ID=
SECRET_ACCESS_KEY=
BUCKET=

# Integrações
API_KEY=            # Google Distance Matrix
API_KEY_PAGARME=    # Pagar.me

# E-mail (Mailgun SMTP)
MAILGUN_USERNAME=
MAILGUN_PASSWORD=
```

### 3. Banco de dados

```bash
npm run typeorm:run                          # aplica as migrations
npm run typeorm:migrate --name=NomeMigration # gera uma nova migration
npm run typeorm:revert                       # desfaz a última migration
```

### 4. Subir a aplicação

```bash
npm run start:dev    # desenvolvimento (watch)
npm run build        # build de produção
npm run start:prod   # executa o build
```

### Outros scripts

```bash
npm run lint      # ESLint
npm run format    # Prettier
npm run test      # testes unitários
npm run test:e2e  # testes end-to-end
```

---

## 📅 Código por semana da imersão

Cada branch corresponde ao estado do código ao fim de uma semana de aulas, o que permite acompanhar a evolução da API passo a passo.

| Semana | Código | Download |
| ------ | ------ | ------ |
| 11 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana11) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana11.zip) |
| 12 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana12) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana12.zip) |
| 13 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana13) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana13.zip) |
| 14 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana14) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana14.zip) |
| 16 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana16) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana16.zip) |
| 17 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana17) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana17.zip) |
| 18 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana18) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana18.zip) |
| 19 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana19) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana19.zip) |
| 20 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana20) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana20.zip) |
| 21 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana21) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana21.zip) |
| 22 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana22) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana22.zip) |
| 23 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana23) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana23.zip) |
| 25 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana25) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana25.zip) |
| 26 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana26) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana26.zip) |
| 27 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana27) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana27.zip) |
| 28 | [Visualizar](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/tree/semana28) | [Download](https://github.com/treinaweb/multistack-ediaristas-api-nestjs/archive/refs/heads/semana28.zip) |

---

<p align="center">
  Desenvolvido e ensinado por <strong><a href="https://github.com/wesleygado">Wesley Gado</a></strong>, docente da TreinaWeb · Imersão Multi-Stack
</p>
