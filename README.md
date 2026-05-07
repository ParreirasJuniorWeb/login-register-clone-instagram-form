# 🔐 Login & Cadastro - Interface de Autenticação

Uma interface de login e cadastro moderna, responsiva e estilizada, inspirada no design do Instagram. O projeto foi desenvolvido utilizando apenas **HTML semântico** e **CSS puro**, sem dependências externas ou JavaScript.

## 📋 Descrição do Projeto

Este projeto apresenta duas páginas interligadas:
- **Página de Login** (`index.html`) - Autenticação de usuários existentes
- **Página de Cadastro** (`register.html`) - Criação de novas contas

A interface oferece uma experiência visual atraente com design responsivo que se adapta perfeitamente a diferentes tamanhos de tela.

## ✨ Características

- ✅ **HTML Semântico** - Estrutura acessível e bem organizada
- ✅ **CSS Responsivo** - Media queries para dispositivos móveis, tablets e desktops
- ✅ **Design Moderno** - Interface limpa e intuitiva
- ✅ **Sem JavaScript** - Funcionalidade pura com HTML e CSS
- ✅ **Tipografia Google Fonts** - Fonte Roboto para melhor legibilidade
- ✅ **Navegação Intuitiva** - Links diretos entre as páginas de login e cadastro
- ✅ **Cross-browser Compatible** - Suporte aos principais navegadores

## 📁 Estrutura do Projeto
```
📦 projeto-login-cadastro 
    ├── 📄 index.html # Página de login 
    ├── 📄 register.html # Página de cadastro 
    ├── 🎨 style.css # Estilos compartilhados 
    ├── 📁 assets # Pasta de imagens e ícones  
    │    ├── info.png # Imagem de autenticação 
    │    └── code.svg # Ícone decorativo SVG 
    └── 📄 README.md # Este arquivo
```

## 🎨 Paleta de Cores

As cores utilizadas no projeto podem ser customizadas através das variáveis CSS definidas no `:root`:

| Variável | Valor | Uso |
|----------|-------|-----|
| `--bg-form` | `#FFF` | Fundo do formulário |
| `--text-color` | `#000` | Cor do texto |
| `--bg-button` | `#0056FB` | Fundo dos botões |
| `--bg-img-description-wrapper` | `#0056FB` | Fundo do painel lateral |
| `--border-radius` | `5px` | Raio dos bordos |

## 📱 Responsividade

O projeto utiliza **CSS Media Queries** para garantir perfeita adaptação em diferentes dispositivos:

### Breakpoints Utilizados

```css
/* Desktop - até 1333px */
@media (max-width: 1333px) { ... }

/* Tablet/Mobile - até 1000px */
@media (max-width: 1000px) { ... }
```

### Comportamentos Responsivos

#### Desktop (> 1333px)

 - Layout em duas colunas lado a lado
 - Formulário à esquerda, painel informativo à direita
 - Imagens e ícones decorativos visíveis

#### Tablet/Mobile (≤ 1000px)

 - Layout em coluna única
 - Formulário em topo, painel informativo abaixo
 - Scroll vertical para visualizar todo o conteúdo
 - Imagens ajustadas para melhor visualização

## 📄 Páginas

### 🔑 Página de Login (index.html)
Formulário para autenticação de usuários com campos:

- E-mail
- Senha
- Botão "Acessar"
- Link para cadastro

```HTML
<input type="text" placeholder="Digite seu e-mail" name="email" required />
<input type="password" placeholder="Digite sua senha" name="password" required />
```
### 📝 Página de Cadastro (register.html)
Formulário para criação de nova conta com campos:

- Nome completo
- E-mail
- Senha
- Aceitar termos e condições (checkbox)
- Botão "Criar conta"
- Link para login

```HTML
<input type="text" placeholder="Digite seu nome completo" name="name" required />
<input type="text" placeholder="Digite seu e-mail" name="email" required />
<input type="password" placeholder="Digite sua senha" name="password" required />
<input type="checkbox" name="terms" id="terms" required />
```

## 🎯 Componentes Principais

### Componente de Formulário
Estrutura reutilizável com:

