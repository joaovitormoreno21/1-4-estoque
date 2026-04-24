# 1/4 — Sistema de Estoque

Sistema de gerenciamento de estoque com sincronização via GitHub para a marca 1/4.

## 📋 Arquivos

- `estoque-1-4-github.html` - Aplicação web (abrir no navegador)
- `dados.json` - Arquivo onde os dados são salvos (será atualizado automaticamente)

## 🚀 Como configurar

### Passo 1: Criar o repositório
1. Acesse [github.com](https://github.com)
2. Crie um novo repositório público chamado `1-4-estoque`
3. Clique em "Create repository"

### Passo 2: Fazer upload dos arquivos
1. Clique em "Add file" → "Upload files"
2. Arraste os dois arquivos:
   - `estoque-1-4-github.html`
   - `dados.json`
3. Clique em "Commit changes"

### Passo 3: Ativar GitHub Pages
1. Vá para **Settings** do repositório
2. Clique em **Pages** (no menu lateral esquerdo)
3. Em "Build and deployment", selecione:
   - Source: **Deploy from a branch**
   - Branch: **main** (ou master)
4. Clique em "Save"

Seu site estará disponível em: `https://joaovitormoreno21.github.io/1-4-estoque/`

### Passo 4: Gerar o token de acesso pessoal
1. Vá para **Settings** (configurações da conta, não do repositório)
2. Clique em **Developer settings** (parte inferior do menu)
3. Clique em **Personal access tokens** → **Tokens (classic)**
4. Clique em **Generate new token** → **Generate new token (classic)**
5. Configure assim:
   - **Note**: `1/4 Estoque App`
   - **Expiration**: Escolha um tempo (recomendo 90 dias ou nunca)
   - **Scopes**: Marque apenas `repo` (acesso a repositórios)
6. Clique em "Generate token"
7. **COPIE E SALVE O TOKEN** (você não verá novamente!)

### Passo 5: Configurar no app
1. Abra o app: `https://joaovitormoreno21.github.io/1-4-estoque/estoque-1-4-github.html`
2. Clique em **⚙️ Config** (última aba)
3. Cole o token no campo "GitHub Token"
4. Verifique se o usuário está como `joaovitormoreno21`
5. Verifique se o repositório está como `1-4-estoque`
6. Clique em **💾 Salvar Configurações**
7. Clique em **🔌 Testar conexão** para verificar

### Passo 6: Sincronizar dados
1. Adicione uma peça ao estoque
2. Clique em **⚙️ Config**
3. Clique em **☁️ Sincronizar agora com GitHub**

Pronto! Seus dados estão salvos no GitHub e sincronizados.

## 📱 Acessar de outro dispositivo

1. No outro celular/computador, acesse: `https://joaovitormoreno21.github.io/1-4-estoque/estoque-1-4-github.html`
2. Configure com o mesmo token
3. Clique em "Sincronizar agora"

Os dados aparecem automaticamente!

## 📥 Backup e restauração

- **Exportar**: Vá em Config e clique em "📥 Exportar dados" para baixar um arquivo `.json`
- **Restaurar**: Copie o conteúdo do arquivo e use na importação (se necessário)

## ⚠️ Importante

- Seu **token é confidencial** — nunca compartilhe com outros!
- O token fica armazenado localmente no seu navegador
- O app funciona **offline** — use "Sincronizar agora" para enviar mudanças

## 🎯 Funcionalidades

✅ Cadastro de peças com cores, tamanhos, costureiras  
✅ Código de rastreio automático (BL-RS-M-001)  
✅ Geração de tags para imprimir  
✅ Sincronização com GitHub  
✅ Backup automático  
✅ Funciona offline  
✅ Acesso de qualquer dispositivo  

## 💡 Dicas

- Sempre sincronize antes de desligar o app se fez alterações
- Faça backups regularmente
- Se tiver problemas, limpe os dados e sincronize novamente

---

**Desenvolvido para 1/4 — Sua marca de estilo**
