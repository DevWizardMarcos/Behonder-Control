<div align="center">

<img src="https://github.com/user-attachments/assets/8edd9274-3943-464f-84d9-a331d16d1e3e" alt="Behonder Control: tela de login com a identidade visual fênix" width="100%" />

# 🔥 Behonder Control

**Controle remoto de laboratórios de informática: liga, desliga, atualiza e executa comandos em salas inteiras de computadores com um clique.**

Nasceu de um problema real: gerenciar manualmente, máquina por máquina, os laboratórios de uma escola de tecnologia. Hoje é uma **API FastAPI em arquitetura hexagonal**, com **CLI** e **painel web em React**, configurável para **qualquer escola** só pelo `.env`.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Paramiko](https://img.shields.io/badge/SSH_·_Paramiko-4D4D4D?style=for-the-badge&logo=gnubash&logoColor=white)
<br/>
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)

[O problema](#-o-problema) •
[Funcionalidades](#-funcionalidades) •
[Arquitetura](#️-arquitetura-hexagonal) •
[Segurança](#-autenticação-e-permissões) •
[Como rodar](#-como-rodar) •
[API](#-api) •
[Status](#-status-do-projeto) •
[Equipe](#-equipe)

</div>

---

## 🎯 O problema

Em uma escola com vários laboratórios, tarefas simples viram horas de trabalho: ligar as máquinas antes da aula, desligar tudo no fim do dia, rodar atualizações, instalar o software que o professor pediu. Tudo **computador por computador**, em salas com Windows e Linux misturados.

O **Behonder Control** resolve isso tratando a **sala** como unidade de trabalho. A equipe de TI escolhe a sala, escolhe a ação, e o sistema dispara para todas as máquinas, respeitando o sistema operacional de cada uma.

## ✨ Funcionalidades

| | Ação | Como funciona |
|---|---|---|
| ⚡ | **Ligar a sala inteira** | Wake-on-LAN via broadcast UDP para todos os MACs da sala |
| 🔌 | **Desligar / reiniciar** | Comando remoto via SSH em todas as máquinas |
| 🔄 | **Atualizar o sistema** | `apt upgrade` no Linux, `winget upgrade --all` no Windows |
| 📦 | **Instalar pacote** | `apt install` ou `winget install`, escolhido pelo SO da sala |
| 🩺 | **Testar conectividade** | Verifica quais máquinas respondem antes de uma operação em massa |
| 🖥️ | **Informações do sistema** | Hostname, kernel/versão, disco e memória de cada máquina |
| ⌨️ | **Comando personalizado** | Executa qualquer comando na sala, com sudo opcional |
| 👥 | **Gestão de usuários** | Cadastro e remoção de operadores, com controle por cargo |

**Multi-escola e multi-SO:** nada é fixo no código. Rede, salas, credenciais e sistema operacional de cada sala vêm do `.env`, e o inventário de máquinas vem de um CSV (`MAC,IP,Sala`). Para levar o sistema para outra escola, basta trocar esses dois arquivos.

## 🏛️ Arquitetura hexagonal

O backend foi reorganizado em **Ports & Adapters** para que as regras de negócio não dependam de framework, banco ou protocolo de rede:

```mermaid
flowchart LR
    subgraph Entrada[Entrypoints]
        API[FastAPI<br/>routers]
        CLI[CLI<br/>terminal]
    end

    subgraph App[Application]
        AS[AuthService]
        US[UserService]
        SS[SalaService]
    end

    subgraph Dom[Domain]
        E[Entidades<br/>User · Sala · Computador]
        P[Ports<br/>interfaces ABC]
    end

    subgraph Ad[Adapters]
        DB[SQLAlchemy]
        CSV[CSV + .env]
        SSH[Paramiko SSH]
        WOL[Wake-on-LAN UDP]
        SEC[bcrypt + JWT]
    end

    API --> App
    CLI --> App
    App --> P
    P -.implementa.- Ad
```

**Por que isso importa:**

- **API e CLI usam exatamente os mesmos casos de uso.** A lógica de "desligar a sala" existe em um lugar só.
- **Trocar infraestrutura não toca na regra de negócio.** Sair do CSV para um banco, ou do SSH para outro protocolo, é escrever um novo adapter que implementa a porta.
- **Testável por design:** os serviços recebem as portas por injeção de dependência (`Depends()` do FastAPI), então dá para testar com implementações falsas.
- **Erros de domínio** (`SalaNotFoundError`, `ForbiddenCargoError`...) são traduzidos para HTTP só na borda, em `api.py`.

```
backend/
├── domain/          # Entidades e portas (interfaces). Zero dependência externa.
├── application/     # Casos de uso: AuthService, UserService, SalaService
├── adapters/        # SQLAlchemy, CSV, Paramiko, Wake-on-LAN, bcrypt/JWT
├── entrypoints/     # FastAPI (routers, schemas, deps) e CLI
├── config.py        # Lê o .env e monta a configuração e os comandos de cada sala
├── scripts/         # create_user.py
└── tools/           # Diagnóstico de Wake-on-LAN
frontend/
└── src/
    ├── app/         # Fluxo login → dashboard
    ├── api/         # Cliente HTTP (authApi.js)
    ├── pages/       # Login, Esqueci a senha, Dashboard
    └── styles/
```

## 🔐 Autenticação e permissões

Um sistema que desliga laboratórios inteiros precisa saber **quem** está pedindo:

- **Login OAuth2 (password flow)** que retorna um **token JWT** com expiração configurável (padrão 8h).
- **Senhas com bcrypt.** O script de criação de usuário pede a senha de forma interativa, sem deixá-la em arquivo nem no histórico do terminal.
- **Autorização por cargo:** só o cargo definido em `ALLOWED_CARGO` (padrão `TI`) acessa salas e usuários. Outros cargos até fazem login, mas recebem `403`.
- Um usuário **não consegue excluir a própria conta**, evitando ficar sem nenhum administrador por engano.
- Credenciais das máquinas e `SECRET_KEY` ficam **apenas no `.env`**, fora do versionamento.

## 🎨 Interface

O painel web tem identidade visual própria, com a fênix da marca e uma estética dark em vermelho e preto:

- **Login** integrado à API, com estado de carregamento, mensagens de erro e botão de mostrar/ocultar senha
- **Recuperação de senha** (tela)
- **Dashboard** com menu lateral por sala, busca e grade de computadores com status visual (online, em uso, offline)

## 🚀 Como rodar

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # ajuste rede, salas e SECRET_KEY

# cria o primeiro usuário de TI (a senha é pedida no terminal)
python scripts/create_user.py --name "Seu Nome" --login seulogin --cargo TI

uvicorn entrypoints.api:app --host 0.0.0.0 --port 8000
```

Swagger em **http://localhost:8000/docs**. Prefere terminal? `python -m entrypoints.cli` abre o menu interativo com as mesmas operações.

### Frontend

```bash
cd frontend
cp .env.example .env             # VITE_API_URL=http://localhost:8000
npm install
npm run dev
```

<details>
<summary><b>⚙️ Configuração do .env (backend)</b></summary>

| Variável | Para que serve |
|---|---|
| `SCHOOL_NAME` | Nome da escola, exibido no título da API |
| `WOL_BROADCAST_IP` | Broadcast para Wake-on-LAN (ex.: `192.168.1.255`) |
| `COMPUTERS_CSV_PATH` | CSV de inventário com as colunas `MAC,IP,Sala` |
| `SALAS` | Salas separadas por vírgula, iguais à coluna `Sala` do CSV |
| `DEFAULT_SALA_OS` / `_USERNAME` / `_PASSWORD` / `_SSH_PORT` | Padrão para salas sem configuração própria |
| `SALA_<NOME>_OS` / `_USERNAME` / `_PASSWORD` / `_SSH_PORT` | Sobrescreve o padrão de uma sala (`OS` = `linux` ou `windows`) |
| `SECRET_KEY` | Assinatura dos tokens JWT |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Validade do token (padrão 480) |
| `DATABASE_URL` | Banco dos usuários (padrão SQLite) |
| `ALLOWED_CARGO` | Cargo autorizado (padrão `TI`) |
| `CORS_ORIGINS` | Origens liberadas para o frontend |

Exemplo do CSV:

```csv
MAC,IP,Sala
0A-E0-AF-AE-05-4F,35.0.0.100,Servidor
0A-E0-AF-F4-13-A1,35.0.0.101,Paris
```
</details>

## 📡 API

Todas as rotas, exceto `/auth/login`, exigem `Authorization: Bearer <token>` de um usuário com cargo TI.

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/auth/login` | Login (form OAuth2), retorna JWT |
| `GET` | `/auth/me` | Usuário autenticado |
| `GET` · `POST` | `/users` | Lista / cria usuários |
| `DELETE` | `/users/{id}` | Remove usuário |
| `GET` | `/salas` | Salas, SO e quantidade de computadores |
| `GET` | `/salas/{sala}` | Detalhes e máquinas da sala |
| `POST` | `/salas/{sala}/wake` | Liga a sala (Wake-on-LAN) |
| `GET` | `/salas/{sala}/connectivity` | Testa SSH em todas as máquinas |
| `GET` | `/salas/{sala}/system-info` | Coleta informações do sistema |
| `POST` | `/salas/{sala}/poweroff` | Desliga a sala |
| `POST` | `/salas/{sala}/restart` | Reinicia a sala |
| `POST` | `/salas/{sala}/update` | Atualiza o SO |
| `POST` | `/salas/{sala}/install` | Instala pacote `{"package": "nome"}` |
| `POST` | `/salas/{sala}/command` | Comando personalizado `{"command": "...", "use_sudo": false}` |

Cada operação em massa devolve o resultado **por máquina** (`ip`, `sucesso`, `saida`), então dá para ver exatamente quais computadores falharam.

## 📍 Status do projeto

| Parte | Status |
|---|---|
| API, autenticação e permissões | ✅ Funcional |
| Wake-on-LAN, SSH e comandos por SO | ✅ Funcional |
| CLI | ✅ Funcional |
| Login no frontend integrado à API | ✅ Funcional |
| Dashboard | 🚧 Layout pronto, integração com `/salas` em andamento |
| Recuperação de senha | 🚧 Interface pronta, envio ainda não implementado |
| Deploy do frontend na Vercel | 🚧 Configurado (`vercel.json`) |

**Próximos passos:** dashboard consumindo a API em tempo real, confirmação antes de ações destrutivas, histórico/auditoria de comandos executados e testes automatizados dos casos de uso.

## 👥 Equipe

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/DevWizardMarcos">
        <img src="https://github.com/DevWizardMarcos.png" width="90" alt="Marcos Simões"/><br/>
        <b>Marcos Simões</b>
      </a><br/>
      <sub>Front-end · UI/UX e identidade visual</sub>
    </td>
    <td align="center">
      <a href="https://github.com/Walter-Alves-602">
        <img src="https://github.com/Walter-Alves-602.png" width="90" alt="Walter Alves"/><br/>
        <b>Walter Alves</b>
      </a><br/>
      <sub>Back-end · Arquitetura, SSH e Wake-on-LAN</sub>
    </td>
  </tr>
</table>

---

<div align="center">

**Behonder Control** · feito por quem vive o dia a dia de um laboratório de informática 🔥

[![Portfólio](https://img.shields.io/badge/Portfólio-B91C1C?style=for-the-badge&logo=vercel&logoColor=white)](https://portifolinodev.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DevWizardMarcos)

</div>
