# eManager Node.js Backend

Este é o backend da aplicação eManager, construído com Node.js.

## Configuração

### Requisitos

- Node.js (versão 18.x ou superior)
- npm ou yarn
- SQLite

### Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/emanager-node-backend.git
   cd emanager-node-backend
   ```

2. Instale as dependências:
   ```bash
   npm install
   # ou
   yarn install
   ```

3. Configure o banco de dados:
   O banco de dados padrão é SQLite. Um arquivo `database.sqlite` será criado automaticamente na primeira execução.

4. Variáveis de Ambiente:
   Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:
   ```
   PORT=3000
   JWT_SECRET=seu_segredo_jwt
   # Outras variáveis de ambiente específicas do seu projeto
   ```

## Executando a Aplicação

```bash
npm start
# ou
yarn start
```

A aplicação estará disponível em `http://localhost:3000`.

## Estrutura do Projeto

```
.
├── app.js                 # Ponto de entrada principal da aplicação
├── database.sqlite        # Banco de dados SQLite
├── docker-compose.yml     # Configuração Docker Compose
├── gateway/               # Serviço de gateway (se aplicável)
├── services/              # Outros microsserviços (se aplicável)
├── src/
│   ├── api/               # Módulos de API (ex: whatsapp)
│   ├── app.js             # Configuração da aplicação Express
│   ├── config/            # Configurações gerais (ex: database.js)
│   ├── controllers/       # Lógica de negócio dos endpoints
│   ├── middleware/        # Middlewares globais
│   ├── middlewares/       # Middlewares globais (duplicado, verificar)
│   ├── models/            # Definição dos modelos de dados (Sequelize)
│   ├── routes/            # Definição das rotas da API
│   ├── seeds/             # Scripts de seed para o banco de dados
│   ├── services/          # Serviços auxiliares (ex: whatsapp.js)
│   └── sync.js            # Script para sincronizar o banco de dados
└── ...
```

## API

A documentação detalhada das APIs está disponível em `src/api/<nome_da_api>/README.md`.

## Contribuição

Contribuições são bem-vindas! Por favor, abra uma issue ou envie um pull request.

## Licença

[MIT](LICENSE) - Adapte conforme a licença do seu projeto.
