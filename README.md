# Leitor de ISBN

Página estática que lê códigos de barras de livros pela câmera (celular ou webcam) e monta uma base de ISBN.

## Uso
1. Abra a página publicada (GitHub Pages) e permita a câmera.
2. **Iniciar leitura** para ler pelo vídeo, ou **Ler de uma foto**.
3. **Identificar pendentes** consulta o Google Books e, na falta, o Open Library.
4. **Baixar base (CSV)** ou **Baixar backup (JSON)**.

## Dados e privacidade
A lista fica somente no navegador (localStorage). Na identificação, apenas o ISBN é enviado ao Google Books e ao Open Library.

## Publicação
Settings → Pages → Deploy from a branch → `main` / `(root)`.

## Terceiros
`zxing.min.js`: [@zxing/library](https://github.com/zxing-js/library) 0.23.0, licença Apache-2.0 (`LICENSE-zxing.txt`).
