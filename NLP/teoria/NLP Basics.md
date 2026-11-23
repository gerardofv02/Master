# NLP

COnceptos básicos

## tokenizacion

ES el proceso de dividir el texto en unidades mínimas significativas como palabras, signos de puntuación, símbolos,...

![alt text](image.png)

La tokenización suele ser el primer paso en todo proceso de NLP

Este paso es necesario porque la maquina necesita decomponer los datos del lenguajenatural en los elementos más básicos (tokens) para poder analizar cada elemento en el contexto de los demás elementos

### word tokenizer
La tokenizacion funciona sin simbolos de puntuacion. Algunos mas etrictos funcionan con estos pero no suele (el word tokenizer)

### character-based tokenizer
La tokenizacion funciona separando los caracteres. Es muy caro computacionalmente y es algo que está descartado

### sub-word based tokenizer

A dia de hoy si nos tienen que cobrar el cconsumo, te cobran por el numero de tokens que envias y recibes, pero aqui cortan las palabras y funciona bien. SEgún el llm funciona de forma distinto.

El primer paso para poder trabajr con un algoritmo mediante computo matematico es con un dataset numerico
La tokenizacion consiste en traducir caracteres a numeros. (palabras a numeros) 

## padding

ES la operacion con la que ajustamos las secuencias de varios vectores a una longitud comun

Una de las ventajas es que, cuando vamos a introducir estos vectores en redes neuronales el padding nos permite estandarizarlas dimensiones de los inputs

Basicamente se les añade un valor 0 para ajustar el tamaño al máximo. La red neurnala parender´a que los 0 no aportan palabras

