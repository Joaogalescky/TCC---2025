# Trabalho de Conclusão de Curso - 3° TADS | 2025

Repositório para o Trabalho de Conclusão de Curso (TCC) do curso de Tecnologia em Análise e Desenvolvimento de Sistemas - 3° TADS | Instituto Federal do Paraná - IFPR.

**Aluno:** João Vitor Campõe Galescky  
**Orientador:** Prof. M.e Edmar André Bellorini  
**Co-orientador:** Prof. Dr. Darlon Vasata

---

## Início Rápido

**Para pesquisadores e estudantes:** Este projeto está totalmente dockerizado para facilitar a continuidade da pesquisa.

```bash
# 1. Clone o repositório
git clone <url-do-repositorio>
cd TCC---2025

# 2. Configure e inicie (defina SECRET_KEY e os dados ADMIN_* no .env)
cp .env.example .env
make docker-up

# 3. Acesse http://localhost:3000 e entre com o ADMIN_EMAIL e ADMIN_PASSWORD
```

**Documentação:** [DOCKER.md](DOCKER.md)

---

## Tema

**Criptografia Homomórfica Aplicada em um Sistema de Eleição**

Este projeto propõe o desenvolvimento de protótipo de sistema de eleição genérico eletrônico que utiliza criptografia totalmente homomórfica para garantir a privacidade e a segurança dos votos, mesmo durante o processamento.

---

## Objetivos
### Objetivo Geral
Este trabalho tem como objetivo avaliar a viabilidade do uso da Criptografia Homomórfica em um sistema de eleição.

### Objetivos Específicos
- Avaliar a viabilidade da aplicação da criptografia totalmente homomórfica (FHE) em sistemas de eleição;
- Desenvolver um protótipo funcional de uma aplicação de eleição;
- Utilizar o esquema de criptografia BFV (Brakerski/Fan-Vercauteren);
- Armazenar votos criptografados em banco de dados relacional;
- Garantir segurança, confidencialidade, integridade e anonimato durante o processo de eleição.

---

## Funcionamento do Sistema

### Papéis
- **Eleitor:** todo usuário cadastrado. Pode votar.
- **Candidato:** usuário marcado pelo administrador. Também vota e pode concorrer nas eleições em que for vinculado.
- **Administrador:** definido no `.env` (`ADMIN_*`). Gerencia usuários candidatos e eleições.

### Ciclo de uma eleição
1. **Em configuração:** a eleição é criada neste estado. O administrador vincula e remove candidatos; ainda não é possível votar.
2. **Aberta:** com pelo menos dois candidatos vinculados, o administrador confirma a configuração com o botão "Abrir votação". A lista de candidatos é travada e a votação acontece.
3. **Encerrada:** o administrador encerra a votação; nenhum voto novo é aceito e o resultado permanece sigiloso.
4. **Apurada:** o administrador apura os votos (descriptografia da soma homomórfica). O resultado fica visível para todos e a eleição é mantida como histórico, sem possibilidade de exclusão.

### Sigilo e conferência do voto
- Cada voto é um vetor com 1 na posição do candidato, cifrado com BFV e gravado no banco **sem o eleitor, sem o candidato e sem horário**. Um registro separado guarda apenas quem já votou, para impedir voto duplo.
- Os votos são agrupados em **lotes** (1.000 por padrão). Quando um lote fecha, ou quando a eleição é encerrada, seus votos viram um subtotal cifrado e são apagados.
- Ao votar, o eleitor recebe um **comprovante** (o hash SHA-256 do voto cifrado). Com ele, confere na tela da eleição se o voto está pendente ou registrado num lote. O comprovante não revela em quem a pessoa votou.
- Os lotes formam uma cadeia de hashes, e a apuração faz **dupla contagem**: o total somado voto a voto precisa bater com a soma dos subtotais dos lotes. Se algo não bater, o resultado não é publicado.
- Nenhum conjunto parcial de votos com menos de 100 votos (nem o que sobra fora dele) pode ser decifrado.

Uma eleição aberta ou encerrada que já recebeu votos não pode ser excluída: o administrador pode apenas **cancelá-la**. Ela fica como "Cancelada", não é apurada, e votos e candidatos permanecem como histórico. Sem votos, a eleição pode ser excluída definitivamente.

