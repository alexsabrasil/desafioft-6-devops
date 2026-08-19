# Desafio 6 DevOps

Projeto desenvolvido durante o treinamento de DevOps com o objetivo de praticar um fluxo de integração contínua, containerização, publicação de imagem Docker e infraestrutura como código.

O laboratório utiliza uma API Node.js, testes automatizados, ESLint, análise SAST, Docker, Docker Hub, GitHub Actions, Terraform e LocalStack.

Ao final, foi construída uma pipeline com seis jobs executados com sucesso:

```text
SAST
   ├── Build Application
   ├── Lint & Code Quality
   └── Unit Tests
          │
          ├── Build & Push to DockerHub
          └── Terraform Validate
```

---

# 1. Tecnologias utilizadas

- Node.js
- Express
- Jest
- ESLint
- njsscan
- Docker
- Docker Hub
- Git
- GitHub
- GitHub Actions
- Terraform
- LocalStack
- PowerShell
- VS Code

---

# 2. Estrutura do projeto

A estrutura final utilizada no laboratório ficou semelhante a:

```text
desafioft_6/
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml
│
├── src/
│   ├── controllers/
│   ├── routes/
│   │   └── product.routes.js
│   ├── app.js
│   └── server.js
│
├── terraform/
│   └── main.tf
│
├── tests/
│   ├── app.test.js
│   └── product.test.js
│
├── .dockerignore
├── .gitignore
├── .prettierrc
├── Dockerfile
├── eslint.config.mjs
├── package-lock.json
├── package.json
└── README.md
```

Arquivos de estado do Terraform, dependências e outros arquivos locais não são versionados.

---

# 3. Instalação das dependências

Na raiz do projeto:

```powershell
npm install
```

Resultado obtido durante o treinamento:

```text
added 426 packages
found 0 vulnerabilities
```

---

# 4. Executando os testes

Para executar os testes unitários:

```powershell
npm test
```

Resultado obtido:

```text
Test Suites: 2 passed, 2 total
Tests:       8 passed, 8 total
Snapshots:   0 total
```

Os testes validaram o funcionamento da aplicação e das rotas de produtos.

---

# 5. Verificação com ESLint

Executar:

```powershell
npm run lint
```

Durante o laboratório foi identificado apenas um warning:

```text
Unexpected console statement
```

Resultado:

```text
0 errors
1 warning
```

O warning está relacionado ao `console.log` utilizado para informar a porta em que o servidor está executando.

---

# 6. Executando a API localmente

O servidor utiliza a variável de ambiente `PORT` e, caso ela não exista, utiliza a porta `3000`.

Trecho utilizado em `src/server.js`:

```javascript
const app = require('./app');

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

A execução padrão seria:

```powershell
npm start
```

---

# 7. Problema encontrado com a porta 3000

Durante o treinamento, a aplicação não conseguiu utilizar a porta `3000`.

O erro apresentado foi semelhante a:

```text
EACCES
listen
port: 3000
```

Primeiro foi verificado se algum processo estava utilizando a porta:

```powershell
netstat -ano | findstr :3000
```

Nenhum processo foi encontrado.

Em seguida foram verificadas as faixas de portas excluídas pelo Windows:

```powershell
netsh interface ipv4 show excludedportrange protocol=tcp
```

Foi constatado que a porta `3000` fazia parte de uma faixa reservada pelo sistema.

No Desafio 5 havia sido utilizada a porta `3006`, porém ela continuava ocupada pelo container daquele projeto.

Foi então verificada a porta `3007`:

```powershell
netstat -ano | findstr :3007
```

Como estava disponível, ela foi utilizada para a execução local.

---

# 8. Executando a aplicação na porta 3007

No PowerShell:

```powershell
$env:PORT=3007; npm start
```

Resultado:

```text
Server is running on port 3007
```

---

# 9. Testando os endpoints

## Status da API

No navegador:

```text
http://localhost:3007/api/status
```

Resposta:

```json
{
  "status": "ok",
  "message": "API is running"
}
```

## Produtos

```text
http://localhost:3007/api/products
```

Resposta inicial:

```json
[]
```

O array vazio indica que o endpoint está funcionando e não havia produtos cadastrados naquele momento.

---

# 10. Docker

Foi criado um `Dockerfile` para containerizar a aplicação.

Conteúdo:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY src ./src

EXPOSE 3000

CMD ["npm", "start"]
```

