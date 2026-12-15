# ChessNotes — Feedback Site

Site estático preparado para **GitHub Pages**, construído a partir do layout do Figma (`iPhone 16 - 1`) com formulário de feedback integrado ao **Formspree** via `@formspree/ajax`.

## Estrutura

- `index.html` — Página principal com hero do Figma e formulário "deixe seu feedback para o chessnotes" (`https://formspree.io/f/xwlbbjwl`).
- `styles.css` — Estilos responsivos (mobile-first fiel ao frame `393×852` + composição balanceada em desktop) usando tipografia **Satoshi**.
- `assets/leomokadraw.svg`, `assets/art-08.svg`, `assets/art-union.svg` — Ilustração e detalhes vetoriais exportados do Figma.
- `.nojekyll` — Mantém o deploy puramente estático no GitHub Pages.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub e envie este diretório para a branch `main`.
2. Em **Settings → Pages**, selecione **Source: Deploy from a branch**, branch `main` e pasta `/ (root)`.
3. Salve e aguarde alguns instantes para a URL `https://<seu-usuario>.github.io/<repositorio>/` ficar disponível.
