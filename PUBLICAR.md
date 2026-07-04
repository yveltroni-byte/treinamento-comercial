# Como publicar este deck

O repositório Git local está pronto e commitado. Falta apenas criar o repositório remoto e fazer o push. O GitHub Pages pode ser ativado em 1 clique depois.

## Opção 1 — GitHub via HTTPS com PAT (recomendado)

### 1. Criar o repo no GitHub

Acesse https://github.com/organizations/g4-educacao/repositories/new e crie o repo:

- **Owner:** `g4-educacao`
- **Repository name:** `treinamento-comercial` (ou outro nome — o link vai mudar)
- **Description:** Treinamento Comercial · G4 Gestão e Estratégia · 35 slides HTML
- **Visibilidade:** Public
- **NÃO** inicialize com README, .gitignore ou license (já temos tudo localmente)

Clique **Create repository**.

### 2. Conectar e dar push

Abra o terminal na pasta do deck e rode:

```bash
cd /Users/yngridveltroni/.g4os-public/workspaces/my-workspace/sessions/260626-new-rainbow/artifacts/deck-treinamento-comercial

# Adiciona o remote
git remote add origin https://github.com/g4-educacao/treinamento-comercial.git

# Renomeia a branch local para 'main' (já está, mas por garantia)
git branch -M main

# Push
git push -u origin main
```

Quando pedir credencial:
- **Username:** seu usuário do GitHub (Yngrid, ou o usuário com permissão na org g4-educacao)
- **Password:** cole o Personal Access Token (PAT) — não é a senha da conta

> Dica: o PAT precisa ter scopes `repo` e `workflow`. Crie em https://github.com/settings/tokens/new

### 3. Ativar GitHub Pages

1. Vá em `https://github.com/g4-educacao/treinamento-comercial/settings/pages`
2. **Source:** `Deploy from a branch`
3. **Branch:** `main` / `(root)`
4. Clique **Save**

Em 30-60 segundos o site está no ar:

- **Apresentação:** `https://g4-educacao.github.io/treinamento-comercial/presenter.html`
- **Catálogo:** `https://g4-educacao.github.io/treinamento-comercial/index.html`

## Opção 2 — Netlify Drop (mais rápido, sem credencial Git)

1. Abra https://app.netlify.com/drop no navegador
2. Arraste a pasta `deck-treinamento-comercial` para a área de drop
3. Em ~30s o site está no ar com um link tipo `https://random-name-123.netlify.app/presenter.html`
4. (Opcional) Crie uma conta grátis para customizar o nome do domínio, ex: `treinamento-comercial-g4.netlify.app`

## Opção 3 — Servidor local na sua rede Wi-Fi

Se for apresentar na mesma sala/rede que outras pessoas:

```bash
cd /Users/yngridveltroni/.g4os-public/workspaces/my-workspace/sessions/260626-new-rainbow/artifacts/deck-treinamento-comercial
python3 -m http.server 8000
```

Outros dispositivos na mesma rede acessam em `http://[seu-ip-local]:8000/presenter.html`.
Para descobrir seu IP local: `ifconfig | grep "inet " | grep -v 127.0.0.1`.

## Dica de apresentação

Quando estiver apresentando, use o modo fullscreen do navegador:

- **Mac:** `Ctrl + Cmd + F` (ou View → Enter Fullscreen)
- **Windows/Linux:** `F11`
- **Atalhos da apresentação:**
  - `→` / `Space` / `Enter` — próximo slide
  - `←` / `Backspace` — slide anterior
  - `Home` / `End` — primeiro / último slide
  - `Esc` — sai do fullscreen
