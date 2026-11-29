# NLP with Deepp learning

![alt text](image-15.png)


## CNN

Han sido adaptadas para NLPpara identificarlocales o caracteristicas en los datos, como la presencia de ciertas ppalabras o frases.
Utilizan filtros (kernels)  que se aplican a subsecuencias de la entrada para producir una representacion condensada de caracteríosticas
Son efectivas para tareas de clasificación de texto y análisis de sentimienntosdonde la presencia de ciertos n-gramas o combinaciones de palabras es más importante que el orden completo de las palabras
Generalmente más rápdias de entrenar y más fáciles de paralelizar que los modelos de secuencia
Combinadas con capas de pooling, permiten destacar palabras más relevantes y disminuir el ruido
![alt text](image-16.png)
![alt text](image-17.png)

## LSTM
Los modelos de secuencia (RNN, GRU, LSTM) están especificamente diseñlados para manejar secuencias de datos. Por tanto, el orden y el contexto de las palabras son importantes
Capturan información a lo largo del tiempo manteniendo un estado (memoria) que se actualiza a medida que se procesa cada elemento de la secuencia
Sin embargo, los lenguajes deben capturarse en dos sentidos (bidireccional)
Son particularmente buenos para tareas como modelado de lenguaje, generación de texto y traducciónautomatica

![alt text](image-18.png)
![alt text](image-19.png)
![alt text](image-20.png)

## encoder-decoder (seq2seq)

Las arquitecturas seq2seq tambien conocidas como encoder-decoder, son modelos de aprendizaje profundo diseñadospara transformar secuencias de entrada en secuencias de salida

Se compone de dos partes principales: el codificador (encoder) y el decodificador (decoder)

![alt text](image-21.png)

### encoder
- toma una secuencia de entrada y la pprocesa para generar una representacion compacta de esta.
- El propósito  del encoder es comprender y codificar la información de entrada en un formatoque el modelopueda utilizarpara realizar la tarea esperadoa
- En tareas de traducción, por ejemplo, el encoder leería la oración en el idioma fuente y la transformaría en un conjunto de vectores que capturan su significado

### decoder
- Toma el vector de contexto generadopor el encoder y comienza el proceso de generarla secuencia de salida, paso a paso
- En cada paso, se basa en el estado actual y la información recibida del encoderpara predecirel siguiente elemento de la secuencia de salida. Continúa este proceso hasta que se genera una señal de paradao hasta que se alcanza un límite predefinidode longitud de secuencia
- En el caso de la traducción, el decodificador usaría el vector de conntexto para empezar a generar la oracion en el idioma objetivo, palabra por palabra

![alt text](image-22.png)

![alt text](image-23.png)

![alt text](image-24.png)