Importante:

A imagem Docker utiliza Node.js 18 Alpine.

A pipeline CI utiliza Node.js 24 devido à versão do ESLint utilizada pelo projeto.

---

# 11. Dockerignore

Foi criado:

```text
.dockerignore
```

Conteúdo:

```text
node_modules
npm-debug.log
.git
.github
.env
coverage
```

Isso evita enviar arquivos desnecessários para o contexto de build do Docker.

---

# 12. Build da imagem Docker

Na raiz do projeto:

```powershell
docker build -t desafioft6-api .
```

Para confirmar:

```powershell
docker images desafioft6-api
```

Durante o laboratório a imagem foi criada com a tag:

```text
desafioft6-api:latest
```

---

# 13. Executando o container

Como a porta `3000` estava reservada no Windows e a `3006` estava sendo utilizada pelo Desafio 5, foi utilizada a porta externa `3007`.

```powershell
docker run -d --name desafioft6-container -p 3007:3000 desafioft6-api
```

O mapeamento significa:

```text
HOST       CONTAINER
3007   ->  3000
```

A aplicação continua escutando internamente na porta `3000`.

---

# 14. Verificando o container

```powershell
docker ps
```

O container deve aparecer com status:

```text
Up
```

e mapeamento semelhante a:

```text
0.0.0.0:3007->3000/tcp
```

---

# 15. Testando a API containerizada

Com o container em execução:

```text
http://localhost:3007/api/status
```

Resposta esperada:

```json
{
  "status": "ok",
  "message": "API is running"
}
```

Nesse momento a requisição já está sendo atendida pela aplicação executada dentro do container Docker.

---

# 16. Parando o container

```powershell
docker stop desafioft6-container
```

Para remover posteriormente:

```powershell
docker rm desafioft6-container
```

---

# 17. Git

Inicialização do repositório:

```powershell
git init
```

Definição da branch principal:

```powershell
git branch -M main
```

---

# 18. Gitignore

Foi criado um `.gitignore` para impedir o versionamento de dependências, estados Terraform e outros arquivos locais.

```text
node_modules/
.env
coverage/
*.log
.terraform/
*.tfstate
*.tfstate.*
.terraform.lock.hcl
```

O arquivo `terraform.tfstate` não deve ser enviado ao GitHub.

---

# 19. Primeiro commit

Adicionar arquivos:

```powershell
git add .
```

Verificar:

```powershell
git status
```

Commit:

```powershell
git commit -m "feat: implementa API e pipeline CI do desafio 6"
```

---

# 20. Repositório GitHub

Repositório utilizado:

```text
desafioft-6-devops
```

Configuração do remote:

```powershell
git remote add origin https://github.com/alexsabrasil/desafioft-6-devops.git
```

Verificação:

```powershell
git remote -v
```

Primeiro push:

```powershell
git push -u origin main
```

Nos próximos commits:

```powershell
git push
```

---

# 21. GitHub Actions

A pipeline está localizada em:

```text
.github/workflows/ci-cd.yml
```

Ela é executada automaticamente em:

```yaml
push:
  branches:
    - main

pull_request:
  branches:
    - main
```

---

# 22. SAST

O primeiro job realiza análise estática de segurança utilizando `njsscan`.

Fluxo:

```text
Checkout
   ↓
Setup Python
   ↓
Install njsscan
   ↓
Run njsscan
```

O scanner analisa o diretório:

```text
src/
```

---

# 23. Build Application

O job prepara o ambiente Node.js e instala as dependências:

```text
Checkout
   ↓
Setup Node.js
   ↓
npm ci
```

---

# 24. Lint & Code Quality

Executa:

```powershell
npm run lint
```

Esse job verifica a qualidade e os padrões definidos pelo ESLint.

