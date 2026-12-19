# Site de Leto Neto

Site estático (só HTML e CSS). Páginas:

- `index.html`: início (foto, frase de destaque, redes)
- `sobre.html`: sobre mim
- `desenvolvedor.html`: lista de apps
- `beba-agua.html`: página do app Beba Água
- `privacidade.html`: política de privacidade do Beba Água
- `empreendedor.html`: "Em breve"
- `contato.html`: e-mail e redes sociais
- `style.css`: todo o visual
- `img/`: fotos

Para ver no computador, basta abrir o `index.html` no navegador.

## Antes de publicar

- Em `beba-agua.html`, troque o `href="#"` do botão "Google Play" pelo link do app na Play Store.
- Em `privacidade.html`, ajuste a data de atualização se mudar o texto.

## Opção 1: GitHub Pages (grátis)

1. Crie uma conta em github.com (se ainda não tiver).
2. Crie um repositório novo e público (ex.: `meus-apps`).
3. Envie os arquivos desta pasta para a raiz do repositório
   (pelo site: **Add file → Upload files**, arraste tudo e clique em **Commit changes**).
4. Vá em **Settings → Pages**.
5. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e clique em **Save**.
6. Em alguns minutos o site estará em `https://SEU-USUARIO.github.io/meus-apps/`.

O arquivo `.nojekyll` já está incluído para o GitHub servir os arquivos como estão.

## Opção 2: Cloudflare Pages (grátis)

1. Crie uma conta em dash.cloudflare.com.
2. Vá em **Workers & Pages → Create → Pages**.
3. Escolha **Upload assets** (enviar arquivos) ou **Connect to Git** (se o site já estiver no GitHub).
4. Dê um nome ao projeto e envie esta pasta.
   - Se conectar ao Git: deixe **Build command** vazio e **Build output directory** como `/`.
5. Clique em **Deploy**. O site ficará em `https://NOME-DO-PROJETO.pages.dev`.

## Link para a Play Store

Na Google Play Console, use `https://.../privacidade.html` (o endereço final do seu site)
como URL da política de privacidade do app.
