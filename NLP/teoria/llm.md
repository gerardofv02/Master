# LLM (LARGE LANGUAGE MODELS)

Cuando aparecieron los primeros encoders-decoders se podrían decir que son los primeros LLM

Los llms son sistemas de IAque analizan grandes cantidades de textos para generar respuestas naturales (de texto) a variadas tareas escritas, emppleando para ello conjunto de datos extensos y algoritmos de aprendizaje automático avanzados.

Son fundamentales en aplicaciones como el procesamiento de lenguaje natural y la traducción automática, formando parte de un campo más ampplio de IA generativa que incluye proyectos como la generación de arte, audio y video

## Disponibilización de LLM

Servicios propietarios:
Los servicios propetarios de chatgpt de openai son altamente eficientes, ofreciendop respuestas rápidas y manejan tareas complejas, pero su operacion y entrenamiento tienen un costo elevado
Estos servicios requieren enviar datos a sus servidores, lo que puede generar preocupaciones de privacidad y control limitado sobre los modelos y su entrenamiento
Los serviciosppropietarios no son gratuitosmas allá de un uso básico, siendoel coste un factor clave para su aplicación a gran escala.

## Modelos de libre uso

Los modelos de código abierto proporcionan una alternativa, con un crecimiento explosivo y comunidades como Hugging face que ofrecen cientos de miles de modelos
Aunque los modelos de código abierto están mejorando en rendimiento, todavía no alcanzan la eficiencia de modelospropietarios avanzados.
En muchos casos de uso, es suficiente con un LLM entrenado para una tarea específica
Actualmente, implementar modelos de lenguaje abierto requiere más esfuerzo, pero se está avanzando rápidamente para facilitar su acceso y uso
Utilizar modelos de código abierto permite un controlmás directo sobre la privacidad y los costes y también la posibilidad de afinar los modelos con datos específicos.

## Releases

### Size
 
Gerenalmente hay varios tamaños que dependen de dos características principalemnte,
- El número de tokens que admite de entrada
- El número de parámetros con el que ha sido entrenado (depende de las capas)

Cuanto más grande, más potente y preciso, pero más costoso computacionalmente

### Flavors

- instruct: Optimizadas para seguir instrucciones de manera más eficaz. El modelo ha sido entrenado y afinado específicamente para comprender y ejecutar mejor las instrucciones dadas por los usuarios, buscando producir respuestas que sean más útiles.
- Chat: Optimizadas para interactuar en formatos de diálogo. Estos modelos están ajustados para mantener conversaciones coherentes, contextuales y engaging con los usuarios, imitando el estilo de una conversación humana.

## Ventajas y desventajas LLM fine-tuning

### Pros

- Adptación de una tarea especifica: Crear un modelo especifico para tu caso de uso
- Costo de inferencia: Modelos adaptados suelen ser mas pequeños, haciendolos mas rapidos en el tiempo de inferencia
- Control: Toda la información de los datos y del modelo permanece completamente bajo tu control

### Contras

- Coste computacional: Este es el uso más costoso de un LLM ya que requerirá tanto tiempo de entrenamiento como costo computacional
- Requisito de datos: Modelosmás grandes requieren conjuntos de datos más grandes

![alt text](image-60.png)

## Quantization

Es una ténica para reducir la precisión de 32 bits en coma flotante de los números que representan los parámetros del modelo como los pesos, sesgos o activaciones

La quantization reduce significativamente el cooste computacional, los tiempos de entrenamiento e inferencia, pero reduce la calidad del modelo

Los tipos de datos de menor precisión más comunes son:

- Float16
- bfloat16
- int12
- int8

## PEFT

Parameter-Efficient Fine-tuning es una técnica que permite adaptar de manera eficiente LLMs a diversas aplicaciones específicas sin necesidad de ajustar todos los parámetros del modelo.

Los ajustes PEFT crean checkpoints de modelos de tamaño reducido, lo cual es más manejable y económico en términos de almacenamiento

## HF libraries

-  Transformers: Modelos preentrenados y el clases como el trainer
- Datsets Sincronizacion eficiente entre datos y modelos
- Accelerate: CPU , un GPU, multiples GPUs o TPUS sin cambios manuales
- PEFT: Facilita el entrenamiento de los modelos gigantes actualizando una sola fraccióin de los parámetros mediante técnicas como LoRA, prefix tuning o P-tuning
- Bitsandbytes: Cuantization a 8-bit y 4-bit permitiendo cargar y entrenar modelos grandes en GPU de consumo normal
- TRL: Herramientas para alinear modelos de lenguaje mediante Aprendizaje por refuerzo
- Diffusers: Especializada en modelos de difusión (como stable diffusion) para imagen y audio
- Safetensors: Un formato de almacenamiento de tensores modernos, diseñado para ser mucho más rapido de cargar y más seguro que los archivos .bin o .pt tradicionales
- Optium: Extensión que optimiza el entrenamiento y la inferencia para hardware específico (Intel, AMD, Graphcore, Habana) y mediante ONNX runtime
 