---

# 25. Problema ESLint x Node.js

Na primeira versão da pipeline foi utilizado Node.js 18.

O GitHub Actions apresentou:

```text
ESLint: 10.8.1

TypeError: util.styleText is not a function
```

Localmente o projeto estava sendo executado com:

```text
Node.js v24.14.0
```

Por isso o problema não aparecia no computador local.

A pipeline foi posteriormente padronizada com:

```yaml
node-version: 24
```

para os jobs Node.js.

Após essa correção:

```text
SAST                  SUCCESS
Build Application     SUCCESS
Lint & Code Quality   SUCCESS
Unit Tests             SUCCESS
```

---

# 26. Testes na pipeline

O job de testes executa:

```powershell
npm test
```

Os oito testes do projeto foram executados com sucesso também no ambiente do GitHub Actions.

---

# 27. Docker Hub

Foi criado o repositório:

```text
alexsasec/desafioft6-api
```

Imagem publicada:

```text
alexsasec/desafioft6-api:latest
```

---

# 28. Secrets do GitHub

Em:

```text
Settings
→ Secrets and variables
→ Actions
→ Repository secrets
```

foram configurados:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

O token foi criado no Docker Hub em:

```text
Account Settings
→ Personal access tokens
```

com permissão de leitura e escrita.

Nunca coloque o token diretamente no código ou no README.

---

# 29. Build e Push automático para Docker Hub

O job Docker depende dos jobs anteriores:

```yaml
needs:
  - sast
  - build
  - lint
  - tests
```

Isso significa que a imagem só é publicada se as verificações anteriores forem aprovadas.

Fluxo:

```text
SAST
Build
Lint
Tests
   ↓
Docker Login
   ↓
Docker Build
   ↓
Docker Push
```

Imagem gerada:

```text
alexsasec/desafioft6-api:latest
```

---

# 30. Testando a imagem publicada no Docker Hub

Em outro computador, não é necessário construir a imagem localmente para demonstrar o container.

Primeiro:

```powershell
docker pull alexsasec/desafioft6-api:latest
```

Depois:

```powershell
docker run -d --name desafioft6-container -p 3007:3000 alexsasec/desafioft6-api:latest
```

Testar:

```text
http://localhost:3007/api/status
```

Se a porta `3007` estiver ocupada, pode ser utilizada outra porta externa disponível, por exemplo:

```powershell
docker run -d --name desafioft6-container -p 8080:3000 alexsasec/desafioft6-api:latest
```

e acessar:

```text
http://localhost:8080/api/status
```

---

# 31. Terraform

A infraestrutura como código está localizada em:

```text
terraform/main.tf
```

O laboratório utiliza o provider AWS apontando para o LocalStack.

---

# 32. Provider AWS + LocalStack

Configuração utilizada:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region                      = "us-east-1"
  access_key                  = "test"
  secret_key                  = "test"
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  endpoints {
    ec2 = "http://localhost:4566"
  }
}
```

As credenciais:

```text
access_key = test
secret_key = test
```

são fictícias e utilizadas apenas no ambiente LocalStack.

---

# 33. Security Group

Foi criado:

```text
desafioft6-sg
```

com liberação TCP da porta:

```text
3000
```

A porta corresponde à porta interna da aplicação Node.js.

---

# 34. EC2 simulada

Foi criada uma instância EC2 no LocalStack:

```hcl
ami           = "ami-12345678"
instance_type = "t2.micro"
```

Tag:

```text
Name = desafioft6-server
```

O recurso foi associado ao Security Group:

```text
desafioft6-sg
```

---

# 35. Inicializando o Terraform

Com LocalStack e Docker em execução:

```powershell
terraform -chdir=terraform init
```

Resultado obtido:

```text
Terraform has been successfully initialized!
```

---

# 36. Validando o Terraform

```powershell
terraform -chdir=terraform validate
```

Resultado:

```text
Success! The configuration is valid.
```

---

# 37. Terraform Plan

```powershell
terraform -chdir=terraform plan
```

Resultado obtido no treinamento:

```text
Plan: 2 to add, 0 to change, 0 to destroy.
```

Os dois recursos planejados eram:

```text
aws_instance.app_server
aws_security_group.app_sg
```

---

# 38. Terraform Apply

Executar:

```powershell
terraform -chdir=terraform apply
```

Quando solicitado:

```text
Enter a value:
```

digitar:

```text
yes
```

Resultado obtido:

```text
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```

---

# 39. Verificando o Terraform State

```powershell
terraform -chdir=terraform state list
```

Resultado:

```text
aws_instance.app_server
aws_security_group.app_sg
```

---

# 40. Inspecionando os recursos

```powershell
terraform -chdir=terraform show
```

No laboratório foi possível confirmar:

```text
instance_state = running
instance_type  = t2.micro
```

Security Group:

```text
desafioft6-sg
```

Porta liberada:

```text
TCP 3000
```

---

# 41. Terraform no GitHub Actions

Existe um job específico:

```text
Terraform Validate
```

Fluxo:

```text
Checkout
   ↓
