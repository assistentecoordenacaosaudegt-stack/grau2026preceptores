# 🚀 Guia Completo de Deploy

## Pré-requisitos

1. ✅ Projeto já está configurado e testado
2. ✅ Build funcionando corretamente
3. ✅ Arquivos de configuração criados (vercel.json, netlify.toml)

## 📦 Passo a Passo - Deploy no Vercel

### 1. Preparar o Código

**Se você ainda NÃO tem o código no GitHub:**

```bash
# Inicializar repositório Git (se ainda não foi feito)
git init

# Adicionar todos os arquivos
git add .

# Criar primeiro commit
git commit -m "Initial commit - Registro de Preceptores"

# Criar repositório no GitHub
# Acesse github.com e crie um novo repositório vazio

# Conectar ao repositório remoto
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git

# Enviar código
git branch -M main
git push -u origin main
```

### 2. Deploy no Vercel

#### Opção A: Via Interface Web (Mais Fácil)

1. **Acesse** [vercel.com](https://vercel.com)
2. **Clique em** "Sign Up" ou "Login"
3. **Conecte** sua conta GitHub
4. **Clique em** "New Project"
5. **Importe** o repositório criado
6. **Configurações automáticas:**
   - Framework Preset: Vite
   - Build Command: `pnpm build`
   - Output Directory: `dist`
   - Install Command: `pnpm install`
7. **Clique em** "Deploy"
8. **Aguarde** 2-3 minutos
9. **Pronto!** Seu app estará em `https://seu-projeto.vercel.app`

#### Opção B: Via CLI (Para Usuários Avançados)

```bash
# Instalar Vercel CLI
npm i -g vercel

# Fazer login
vercel login

# Deploy
vercel

# Deploy para produção
vercel --prod
```

### 3. Personalizar Domínio (Opcional)

1. No dashboard do Vercel, acesse seu projeto
2. Vá em "Settings" → "Domains"
3. Adicione um domínio personalizado
4. Siga as instruções para configurar DNS

---

## 📦 Passo a Passo - Deploy no Netlify

### 1. Deploy no Netlify

#### Opção A: Via Interface Web (Mais Fácil)

1. **Acesse** [netlify.com](https://netlify.com)
2. **Clique em** "Sign Up" ou "Login"
3. **Conecte** sua conta GitHub
4. **Clique em** "Add new site" → "Import an existing project"
5. **Selecione** GitHub e autorize o acesso
6. **Escolha** seu repositório
7. **Configurações** (já detectadas automaticamente):
   - Build command: `pnpm install && pnpm build`
   - Publish directory: `dist`
   - Branch: `main`
8. **Clique em** "Deploy site"
9. **Aguarde** 2-3 minutos
10. **Pronto!** Seu app estará em `https://seu-projeto.netlify.app`

#### Opção B: Via CLI (Para Usuários Avançados)

```bash
# Instalar Netlify CLI
npm install -g netlify-cli

# Fazer login
netlify login

# Deploy
netlify deploy

# Deploy para produção
netlify deploy --prod
```

#### Opção C: Drag & Drop (Mais Rápido)

1. **Execute o build:**
   ```bash
   pnpm build
   ```

2. **Acesse** [app.netlify.com/drop](https://app.netlify.com/drop)

3. **Arraste** a pasta `dist` para a área de upload

4. **Pronto!** Seu app estará online em segundos

### 2. Personalizar Domínio (Opcional)

1. No dashboard do Netlify, acesse seu projeto
2. Vá em "Domain settings"
3. Clique em "Add custom domain"
4. Siga as instruções para configurar DNS

---

## 🔧 Variáveis de Ambiente (Para Supabase)

### No Vercel:

1. Vá em "Settings" → "Environment Variables"
2. Adicione:
   - `VITE_SUPABASE_URL`: URL do seu projeto Supabase
   - `VITE_SUPABASE_ANON_KEY`: Chave pública do Supabase

### No Netlify:

1. Vá em "Site settings" → "Build & deploy" → "Environment"
2. Clique em "Edit variables"
3. Adicione as mesmas variáveis acima

---

## 🎯 Verificar se Funcionou

Após o deploy, teste:

1. ✅ Acesse o link fornecido
2. ✅ Preencha o formulário de cadastro
3. ✅ Registre uma entrada/saída
4. ✅ Clique no botão "Dashboard" (canto inferior direito)
5. ✅ Veja os dados sendo exibidos
6. ✅ Teste a exportação CSV

---

## 🔄 Atualizações Futuras

Sempre que você fizer alterações no código:

```bash
# Adicionar mudanças
git add .

# Criar commit
git commit -m "Descrição das alterações"

# Enviar para GitHub
git push

# O Vercel/Netlify vai fazer deploy automaticamente!
```

---

## 🆘 Problemas Comuns

### Build falhou no Vercel/Netlify

**Solução:**
- Verifique se o build funciona localmente: `pnpm build`
- Confira se todas as dependências estão no `package.json`
- Verifique os logs de erro no dashboard

### Página em branco após deploy

**Solução:**
- Abra o console do navegador (F12)
- Verifique se há erros
- Certifique-se que os arquivos de configuração estão corretos

### Dados não aparecem entre dispositivos

**Isso é normal!** O localStorage é local ao navegador.

**Solução:** Conecte o Supabase para dados centralizados.

---

## 📞 Suporte

- Vercel: [vercel.com/docs](https://vercel.com/docs)
- Netlify: [docs.netlify.com](https://docs.netlify.com)

---

**Grau Técnico © 2026**
_Caminhando juntos por uma educação transformadora!_
