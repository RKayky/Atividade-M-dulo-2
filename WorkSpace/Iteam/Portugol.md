___
###### Sintaxe e Lógica 

``` pascal
algoritmo "Olá mundo"
var

inicio
escreva("Olá mundo") // Comando de saída do portugol, ele printa coisas na tela
escreval ("Me livrei da maldição") // Salta pra linha de baixo

fimalgoritmo
```
###### Variáveis:
→ São “Armários” espaços, que nada mais é a representação básica da memória do computador. Cada espaço recebe um “etiqueta” e um dado. Variáveis simples só aceitam dados únicos, pra colocar outro é preciso retirar.

+ **Padrão:** 
+ NOME: Tipo_de_dado, ele são etiquetas dos dados que especificam o <mark style="background: #ABF7F7A6;">tipo do dado</mark> e o <mark style="background: #ADCCFFA6;">próprio dado</mark>

Ou seja um <mark style="background: #ABF7F7A6;">IDENTIFICADOR</mark> e um <mark style="background: #FFB86CA6;">Tipo</mark>
→ O identificadores devem ter esses seguintes requisitos:
1. Deve começar com uma letra
2. Os próximos devem ser letras ou números 
3. Não podem usar nenhum símbolo, exceto “underline _”
4. Não podem conter espaços em branco
5. Sem acentos 
6. Não pode ser uma palavra <mark style="background: #ADCCFFA6;">reservada</mark> : Palavras que fazem parte da sintaxe

**Tipos Primitivos:** 

1.  Inteiros: Apenas números dos conjuntos do naturais
2. Real: Conjunto do reais 
3. Caractere: “a” “Tudo entre Aspas”
4. Bool/lógico 


**Algoritmo multiplicar por 2**
→ O usuário devera entra com N valor. O computador guardara o N valor multiplicado por 2 na variavel Resul. O resultado aparecerar na tela.

``` pascal
algoritmo "2"

var
n1, multi: inteiro

inicio

escreval("digite um número ")
leia(n1)

multi <- n1 * 2
 
escreva("O resultado é", multi)

fimalgoritmo

```

**Algoritmo maior que 0**
``` pascal
algoritmo "Maior que zero"

var
n1: inteiro

inicio

escreval("digite um número ")
leia(n1)

	Se n1 > 0 então
		escreva("O número é maior que 0")
	Senão 
		escreva("O número é menor que 0 (negativo)")
	FIm se

fimalgoritmo

```

``` pascal
algoritmo "Media"

var
n1, n2, soma: Real

inicio

escreval("digite a primeira nota ")
leia(n1)

escreval("Digite a segunda nota ")
leia(n2)

	Se soma >= 7 então
		escreva("Passou")
	Senão 
		escreva("Reprovou")
	FIm se

fimalgoritmo

```

**Atribuição**:
|→ msg ← “Olá mundo”
A variável msg recebe Olá mundo 

**Entrada e Saída de dodos**

Saída são: Escreva, escreval… são para mostrar os outputs do sistema
Entrada são: Leia… recebe os dados 

``` pascal
algoritmo "test"
Const

	Valor_fixo = 9090
	
var
n1, n2, soma: Real

inicio


fimalgoritmo

```