Setup Terraform
   ↓
terraform init -backend=false
   ↓
terraform validate
```

A pipeline não executa `terraform apply` no GitHub Actions.

Isso ocorre porque:

```text
http://localhost:4566
```

no runner do GitHub não representa o LocalStack executado no computador local.

O provisionamento do laboratório foi realizado localmente com Terraform + LocalStack.

O GitHub Actions valida o código Terraform sem tentar acessar a infraestrutura local.

---

# 42. Pipeline final

A execução final do GitHub Actions apresentou todos os jobs com sucesso:

```text
SAST                         SUCCESS
Build Application            SUCCESS
Lint & Code Quality          SUCCESS
Unit Tests                    SUCCESS
Build & Push to DockerHub    SUCCESS
Terraform Validate           SUCCESS
```

Fluxo geral:

```text
                    ┌─────────────┐
                    │    PUSH     │
                    │    MAIN     │
                    └──────┬──────┘
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
           SAST          BUILD          LINT
             │             │             │
             └─────────────┼─────────────┘
                           │
                           ▼
                         TESTS
                           │
                    ┌──────┴──────┐
                    │             │
                    ▼             ▼
              DOCKER HUB      TERRAFORM
              BUILD/PUSH       VALIDATE
```

---

# 43. Como executar em outro computador

## Pré-requisitos

Para executar todo o laboratório:

- Git
- Node.js
- npm
- Docker Desktop
- Terraform
- VS Code
- LocalStack para a parte de infraestrutura

---

## Clonar o projeto

```powershell
git clone https://github.com/alexsabrasil/desafioft-6-devops.git
```

Entrar no diretório:

```powershell
cd desafioft-6-devops
```

---

## Instalar dependências

```powershell
npm install
```

---

## Executar testes

```powershell
npm test
```

---

## Executar lint

```powershell
npm run lint
```

---

## Executar aplicação

Tentar inicialmente:

```powershell
npm start
```

Se a porta `3000` estiver indisponível:

```powershell
$env:PORT=3007; npm start
```

Testar:

```text
http://localhost:3007/api/status
```

---

# 44. Demonstração rápida usando Docker Hub

Esta é uma das formas mais rápidas de demonstrar o projeto em outro computador.

Com Docker Desktop iniciado:

```powershell
docker pull alexsasec/desafioft6-api:latest
```

Executar:

```powershell
docker run -d --name desafioft6-container -p 3007:3000 alexsasec/desafioft6-api:latest
```

Verificar:

```powershell
docker ps
```

Abrir:

```text
http://localhost:3007/api/status
```

Depois:

```text
http://localhost:3007/api/products
```

Parar:

```powershell
docker stop desafioft6-container
```

Remover:

```powershell
docker rm desafioft6-container
```

---

# 45. Demonstração do Terraform

Com Docker Desktop e LocalStack iniciados:

```powershell
terraform -chdir=terraform init
```

Depois:

```powershell
terraform -chdir=terraform validate
```

Plano:

```powershell
terraform -chdir=terraform plan
```

Aplicação:

```powershell
terraform -chdir=terraform apply
```

Confirmar com:

```text
yes
```

Verificar recursos:

```powershell
terraform -chdir=terraform state list
```

Detalhes:

```powershell
terraform -chdir=terraform show
```

---

# 46. Destruindo a infraestrutura de laboratório

Quando não precisar mais dos recursos simulados:

```powershell
terraform -chdir=terraform destroy
```

Confirmar:

```text
yes
```

Isso remove os recursos gerenciados pelo Terraform no ambiente LocalStack.

---

# 47. Comandos úteis

## Node.js

```powershell
node --version
npm --version
npm install
npm start
npm test
npm run lint
```

## Portas

```powershell
netstat -ano | findstr :3000
netstat -ano | findstr :3007
netsh interface ipv4 show excludedportrange protocol=tcp
```

## Docker

```powershell
docker ps
docker ps -a
docker images
docker build -t desafioft6-api .
docker stop desafioft6-container
docker rm desafioft6-container
```

## Docker Hub

```powershell
docker pull alexsasec/desafioft6-api:latest
```

## Git

```powershell
git status
git add .
git commit -m "mensagem"
git push
git log --oneline
git remote -v
```

## Terraform

```powershell
terraform -chdir=terraform init
terraform -chdir=terraform validate
terraform -chdir=terraform plan
terraform -chdir=terraform apply
terraform -chdir=terraform state list
terraform -chdir=terraform show
terraform -chdir=terraform destroy
```

---

# 48. Problemas encontrados e soluções

## Porta 3000 indisponível

**Problema**

```text
EACCES
port 3000
```

**Diagnóstico**

```powershell
netsh interface ipv4 show excludedportrange protocol=tcp
```

**Solução**

Utilizar outra porta externa disponível:

```powershell
$env:PORT=3007; npm start
```

---

## Porta 3006 ocupada

Foi identificado que o Docker já estava utilizando essa porta para o container do Desafio 5.

Verificação:

```powershell
netstat -ano | findstr :3006
```

Por isso foi utilizada a porta `3007`.

---

## ESLint falhando no GitHub Actions

**Erro**

```text
ESLint: 10.8.1
TypeError: util.styleText is not a function
```

**Causa observada no laboratório**

O job estava executando com Node.js 18 enquanto o ambiente local utilizava Node.js 24.

**Solução**

Padronização dos jobs Node.js da pipeline:

```yaml
node-version: 24
```

---

## AWS CLI não encontrada

Ao tentar:

```powershell
aws --endpoint-url=http://localhost:4566 ec2 describe-instances
```

o Windows informou que:

```text
aws não é reconhecido como nome de cmdlet
```

A AWS CLI não estava instalada no ambiente.

Não foi necessário instalá-la para concluir o laboratório, pois os recursos puderam ser verificados com:

```powershell
terraform -chdir=terraform state list
```

e:

```powershell
terraform -chdir=terraform show
```

---

# 49. Resultado final

O Desafio 6 permitiu praticar um fluxo DevOps envolvendo:

```text
Código
  ↓
Testes
  ↓
Lint
  ↓
SAST
  ↓
Docker
  ↓
GitHub
  ↓
GitHub Actions
  ↓
Docker Hub
  ↓
Terraform
  ↓
LocalStack
```

A aplicação foi testada localmente e em container Docker.

A imagem foi publicada automaticamente no Docker Hub por meio do GitHub Actions.

A infraestrutura foi definida com Terraform e provisionada em ambiente AWS simulado pelo LocalStack.

O código Terraform também passou a fazer parte da pipeline por meio de um job específico de validação.

A execução final do GitHub Actions apresentou os seis jobs aprovados, concluindo o fluxo proposto para o laboratório.

---

# 50. Referências do projeto

## GitHub

```text
https://github.com/alexsabrasil/desafioft-6-devops
```

## Docker Hub

```text
alexsasec/desafioft6-api:latest
```

---

## Autora

**Alexsandra Tavares**

## Professor

**Bruno Álexy**

Projeto desenvolvido como atividade prática de treinamento em DevOps.