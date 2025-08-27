# PitchLab — Desafio Técnico Fullstack Pleno

Miniaplicação de ideação colaborativa com **chat em tempo real**, **ideias votáveis** e **assistente de IA** (via **Groq**) para **resumo**, **tags** e **pitch** gerados a partir da conversa.

**Prazo:** **2 dias corridos (48 horas) a partir do recebimento do desafio.**
**Objetivo:** avaliar profundidade técnica, qualidade de engenharia e boas práticas.

---

## 1) Escopo Funcional

**Obrigatório**

* **Salas**: criar, listar e ingressar.
* **Mensagens**: troca em tempo real por sala, com persistência.
* **Ideias**: derivadas da conversa (ou texto livre), com **voto** (+1) em tempo real.
* **IA (Groq)**:

  * **Resumo** das últimas mensagens de uma sala.
  * **Tags sugeridas** (3–5).
  * **Pitch** curto (estruturado).
* **Front-end**: visão de salas; visão de sala com chat e painel de ideias; botões para acionar IA.

**Autenticação**

* Mínima (identificação por nome) **ou** JWT simples (**diferencial**).

**Critérios de aceite**

* Mensagem enviada → refletida **imediatamente** aos participantes e **persistida**.
* Ideia criada → exibida em tempo real e **persistida**.
* Voto em ideia → pontuação atualizada em tempo real.
* Ações de IA → respostas **úteis**, **consistentes** e **armazenadas** (mensagem de assistente e/ou campo dedicado).

---

## 2) Arquitetura & Stack

**Back-end (API)**

* Node.js, TypeScript, **Express** (REST), **Socket.IO** (tempo real).
* **Prisma** + **PostgreSQL**.
* Validação de entrada (ex.: Zod ou equivalente).
* Testes com **Vitest** (opcional).

**Front-end (APP)**

* **Next.js** (App Router ou Pages) + **Tailwind CSS**.
* **Socket.IO Client**; gestão de estado a seu critério.

**IA**

* **Groq** com **modelo gratuito** disponível.
* A **chave** deve permanecer **exclusivamente no back-end**.

**Infra**

* Dockerfiles em `/api` e `/app`.
* **Compose apenas do Postgres** para desenvolvimento rápido (ver seção 10).

**Compartilhamento de pacotes**

* **Opcional**: você pode criar `/packages` (tipos/contratos/utilitários).
* **Não é obrigatório**; o repositório pode ser **totalmente isolado** entre back e front.

---

## 3) Modelagem de Dados

A base contempla, conceitualmente:

* **Usuário**, **Sala**, **Mensagem**, **Ideia**, **Tag** e associação de **tags por mensagem**.
* Papel da mensagem (**usuário/assistente**) para registrar saídas da IA.
* Ideias vinculadas à sala, com **pontuação** de votos.

> Um arquivo **exemplo** de modelagem já está em `schema.prisma` — ele é **sugestão** e pode ser **adaptado** às suas decisões.

---

## 4) API & Tempo Real

**Rotas mínimas (nível conceitual)**

* **Salas**: criação e listagem.
* **Mensagens por sala**: listagem **paginada** (cursor recomendado) e criação; opção de acionar IA ao criar.
* **Ideias**: criação e voto.
* **IA**: ações de **resumo**, **tags** e **pitch**.

**Eventos Socket.IO esperados**

* Entrada em sala, **nova mensagem**, **digitando** (desejável), **nova ideia**, **voto em ideia**, **novo resumo**.

**Requisitos não funcionais**

* **CORS** restrito ao domínio do APP (dev e produção).
* Tratamento consistente de **erros** e **códigos HTTP**.
* **Paginação por cursor** no histórico de mensagens.
* Endpoint de **saúde**.

---

## 5) Configuração & Ambientes

**Variáveis de ambiente – API**
`PORT`, `APP_ORIGIN`, `DATABASE_URL`, `GROQ_API_KEY`, `GROQ_MODEL`.

**Variáveis de ambiente – APP**
`NEXT_PUBLIC_API_URL`.

**Políticas**

* **Não** publique segredos.
* Forneça **`.env.example`** em **/api** e **/app** com placeholders e instruções claras.

---

## 6) Integração com IA (Groq)

* Utilize um **modelo gratuito** disponível.
* Chame a IA **no back-end** e registre as respostas de forma **auditável** (mensagem de assistente e/ou campos dedicados).
* **Rate limiting** nas rotas de IA é considerado **diferencial**.

---

