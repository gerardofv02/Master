# Hugging face

Es una empresa de tecnología open source de IA clave en el avance y la democratización de la tecnología de procesamiento de lenguaje natural, facilitando el acceso a modelos de IA avanzados y fomentando una comunidad de colaboración

- Modelos d elenguaje: Hugging Face (HF) es famoso por su biblioteca transformers, que proporcionamiles de modelos preentrenados para una variedad de tareas de NLP, como traduciión, reusmen, clasificación de textos y generación de textos. Estos modelos incluyen BERT , GPT, T5 y muchos otros
- Colaboracion y comunidad: La compañía promueve una cultura de código avierto y colaboración. Su plataforma permite a los investigadores y desarrolladores compartir y colaborar en modelos de IA
- Investigación y desarrollo: La empresa está activamente involucrada en la investigación de vanguardia en IA y NLP. Publica regularmente trabajos y contribuye al avancedel campo.
- Aplicaciones en la industria: Ademas de su impacto en la investigfación, HF también tieneuna presencia significativa en la industria, ayudando a las empresas a implementar soluciones de NLP

Otros ecosistemas:
![alt text](image-50.png)


## Licensing
![alt text](image-51.png)

## GDPR
![alt text](image-52.png)

## Nuevo paradigma
![alt text](image-53.png)

## Pipeline

La form,a mas sencilla de resolver cualquier tarea de NLP es mediante la clase pipeline de transformers. Esta clase permite conectar un modelo conlos pasoos necesariosde preprocesamiento y portprocesamiento.

Los modelos se pueden explorar  en el hub de modelos de HF
Cada modelo está diseñado apara cumplir con una o varias tareas específicas

## Tasks

Las tareas que se pueden realizar en HF son las siguientes:
![alt text](image-54.png)

Es importante saber que cada tarea realiza operaciones distinas dentro del pipeline
Esto implicaque el pipeline tendrá argumentos disntitos cunado se configure

Por ejemplo la tarea 'translation' tendrá el argumento '0language'.
Pero este argumento no tendrá sentido en la tarea 'image-to-image'

La clase pipelinees una abstraccion de clases mas complejas dedicadas a cada una de estas tareas

![alt text](image-55.png)
![alt text](image-56.png)

## automodel

La clase automodel y el método from_pretrained permite descargar el modelo pre-entrenado del hub de la misma manera que se hizo con el tokenizer

Existe otra forma de cargaar el modelo emdiante el método from_cvonfig. Sin embnargo, el parámetro de entrada no es el nombre del modelo, sino un objeto de la clase autoconfig que, a su vez, también tiene un método from_pretrained.

La principal ventaja es que podemos explorar y personalizar la configuración del modelo

## Model Arquitectures

Existen numerosas arquitecturas de modelos en los Transformers, cada una dedicada a una tarea específica

AutoModel solo extrae hasta los hidden states (features), si también queremos las cabeceras (head), necesitamos otro tipo de clase mas especifica para cada tarea

![alt text](image-57.png)
