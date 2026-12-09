# Rootkit Researchers

Site estático em inglês com quatro páginas. `index.html` abre o índice de papers, `resources.html` reúne as referências, `partners.html` lista as colaborações e `about.html` apresenta a comunidade.

## Prévia local

Abra `index.html` no navegador ou rode `python3 -m http.server 8000` na raiz e acesse `http://localhost:8000`.

## Logotipo em ASCII

O logotipo usa letras inclinadas no estilo Slant do FIGlet, com uma sombra em pontuação. O desenho aparece como texto no bloco `<pre class="ascii-logo">` de `index.html`. Os trechos de uma mesma letra usam o mesmo `--letter` para se moverem juntos na onda. A fonte do site é uma adaptação para web da [Terminus Font](https://terminus-font.sourceforge.net/).

Abra `assets/rootkit-logo.ans` no [teXt0wnz](https://text.0w.nz/) para editar a arte e suas cores.

## Adicionar um paper

1. Salve o paper na pasta `papers/` em HTML ou PDF.
2. Para o primeiro paper, troque `No papers published yet.` na seção **Papers** em `index.html` pela lista abaixo. Para os próximos, acrescente um `<li>` à mesma lista. Troque `.html` por `.pdf` no link quando necessário.

```html
<ul class="catalog">
  <li>
    <a href="papers/nome-do-paper.html">Título do paper</a>
    <p>Autor · <time datetime="2026-12-03">December 3, 2026</time></p>
  </li>
</ul>
```

3. Confira o link na prévia local e envie o paper e o `index.html` atualizado para a branch do GitHub Pages.

## GitHub Pages

1. Envie os quatro arquivos HTML, `assets/` e `.nojekyll` para a raiz do repositório. Inclua `papers/` quando houver artigos.
2. Em **Settings → Pages**, escolha **Deploy from a branch**.
3. Selecione `main` e `/ (root)`, depois clique em **Save**.

[Documentação do GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
