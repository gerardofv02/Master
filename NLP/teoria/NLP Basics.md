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

## tf-idf teorico

Es un algortimo utilizando en NLP donde se recupera informaciónpara reflejar la importancia de una palabra en un documento dentro de una coleccion de documentos o corpus.

Este método es ampliamente utilizado para la extracción  de características en tareas comola clasificaciñon de textos, analisis de sentimientos  y la recomendacion de sistemas. Permite a los sistemas de busqueda y otros sistemas de procesamientode texto de priorizarla spalabras en los documentosen funcion de dos formulas: TF y IDF

![alt text](image-1.png)

ESta puntuacion es alta  para terminos que son frecuentes  en un documento particular pero no en muchos documentos del corpuslo que significa que estos terminos son potencialmente mas relevantes para ese documetnoo. EL tf se calcula para cada documento, mientras que el IDF se calcula de forma global al corpuis
para  cada una de las filas
t = frecuencia con la que aparece un termino
d= ponderada en funcion de cuantas veces se repite en el documento
D= dividido por cuantas veces sale entodoso los docuemtnso

### TF (term-frecuency)

REfleja la frecuencia con la que un termino (palabra) aparece en un documento. Es simplemente el numero de veces que aparece un termino en un documento, dividido por el numero total de terminos en ese documento. Esto ayuda a ajustar por el hecho de que algunos documentosson mas largos que otros
![alt text](image-2.png)

### IDF (Inverse- document frecuency)

Evalúa la importancia de un termino en todo el corpus. La idea es que si una palabra aparece en muchos documentos, es menos significativa para identificar un documento en particular. Se calcula tomando el logaritmo de  la division del numero total de documentospor el numero de documentos que contiene el termino

![alt text](image-3.png)

Ejemplo:
![alt text](image-4.png)
![alt text](image-5.png)

Esto sirve para evaluar cuan importante son la spaablaras que hay en todo mi corpus.

## Stopwords

Uno de los trucos es quitar algunas palabras que funcionen como conectores y no aporten un significado real al texto.
Por ello estas deberian de eliminarse antes de entrar al modelo:

- Articulos: el, la, los, las, un, una, unos, unas
- Preposiciones: a, ante, bajo, con, contra, de, desde, en, entre, hacia, hasta, por, según, sin., sobre, tras
- pronombres: yo, tú, el, ella, nosotros, vosotros, ellos, ellas
- Conectores y conjunciones: y, e, ni, o, u, pero, aunque, sino, porque, como
- Adverbios comunes: muy, bien, mal, antes, después, tarde, pronto, aqui, alli, ahora, antes
- Verbos auxiliares y modales: ser, estar, haber, tener, poder, deber

Estas palarbas suelen filtrarse en el analiss de texto para enfocarse en palabras que aportan significados más específicos y relevantes al contenido que se está aproximando

## FUrther readings

Este tema se puede completar con el algortimos Latent Dirichleet Allocation. ESte algortimo se utiliza para describir colecciones de documentos con palarbas que se generan a partir de una mezcla de temas. Así cada tema se caracterizapor una distribución de palabras (topic modeling)

Un uso habitual es el de clasificar una coleccion de textos no supervisados en diferentes grupos. EL caso de uso es muy similar al visto de TF*IDF + KMEANS (celdas). Sin embargo el enfoque matemático es distinto

## REgular expressions

- Las expresiones regulares  son una secuencia de caracteres que forman un patro de busqueda

- Su utilidad principal es encontrar, extraer o reemplazar información dentro de grandes bloques de texto siguiendo reglas específicas

Ejemplos: ![alt text](image-6.png)

Importante para los regex:
![alt text](image-7.png)