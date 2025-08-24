# 🚀 Guia de Deploy para GitHub Pages

Este documento contém instruções detalhadas para configurar e fazer deploy do projeto Tic-Tac-Toe no GitHub Pages.

## 📋 Pré-requisitos

- Conta no GitHub
- Repository criado no GitHub
- Node.js 24 instalado localmente
- Yarn instalado globalmente

## 🔧 Configuração Inicial

### 1. Preparar o Repositório

1. **Crie um novo repositório no GitHub** ou use um existente
2. **Clone o repositório localmente:**
   ```bash
   git clone https://github.com/SEU_USUARIO/NOME_DO_REPO.git
   cd NOME_DO_REPO
   ```

### 2. Configurar URL Base

**IMPORTANTE:** Atualize a configuração da URL base no `vite.config.mjs`:

```javascript
base: process.env.NODE_ENV === 'production' ? '/NOME_DO_SEU_REPO/' : '/',
```

Substitua `NOME_DO_SEU_REPO` pelo nome real do seu repositório.

### 3. Configurar GitHub Pages

1. **Acesse as configurações do repositório:**
   - Vá para `Settings` > `Pages`

2. **Configure o Source:**
   - Selecione `GitHub Actions` como source
   - **NÃO** selecione uma branch manual

3. **Verifique as permissões:**
   - Vá em `Settings` > `Actions` > `General`
   - Em "Workflow permissions", selecione "Read and write permissions"

## 🚀 Deploy Automático

### Como Funciona

O deploy é **100% automático** através do GitHub Actions. Sempre que você fizer push para a branch `main` ou `master`, o sistema irá:

1. ✅ Instalar Node.js 24
2. ✅ Instalar dependências com Yarn
3. ✅ Executar o build de produção
4. ✅ Fazer deploy para GitHub Pages

### Fazer o Primeiro Deploy

1. **Adicione todos os arquivos:**
   ```bash
   git add .
   ```

2. **Faça o commit:**
   ```bash
   git commit -m "🚀 Configuração inicial para GitHub Pages"
   ```

3. **Envie para o GitHub:**
   ```bash
   git push origin main
   ```

4. **Acompanhe o processo:**
   - Vá na aba `Actions` do seu repositório
   - Aguarde o workflow "Deploy to GitHub Pages" completar (≈ 2-3 minutos)

### Acessar sua Aplicação

Após o deploy bem-sucedido, sua aplicação estará disponível em:
```
https://SEU_USUARIO.github.io/NOME_DO_REPO/
```

## 🛠️ Comandos Disponíveis

### Desenvolvimento Local
```bash
yarn install          # Instalar dependências
yarn dev              # Servidor de desenvolvimento
yarn build             # Build de produção
yarn preview           # Preview do build local
```

### Deploy Manual (Alternativo)
```bash
yarn deploy            # Deploy manual via gh-pages (não recomendado)
```

## 🐛 Solução de Problemas

### ❌ Página em branco ou recursos não carregam

**Problema:** URL base incorreta
**Solução:** Verifique se o `base` no `vite.config.mjs` corresponde ao nome do seu repositório

### ❌ Deploy falha na instalação

**Problema:** Versão do Node.js incompatível
**Solução:** O workflow está configurado para Node.js 24. Verifique se não há conflitos no `package.json`

### ❌ Workflow não executa

**Problema:** Permissões insuficientes
**Solução:** 
1. Vá em `Settings` > `Actions` > `General`
2. Ative "Allow all actions and reusable workflows"
3. Selecione "Read and write permissions"

### ❌ 404 ao acessar a página

**Problemas possíveis:**
1. **GitHub Pages não ativado:** Vá em `Settings` > `Pages` e configure
2. **Branch incorreta:** Use `main` ou `master`
3. **URL incorreta:** Verifique se está usando `https://usuario.github.io/repo/`

## 📊 Monitoramento

### Verificar Status do Deploy
1. Vá na aba `Actions` do repositório
2. Clique no último workflow executado
3. Verifique se todos os steps passaram

### Logs de Debug
Se algo der errado, os logs detalhados estão disponíveis na aba `Actions` > clique no workflow com erro.

## 🔄 Atualizações

Para fazer atualizações no projeto:

1. **Faça suas alterações localmente**
2. **Teste com:**
   ```bash
   yarn dev
   ```
3. **Faça commit e push:**
   ```bash
   git add .
   git commit -m "✨ Sua mensagem de commit"
   git push origin main
   ```
4. **O deploy acontece automaticamente**

## 🎯 Checklist Final

- [ ] Repositório criado no GitHub
- [ ] URL base configurada corretamente no `vite.config.mjs`
- [ ] GitHub Pages configurado para usar GitHub Actions
- [ ] Permissões do Actions configuradas
- [ ] Primeiro push realizado
- [ ] Workflow executou com sucesso
- [ ] Aplicação acessível na URL final

---

**🎉 Parabéns!** Seu jogo Tic-Tac-Toe está agora rodando no GitHub Pages com deploy automático!
