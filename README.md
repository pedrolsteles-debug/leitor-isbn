# Minha biblioteca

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

## Biblioteca virtual

O leiaute tem quatro abas (Leitor, Histórico, Minha estante e Planilha) e uma barra de progresso à direita.
A aba Planilha importa XLSX ou CSV para ser complementada pelas leituras e baixa o resultado em CSV.
"Buscar ISBN por título" propõe edições para as linhas sem código; nada é gravado sem confirmação.

Os livros escaneados preenchem prateleiras automáticas de 20; ao completar uma, a próxima se abre.
Opcionalmente, crie prateleiras com o nome dos móveis (ex.: `escritório`, 3 gera `escritório-1` a `escritório-3`) e mova os livros arrastando ou pelo painel da capa.
A organização fica salva neste navegador e vai junto no backup.

## Minha estante

Vincule livros a `local-prateleira`, à mão ou a partir de uma foto da prateleira. A foto é lida no próprio aparelho
(Tesseract.js, licença Apache-2.0, pasta `ocr/`) e gera sugestões que precisam de confirmação.
