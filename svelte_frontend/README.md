# Frontend - Sistema de Eleição com Criptografia Homomórfica

## Descrição

Este diretório implementa a interface de usuário do sistema de eleição eletrônico com criptografia homomórfica. Desenvolvida com Svelte 5 e SvelteKit, a aplicação oferece uma experiência moderna e responsiva para o processo democrático digital, servindo como camada de apresentação que interage com o backend criptográfico.

## Arquitetura e Tecnologias

### Framework Principal
- **Svelte 5**: Framework reativo para construção de interfaces de usuário
- **SvelteKit**: Meta-framework que fornece roteamento, SSR e outras funcionalidades avançadas
- **TypeScript**: Linguagem de programação tipada para maior robustez do código

### Estilização e UI
- **Tailwind CSS 4**: Framework CSS utilitário para estilização responsiva
- **@tailwindcss/typography**: Plugin para tipografia aprimorada

### Ferramentas de Desenvolvimento
- **Vite**: Bundler e servidor de desenvolvimento
- **Vitest**: Framework de testes unitários
- **Playwright**: Navegador usado pelo Vitest nos testes de componentes

## Estrutura do Projeto

```
svelte_frontend/
├── src/
│   ├── lib/
│   │   ├── api.ts              # Cliente HTTP para comunicação com backend
│   │   ├── components/         # Componentes reutilizáveis
│   │   │   ├── Toast.svelte    # Componente de notificações
│   │   │   ├── ElectionStatusBadge.svelte  # Selo de status (Em configuração, Aberta, Encerrada, Apurada, Cancelada)
│   │   │   └── ElectionResults.svelte      # Resultado da apuração
│   │   └── stores/             # Gerenciamento de estado global
│   │       └── auth.ts         # Store de autenticação
│   ├── routes/                 # Páginas da aplicação
│   │   ├── +layout.svelte      # Layout base da aplicação
│   │   ├── +page.svelte        # Página inicial (redirecionamento)
│   │   ├── admin/              # Administração (somente administrador)
│   │   ├── election/           # Módulo de eleições
│   │   ├── login/              # Módulo de autenticação
│   │   └── register/           # Módulo de cadastro
│   ├── app.html               # Template HTML base
│   └── app.d.ts               # Definições de tipos TypeScript
├── static/                    # Arquivos estáticos
└── package.json              # Configurações e dependências
```

## Funcionalidades Implementadas

### 1. Sistema de Autenticação
- **Login**: Autenticação via email/senha com tokens JWT
- **Registro**: Cadastro de novos usuários no sistema
- **Gerenciamento de Sessão**: Persistência de estado de autenticação

### 2. Interface de Votação
- **Listagem de Eleições**: Visualização de eleições disponíveis e do status de cada uma
- **Seleção de Candidatos**: Interface para escolha de candidatos
- **Processo de Votação**: Submissão segura de votos criptografados, apenas com a eleição aberta (eleições em configuração aparecem sem a opção de votar)
- **Comprovante**: Depois de votar, o eleitor vê o comprovante (hash do voto cifrado) com botão para copiar; ele não revela o candidato escolhido
- **Conferência**: Na tela de cada eleição, um campo recebe o comprovante e mostra se o voto está pendente (lote aberto) ou registrado num lote
- **Resultado**: Exibido para todos após a apuração

### 3. Administração
Disponível em `/admin` e nos botões da tela de eleições, apenas para o administrador:
- **Usuários**: Marcar ou desmarcar usuários como candidatos; excluir contas e reativar contas excluídas logicamente
- **Eleições**: Criar eleições (em configuração) e vincular ou remover candidatos
- **Abrir votação**: Confirma a configuração (exige ao menos 2 candidatos); a lista de candidatos é travada e os votos passam a ser aceitos
- **Encerrar eleição**: Impede novos votos
- **Apurar votos**: Publica o resultado; eleições apuradas não podem ser excluídas
- **Excluir ou cancelar eleição**: Sem votos, a eleição é excluída; com votos, só pode ser cancelada e fica no histórico

### 4. Atualizações em Tempo Real
- **Server-Sent Events (SSE)**: Recebimento de atualizações automáticas
- **Sincronização de Estado**: Atualização dinâmica da interface

