# HabitFlow

HabitFlow é uma aplicação web de monitoramento de hábitos e produtividade. O projeto apresenta uma tela inicial, um fluxo de login e cadastro e um painel para acompanhar tarefas diárias.

## Desenvolvedores

- [Igor da Cruz](https://github.com/iguu0) - JavaScript
- [Ghuilherme César](https://github.com/guilhermecesar07) - CSS
- [Kauã Manoel](https://github.com/kauaManoel) - HTML
- [Thiago Souza](https://github.com/THsouza07) - Design e Figma

## Funcionalidades atuais

### Tela inicial

- Apresentação visual em tela cheia.
- Botões de **Login** e **Entrar**.
- Modal de autenticação com modos de login e criação de conta.
- Validação de e-mail e senha.
- Exibição de mensagens de erro.
- Armazenamento local de usuários e da sessão.

### Painel

- Navegação lateral entre Visão Geral, Meu Checklist e Perfil.
- Área de saudação no cabeçalho.
- Indicadores de tarefas totais, concluídas e percentual de progresso.
- Gráfico circular de progresso.
- Contadores de categorias e hábitos.
- Layout responsivo para desktop e dispositivos menores.

### Meu Checklist

- Cadastro de tarefas por meio de um modal.
- Campo de nome, descrição e categoria para o hábito.
- Categorias: Saúde, Carreira, Hobby, Estudo e Outro.
- Pesquisa por nome.
- Filtro por todas, concluídas ou pendentes.
- Marcação e desmarcação de tarefas concluídas.
- Edição do nome da tarefa.
- Exclusão de tarefas.
- Atualização dos contadores e do gráfico após alterações.

### Perfil

- Exibição somente leitura do nome e do e-mail da sessão atual.
- Avatar padrão.

## Tecnologias

- HTML5
- CSS3
- JavaScript puro
- `localStorage` do navegador

Não há framework, gerenciador de pacotes ou processo de instalação.

## Estrutura do projeto

```text
HabitFlow/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── img/
│   ├── editar.png
│   ├── lixeira.png
│   ├── logo-habitflow.png
│   ├── tela-inicial.jpg
│   └── favicon/
└── README.md
```

### Arquivos principais

| Arquivo ou pasta | Responsabilidade |
|---|---|
| `index.html` | Tela inicial, autenticação e estrutura completa do painel |
| `css/style.css` | Identidade visual, componentes e responsividade |
| `js/script.js` | Login, cadastro, navegação e manipulação das tarefas |
| `img/` | Imagens, ícones, logo e favicons |

## Como executar

Não é necessário instalar dependências.

```bash
git clone https://github.com/iguu0/HabitFlow.git
cd HabitFlow
```

Abra o arquivo `index.html` no navegador ou execute o projeto por meio de uma extensão de servidor local.

No painel, o fluxo disponível é:

1. Abrir a tela inicial.
2. Criar uma conta ou acessar uma conta existente.
3. Entrar no painel.
4. Adicionar tarefas no **Meu Checklist**.
5. Pesquisar, filtrar, concluir, editar ou excluir tarefas.

## Navegação

| Área | Elemento |
|---|---|
| Visão Geral | `#visao-geral` |
| Meu Checklist | `#meu-checklist` |
| Perfil | `#perfil` |

A navegação é realizada pela barra lateral.

## Persistência e limitações atuais

- Contas e a sessão são armazenadas em `localStorage`.
- As senhas cadastradas são codificadas em Base64, não criptografadas.
- O projeto não possui autenticação de servidor ou banco de dados.
- Hábitos e tarefas permanecem apenas em memória enquanto a página está aberta.
- A descrição informada no formulário não é integrada aos dados exibidos na lista.
- O perfil exibe apenas nome e e-mail da sessão; os demais dados não são editados ou salvos.
- Os indicadores são calculados a partir das tarefas criadas durante a sessão.