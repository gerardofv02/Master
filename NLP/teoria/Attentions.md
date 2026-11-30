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

Los transformers son un tipo de arquitectura de modelo que se ha vuelto fundamental en el procesamiento del lenguaje narutral (NLP) y en varias otras áreas de la inteligencia artificial
Se basan en mecanaismos de atencion. Esto les permite ponderar la importancia de diferentes partes de las oraciones de manera dinámica, lo que mejora su capacidad para entenderel contexto y las relaciones entre palabras
La arquitectura de los transformers se divide principalmente en dos componentes: el encoder y el decoder
Además es altamente paralelizable, lo que la hace muy eficientepara el entrenamientoen hardware moderno, como las GPUs

Hay arquitecturas que solo tienen encoder, hay otras con solo el decoder y hay otras con ambas. Si tuviesen ambas el encoder se terminaría metiendo enm el decoder
![alt text](image-35.png)

## encoder

El encoder transformala secuencia de entrada en uina secuencia de representaciones vectoriales

![alt text](image-36.png)
En el encoder se mete la frase entera y se va entrenando con los embeedinngs

![alt text](image-37.png)

Estas representaciojnes contienen tanto la información original de la entrada comoel contexto adicional recopilado a través del mecanismo de atenciónn

BERT(Bidirectional Encoder Representations from Transformers) solo utiliza encoder (encoder-only)

## decoder

El decoder transforma palabra a palabra, de forma auto-regresiva, la secuenciade entrada en una secuencia de salida>(seq2seq)

![alt text](image-38.png)
![alt text](image-39.png)

GPT(Generative Pretrained Transformer) solo utiliza decoder (decoder-only)

Primero se mete el start of sentence (sos), no sacas nada y luego le vas  ala siguiente palabra. Se va cargando la informacion de la siguiente, y pasa al final por el softmax y saca la palabra que tiene que sacar del ingles. Por ejemplo de 'me gustan los nachos' a 'I like nachos' Una vez que se haya escrito la primera palabra (tras el buen entrnamiento) ya sabrá casi como tiene que ser la frase. Cuadno se termina, tiene que poner el eos (end of sentence)

## Training

![alt text](image-40.png)

## inferencia

Paso 1:
![alt text](image-41.png)

Paso 2:
![alt text](image-42.png) 
 ua  vez el encoder ya ha procesado eso, no e snecesario que se vuelva a procesar

Paso 3:
![alt text](image-43.png)

Paso 4: 
![alt text](image-44.png)

Paso 5: 
![alt text](image-45.png)

## Transformers

Este tema acaba con la arquitectura de los transformers, que ha tenido un impactomuy grande en deep learning y generative AI. Sin embargo, hay que tener en cuenta que cada modelo entrenadocon esta arquitectura como base, tiene características únicas:

- No todos los modelos usan encoders, o decoders.
- Las capas pueden variar
- La parametrizacion podria ser diferente
- El entrenamientose puede hacer con  diversas técnicas
- El dataset de entrenamiento es clave para conseguirbuenos resultados

## Bert y GPT

![alt text](image-46.png)

![alt text](image-47.png)

### Masked language model (entrenamiento de BERT)

Masked language model (MLM) es una técnica de entrenamiento que enseña a entender la relacion de palabras individualesdentro del contexto de una frase

- El modelo recibe una oración donde algunas palabnras han sido ocultadas o "enmascaradas". Su unico trabajo es adivinarcuales son esas palabrasbasandose en el contexto de toda la oracion
- En concreto, se selecciona el 15% delas palabras de un texto,
    - El 80% se reemplaza or el token especial [MASK]
    - El 10% se reemplaza por una palabra aleatoria (para que el modelo aprenda a idenntificar errores)
    - El 10% se deja igual (para que el modelo mantenga una representacion real de la palabra)

La funcion de pérdida de MLM/BERT se calcula solo sobre las palabras enmascaradas

### Next sentence Prediction (entrenamiento de BERT)

Next sentence prediction (NSP) es una ténica de entrenamiento que enseña a entender la relaciópn lógica entre dos oraciones completas

- El modelo recibe dos oraciones A y B concatenadas, unas veces la segunda frase sí se correspondecon la primera frase y otrras veces no. Su único trabajo es adivinar cuálesson esas vecesson verdaderamente consecutivas
- En concreto:
    - EN el 50% de los casos: La oración B es la que realmente seguía a la A
    - EN el otro 50% de los casos: La oración B es una frase elegida al azarde cualquier otra parte del dataset

La función de pérdida de NSP/VBERT está calculado sobre un clasificador encima del transofmer que clasifica el token CLS
Finalmente, la funcion de perdida de BERT es la sumade ambas funciones de pérdida

Ejemplo:
![alt text](image-48.png)

### Casual Language Modeling (entrenamiento GPT)

Casual Lnaguage Modeling (CLM) es un ténica de entrenamientoque enseña a prececir la siguiente palabra lógica de manera unidireccional.

- El modelo recibe las primeras palabras de una frase y aprende a predecir la siguiente palabra
- Para que las prediccionesnno sean deterministas, el modelo escoge top-k posibles salidas y enruta una de ellas aleatoriamente cada vez. La temperatura de un modelo es un parámetro que permite aumentarlas probabilidades de haber m´ñas posibles predicciones
- Para que esto funcione con Attention, se aplica un truco matemático en la capa de atención llamado 'Masked attention'':
    - Cuando el modelo está procesando la palabra 'está', la máscara bloquea físicamentelas palabras que vienen después ('en','la','alfombra'). Fuerzan a cero los pesos de las sigueintes palabras
    - Esto garantiza que el modelo aprendaa generar textosbbasándose solo en el pasado, imitando cómo hablamoso escribimos los humanos(palabra por palabra)

![alt text](image-49.png)