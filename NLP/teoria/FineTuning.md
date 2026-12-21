# Fine Tuning

Es lo que queda por ver dentro de hugging face

## datasets

- Libreria de hugging face que nos permite descargar datasets de su hub y tambien subir nuestros propios datasets
- Está optimizadapara ser eficientes en memoria y rendimiento
- Está diseñada para manejar grandes cojuntos de datos que podríanno caber en la memoria RAM de manera eficiente
- Contiene funciones integradaspara el preprocesamiento y la trasnsformaciópn de variables
- No solo para textos, también Audios e Imágenes

Fine tunning es la técnica de tomar un odelo que ya ha sido entrenado en un conjunto de datos grande y ajustarlo posteriormente con un conjunto de datos mas pequeñlo y específico

Esto nos permite al modelo adaptarse a tareas específicas manteniendo la riqueza de conocimientosadquirtidos duranbte el pre-entrenamiento

![alt text](image-58.png)

- En transfer learning se suelen entrenar solo las capas finales del modelo (generalmente, de hidden states en adelate)
- En fine tuning se entrenan todas las capas

## TRraining arguments

La clase trainginarguments conmtendrá todos los hiperparámetros que luego la clase trainer usará ppara el entrenamiento y la evaluacion

El unico argumento es un directoriodonde se guardará el modelo entrenado, así como los puntos de control (checkpoints) a lo largo del proceso

## Trainer

Trainer es una clase de HFque abstrrae y simplifica el proceso de entrenamiento de modelos

![alt text](image-59.png)


## Data Collators

Los datacollators son objetos que se utilizan para agrupar de forma eficiente muestras individuales de datos en lotes para el entrenamiento o la evaluacion de modelos de procesamiento de NLP

- Datacollatorwithpadding: Agrega automaticamente padding a los datos para que todos los elementos de un lote tgengan la misma longitud. Es util para modelos de secuencia que necesiten entradas de longitud uniforme
- DataCollatorForTokenClassification: Ideal para tareas de clasificación de tokens, como el reconocmiento de entidades nombradas, donde el paddingdebne ser aplicado a los tokens
- DataCollatorForSeq2Seq:; Especifico para modelos de secuencia a secuencia, como t5 o bart,donde se requiere padding tantopara entrada como para las etiquetas de salida