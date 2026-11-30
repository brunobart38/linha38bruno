# Calculadora Compra & Revenda

Baseada na folha Google "Compra & Revenda | Investir em Imobiliário" (folha Compra&Revenda).

- **Ficheiro:** `calculadora-compra-revenda.html`, uma página única sem dependências externas. Pode ser colada num bloco HTML ou incorporada num `<iframe>`.
- **No site:** o site linha38.com é gerido pelo Bohdan. Para a pôr online, envie-lhe este ficheiro.
- **WhatsApp:** tem o botão "Enviar por WhatsApp", que envia um resumo dos dois cenários. Quando a página está online, o resumo inclui também um link para a mesma simulação. No telemóvel aparece um cenário de cada vez. Os valores estão escritos no próprio ficheiro, por isso aparecem mesmo sem JavaScript.

## Secções e parâmetros (dois cenários lado a lado)

| Secção | Valores editáveis | Calculados |
|---|---|---|
| Imóvel e aquisição | Venda estimada, VPT, compra, finalidade (Isento / HPP / HS), escritura, registos, CPCV | IMT, IS 0,8%, total |
| Financiamento do imóvel | % financiada, prazo, TAN, comissões, IS %, registo de hipoteca | Valor financiado, IS €, prestação, total |
| Obras | Orçamento ou método m² (área × €/m²), zona ARU | Orçamento com IVA (6% em ARU, 23% fora) |
| Financiamento da obra | % financiada, prazo, TAN, comissões, IS %, hipoteca, tranches | Valor, IS €, tranches, prestação, total |
| Retenção | Meses, seguros, condomínio, eletricidade, água | Juros mensais, total |
| Venda | Comissão %, CPCV, penalizações de amortização antecipada | Comissão + IVA, penalizações, total |
| Impostos | Empresa (IRC) ou Particular (IRS) | Imposto sobre o lucro |

## Resultados

Capitais próprios, custos associados, lucro bruto e lucro após impostos, retorno total (antes e depois de impostos), cash-on-cash e retorno anualizado (simples).

## Notas sobre a folha original

- No Cenário 1, o valor de compra é 10 000 €, o que parece um erro de digitação e dá um retorno de 384%.
- A folha calcula os retornos com o lucro **antes** de impostos. A calculadora mostra os dois.
- O retorno anualizado é proporcional (retorno × 12 ÷ meses), não composto.
- Os impostos estão simplificados: uma taxa única, sem derrama nem a taxa reduzida para PME. A isenção de IMT para revenda tem condições. Confirme sempre com o contabilista ou com os advogados.
- As tabelas de IMT são as de 2026 (Continente).
