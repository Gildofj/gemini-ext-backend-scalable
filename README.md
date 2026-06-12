# Backend Scalable Extension for Gemini CLI / Antigravity

[![Gemini CLI Extension](https://img.shields.io/badge/Gemini%20CLI-Extension-blueviolet)](https://github.com/google/gemini-cli)
[![Antigravity](https://img.shields.io/badge/Antigravity-Compatible-brightgreen)](https://github.com/google/gemini-cli)
[![Architecture](https://img.shields.io/badge/Architecture-Hexagonal%20%2F%20Clean-orange)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

Uma extensão inovadora e ultra-robusta para o **Gemini CLI** e **Antigravity CLI** projetada para inicializar projetos backend modernos, altamente escaláveis e manuteníveis. Mais do que apenas um gerador de código (scaffolding), esta extensão injeta uma **Sandbox de IA Local de Alta Performance** integrada a uma equipe de agentes dedicados ao ciclo de vida do seu novo projeto.

---

## 💡 A Ideia Central

Manter os padrões arquiteturais de **Ports & Adapters (Arquitetura Hexagonal)** e garantir a qualidade de código em equipes ou no desenvolvimento solo é um desafio constante. 

Esta extensão resolve isso em duas frentes:
1. **Arquitetura Impecável:** Estrutura um projeto backend em camadas isoladas onde o domínio e as regras de negócio são completamente puros e desacoplados de frameworks, bancos de dados ou drivers de terceiros.
2. **Governança por Multi-Agentes de IA:** Insere uma Sandbox de IA (`.gemini/`) local exclusiva no projeto gerado. Essa sandbox contém um time completo de agentes especializados com nomes personalizados dinamicamente baseados no nome do seu projeto, trabalhando em um pipeline rígido e automatizado de desenvolvimento, revisão e testes.

---

## 🛠️ Arquitetura do Projeto Gerado

O subagente `backend-setup` cria uma estrutura de diretórios rigorosa de acordo com a Arquitetura Hexagonal:

```text
meu-projeto/
├── GEMINI.md                    # Manual de governança e pipeline de IA do projeto
├── .gemini/                     # Sandbox de agentes locais de IA
│   └── agents/
│       ├── meu_projeto_architect.md
│       ├── meu_projeto_developer.md
│       ├── meu_projeto_reviewer_code_quality.md
│       ├── meu_projeto_reviewer_security.md
│       ├── meu_projeto_reviewer_performance.md
│       └── meu_projeto_qa.md
├── src/
│   ├── domain/                  # Coração da aplicação (Sem dependências externas)
│   │   ├── entities/            # Entidades de negócio puras
│   │   ├── usecases/            # Regras e fluxos de aplicação
│   │   └── ports/               # Interfaces e contratos
│   │       ├── inbound/         # Casos de uso expostos (Interfaces de entrada)
│   │       └── outbound/        # Interfaces de bancos, mensageria, etc. (Saída)
│   ├── adapters/                # Implementações concretas de infraestrutura
│   │   ├── inbound/             # Controllers HTTP, Rotas Express/FastAPI, Listeners
│   │   └── outbound/            # Repositórios SQL/NoSQL, Clientes HTTP, Publishers
│   └── config/                  # Configurações globais, DI (Injeção de Dependências) e Env
├── package.json                 # Esqueleto de dependências (ex: Node/TS/Prisma/Vitest)
└── tsconfig.json                # Configuração estrita de compilação TypeScript
```

---

## 🤖 O Pipeline Mandatório de IA (`GEMINI.md`)

O grande diferencial desta extensão é o arquivo de governança `GEMINI.md` gerado na raiz do novo projeto backend. Ele força o agente principal do Gemini CLI a atuar como um **Gerente de Orquestração** que coordena de forma estrita o seguinte fluxo:

1. 📐 **Planejamento (`@<nome_projeto>_architect`):** Analisa a tarefa solicitada e modela o domínio (usecases, ports) e adaptadores. O pipeline é pausado e exige a confirmação explícita do usuário antes de prosseguir.
2. 💻 **Desenvolvimento (`@<nome_projeto>_developer`):** Implementa a feature seguindo o plano aprovado, garantindo tipagem estrita, tratamento de erro seguro e barreiras de isolamento hexagonal.
3. 🔍 **Revisão Tripla (Reviewers):**
   - **`@<nome_projeto>_reviewer_code_quality`:** Garante conformidade com SOLID, DRY e limitação hexagonal.
   - **`@<nome_projeto>_reviewer_security`:** Audita contra vulnerabilidades OWASP Top 10 e vazamentos de stacktraces/segredos.
   - **`@<nome_projeto>_reviewer_performance`:** Audita queries do banco, N+1 queries, pooling de conexão e concorrência.
   - *Nota: Qualquer reprovação faz o código retornar para o Desenvolvedor para correção automática.*
4. 🧪 **Testes e Cobertura (`@<nome_projeto>_qa`):** Escreve testes unitários e de integração (usando Vitest/Supertest) e executa o runner para confirmar 100% de sucesso e alta cobertura.

---

## 🚀 Como Instalar a Extensão

Como uma extensão nativa do Gemini CLI/Antigravity, você pode cloná-la ou adicioná-la à pasta de extensões globais do seu ambiente local:

### Instalação Local/Desenvolvimento

```bash
# Clone o repositório em sua máquina
git clone https://github.com/Gildofj/gemini-ext-backend-scalable.git

# Acesse o diretório
cd gemini-ext-backend-scalable
```

Adicione o caminho deste repositório na lista de extensões ou referências do seu `gemini-cli`/`antigravity` global (ou use como uma extensão de workspace para o Gemini CLI local).

---

## 💻 Como Usar

Com a extensão instalada global ou localmente no Gemini CLI, invoque o subagente responsável pela geração de infraestrutura:

```bash
gemini-cli invoke backend-setup
```

Ou através do **Antigravity CLI**:

```bash
antigravity invoke backend-setup
```

### O que acontece a seguir?
1. O subagente perguntará a pasta de destino do novo projeto (padrão: `./backend-project`).
2. O subagente extrairá o nome da pasta (ex: `my-api`), normalizará para `my_api`, e criará todos os arquivos de arquitetura de software base.
3. A Sandbox local com agentes de IA personalizados (`@my_api_architect`, `@my_api_developer`, etc.) será gerada em `.gemini/agents/`.
4. O arquivo `GEMINI.md` de governança será gerado, e a partir desse momento, as IAs trabalharão em sincronia e harmonia no desenvolvimento contínuo da sua API!

---

## 🛠️ Tecnologias de Referência Geradas (Default)
- **Runtime:** Node.js com TypeScript de alta performance.
- **Banco de Dados & ORM:** Prisma ORM com suporte a PostgreSQL/MySQL/SQLite (com patterns de repositórios isolados).
- **Testes:** Vitest + Supertest + Mocks integrados nativos no setup de QA.
- **Framework Opcional/Flexível:** Express, NestJS ou FastAPI (Python)/Go (conforme configurado/solicitado).

---

## 🤝 Contribuições

Contribuições são extremamente bem-vindas! Sinta-se à vontade para abrir uma *Issue* ou enviar um *Pull Request* para melhorias nos prompts dos agentes gerados, novos templates de backend (NestJS completo, FastAPI, Go) ou melhorias estruturais.

---

## 📝 Licença

Este projeto está sob a licença [MIT](LICENSE).

---
*Criado com 💜 por [Gildofj](https://github.com/Gildofj) usando o poder de engenharia e orquestração do Gemini CLI.*
