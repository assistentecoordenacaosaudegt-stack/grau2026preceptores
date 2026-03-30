# 📲 Registro de Preceptores - Grau Técnico

Aplicativo web para registro de frequência e atividades de preceptores do Grau Técnico.

## 🚀 Deploy Rápido

### Opção 1: Deploy no Vercel (Recomendado)

1. **Crie uma conta no Vercel**
   - Acesse [vercel.com](https://vercel.com)
   - Faça login com GitHub, GitLab ou Bitbucket

2. **Importe o projeto**
   - Clique em "New Project"
   - Importe este repositório
   - O Vercel detectará automaticamente as configurações

3. **Deploy**
   - Clique em "Deploy"
   - Aguarde 2-3 minutos
   - Seu app estará disponível em: `seu-app.vercel.app`

### Opção 2: Deploy no Netlify

1. **Crie uma conta no Netlify**
   - Acesse [netlify.com](https://netlify.com)
   - Faça login com GitHub, GitLab ou Bitbucket

2. **Importe o projeto**
   - Clique em "Add new site" → "Import an existing project"
   - Selecione seu repositório

3. **Configurações de Build** (já configuradas automaticamente via netlify.toml)
   - Build command: `pnpm install && pnpm build`
   - Publish directory: `dist`

4. **Deploy**
   - Clique em "Deploy site"
   - Seu app estará disponível em: `seu-app.netlify.app`

## 💻 Desenvolvimento Local

```bash
# Instalar dependências
pnpm install

# Rodar em desenvolvimento
pnpm dev

# Build para produção
pnpm build

# Preview do build
pnpm preview
```

## 🎨 Funcionalidades

- ✅ Cadastro de preceptores
- ✅ Registro de entrada/saída (frequência)
- ✅ Relatórios detalhados de estágio
- ✅ Dashboard para visualizar dados coletados
- ✅ Exportação de dados em CSV
- ✅ Armazenamento local (localStorage)

## 📊 Visualizar Dados Coletados

Clique no botão flutuante verde "Dashboard" no canto inferior direito para:
- Ver todos os cadastros
- Consultar registros de frequência
- Analisar relatórios de estágio
- Exportar dados em CSV

## 🗄️ Armazenamento de Dados

### Armazenamento Atual (localStorage)
- Os dados ficam salvos no navegador
- Cada usuário vê apenas seus próprios dados
- Dados persistem entre sessões

### Conectar Supabase (Recomendado para uso em produção)
Para centralizar todos os dados e permitir acesso de múltiplos dispositivos:

1. Crie uma conta no [Supabase](https://supabase.com)
2. Crie um novo projeto
3. Configure as variáveis de ambiente no Vercel/Netlify:
   - `VITE_SUPABASE_URL`: URL do seu projeto
   - `VITE_SUPABASE_ANON_KEY`: Chave pública do projeto

## 🔗 Compartilhamento

Após o deploy, compartilhe o link gerado:
- Vercel: `https://seu-app.vercel.app`
- Netlify: `https://seu-app.netlify.app`

Você pode personalizar o domínio nas configurações de cada plataforma.

## 🛠️ Tecnologias

- React 18
- TypeScript
- Tailwind CSS v4
- Vite
- Lucide React (ícones)
- Canvas Confetti (animações)

## 📝 Estrutura do Projeto

```
src/
├── app/
│   ├── App.tsx              # Componente principal
│   └── components/
│       ├── CadastroInicial.tsx
│       ├── RegistroFrequencia.tsx
│       ├── RelatorioEstagio.tsx
│       ├── MensagemSucesso.tsx
│       ├── TelaFinal.tsx
│       └── Dashboard.tsx
└── styles/
    ├── fonts.css
    ├── theme.css
    └── tailwind.css
```

## 📄 Licença

Grau Técnico © 2026

---

**Desenvolvido para Grau Técnico**
_Caminhando juntos por uma educação transformadora!_
