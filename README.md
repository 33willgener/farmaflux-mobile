# FarmaFlux - Sistema de Gestão Farmacêutica Hospitalar

<div align="center">
  <img src="https://files.manuscdn.com/user_upload_by_module/session_file/310519663047040538/ikLtqMBEVSvZjtgH.png" alt="FarmaFlux Logo" width="200"/>
  
  <p><strong>Aplicativo móvel completo para gestão de medicamentos, insumos hospitalares e controle de estoque em ambiente hospitalar</strong></p>

  [![React Native](https://img.shields.io/badge/React%20Native-0.81-blue.svg)](https://reactnative.dev/)
  [![Expo](https://img.shields.io/badge/Expo-SDK%2054-black.svg)](https://expo.dev/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue.svg)](https://www.typescriptlang.org/)
  [![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
</div>

---

## 📋 Sobre o Projeto

**FarmaFlux** é um sistema completo de gestão farmacêutica hospitalar desenvolvido com React Native e Expo. O aplicativo oferece controle total sobre medicamentos, materiais hospitalares, soros, requisições entre setores, carrinho de parada e gestão de pacientes, com suporte a múltiplos perfis de usuário e auditoria completa.

### ✨ Principais Funcionalidades

- 🏥 **Dashboard Inteligente**: Visão geral com métricas críticas (estoque baixo, vencimentos, requisições)
- 💊 **Controle de Medicamentos**: Gestão completa com categorias, lotes, validades e movimentações
- 🩹 **Insumos Hospitalares**: Controle de materiais e soros com rastreabilidade
- 🚨 **Carrinho de Parada**: Checklist diário com verificação de itens e conformidade
- 📋 **Requisições entre Setores**: Fluxo completo de solicitação, aprovação e entrega
- 👥 **Gestão de Pacientes**: Cadastro, internação e vinculação de medicamentos
- 🔔 **Sistema de Notificações**: Alertas automáticos para eventos críticos
- 🔐 **8 Perfis de Usuário**: Controle de acesso granular por função
- 📊 **Auditoria Completa**: Registro de todas as ações no sistema
- 🔧 **Integração GitHub CLI**: Demonstração de recursos avançados

---

## 🏗️ Arquitetura

### Stack Tecnológica

**Frontend Mobile:**
- React Native 0.81 com Expo SDK 54
- TypeScript 5.9 para type safety
- NativeWind 4 (Tailwind CSS para React Native)
- React Navigation 7 com Expo Router 6
- tRPC para comunicação type-safe com backend
- TanStack Query para gerenciamento de estado assíncrono

**Backend:**
- Node.js com Express
- tRPC para APIs type-safe
- Drizzle ORM para queries SQL
- MySQL como banco de dados
- Autenticação com Manus OAuth
- GitHub CLI para integração

### Banco de Dados

O sistema utiliza **15 tabelas** relacionais:

1. **users** - Usuários do sistema com 8 perfis diferentes
2. **setores** - Setores hospitalares (UTI, emergência, farmácia, etc.)
3. **leitos** - Leitos por setor com status de ocupação
4. **pacientes** - Cadastro de pacientes internados
5. **medicamentos** - Catálogo de medicamentos com controle de estoque
6. **materiais** - Materiais hospitalares (descartáveis, instrumentais, etc.)
7. **soros** - Soluções intravenosas e soros
8. **lotes** - Lotes de medicamentos/materiais com validade
9. **movimentacoes** - Histórico de entradas/saídas
10. **requisicoes** - Requisições entre setores
11. **requisicao_itens** - Itens das requisições
12. **crash_cart_checklists** - Checklists do carrinho de parada
13. **crash_cart_itens** - Itens verificados no checklist
14. **notificacoes** - Sistema de notificações
15. **audit_logs** - Logs de auditoria

---

## 👥 Perfis de Usuário

O sistema suporta **8 perfis** com permissões específicas:

| Perfil | Descrição | Principais Permissões |
|--------|-----------|----------------------|
| **Administrador** | Acesso total ao sistema | Todas as funcionalidades |
| **Farmacêutico** | Gestão da farmácia | Medicamentos, lotes, requisições |
| **Enfermeiro** | Cuidados aos pacientes | Pacientes, medicamentos, carrinho |
| **Médico** | Prescrições médicas | Pacientes, prescrições |
| **Técnico** | Suporte técnico | Equipamentos, manutenção |
| **Auxiliar** | Apoio operacional | Visualização, movimentações básicas |
| **Recepcionista** | Atendimento | Cadastro de pacientes |
| **Estoquista** | Controle de estoque | Movimentações, inventário |

---

## 🚀 Como Executar

### Pré-requisitos

- Node.js 22+
- pnpm 9+
- MySQL 8+
- Expo Go (para testar no dispositivo)

### Instalação

```bash
# Clone o repositório
git clone https://github.com/33willgener/farmaflux-mobile.git
cd farmaflux-mobile

# Instale as dependências
pnpm install

# Configure as variáveis de ambiente
cp .env.example .env
# Edite .env com suas credenciais do banco de dados

# Execute as migrações do banco de dados
pnpm db:push

# Inicie o servidor de desenvolvimento
pnpm dev
```

### Executar no Dispositivo

1. Instale o **Expo Go** no seu dispositivo ([iOS](https://apps.apple.com/app/expo-go/id982107779) | [Android](https://play.google.com/store/apps/details?id=host.exp.exponent))
2. Escaneie o QR code exibido no terminal
3. O aplicativo será carregado automaticamente

---

## 📱 Capturas de Tela

### Dashboard
Visão geral com métricas críticas e acesso rápido aos módulos principais.

### Controle de Medicamentos
Lista completa de medicamentos com busca, filtros e alertas de estoque baixo.

### Carrinho de Parada
Checklist diário com verificação de itens, validades e conformidade.

### Requisições
Fluxo completo de requisição entre setores com aprovação e rastreamento.

---

## 🔧 Integração GitHub CLI

O aplicativo inclui uma demonstração de integração com GitHub CLI, permitindo:

- ✅ Listar repositórios do usuário autenticado
- ✅ Visualizar commits recentes de cada repositório
- ✅ Listar issues abertas e fechadas
- ✅ Informações do perfil GitHub

**Nota:** Requer autenticação prévia com `gh auth login` no servidor.

---

## 🎨 Design

O aplicativo segue as **Apple Human Interface Guidelines (HIG)** com:

- ✅ Interface otimizada para uso com uma mão
- ✅ Orientação retrato (9:16)
- ✅ Componentes nativos do iOS/Android
- ✅ Suporte a tema claro e escuro
- ✅ Haptic feedback em ações importantes
- ✅ Animações suaves e responsivas

### Paleta de Cores

- **Primary**: `#0066CC` (Azul Médico)
- **Success**: `#00A86B` (Verde Hospitalar)
- **Warning**: `#FF9500` (Amarelo Alerta)
- **Error**: `#FF3B30` (Vermelho Crítico)

---

## 📊 Estrutura do Projeto

```
farmaflux/
├── app/                      # Telas do aplicativo (Expo Router)
│   ├── (tabs)/              # Navegação por tabs
│   │   └── index.tsx        # Dashboard principal
│   ├── github.tsx           # GitHub Explorer
│   └── _layout.tsx          # Layout raiz
├── components/              # Componentes reutilizáveis
│   ├── screen-container.tsx # Container com SafeArea
│   └── ui/                  # Componentes de UI
├── server/                  # Backend (tRPC + Express)
│   ├── db.ts               # Funções de banco de dados
│   ├── routers.ts          # Rotas tRPC
│   ├── github.ts           # Integração GitHub CLI
│   └── _core/              # Infraestrutura do servidor
├── drizzle/                # Schema e migrações do banco
│   ├── schema.ts           # Definição das 15 tabelas
│   └── migrations/         # Migrações SQL
├── hooks/                  # React Hooks customizados
├── lib/                    # Utilitários e configurações
├── assets/                 # Imagens e recursos estáticos
└── design.md              # Documentação de design
```

---

## 🧪 Testes

```bash
# Executar testes unitários
pnpm test

# Verificar tipos TypeScript
pnpm check

# Lint do código
pnpm lint
```

---

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👨‍💻 Autor

Desenvolvido com ❤️ para otimizar a gestão farmacêutica hospitalar.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues e pull requests.

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

## 📞 Suporte

Para dúvidas ou suporte, abra uma issue no repositório.

---

<div align="center">
  <p>Feito com React Native, Expo e muito ☕</p>
</div>