## 7) Qualidade, Segurança e Operação

**Qualidade**

* Tipagem consistente; separação de camadas; nomenclatura clara.
* Validações reutilizáveis; documentação objetiva de decisões e trade-offs.

**Segurança**

* Sanitização de entrada; CORS restrito; logs sem dados sensíveis.
* Segredos via variáveis de ambiente; nunca no cliente.

**Operação**

* Logs estruturados; health-check; aplicação confiável de migrações.
* Scripts previsíveis de desenvolvimento e produção (12-Factor).

---

## 8) Testes

* **Unidades**: serviços e repositórios (mocks quando fizer sentido).
* **Integração**: ao menos um fluxo essencial (ex.: criar mensagem → broadcast).
* Valoriza-se **utilidade** e **relevância** dos testes.

---

## 9) Execução Local (sem Docker)

* Configure envs em **/api** e **/app** conforme os exemplos.
* Garanta um Postgres local acessível e aplique as **migrações do Prisma**.
* Inicie **API** e **APP** separadamente, apontando o APP para a API via `NEXT_PUBLIC_API_URL`.

---

## 10) Execução com Docker — Somente Postgres

Para facilitar o desenvolvimento sem instalar o banco localmente:

* Há um **arquivo de Compose exclusivo do Postgres** disponível no repositório.
* **Passos de uso:**

  1. Inicie o serviço do banco com o Compose de Postgres disponibilizado.
  2. Ajuste a `DATABASE_URL` na API para apontar ao host e porta configurados.
  3. Gere o client e aplique as **migrações do Prisma**.
  4. Desenvolva normalmente com a API e o APP apontando para esse banco.
  5. Encerre o serviço quando não estiver usando e, se necessário, limpe o volume para reiniciar do zero.

> O Compose do banco é destinado **somente ao desenvolvimento local**. Para produção, utilize uma instância gerenciada ou reforce segurança, backup e observabilidade.

---

## 11) Entregáveis

Inclua no repositório:

* **README** (este), atualizado com detalhes da sua implementação.
* **`/api/.env.example` e `/app/.env.example`** (sem segredos).
* **`schema.prisma`** (exemplo inicial + suas adaptações) e **migrations**.
* Scripts de desenvolvimento/produção claros para API e APP.
* (Opcional) Coleção Postman/Insomnia ou `.http`.
* (Opcional) Capturas/GIF demonstrando o fluxo principal.

**Entrega:** envie o link do repositório; conceda acesso se privado.

---

## 12) Critérios de Avaliação

| Critério                                                 | Peso |
| -------------------------------------------------------- | ---- |
| Funcional (tempo real + IA + CRUD)                       | 30%  |
| Qualidade de código (TS, arquitetura, padrões)           | 20%  |
| Modelagem & Prisma (relações, migrações, consistência)   | 15%  |
| API & Segurança (validação, erros, 12-factor)            | 10%  |
| Documentação & DX (README, scripts, envs)                | 10%  |
| Testes (utilidade e pertinência)                         | 10%  |
| Observabilidade/Operação (logs, health, start confiável) | 5%   |

**Diferenciais:** JWT simples; paginação por cursor robusta; rate limiting em `/ai/*`; CI básica; lint/prettier; hooks de commit.

---

## 13) Roadmap Sugerido (48h)

**Dia 1**

* Configuração do repositório; Postgres via Compose; Prisma a partir do schema base.
* API: rotas e eventos mínimos; persistência de mensagens/ideias; tempo real funcional.
* APP: fluxo de salas; tela de sala com chat e painel de ideias.

**Dia 2**

* Integração Groq (resumo, tags, pitch) com persistência.
* Paginação de mensagens; indicador “digitando…”.
* Fortalecer validações, CORS, health-check; revisar README e `.env.example`.
* (Tempo extra) testes essenciais e melhorias de DX.

---

## 14) FAQ

**Preciso compartilhar pacotes entre back e front?**
Não. É **opcional**; utilize se agregar valor (ex.: tipos e contratos).

**O schema Prisma é obrigatório tal como fornecido?**
Não. Ele é uma **sugestão inicial**; adapte conforme suas decisões.

**Preciso de autenticação completa?**
Não. Identificação simples basta; **JWT** é diferencial.

**Qual modelo Groq devo usar?**
Qualquer **modelo gratuito** disponível que atenda ao escopo; documente a escolha.

---

**Boa construção!** Foque em clareza, confiabilidade e qualidade para demonstrar domínio fullstack com tempo real e IA.