### 5. Gerenciamento de Estado
- **Svelte Stores**: Gerenciamento reativo do estado da aplicação
- **Persistência Local**: Armazenamento de tokens de autenticação

## Configuração e Execução

### Pré-requisitos
- Node.js 20.19+ ou 22.12+ (exigência do Vite 7; a imagem Docker usa `node:20-alpine`)
- npm, pnpm ou yarn

### Instalação de Dependências
```bash
npm install
```

### Execução em Modo de Desenvolvimento
```bash
npm run dev
```
A aplicação estará disponível em `http://localhost:5173`

### Execução com Abertura Automática do Navegador
```bash
npm run dev -- --open
```

### Construção para Produção
```bash
npm run build
```

### Visualização da Build de Produção
```bash
npm run preview
```

### Execução de Testes
```bash
# Testes unitários
npm run test:unit

# Todos os testes
npm run test
```

Os testes atuais são os exemplos do template do SvelteKit (`src/demo.spec.ts` e `src/routes/page.svelte.spec.ts`). O teste de componente roda no navegador do Playwright, que precisa ser instalado uma vez:
```bash
npx playwright install chromium
```

## Comunicação com Backend

A aplicação frontend comunica-se com o backend FastAPI através de uma API REST implementada no arquivo `src/lib/api.ts`. As principais operações incluem:

### Endpoints de Autenticação
- `POST /auth/token`: Obtenção de token de acesso
- `POST /users`: Registro de novos usuários
- `GET /users/me`: Dados do usuário autenticado (papel de candidato e administrador)

### Endpoints de Eleições
- `GET /elections`: Listagem de eleições disponíveis
- `GET /elections/{id}/candidates`: Obtenção de candidatos por eleição

### Endpoints de Votação
- `POST /vote/election/{id}`: Submissão de voto criptografado
- `GET /vote/results/{id}`: Consulta de resultados da eleição apurada
- `GET /vote/receipt/{election_id}/{receipt_hash}`: Conferência do comprovante
- `GET /elections/{id}/audit`: Lotes e comprovantes da eleição (disponível em `api.getAudit`)

### Endpoints de Administração
- `GET /users` e `PATCH /users/{id}/candidate`: Listagem de usuários e definição de candidatos
- `DELETE /users/{id}` e `POST /users/{id}/reactivate`: Exclusão e reativação de contas
- `POST /elections` e `DELETE /elections/{id}`: Criação e exclusão de eleições sem votos
- `POST /elections/{id}/cancel`: Cancelamento de eleição com votos
- `POST` e `DELETE /elections/{id}/candidates/{candidate_id}`: Vínculo de candidatos
- `POST /elections/{id}/open`: Abertura da votação
- `POST /elections/{id}/close`: Encerramento da eleição
- `POST /elections/{id}/tally`: Apuração dos votos

## Segurança e Privacidade

### Autenticação
- Utilização de tokens JWT para autenticação stateless
- Armazenamento seguro de tokens no localStorage
- Validação automática de expiração de tokens

### Comunicação
- Headers de autorização em todas as requisições autenticadas
- Tratamento de erros de autenticação com redirecionamento automático

### Interface de Usuário
- Validação de formulários no lado cliente
- Feedback visual para operações assíncronas
- Tratamento de estados de carregamento e erro

## Considerações de Desenvolvimento

### Padrões de Código
- Utilização de TypeScript para tipagem estática
- Componentes Svelte com sintaxe moderna (runes)
- Separação clara entre lógica de negócio e apresentação

### Responsividade
- Design responsivo utilizando Tailwind CSS
- Adaptação para diferentes tamanhos de tela
- Acessibilidade básica implementada

### Performance
- Lazy loading de rotas via SvelteKit
- Otimização automática de bundles via Vite
- Gerenciamento eficiente de estado reativo

## Integração com Sistema Criptográfico

O frontend atua como interface transparente para o sistema criptográfico:
- **Abstração Criptográfica**: Oculta a complexidade da criptografia homomórfica do usuário
- **Transmissão Segura**: Envia dados de votação via HTTPS para processamento criptográfico
- **Validação de Integridade**: Recebe confirmações sem exposição de dados sensíveis
- **Apresentação de Resultados**: Exibe contagens descriptografadas mantendo privacidade individual