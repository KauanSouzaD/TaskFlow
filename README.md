# TaskFlow

Aplicação web para organizar tarefas pessoais. O TaskFlow permite criar uma conta local, entrar, adicionar tarefas com título e descrição, filtrar tarefas ativas ou concluídas, marcar tarefas como concluídas e removê-las.

## Para que serve

O projeto oferece uma interface simples para acompanhar atividades em um único lugar. É composto por uma aplicação frontend feita com React, TypeScript e Vite.

## Sobre a API

Este repositório **não possui uma API backend** nem se conecta a um servidor. A autenticação e o método `apiFetch` são simulados no navegador usando `localStorage`.

O `AuthContext` implementa estas operações locais:

- **Cadastro:** armazena nome, e-mail e senha no navegador e inicia a sessão.
- **Login:** compara e-mail e senha com os dados armazenados localmente.
- **Logout:** remove a sessão atual.
- **Tarefas via `apiFetch`:** reconhece caminhos `/api/tasks` para listar (`GET`), criar (`POST`) e excluir por identificador (`DELETE`) tarefas armazenadas localmente.

Essas rotas são apenas uma camada de compatibilidade simulada: não fazem requisições HTTP a um backend. Os dados ficam no navegador e não são compartilhados entre dispositivos. As senhas também são armazenadas sem hash, portanto essa implementação é somente para demonstração e desenvolvimento; não deve ser usada como autenticação de produção.

Além disso, a tela principal de tarefas (`MainTarefas`) mantém as tarefas no estado da página e, no momento, não chama `apiFetch`. Assim, as tarefas criadas nessa tela não são persistidas após recarregar ou sair da página.

## Tecnologias

- React 19
- TypeScript
- Vite
- React Router
- Tailwind CSS

## Requisitos

- Node.js e npm instalados

## Executar localmente

```bash
npm install
npm run dev
```

O Vite exibirá no terminal o endereço local para abrir no navegador.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento. |
| `npm run build` | Verifica os tipos TypeScript e gera a versão de produção em `dist/`. |
| `npm run preview` | Serve localmente a versão gerada para pré-visualização. |
| `npm run lint` | Executa o ESLint. |

## Estrutura principal

```text
src/
  components/   Componentes reutilizáveis, incluindo proteção de rotas
  contexts/     Estado de autenticação e simulação local de API
  pages/        Telas inicial, login, cadastro e tarefas
  routes/       Definição das rotas da aplicação
```

## Evolução da API

Para usar o TaskFlow com vários usuários e persistência real, será necessário criar um backend que implemente autenticação segura e operações de tarefas, substituir o armazenamento em `localStorage` por requisições HTTP e conectar a tela principal às operações de leitura e gravação.
