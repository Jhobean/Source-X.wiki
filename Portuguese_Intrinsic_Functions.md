# Portuguese:Intrinsic Functions

{{Languages|Intrinsic_Functions}}

Funções intrínsecas são funções especiais que somente podem ser usadas em funções de avaliação, como [EVAL](EVAL.md), [FEVAL](FEVAL.md), [FHVAL](FHVAL.md), [FVAL](FVAL.md) e [HVAL](HVAL.md). Algumas das funções e propriedades embutidas irão avaliar automaticamente seus parâmetros, por exemplo a função [IF](IF.md) e [WHILE](WHILE.md) automaticamente irão avaliar suas condicionais.

Diferente da sintaxe para funções normais (&lt;FUNCTION args&gt;), a sintaxe para retornar um valor de uma função intrínseca é:

<tt>FUNCTION(*args*)<br /></tt>

A tabela a seguir detalha todas as funções intrínsecas no SphereServer:

{| border="1" cellspacing="4" cellpadding="4"
| **Nome** || **Descrição**
|-
| [COS](COS.md)(*valor*) || Retorna o cosseno de *valor*.
|-
| [ID](ID.md)(*defname*) || Retorna o valor numérico de *defname*.
|-
| [ISOBSCENE](ISOBSCENE.md)(*texto*) || Retorna 1 se *texto* é considerado como texto obsceno.
|-
| [ISNUMERIC](ISNUMERIC.md)(*valor*) || Retorna 1 se *valor* é numérico.
|-
| [LOGARITHM](LOGARITHM.md)(*valor*) || Retorna o logarítimo na base-10 de *valor*.
|-
| [LOGARITHM](LOGARITHM.md)(*valor*, *base*) || Retorna o logarítimo de *value* na base-*base* . (Aceita "e" e "pi" como bases, bem como valores numéricos)
|-
| [NAPIERPOW](NAPIERPOW.md)(*valor*) || Retorna e neperiano (2.7182818) para o power de *valor*.
|-
| [QVAL](QVAL.md)(*a, b, less_than, equal_to, greater_than*) || Retorna *less_than* se *a* é menor/menos que *b*, *equal_to* se *a* é igual a *b*, ou *greater_than* se *a* é maior/mais que *b*.
|-
| [RAND](RAND.md)(*valor*) || Retorna um valor aleatório entre 0 e *valor-1*.
|-
| [RAND](RAND.md)(*min, max*) || Retorna um valor aleatório entre *min* e *max*.
|-
| [RANDBELL](RANDBELL.md)(*valor, variância*) || Calcula um valor baseado na curva em forma de sino (Gauss).
|-
| [SIN](SIN.md)(*valor*) || Retorna o seno de *valor*.
|-
| [STRCMP](STRCMP.md)(*linha1, linha2*) || Compara *linha1* com *linha2* e retorna o resultado. Sensível a caixa alta. (<= 1 = *linha1* menor/menos que *linha2*, 0 = *linha1* igual a/equivalente *linha2*, >= 1 = *linha1* maior/mais que *linha2*)
|-
| [STRCMPI](STRCMPI.md)(*linha1, linha2*) || Compara *linha1* com *linha2* e retorna o resultado. NÃO sensível a caixa alta. (<= 1 = *linha1* menor/menos que *linha2*, 0 = *linha1* igual a/equivalente *linha2*, >= 1 = *linha1* maior/mais que *linha2*)
|-
| [STRINDEXOF](STRINDEXOF.md)(*texto, search, n*) || Retorna o indice da sequencia de caracteres *search*  no *texto*, a começar do caractere número *n*. (começando de zero)
|-
| [STRLEN](STRLEN.md)(*texto*) || Retorna o comprimento de *texto*.
|-
| [STRMATCH](STRMATCH.md)(*padrão, texto*) || Retorna 1 se *texto* corresponde especificamente ao *padrão*.
|-
| [STRREGEX](STRREGEX.md)(*padrão, texto*) || Retorna 1 se *texto* corresponde à expressão regular especificada *padrão*.
|-
| [SQRT](SQRT.md)(*valor*) || Retorna a raiz quadrada de *value*.
|-
| [TAN](TAN.md)(*valor*) || Retorna a tangente de *value*.
|}

[Category: Reference Compendium](Category:_Reference_Compendium.md)
[Category: Scripts](Category:_Scripts.md)