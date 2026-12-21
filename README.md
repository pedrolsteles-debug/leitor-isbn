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

## Estante virtual

Informe o local e o número de prateleiras (ex.: `escritório`, 3) para criar `escritório-1` a `escritório-3`.
Arraste cada livro para a prateleira, ou clique nele e escolha a prateleira no painel da capa.
A organização fica salva neste navegador e vai junto no backup.
