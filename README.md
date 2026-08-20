# 🚀 GitLab CI/CD App Base

Projeto de demonstração de **CI/CD com Node.js e Docker**, implementando pipeline automatizado de testes e build com GitHub Actions.

## 📋 Descrição

Este projeto implementa uma aplicação Node.js com Express, incluindo:

- **Aplicação Express.js** simples e funcional
- **Testes automatizados** com Jest
- **Docker** para containerização
- **GitHub Actions** para CI/CD automatizado
- **Pipeline de testes** em múltiplas versões do Node.js

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────┐
│      GitHub Actions CI/CD Pipeline      │
├─────────────────────────────────────────┤
│                                         │
│  1. Checkout código                     │
│  2. Setup Node.js (16.x, 18.x, 20.x)   │
│  3. Instalar dependências               │
│  4. Executar testes                     │
│  5. Build Docker image                  │
│  6. Testar Docker image                 │
│                                         │
└─────────────────────────────────────────┘
```

## 📁 Estrutura do Projeto

```
gitlab-cicd-app-base/
├── app/                          # Aplicação Node.js
│   ├── index.html               # Página HTML
│   ├── server.js                # Servidor Express
│   ├── server.test.js           # Testes
│   ├── package.json             # Dependências
│   └── package-lock.json        # Lock file
├── .github/
│   └── workflows/
│       └── ci.yml               # GitHub Actions workflow
├── Dockerfile                    # Dockerfile para build
├── .gitignore                    # Arquivos ignorados
└── README.md                     # Este arquivo
```

## 🚀 Como Usar

### Pré-requisitos

- **Node.js** (versão 16 ou superior)
- **Docker** (opcional, para containerização)

### Instalação Local

```bash
# 1. Clonar o repositório
git clone https://github.com/vhcamposq/gitlab-cicd-app-base.git
cd gitlab-cicd-app-base

# 2. Instalar dependências
cd app
npm install

# 3. Executar a aplicação
npm start

# 4. Acessar no navegador
# http://localhost:3000
```

### Executar Testes

```bash
cd app
npm test
```

### Usar Docker

```bash
# 1. Build da imagem
docker build -t bootcamp-node-app:latest .

# 2. Executar container
docker run -p 3000:3000 bootcamp-node-app:latest

# 3. Acessar
# http://localhost:3000
```

## 📊 CI/CD Pipeline

O GitHub Actions executa automaticamente:

### 1. **Testes** (Test Job)
- Testa em múltiplas versões do Node.js (16.x, 18.x, 20.x)
- Instala dependências
- Executa suite de testes com Jest
- Faz upload dos resultados

### 2. **Build** (Build Job)
- Depende do sucesso dos testes
- Constrói imagem Docker
- Testa a imagem Docker

### Triggers

O pipeline é acionado por:
- Push nas branches `main` ou `master`
- Pull requests para `main` ou `master`

## 📝 Arquivos Principais

### `app/server.js`
Servidor Express simples que serve a página HTML na porta 3000.

### `app/server.test.js`
Testes automatizados usando Jest.

### `app/package.json`
Dependências do projeto:
- **express**: Framework web
- **jest**: Framework de testes
- **jest-junit**: Reporter de testes em XML

### `Dockerfile`
Dockerfile para containerizar a aplicação com Node.js 16.

### `.github/workflows/ci.yml`
Configuração do GitHub Actions para CI/CD automatizado.

## 🔧 Comandos Úteis

```bash
# Instalar dependências
npm install

# Iniciar aplicação
npm start

# Executar testes
npm test

# Build Docker
docker build -t bootcamp-node-app:latest .

# Executar Docker
docker run -p 3000:3000 bootcamp-node-app:latest

# Parar container
docker stop <container_id>
```

## 📊 Versões Testadas

O pipeline testa a aplicação em:
- Node.js 16.x
- Node.js 18.x
- Node.js 20.x

## 🔐 Segurança

- ✅ Testes automatizados em cada push
- ✅ Build validado antes de merge
- ✅ Dependências versionadas
- ✅ Dockerfile otimizado

## 📚 Recursos Úteis

- [Express.js Documentation](https://expressjs.com/)
- [Jest Documentation](https://jestjs.io/)
- [Docker Documentation](https://docs.docker.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

## 🆘 Troubleshooting

### Porta 3000 já em uso

```bash
# Linux/macOS
lsof -i :3000
kill -9 <PID>

# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

### Erro ao instalar dependências

```bash
# Limpar cache do npm
npm cache clean --force

# Remover node_modules
rm -rf node_modules package-lock.json

# Reinstalar
npm install
```

### Erro ao executar testes

```bash
# Verificar se jest está instalado
npm list jest

# Reinstalar dependências
npm install

# Executar testes com verbose
npm test -- --verbose
```

## 📝 Licença

ISC

## 👨‍💼 Autor

**Vinicius Hernandez Campos Quadros**

---

**Desenvolvido com ❤️ para a comunidade de DevOps e CI/CD**
