# Portal ADREDU
Site estático, sem build. Todos os links apontam para https://linktr.ee/ADREDU

## GitHub
1. Extraia o ZIP.
2. Crie um repositório (ex.: `adredu-portal`).
3. Em **Add file > Upload files**, arraste o CONTEÚDO da pasta (o `index.html` fica na raiz) e faça o commit.

## Cloudflare Pages
1. Painel Cloudflare > **Workers & Pages > Create > Pages > Connect to Git**.
2. Escolha o repositório. Framework preset: **None**. Build command: vazio. Output directory: `/`.
3. **Save and Deploy**. Cada novo commit publica de novo.
