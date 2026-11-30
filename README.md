# Atividade — Desenvolvimento Web III

Repositório desenvolvido para a disciplina de **Desenvolvimento Web III** do curso de **Desenvolvimento de Software Multiplataforma (DSM)** da **FATEC Jacareí**.

O objetivo da atividade é aplicar conceitos de **testes unitários automatizados** em uma aplicação back-end construída com **Node.js** e **TypeScript**, utilizando o framework **Jest** para validar regras de negócio, tratamento de exceções e integrações entre camadas por meio de *mocks*, *stubs* e *spies*.

---

## Tecnologias Utilizadas

- **Node.js**
- **TypeScript**
- **Jest** & **ts-jest**
- **PostgreSQL** / **Docker** (ambiente de banco de dados)

---

## Estrutura do Projeto

```text
server/
├── src/
│   ├── repositories/        # Camada de acesso a dados (students, courses, enrollments)
│   ├── services/            # Regras de negócio e validações
│   └── utils/               # Funções auxiliares e validadores
├── tests/                   # Suítes de testes unitários com Jest
│   ├── repositories/        # Testes dos repositórios
│   └── services/            # Testes dos serviços (mocks, stubs e spies)
├── jest.config.js           # Configuração do Jest com TypeScript
├── package.json
└── tsconfig.json
