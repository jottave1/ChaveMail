<div align="center">

<img src="static/icon.svg" width="72" alt="ChaveMail">

# ChaveMail

**A confiança começa no acesso.**

Cadastro com confirmação por e-mail, códigos temporários e sessões JWT.

![Python](https://img.shields.io/badge/Python-3.13-3d57ae?style=flat-square)
![FastAPI](https://img.shields.io/badge/API-FastAPI-3d57ae?style=flat-square)
![SQLite](https://img.shields.io/badge/Database-SQLite-3d57ae?style=flat-square)
[![CI](https://github.com/jottave1/ChaveMail/actions/workflows/ci.yml/badge.svg)](https://github.com/jottave1/ChaveMail/actions)
[![MIT](https://img.shields.io/badge/Licença-MIT-3d57ae?style=flat-square)](LICENSE)

[Executar](#executar) · [Testes](#testes) · [Configuração](#configuração)

<img src="docs/images/inicio.png" width="100%" alt="Interface inicial do ChaveMail">

</div>

## Sobre

Uma implementação nova, com código, API e interface escritos para este projeto. Python cuida dos dados e das regras; HTML, CSS e JavaScript compõem a experiência web, sem Node ou build obrigatórios para executar.

<img src="docs/images/painel.png" width="100%" alt="Painel funcional do ChaveMail">

## Executar

Requisito: **Python 3.13**. Na pasta do projeto:

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python server.py
```

No Linux/macOS, use `.venv/bin/python` nos dois últimos comandos.

Abra **http://localhost:8105**. O banco local é criado automaticamente em `data/`. A documentação da API fica em **http://localhost:8105/docs** e o schema em `/openapi.json`.

Com Docker:

```bash
docker compose up --build
```

O Compose usa um volume persistente e expõe a porta apenas na interface local do computador. Para configurar credenciais no container, passe variáveis no Compose ou um `env_file`; o `.env` não é copiado para a imagem.

## O que você pode fazer

- Cadastrar nome, e-mail e senha.
- Confirmar o cadastro com um código de seis dígitos.
- Reenviar o código com intervalo mínimo de 30 segundos.
- Entrar somente depois da confirmação.
- Receber um JWT de acesso de 15 minutos e refresh rotativo de até sete dias.
- Consultar e editar o próprio perfil.
- Renovar e encerrar a sessão, ou excluir a própria conta.
- Acompanhar o histórico das ações da conta.

<img src="docs/images/verificacao.png" width="100%" alt="Confirmação com código e prévia local do e-mail">

## Experimente o fluxo completo

1. Clique em **Experimentar o fluxo completo**. Isso inicia um cadastro real no banco local, usando nome e e-mail fictícios.
2. Clique em **Ler meu e-mail de teste** para ver a mensagem vinculada àquele cadastro.
3. Copie os seis dígitos e confirme.
4. Explore **Minha sessão**, renove o token e consulte **Minha conta**.

Você também pode criar uma conta manualmente. Sem SMTP, a mensagem fica na fila local. A prévia de e-mail só é disponibilizada quando `DEMO_MODE=1` e exige o identificador aleatório do cadastro pendente. Ela não é uma caixa de entrada pública de todas as contas.

## Regras de autenticação

O cadastro fica em uma tabela de pendências; a conta de usuário é criada apenas após a confirmação correta. Senhas usam Argon2. O código é guardado como hash no cadastro pendente, expira em cinco minutos e bloqueia após cinco erros. O reenvio substitui o código e a validade. O corpo do e-mail fica na fila para entrega, por isso o banco local contém mensagens e deve ser tratado como dado da aplicação.

O JWT é emitido e validado pela biblioteca PyJWT, com algoritmo fixado, emissor e audiência. O servidor também exige uma sessão ativa no banco. O refresh anterior deixa de funcionar após a renovação; sair revoga a sessão. A chave fica na variável `JWT_SECRET` ou é gerada em `data/.jwt-key` para uso local.

## API

| Método | Rota | Finalidade |
| --- | --- | --- |
| POST | `/api/register` | Criar cadastro pendente |
| POST | `/api/resend` | Reenviar pelo `ticket` do cadastro |
| POST | `/api/verify` | Confirmar `ticket` e `code`; receber tokens |
| POST | `/api/login` | Entrar com e-mail e senha |
| POST | `/api/refresh` | Trocar o refresh por um novo par |
| POST | `/api/logout` | Revogar a sessão atual |
| GET / PATCH / DELETE | `/api/me` | Consultar, editar nome ou excluir a própria conta |
| GET | `/api/activity` | Histórico da própria conta |

Nas rotas protegidas, use `Authorization: Bearer SEU_ACCESS_TOKEN`. O e-mail confirmado não é alterado pelo formulário de perfil: outro endereço exige uma nova confirmação. A interface não exibe o token em texto na tela.

## Escopo

Aplicação demonstrativa de autenticação com SQLite, API própria e interface responsiva. Não inclui recuperação de senha, autenticação em dois fatores ou administração de empresas. A entrega real por SMTP precisa ser configurada e verificada com o provedor da instalação. A prévia local deve permanecer desativada em uma implantação pública.

## Configuração

Copie `.env.example` para `.env`. Variáveis do sistema têm prioridade.

| Variável | Uso |
| --- | --- |
| `HOST`, `PORT` | Interface e porta do servidor |
| `PUBLIC_URL` | Origem aceita para escritas do navegador |
| `DATABASE_PATH` | Caminho do banco local |
| `DEMO_MODE` | `1` habilita demonstração; `0` desativa |
| `COOKIE_SECURE` | `1` para cookies de sessão sob HTTPS |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_TLS` | Transporte de e-mail |
| `SMTP_FROM`, `SMTP_USER`, `SMTP_PASSWORD` | Remetente e autenticação SMTP |

Sem SMTP, os e-mails permanecem na fila local. Configurar um provedor exige as credenciais do responsável pela instalação. Os testes não enviam e-mails reais. O worker local verifica a fila a cada dez segundos.

Para exposição pública, use HTTPS, uma origem explícita em `PUBLIC_URL`, `DEMO_MODE=0`, um banco novo sem contas fictícias e backup. Desativar o modo demo não apaga dados já existentes. Os projetos usam um único processo de aplicação e não têm infraestrutura distribuída.

## Estrutura

```text
server.py           Entrada da API e regras do produto
core.py             Persistência, sessões e fila de e-mails
platform_app.py     Inicialização e infraestrutura HTTP
static/             Interface e interações do navegador
test_api.py         Testes com banco temporário
docs/images/        Capturas da implementação nova
```

`identity.py` concentra o cadastro pendente/inativo, confirmação, tokens, perfil e modelos.

## Testes

```bash
python -m unittest -v
```

As suítes usam um banco temporário e cobrem os fluxos e falhas relevantes do produto. O workflow no GitHub também compila o Python e verifica a sintaxe do JavaScript, com execução automática em pushes e pull requests e acionamento manual por **Run workflow**.

A interface foi exercitada em Chrome com larguras de 1440 e 390 px. As capturas mostram dados fictícios usados na verificação local; não são números de clientes reais.

<details><summary>Interface no celular</summary>

<img src="docs/images/mobile.png" width="340" alt="Interface responsiva no celular">

</details>

## Licença

[MIT](LICENSE).
