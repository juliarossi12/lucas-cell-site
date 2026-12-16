# Lucas Cell – site

Site da Lucas Cell, assistência técnica de celular em Águas Lindas de Goiás (GO).

- `index.html`: página única. Funciona sem build: é só abrir no navegador ou publicar no GitHub Pages.
- `img/`: fotos da loja e logo.
- `favicon.svg`: logo em vetor.

## Publicar no GitHub Pages

1. No repositório, abra **Settings > Pages**.
2. Em **Source**, escolha **Deploy from a branch**, depois a branch `main` e a pasta `/ (root)`.
3. Salve. Em poucos minutos o site fica em `https://SEU-USUARIO.github.io/lucas-cell-site/`.

## Ligar o domínio (lucascell.com.br)

1. Em **Settings > Pages > Custom domain**, digite `lucascell.com.br` e salve.
2. No registro.br, no DNS do domínio, crie estes registros:
   - `A` para `@` apontando para 185.199.108.153, 185.199.109.153, 185.199.110.153 e 185.199.111.153;
   - `CNAME` para `www` apontando para `SEU-USUARIO.github.io`.
3. Depois que o domínio funcionar, marque **Enforce HTTPS**.

## Pendências

- Preencher o prazo de garantia: procurar `[PRAZO DA GARANTIA]` no `index.html`.
