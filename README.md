# ControlAI - Template do Curso "Do Zero ao App"

> **Template exclusivo para alunos do módulo Vibe Coding Avançado da [NoCode StartUp](https://nocodestartup.io/)**

Este repositório é um template criado especificamente para que os alunos acompanhem as aulas ministradas no módulo **Vibe Coding Avançado** que se chama **"Do Zero ao App"** da escola **[NoCode StartUp](https://nocodestartup.io/)**.

## 📚 Sobre o Curso

Este template faz parte de um curso privado da **[NoCode StartUp](https://nocodestartup.io/)**, onde você aprenderá a desenvolver uma plataforma SaaS Multi-tenant completa do zero, utilizando o Cursor como ferramenta principal de desenvolvimento.

### 🎯 Objetivo do Projeto

O **ControlAI** é uma Plataforma de Inteligência Artificial Privada (SaaS Multi-tenant) que servirá como MVP (Produto Mínimo Viável) do curso. Esta plataforma permitirá que empresas (Tenants) se inscrevam, gerenciem seus colaboradores e utilizem modelos de LLM (como OpenAI/Claude) sob um contexto seguro e privado.

## 🚀 Como Começar

### 1. Criar seu repositório a partir do template

1. Acesse o repositório template: [https://github.com/NoCode-StartUp/controlia-1.0.git](https://github.com/NoCode-StartUp/controlia-1.0.git)
2. Clique no botão **"Use this template"** (verde, no topo da página)
3. Escolha **"Create a new repository"**
4. Preencha:
   - **Owner**: Sua conta do GitHub
   - **Repository name**: Nome do seu repositório (ex: `controlia-meu-projeto`)
   - **Visibility**: Public ou Private (escolha conforme preferir)
5. Clique em **"Create repository from template"**

### 2. Clonar o repositório localmente

```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
cd SEU-REPOSITORIO
```

### 3. Verificar a branch atual

Ao clonar, você já estará na branch `inicio`, que contém o projeto inicial do Lovable pronto para começar.

```bash
# Verificar branch atual
git branch

# Ver todas as branches disponíveis
git branch -a
```

### 4. Criar sua branch de trabalho

Para cada aula, crie uma branch de trabalho a partir do checkpoint:

```bash
# Para a aula 01
git checkout aula-01-inicial
git checkout -b aula-01-meu-trabalho

# Para a aula 02
git checkout aula-02-inicial
git checkout -b aula-02-meu-trabalho
```

## 📋 Estrutura de Branches

Este repositório utiliza uma estrutura de branches para organizar o progresso do curso:

### Branches Principais

- **`inicio`** (default branch) - Projeto inicial do Lovable, estado limpo para começar
- **`main`** (protegida) - Projeto completo final, apenas para referência

### Branches de Checkpoint por Aula

Cada aula possui duas branches:

- **`aula-XX-inicial`** - Checkpoint antes da aula (estado inicial para começar a aula)
- **`aula-XX-final`** - Solução completa da aula (referência para comparar seu trabalho)

#### Exemplo de Branches Disponíveis:

```
inicio              → Projeto inicial (comece aqui)
aula-01-inicial     → Checkpoint antes da aula 1
aula-01-final       → Solução completa da aula 1
aula-02-inicial     → Checkpoint antes da aula 2
aula-02-final       → Solução completa da aula 2
... (uma branch por aula)
main                → Projeto completo final (referência)
```

## 📖 Como Trabalhar com as Branches

### Seguindo uma aula específica

```bash
# 1. Ver todas as branches disponíveis
git branch -a

# 2. Fazer checkout da branch de checkpoint da aula
git checkout aula-01-inicial

# 3. Criar sua branch de trabalho
git checkout -b aula-01-meu-trabalho

# 4. Trabalhar na aula normalmente
# ... fazer commits conforme avança ...

# 5. Se se perder, volte ao checkpoint
git checkout aula-01-inicial
git checkout -b aula-01-meu-trabalho-v2
```

### Comparar seu trabalho com a solução

```bash
# Ver diferenças entre sua branch e a solução
git diff aula-01-final

# Ou verificar a solução completa
git checkout aula-01-final
# (depois volte para sua branch)
git checkout aula-01-meu-trabalho
```

## ⚠️ Importante

- **NÃO use a branch `main` diretamente para trabalhar!** Ela contém o projeto completo final.
- **Sempre comece da branch `inicio` ou do checkpoint da aula específica** (`aula-XX-inicial`).
- **Crie uma branch de trabalho** para cada aula para manter seu progresso organizado.
- Se se perder em alguma aula, volte ao checkpoint inicial dela e recomece.

## 📄 Sobre o Projeto ControlAI

### Visão Geral

O **ControlAI** é uma Plataforma SaaS Multi-tenant que permite que empresas:

- Se inscrevam e gerenciem seus colaboradores
- Utilizem modelos de LLM (OpenAI/Claude) sob contexto seguro e privado
- Gerenciem múltiplos agentes de IA customizados
- Tenham controle total sobre seus custos de tokens (modelo BYOK - Bring Your Own Key)

### Stack Tecnológica

- **Framework**: React & Vite
- **Roteamento**: React Router DOM
- **Banco de Dados**: Supabase (PostgreSQL, Auth, RLS, Storage)
- **Pagamentos**: Stripe (Assinaturas SaaS)
- **E-mails**: Resend (E-mails Transacionais)
- **IA/LLM**: OpenAI/Claude (Via Chave BYOK) e AI SDK
- **Hosting**: Vercel
- **UI/Design**: Shadcn UI

### Pilares do Produto

1. **Segurança Multi-tenant (RLS)**: Segregação estrita de dados entre empresas
2. **Modelo BYOK**: Cliente fornece sua própria chave API de LLM
3. **Gestão Completa**: Painéis separados para Admin Master e Admin Tenant
4. **Foco na Conversão**: Landing Page e Pricing otimizados

> Para mais detalhes sobre o projeto, consulte o **PRD (Product Requirements Document)** disponível nas aulas do curso.

## 🛠️ Tecnologias Utilizadas

Este projeto foi criado com:

- [Vite](https://vitejs.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [React](https://react.dev/)
- [shadcn-ui](https://ui.shadcn.com/)
- [Tailwind CSS](https://tailwindcss.com/)

## 📚 Recursos Adicionais

- **Repositório Template**: [https://github.com/NoCode-StartUp/controlia-1.0.git](https://github.com/NoCode-StartUp/controlia-1.0.git)
- **NoCode StartUp**: [Escola de desenvolvimento NoCode/LowCode](https://nocodestartup.io/)
- **Curso**: Vibe Coding Avançado - "Do Zero ao App"

## 🤝 Suporte

Este template é exclusivo para alunos do curso "Do Zero ao App" da [NoCode StartUp](https://nocodestartup.io/). Para dúvidas sobre o curso, consulte os canais de suporte da escola.

---

**Desenvolvido exclusivamente para o curso "Do Zero ao App" da [NoCode StartUp](https://nocodestartup.io/)**

