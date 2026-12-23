# Minha biblioteca

Versão 2.2. A versão 1 está preservada no ramo `versao-1` deste repositório.

Página estática que lê códigos de barras de livros pela câmera (celular ou webcam) e monta uma base de ISBN.

## Uso
1. Abra a página publicada (GitHub Pages) e permita a câmera.
2. **Iniciar leitura** para ler pelo vídeo, ou **Ler de uma foto**.
3. **Identificar pendentes** consulta a CBL (via BrasilAPI), o Open Library e o Google Books. O Google Books pede uma chave própria, informada na aba Leitor e guardada só no navegador.
4. **Baixar base (CSV)** ou **Baixar backup (JSON)**.

## Dados e privacidade
A lista fica somente no navegador (localStorage). Na identificação, apenas o ISBN é enviado ao Google Books e ao Open Library.
Para discos, o código de barras, o número de catálogo ou o artista e o título são enviados ao MusicBrainz; as capas vêm do Cover Art Archive.

## Publicação
Settings → Pages → Deploy from a branch → `main` / `(root)`.

## Terceiros
`zxing.min.js`: [@zxing/library](https://github.com/zxing-js/library) 0.23.0, licença Apache-2.0 (`LICENSE-zxing.txt`).

## Biblioteca virtual

O leiaute tem sete abas (Leitor, Histórico, Minha estante, Discos, Capas, Planilha e Informações) e uma barra de progresso à direita.
A aba Planilha importa XLSX ou CSV para ser complementada pelas leituras e baixa o resultado em CSV.
No XLSX, todas as abas visíveis são lidas: as que têm coluna Título ou ISBN viram itens; as demais ficam na aba Informações, só no navegador e no backup.
"Buscar ISBN por título" propõe edições para as linhas sem código; nada é gravado sem confirmação.

Os livros escaneados preenchem prateleiras automáticas de 20; ao completar uma, a próxima se abre.
Opcionalmente, crie prateleiras com o nome dos móveis (ex.: `escritório`, 3 gera `escritório-1` a `escritório-3`) e mova os livros arrastando ou pelo painel da capa.
A organização fica salva neste navegador e vai junto no backup.

## Minha estante

Vincule livros a `local-prateleira`, à mão ou a partir de uma foto da prateleira. A foto é lida no próprio aparelho
(Tesseract.js, licença Apache-2.0, pasta `ocr/`) e gera sugestões que precisam de confirmação.

## Discos

No Leitor, escolha CD, DVD ou Vinil. A moldura circular (disco) ou quadrada (capa) recorta a imagem, e o texto é lido no próprio aparelho
(Tesseract.js) para sugerir o item da lista; nada é gravado sem confirmação. A imagem lida pode servir de capa. O CD é identificado pelo código de barras; o vinil, pelo número de catálogo ou pelo artista e título.
Os dados vêm do MusicBrainz (uma consulta por segundo, sem chave) e a edição precisa ser confirmada. A aba Discos mostra os CDs e DVDs em um expositor giratório.

## Capas

A aba Capas percorre os itens sem capa e propõe imagens, que só são gravadas após a escolha. Para isso, o título e o autor ou artista
são enviados ao Open Library e, com chave, ao Google Books (livros), ou ao MusicBrainz e à Wikipédia (discos). Também aceita foto ou imagem colada.
