# 📦 Portal de Pedidos · Grupo Gritsch

> Sistema interno de gestão de suprimentos e compras para as filiais do Grupo Gritsch.

---

## ✨ Funcionalidades

- **Dashboard executivo** com KPIs, gráficos de evolução mensal, ranking de filiais e pedidos recentes
- **Novo pedido** com catálogo de produtos, busca por categoria e cálculo automático de totais
- **Fluxo de aprovação** — Pendente → Em análise → Aprovado → Comprado → Entregue
- **Relatórios executivos** com Curva ABC, gastos por filial, comparativo solicitado × aprovado × entregue
- **Gestão de cadastros** — Produtos, Filiais, Fornecedores, Usuários
- **Importação de histórico** via planilha `.xlsx` ou `.csv`
- **Log de auditoria** de todas as ações do sistema
- **Controle de acesso por perfil** — Admin, Compras, Filial, Diretoria
- **Notificações** de pedidos pendentes e urgentes

---

## 🚀 Deploy

### GitHub Pages (recomendado)

1. Faça fork ou clone este repositório
2. Vá em **Settings → Pages**
3. Em **Source**, selecione `main` branch e pasta `/ (root)`
4. Clique em **Save**
5. Acesse em `https://<seu-usuario>.github.io/<nome-do-repo>/`

### Hostinger / Apache

Faça upload de todos os arquivos para `public_html/`. O arquivo `.htaccess` já está configurado.

### Local (sem servidor)

Abra o `index.html` diretamente no navegador — funciona sem backend.

---

## 🗂 Estrutura

```
.
├── index.html              # Aplicação completa (SPA)
├── favicon.svg             # Ícone do portal
├── robots.txt              # Bloqueia indexação (portal interno)
├── .htaccess               # Config Apache (Hostinger)
├── assets/
│   └── js/
│       ├── chart.umd.min.js    # Chart.js 4.4.1
│       └── xlsx.full.min.js    # SheetJS 0.18.5
└── README.md
```

---

## 🔐 Usuários Demo

| Perfil       | E-mail                        | Senha    |
|--------------|-------------------------------|----------|
| Admin        | `admin@gritsch.com.br`        | `123456` |
| Compras      | `compras@gritsch.com.br`      | `123456` |
| Diretoria    | `diretoria@gritsch.com.br`    | `123456` |
| Filial CWB   | `cwb@gritsch.com.br`          | `123456` |
| Filial SC    | `sc@gritsch.com.br`           | `123456` |
| Filial FLP   | `fpolis@gritsch.com.br`       | `123456` |
| Filial SP    | `sp@gritsch.com.br`           | `123456` |

> ⚠️ Dados armazenados no `localStorage` do navegador. Cada usuário/dispositivo tem seu próprio banco local. Para produção real, substituir por backend com banco de dados.

---

## 🛠 Tecnologias

| Lib | Versão | Uso |
|-----|--------|-----|
| [Chart.js](https://www.chartjs.org/) | 4.4.1 | Gráficos de barra, rosca e pizza |
| [SheetJS](https://sheetjs.com/) | 0.18.5 | Importação/exportação de Excel |
| [Fraunces](https://fonts.google.com/specimen/Fraunces) | — | Tipografia de títulos |
| [DM Sans](https://fonts.google.com/specimen/DM+Sans) | — | Tipografia de interface |
| Vanilla JS | ES2020 | Lógica da aplicação (sem frameworks) |

---

## 📸 Perfis de Acesso

| Perfil | Acesso |
|--------|--------|
| **Admin** | Tudo — incluindo gestão de usuários e auditoria |
| **Compras** | Aprovação, produtos, fornecedores, relatórios, importação |
| **Diretoria** | Dashboard, relatórios, auditoria (somente leitura) |
| **Filial** | Novo pedido, meus pedidos |

---

## 📄 Licença

Uso interno — Grupo Gritsch. Todos os direitos reservados.