### Exclusão de contas
- Quem nunca participou de uma eleição tem a conta excluída definitivamente.
- Quem já votou, ou foi candidato numa eleição aberta, tem a conta **excluída logicamente**: perde o acesso, mas votos e candidaturas continuam no histórico, e o e-mail e o nome de usuário seguem reservados. O administrador pode reativar a conta.
- Um candidato que exclui a conta durante a votação continua na cédula, marcado como "(conta excluída)", e pode receber votos.

Detalhes das regras e rotas da API em [fast_backend/README.md](fast_backend/README.md).

---

## Tecnologias Utilizadas

### Frameworks
- [Svelte](https://svelte.dev) – Front-End;
- [FastAPI](https://fastapi.tiangolo.com) – Back-End.

### Linguagens
- JavaScript;
- Typescript;
- Python;
- SQL.

### Bibliotecas e Dependências
- [OpenFHE](https://openfhe.org/) – Biblioteca de criptografia homomórfica baseada no esquema BFV.

### Banco de Dados
- [SQLite](https://sqlite.org/)

---

## Ferramentas de Desenvolvimento
- [Visual Studio Code](https://code.visualstudio.com) – Editor de código-fonte;
- [MySQL Workbench](https://www.mysql.com/products/workbench) – Modelagem;
- [Beekeper Studio](https://www.beekeeperstudio.io/pt-br/) - Administração do banco de dados SQL;
- [Node.js](https://nodejs.org/pt) - Ambiente de Execução JavaScript;
- [PlantUML](https://plantuml.com/) – Diagramação de fluxos, sequências e arquitetura;
- [Oracle VirtualBox](https://www.virtualbox.org/) - Virtualização do Ambiente.

---

## Esquema Criptográfico

- **BFV (Brakerski-Fan-Vercauteren):** Esquema de criptografia homomórfica que permite operações de adição e multiplicação sobre dados criptografados.

---

## Como Executar o Projeto

### Opção 1: Usando Docker (Recomendado)

#### Pré-requisitos
- [Docker](https://docs.docker.com/get-docker/) 20.10+
- [Docker Compose](https://docs.docker.com/compose/install/) 2.0+

#### Passos para Execução

1. **Clone o repositório:**
```bash
git clone <url-do-repositorio>
cd TCC---2025
```

2. **Configure as variáveis de ambiente:**
```bash
cp .env.example .env
# Edite o arquivo .env conforme necessário
```

3. **Inicie os containers:**
```bash
make docker-build
make docker-up
```

Ou diretamente:
```bash
docker compose up --build -d
```

4. **Acesse a aplicação:**
- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:8000
- **Documentação da API:** http://localhost:8000/docs

#### Comandos Úteis

```bash
# Ver logs dos containers
make docker-logs

# Parar os containers
make docker-down

# Reiniciar os containers
make docker-restart

# Ver status dos containers
make docker-ps

# Limpar containers, imagens e volumes
# ATENÇÃO: apaga também o volume eleicao_keys; sem as chaves,
# os votos gravados não podem mais ser decifrados
make docker-clean
```

### Opção 2: Instalação Local

#### Backend (FastAPI)

**Pré-requisitos:** Python 3.12, a biblioteca de sistema `libgomp1` e glibc 2.39 ou mais recente (Ubuntu 24.04+), exigidos pelo pacote `openfhe`.

1. **Instale as dependências:**
```bash
cd fast_backend
pip install poetry
poetry install
```

Sem Poetry, use as versões fixadas: `pip install -r requirements.txt` (na raiz do projeto).

2. **Configure as variáveis de ambiente** a partir do modelo `env.c` (detalhes em [fast_backend/README.md](fast_backend/README.md)):
```bash
cp env.c .env
```

3. **Crie ou atualize o banco de dados:**
```bash
poetry run alembic upgrade head
```

4. **Execute o servidor:**
```bash
poetry run fastapi dev src/app.py
```

#### Frontend (Svelte)

**Pré-requisito:** Node.js 20.19+ ou 22.12+ (exigência do Vite 7).

1. **Instale as dependências:**
```bash
cd svelte_frontend
npm install
```

2. **Execute o servidor de desenvolvimento:**
```bash
npm run dev
```

---

## Instituição

[![IFPR Logo](https://user-images.githubusercontent.com/126702799/234438114-4db30796-20ad-4bec-b118-246ebbe9de63.png)](https://www.ifpr.edu.br)

**Instituto Federal do Paraná - IFPR - Campus [Cascavel](https://ifpr.edu.br/cascavel/)**  
Curso: Tecnologia em Análise e Desenvolvimento de Sistemas.

---

> Documento elaborado com [StackEdit](https://stackedit.io).
