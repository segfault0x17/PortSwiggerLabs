## Payload

<>`<img src=1 onerror=alert(1)>`

Por que funciona:

| Passo | O que acontece |
|-------|---------------|
| 1. Você envia | `<><img src=1 onerror=alert(1)>` |
| 2. `replace('<', '&lt;')` | Só pega o **primeiro** `<` → `&lt;><img src=1 onerror=alert(1)>` |
| 3. `replace('>', '&gt;')` | Só pega o **primeiro** `>` → `&lt;&gt;<img src=1 onerror=alert(1)>` |
| 4. Vai para `innerHTML` | `&lt;&gt;` renderiza como texto `<>`, e `<img src=1 onerror=alert(1)>` **executa** |

Os <> no início "consumem" a única substituição que a função faz, e o <img> real passa reto.

Resumindo: o que você estava tentando (pré-encodar &lt;) é um bypass para funções que escapam < mas não &. Aqui o problema é diferente — 
a função só escapa a primeira ocorrência. ⁠ 
O <> no início é o "isca" que faz a função "queimar" sua única chance de escape.

## Por que <<`img src=1 onerror=alert(1)`>> não funciona?

| Passo | Resultado |
|-------|-----------|
| `replace('<', '&lt;')` pega o **1º** `<` | `&lt;<img src=1 onerror=alert(1)>>` |
| `replace('>', '&gt;')` pega o **1º** `>` | `&lt;<img src=1 onerror=alert(1)&gt;>` |

Agora o browser interpreta:

- &lt; → texto <
- <img src=1 onerror=alert(1) → tag incompleta (nunca recebeu o > que fecha)
- &gt; → texto > (decodifica como caractere, não como fechamento de tag)
- `>` → texto `>`

A tag <img fica "aberta" para sempre — o browser não a reconhece como elemento válido, então o onerror nunca dispara.

Comparando com <> no início:

| Payload | O `>` da função pega | A tag `<img...>` fica |
|---------|----------------------|----------------------|
| `<><img src=1 onerror=alert(1)>` | O `>` da **isca** (o `>` do `<>`) | **Inteira**, com seu próprio `>` intacto → executa |
| `<<img src=1 onerror=alert(1)>>` | O `>` **da tag** (o último `>`) | **Sem fechamento** → não executa |

A regra: a isca precisa consumir a substituição da função antes da tag real. <> no início faz isso (o > da isca é o primeiro > do string). 
<< no início não — o primeiro > que a função encontra já é o da tag.
