# Gitea Lab: Pipeline Completa de CI/CD com Gitea

Este projeto demonstra uma pipeline completa de CI/CD usando Gitea em ambiente local. Inclui provisionamento do Gitea, criação de uma aplicação hello-world em Node.js, automação de build via Gitea Actions, criação de imagem Docker e publicação no registry interno do Gitea.

O objetivo é criar um ambiente reproduzível, onde qualquer pessoa possa clonar este repositório e executar o fluxo do zero, seguindo boas práticas de versionamento, automação e empacotamento.

## Pré-requisitos

- **Sistema Operacional:** Windows (testado no Windows 10/11).
- **Docker e Docker Compose:** Instalados e funcionando. Verifique com `docker --version` e `docker-compose --version`.
- **Git:** Instalado para clonar repositórios.
- **Portas livres:** 3000 (Gitea web), 222 (SSH do Gitea).
- **Acesso ao Docker socket:** O runner precisa acessar o socket do Docker host (certifique-se de que o Docker Desktop esteja rodando).

## Instalação e Configuração Inicial

1. **Clone este repositório:**
git clone https://github.com/seu-usuario/gitea-lab.git # Substitua pela URL real se hospedado externamente
cd gitea-lab

2. **Suba o Gitea:**
Execute o Docker Compose para provisionar o Gitea:
docker-compose up -d
- Isso cria o container `gitea` com volumes em `./data` para persistência.
- Aguarde alguns segundos para o Gitea inicializar. Verifique com `docker ps` se o container está rodando.

3. **Acesse o Gitea pela primeira vez:**
- Abra o navegador em `http://localhost:3000`.
- Na tela inicial, configure o Gitea:
  - **Database Type:** SQLite3 (padrão).
  - **Site Title:** Gitea Lab (ou qualquer nome).
  - **Admin Account:** Crie um usuário admin (e.g., username: `admin`, email: `admin@example.com`, senha: `admin123`).
  - Clique em "Install Gitea".
- Faça login como admin.

4. **Configure o Runner para CI/CD:**
- O runner é necessário para executar os workflows de Gitea Actions.
- Execute o Docker Compose para o runner:
  ```
  docker-compose -f [docker-compose.runner.yml](http://_vscodecontentref_/0) up -d
  ```
  - Isso registra o runner automaticamente (usando o token hardcoded no arquivo — em produção, gere um novo token via UI do Gitea em Admin > Runners).
  - Verifique se o container `gitea-runner` está rodando com `docker ps`.

## Criando o Primeiro Repositório e Aplicação

1. **Crie o repositório "hello-world":**
- No Gitea (http://localhost:3000), faça login como admin.
- Clique em "+" > "New Repository".
  - **Owner:** admin (ou seu usuário).
  - **Repository Name:** hello-world.
  - **Description:** Aplicação hello-world para demonstração de CI/CD.
  - Marque "Initialize repository with a README" (opcional, mas recomendado).
  - Clique em "Create Repository".

2. **Clone o repositório localmente:**
git clone http://localhost:3000/admin/hello-world.git
cd hello-world

3. **Adicione o código da aplicação:**
- Copie os arquivos do projeto (de `hello-world/` neste repositório) para o diretório clonado:
  - `package.json`
  - `app/index.js`
  - `dockerfile`
  - `.gitea/workflows/ci.yml`
- Commit e push:
  ```
  git add .
  git commit -m "Add hello-world app and CI workflow"
  git push origin main
  ```

4. **Configure Secrets para o Registry:**
- No Gitea, vá para o repositório hello-world > Settings > Secrets and Variables > Actions.
- Adicione dois secrets:
  - **REGISTRY_USER:** `admin` (ou seu username).
  - **REGISTRY_PASSWORD:** `admin123` (ou sua senha — use uma senha forte em produção).
- Esses secrets são usados pelo workflow para logar no registry interno.

## Executando a Pipeline

1. **Dispare o CI:**
- Após o push, o workflow em `.gitea/workflows/ci.yml` deve rodar automaticamente.
- Vá para o repositório no Gitea > Actions para ver o progresso.
- O workflow faz checkout, builda a imagem Docker e pusha para o registry interno (`localhost:3000/admin/hello-world:latest`).

2. **Verifique a imagem no Registry:**
- No Gitea > Packages (no menu lateral).
- Procure por `hello-world` — a imagem deve estar listada.
- Teste o pull localmente:
  ```
  docker pull localhost:3000/admin/hello-world:latest
  ```

3. **Execute a aplicação:**
- Rode a imagem:
  ```
  docker run -p 8080:3000 localhost:3000/admin/hello-world:latest
  ```
- Acesse `http://localhost:8080` — deve exibir "Hello from Gitea CI/CD 🚀".

## Estrutura do Projeto

- `docker-compose.yml`: Configuração do Gitea.
- `docker-compose.runner.yml`: Configuração do runner para Actions.
- `data/`: Volume persistente para dados do Gitea (repositórios, logs, etc.).
- `hello-world/`: Código da aplicação exemplo (para copiar no repo criado).

## Troubleshooting

- **Gitea não inicia:** Verifique logs com `docker logs gitea`. Certifique-se de que as portas 3000 e 222 estão livres.
- **Runner não registra:** Gere um novo token em Gitea Admin > Runners e atualize `docker-compose.runner.yml`.
- **CI falha:** Verifique secrets e se o runner está ativo. Logs estão em `data/gitea/actions_log/`.
- **Imagem não aparece no registry:** Certifique-se de que o push no workflow foi bem-sucedido.
- **Permissões no Windows:** Execute comandos como administrador se houver problemas com Docker.

## Próximos Passos e Melhorias

- Adicione testes automatizados no workflow (e.g., via Jest para Node.js).
- Use versionamento semântico para imagens (e.g., tags baseadas em Git tags).
- Configure notificações ou integrações adicionais.
- Para produção, use um banco de dados externo e segredos seguros.

Se seguir estes passos, o ambiente deve ser totalmente reproduzível em qualquer máquina com Docker. Boa sorte!