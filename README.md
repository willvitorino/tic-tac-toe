# Tic-Tac-Toe 🎮

Um jogo da velha moderno e interativo desenvolvido com Vue 3, TypeScript e TailwindCSS.

## 🚀 Demo

Acesse o jogo online: [https://willvitorino.github.io/tic-tac-toe/](https://willvitorino.github.io/tic-tac-toe/)

## ✨ Funcionalidades

- **Dois modos de jogo:**
  - 👥 Jogador vs Jogador (PvP)
  - 🤖 Jogador vs Computador (IA inteligente)
- **Interface moderna** com animações suaves
- **Placar persistente** durante a sessão
- **IA estratégica** que segue as regras clássicas do Tic-Tac-Toe
- **Design responsivo** para todos os dispositivos
- **Indicadores visuais** de turno e vitória

## 🛠️ Tecnologias

- **Vue 3** - Framework JavaScript reativo
- **Vite** - Build tool rápida
- **TailwindCSS** - Framework CSS utilitário
- **Node.js 24** - Runtime JavaScript
- **Yarn** - Gerenciador de pacotes
- **GitHub Pages** - Hospedagem estática

## 📋 Pré-requisitos

- Node.js 24 ou superior
- Yarn

## 🏗️ Instalação e Desenvolvimento

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/SEU_USUARIO/tic-tac-toe.git
   cd tic-tac-toe
   ```

2. **Instale as dependências:**
   ```bash
   yarn install
   ```

3. **Execute em modo de desenvolvimento:**
   ```bash
   yarn dev
   ```

4. **Acesse no navegador:**
   ```
   http://localhost:5173
   ```

## 🚢 Build e Deploy

### Build local:
```bash
yarn build
yarn preview
```

### Deploy no GitHub Pages:

O projeto está configurado para deploy automático via GitHub Actions. Para ativar:

1. **Configure seu repositório:**
   - Vá em `Settings` > `Pages`
   - Selecione `GitHub Actions` como source

2. **Atualize a URL base:**
   - No arquivo `vite.config.mjs`, substitua `/tic-tac-toe/` pelo nome do seu repositório

3. **Faça push para a branch main/master:**
   ```bash
   git add .
   git commit -m "🚀 Configuração inicial para GitHub Pages"
   git push origin main
   ```

O deploy será executado automaticamente e sua aplicação estará disponível em:
`https://SEU_USUARIO.github.io/NOME_DO_REPOSITORIO/`

## 🎯 Como Jogar

### Modo Jogador vs Jogador
1. Clique em "👥 Jogador vs Jogador"
2. Os jogadores se alternam clicando nas células vazias
3. X sempre começa primeiro
4. O primeiro a conseguir 3 em linha ganha!

### Modo vs Computador
1. Clique em "🤖 vs Computador"
2. Você joga como X (sempre começa)
3. O computador joga como O com estratégia inteligente
4. Tente vencer a IA!

## 🧠 Estratégia da IA

A IA segue uma estratégia hierárquica:
1. **Vencer** - Completa uma linha se possível
2. **Bloquear** - Impede a vitória do jogador
3. **Centro** - Ocupa o centro se disponível
4. **Cantos** - Prefere cantos estratégicos
5. **Bordas** - Ocupa bordas como última opção

## 📁 Estrutura do Projeto

```
tic-tac-toe/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions para deploy
├── public/
│   └── favicon.ico
├── src/
│   ├── App.vue                 # Componente principal do jogo
│   └── main.js                 # Ponto de entrada
├── .nvmrc                      # Versão do Node.js
├── package.json                # Dependências e scripts
├── vite.config.mjs             # Configuração do Vite
└── tailwind.config.js          # Configuração do TailwindCSS
```

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 🏆 Créditos

Desenvolvido como parte de um desafio de programação para demonstrar habilidades em Vue 3 e desenvolvimento frontend moderno.
