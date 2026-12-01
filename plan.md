# PayGo — redesign premium global

## Direcção visual

Adoptar uma linguagem fintech internacional “Global Utility”: navy/ink profundo para confiança, violeta eléctrico como cor proprietária, teal para tecnologia e estados positivos, e superfícies claras no backoffice. A home terá uma presença editorial premium, com hero escuro, gradientes discretos, CTA violeta e componentes com mais contraste e menos neon.

## Implementação

- `assets/css/custom.css`: fonte global para páginas públicas e redesign da home.
- `admin/admin-theme.css`: sistema visual comum para todas as páginas de administração, preservando classes funcionais, IDs e responsividade.
- Todas as páginas públicas passam a carregar o CSS global.
- Todas as páginas `admin/*.html` passam a carregar o tema administrativo comum.
- A estrutura HTML e os scripts existentes serão preservados; a mudança é feita por tokens e CSS em camadas para reduzir risco funcional.

## Componentes

- Canvas, superfícies, bordas, tipografia e sombras tokenizados.
- Navegação, sidebar, cards, tabelas, formulários, badges, toasts e hero normalizados.
- Home com hero premium, cartão visual e secções de conversão mantendo o conteúdo actual.
