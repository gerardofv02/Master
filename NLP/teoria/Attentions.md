# Attention

Hay problemas con el encoder-decoder. 
Los modelos seq2seq tradicionales (RNNs, LSTM y GRU) presentan limitaciones cuando trabajan con secuencias de texxto grandes    
En estos modelos el vector de conextopresenta un cuello de botella al tener limitadas las dimensioonesen las que se almacena esta información

Como solucion, en lugar de forzar a todo el input a un solo vector, la Attention es un mecanismoque nos permite en cada paso de la salida, se 'mire hacia atrás' directamentea las partes relevantes de la secuencia de entrada original

Attention es un mecanismo que nos permite centrarnos en la parte mas importante  de la ffrase/oracion/texto de entrada que, en cada paso de generacion de texto prioriza la informaicon de contexto mas relevante

Asi:
- Durante el entrenamiento, cada unidad (o cabeza) de Attention ignorarála inforamción irrelevante y se centra en la información importante que considera
- Durante la generación de texto de salida, recupera dinámicamente esta información durante el procesode elegir la palabra a generar

## moptoivacion:

Una de llas tareas mas importantes en los language models (LMs) es predecir la próxima palabra basándose en el contexto de las palabras anteriores:
![alt text](image-25.png)

## self-attention

Durante el proceso de entrenamiento de un mecanismo de Attention, este trata de entender la relación entre las palabras en cada fraseconsigo misma (self-attention)
![alt text](image-26.png)

## Attentiojn is all you need

El mecanismo de Attention priomeramente abordado como una parte de RNN sobre arquitecturas   encoder-decoder.

Sin embargo fue en 2017con el Artículo Attention is all you need cuando fue introducido con mayor éxito:
- Primera vez introducido con MLP
- Primera vez con una capa Scaled

Este mecanismo funcionaba tan bien que dio lugar al nacimiento de los transformers (con Bert como primera arquitectura transformer)

## attention mechanism

Los mecanismos de Attention toman un conjunto de vectores como entrada y tienen la tarea de producir otro conjunto de vectores de salida

Lo que se genere variará según el tipo de mecanismo empleado.
- En el caso del hard atytention, cada vecotr resultante se enfoca exclusivamente en un solo vectorde entrada, el que ocupa la misma posición que el
- El de soft attention crea vecotres que resultan la mezcla de todos los vectores de entrada
- el de self-attention es una variante de soft attention donde la relevancia de cada vector de entrada se determina según su parecidocon los demas vectores ingresados

![alt text](image-27.png)

![alt text](image-29.png)

## scaled dot-product self attention

Mientras que el dot-product Attention exisitia antes de este articulo, la introduccion de un factor de escala mejoró significativamente el rendimiento del mecanismo

El scaled dot-product Attention toma tres conjuntos de vectores como entrada:
Queries (Q), Keys (K), Values (V):

- Query: Cuán relevantes son otros elementos (como palabras en una oracion) respecto al elemento actual
- Key: Cuando una query busca la relevancia o atención de otrosw elementos, s ecompara con las keys para determinarque tan alineados o similares son
- Values: son  los que realmente se agregan o toman en cuenta. Representanla informacion real que se quiere extraer de la secuencia de referencia, ponderada por lla importancia calculada en el pproceso de antención

![alt text](image-28.png)

Pimrero se calculanmlas puntuaciones de atencion mediante el producto punto de queries con keys , y luego se escalan por un factor derivado dfe la dimension de las keys:

![alt text](image-30.png)

- El escaalado es crucioal. sin este termino los productos puintopodrían crecer miuy grandes en magnitud, empujando la funcion softmax hacia regionesdonde tiene gradientes muy pequeños (es decir, en el problema del gradiente que desaparece)
- A las puntuciones resultantes se les aplicala función softmaxpara obtener los pesos de atencion, asegurando que sumen 1 y puedan interpretarse como probabilidades
- Finalmente, los pesos de atención se multiplican por el conjunto de vectores Values,para obtener el resultado final del mecanismo de atencion

![alt text](image-31.png)
![alt text](image-32.png)

## multihead attention

En lugar de tener una sola 'cabeza' de Scaled dot-product attention analizandola secuencia de entrada una vez, multihead attention utiliza múltiples cabezas de atenciónque operan en paralelo

Cada cabeza de atencion aprende a enfocarse en diferentes partes de la secuenciade entrada, lo que permiteal modelo capturar una gama más rica de relaciones contextuales

![alt text](image-33.png)

![alt text](image-34.png)

# Transformers

Los transformers sonun rip