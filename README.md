# 📝 Prompts Manager

Um gerenciador de prompts simples e elegante desenvolvido com HTML e CSS puro, focado na prática de conceitos fundamentais de desenvolvimento web.

## 🎯 Sobre o Projeto

Este projeto é uma aplicação web minimalista para criação e edição de prompts de IA. Foi desenvolvido como parte de estudos práticos em HTML e CSS, demonstrando conceitos como:

- **Layout responsivo** com Flexbox
- **Design system** com variáveis CSS
- **Componentes reutilizáveis** (botões, inputs)
- **Estados visuais** (hover, focus, empty states)
- **Tipografia** e hierarquia visual
- **Acessibilidade** básica

## ✨ Funcionalidades

- ✏️ **Edição inline** de títulos e conteúdo de prompts
- 📋 **Botão de copiar** para facilitar o uso dos prompts
- 💾 **Sistema completo de persistência** com localStorage
- 🔍 **Busca por título** dos prompts salvos
- 📝 **Lista de prompts** na sidebar com visualização organizada
- ➕ **Criar novos prompts** com botão dedicado
- 🗑️ **Remover prompts** individualmente
- 📱 **Sidebar responsiva** com botões de abrir/fechar
- 🎯 **Seleção de prompts** para edição
- ✏️ **Edição de prompts existentes** com salvamento automático
- ✅ **Validação de campos** obrigatórios
- 🎨 **Interface dark mode** moderna e limpa
- 📱 **Design responsivo** para diferentes tamanhos de tela

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização e layout
  - CSS Custom Properties (variáveis)
  - Flexbox para layout
  - Pseudo-elementos para placeholders
  - Transições e estados hover
- **JavaScript (Vanilla)** - Funcionalidades interativas
  - localStorage para persistência
  - Clipboard API para cópia
  - Event listeners para interações
  - Manipulação do DOM
- **Google Fonts** - Tipografia (Inter)

## 📁 Estrutura do Projeto

```
prompts_manager/
├── assets/                 # Recursos visuais
│   ├── collapse.svg       # Ícone de colapsar sidebar
│   ├── copy.svg           # Ícone de copiar
│   ├── favicon.svg        # Favicon da aplicação
│   ├── logo.svg           # Logo
│   ├── open.svg           # Ícone de abrir sidebar
│   ├── remove.svg         # Ícone de remover prompt
│   └── search.svg         # Ícone de busca
├── index.html             # Página principal
├── script.js              # Lógica da aplicação
├── style.css              # Estilos da aplicação
└── README.md              # Documentação do projeto
```

## 🎨 Design System

### Cores

- **Background**: `#0d0d0d` (gray-900)
- **Accent**: `#4863f7` (accent-600)
- **Accent Light**: `#7878d7` (accent-500)
- **Alert**: `#ff5c5c` (alert-600)
- **Text**: `#ffffff` (white)
- **Gray**: `#424242` (gray-200), `#737373` (gray-100)

### Tipografia

- **Fonte**: Inter (Google Fonts)
- **Título**: 32px, weight 600
- **Conteúdo**: 16px, line-height 32px
- **Botões**: 14px, weight 500

## 🚀 Como Executar

1. Clone ou baixe o projeto
2. Abra o arquivo `index.html` em qualquer navegador moderno
3. Comece a editar os prompts clicando nos campos de título e conteúdo

## 📝 Como Usar

### Criando um Novo Prompt

1. Clique no botão **"Novo prompt"** na sidebar
2. Digite o título na área de título
3. Escreva o conteúdo do prompt na área de conteúdo
4. Clique em **"Salvar"** para persistir o prompt

### Editando um Prompt Existente

1. Na sidebar, clique em um prompt da lista para carregá-lo
2. Edite o título ou conteúdo conforme necessário
3. Clique em **"Salvar"** para salvar as alterações

### Outras Funcionalidades

- **Copiar**: Use o botão "Copiar" para copiar o conteúdo para a área de transferência
- **Buscar**: Digite na barra de busca para filtrar prompts por título
- **Remover**: Clique no ícone de lixeira ao lado de um prompt para removê-lo
- **Sidebar**: Use os botões de abrir/fechar para controlar a visibilidade da sidebar

## 🔧 Conceitos Demonstrados

### CSS

#### Layout

- **Flexbox**: Para layout principal e alinhamento de elementos
- **Viewport Units**: `100vh` e `100vw` para ocupar toda a tela
- **Gap**: Para espaçamento consistente entre elementos

#### Componentes

- **Botões**: Estados hover, outline e primary
- **Campos Editáveis**: Placeholders dinâmicos com pseudo-elementos
- **Scrollbar**: Customização da barra de rolagem

#### Responsividade

- **Meta viewport**: Para dispositivos móveis
- **Unidades relativas**: Para escalabilidade
- **Flexbox**: Para adaptação automática

### JavaScript

#### Funcionalidades Principais

- **localStorage**: Persistência de dados no navegador
- **Clipboard API**: Cópia de conteúdo para área de transferência
- **Event Delegation**: Manipulação eficiente de eventos
- **DOM Manipulation**: Criação e atualização dinâmica de elementos

#### Padrões de Código

- **Separação de responsabilidades**: Funções específicas para cada funcionalidade
- **Estado centralizado**: Objeto `state` para gerenciar dados da aplicação
- **Validação de entrada**: Verificação de campos obrigatórios
- **Error Handling**: Tratamento de erros com try/catch

## 🎓 Objetivos de Aprendizado

Este projeto foi desenvolvido para praticar:

### HTML & CSS

- ✅ Estruturação semântica de HTML
- ✅ Organização de CSS com metodologia BEM implícita
- ✅ Uso de variáveis CSS para design system
- ✅ Criação de componentes reutilizáveis
- ✅ Estados visuais e interações
- ✅ Layout responsivo com Flexbox
- ✅ Acessibilidade básica

### JavaScript

- ✅ Manipulação do DOM
- ✅ Gerenciamento de estado da aplicação
- ✅ Persistência de dados com localStorage
- ✅ Event handling e delegation
- ✅ Validação de formulários
- ✅ APIs nativas do navegador (Clipboard)
- ✅ Tratamento de erros

## 🔮 Próximos Passos

Para evoluir este projeto, considere implementar:

- [x] ✅ Funcionalidade JavaScript para salvar prompts
- [x] ✅ Sistema de busca e filtros
- [x] ✅ Persistência local (localStorage)
- [x] ✅ Validação de formulários
- [ ] Sistema de categorias para organizar prompts
- [ ] Exportação para diferentes formatos
- [ ] Temas personalizáveis
- [ ] Atalhos de teclado
- [ ] Sistema de favoritos
- [ ] Histórico de alterações
- [ ] Importação de prompts
- [ ] Compartilhamento de prompts

## 📄 Licença

Este projeto é de uso educacional e está disponível para fins de aprendizado.

---

**Desenvolvido com ❤️ para prática de HTML e CSS**