- Inputs de texto e senha
- Botões com efeito hover
- Labels acessíveis
- Validação HTML nativa (required)
### Painel Informativo (Aparte)
- Imagem destacada
- Título motivacional
- Descrição com múltiplos parágrafos
- Design visual diferenciado com cor de fundo
### Elementos Decorativos
- Ícone SVG no canto do formulário (opacidade 0.3)
- Imagem de fundo do botão
- Efeitos visuais sutis

## 🔍 Detalhes Técnicos
### Resetar CSS
O projeto inclui um reset CSS completo para garantir consistência visual em todos os navegadores:
```CSS
* {
  margin: 0;
  border: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Roboto', sans-serif;
  text-decoration: none;
  outline: 0;
  border: none;
  overflow-x: hidden;
}
```

### Flexbox
Layout construído integralmente com Flexbox para máxima flexibilidade e responsividade:
```CSS
main {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
}
```

## Fontes
Utiliza a fonte **Roboto** do Google Fonts com pesos:

400 (Regular)
500 (Médio)
700 (Negrito)

## Efeitos Visuais
- Transição suave nos botões (0,5s easy-in-out)
- Transform ao passar o mouse
- Opacidade em elementos decorativos
- Z-index para controle de camadas

## 🚀 Como Utilizar
1. **Clone ou baixe o repositório**
```bash
git clone <url-do-repositorio>
cd projeto-login-cadastro
```
2. **Abra o arquivo `index.html` no navegador**
- Use um servidor local (recomendado):
```bash
    python -m http.server 8000
    # Acesse: http://localhost:8000
```
- Ou abra diretamente no navegador 

3. **Navegue entre as páginas** 
- Clique em "Cadastre-se" para ir para register.html
- Clique em "Faça login" para voltar a index.html

## Funcionalidades Futuras (Opcional)
Possíveis melhorias para versões futuras:

- ✏️ Validação de formulário com JavaScript
- 💾 Persistência de dados com LocalStorage
- 🔒 Sistema de autenticação backend
- 🌙 Modo escuro (Modo Escuro)
- 🔐 Recuperação de senha
- 📧 Verificação de email
- 🎭 Animações CSS avançadas

## Checklist de Validação
- ✅ [X] HTML semântico e validado
- ✅ [X] CSS puro sem pré-processadores
- ✅ [X] Sem dependências externas (exceto Google Fonts)
- ✅ [X] Sem JavaScript
- ✅ [X] Responsivo em todos os dispositivos
- ✅ [X] Acessibilidade básica implementada
- ✅ [X] Performance otimizada
- ✅ [X] Código bem organizado e comentado

## 🌐 Compatibilidade
Testado e compatível com os principais navegadores modernos:
- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari
- Opera

## 📚 Recursos Utilizados
- [Google Fonts - Roboto](https://fonts.google.com/specimen/Roboto)
- [SVG Icons - Flaticon](https://www.flaticon.com/)
- [Imagens de Autenticação - Unsplash](https://unsplash.com/s/photos/authentication)
- [CSS Tricks - Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [MDN Web Docs - CSS Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries/Using_media_queries)
- [W3C - HTML5 Validation](https://validator.w3.org/)
- [W3C - CSS Validation](https://jigsaw.w3.org/css-validator/)
- [Elementos Semânticos HTML5](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
- [CSS Flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox)
- [Consultas de Mídia CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/Media_Queries)

## 📝 Notas Importantes
- Este projeto é apenas a interface - sem funcionalidades de backend
- Nenhum JavaScript foi utilizado
- Os formulários não fazem submit de dados
- As imagens são placeholders e devem ser substituídas por suas próprias

## 📄 Licença
Este projeto está disponível para uso livre e educacional.

## 👨 💻 Autor
Desenvolvido como um exercício prático de HTML e CSS semântico.

Data de criação: 2026-05-07

## 📞 Suporte
Para dúvidas ou sugestões sobre o projeto, consulte o código comentado nos arquivos HTML e CSS.

## 🎉 Agradecimentos
Agradeço a todos os recursos e tutoriais que me ajudaram a desenvolver este projeto, especialmente a comunidade de desenvolvedores web que compartilha conhecimento e inspirações.

---
⭐ Se este projeto foi útil, considere marcar como favorito!