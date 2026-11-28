# Embeddings

## Embedings space

ES un espacio vectorial utilizado en NLP para representar palabras o frases (entidades).

- Los embeddings transforman entidades  a vectores de alta dimensionalidad, donde cada dimension representa una caracteristica latente que puede  o no tener un significado interpretable
- La cercania o lejanía entre dos vectores en el espacio de embeddings puede interpretarse como similitud o disimilitud entre las entidades que representan
- Los embedings suelen ser aprendidos de grandes corpus de texto.  

Puede considerarse uno de los grandes avances del depplearning en provkemas complejos de NLP

![alt text](image-8.png)
![alt text](image-9.png)
![alt text](image-10.png)
![alt text](image-11.png)

## simulitud del coseno

La similitud del coseno es una medida de similitud entre dos vecotres no nulos en un espacio con producto interior que se utiliza a menudo para comparar documentos en el procesamiento de texto

La similitud del cosenovaría entre -1 y 1

- Un valor de 1 indica que los dos vectores son idénticos en orientación
- UN valor de 0 indica que los vectores son ortogonales (independientes)
- Un valore de -1 oindica que los vectores son diametralmente opuestos

La similitud del coseno es una métrica que pondera  la cercanía de dos puntos en un espacio vectorial -> la usamos en nlp para ver cuán similares son dos palabras

## algoritmo word2vec

ESte algoritmo fue creado por google
es un tecnica para crear word embeddings
Su arquitectura esta basada en dos redes neutronales concatenadas: CBOW (Continuous bag of words) y skip-gram

CBOW predice una palabra objetivo basándose en las palabras de contexto
Skip gram predice las palabras  de contexto a aprtir de una palabra objetivo

![alt text](image-12.png)

![alt text](image-13.png)

![alt text](image-14.png)

## sentences-transformers

- desarrollado por UKPLab, sentence-transformers  extiende la funcionalidad de la popular libreria transformers de HuggingFace
- Sentences-transformers está optimizadapara trabajar a nivel de oraciones o textos mas largos, generando embeddings que acpturan el significado completo del texto introducido
- Soporte para múltiples modelospreentrenados específicamente diseñados para la generación de embeddings de oraciones
- Funcionalidadespara realizar tareas de NLP como agrupacion semántica, búsqueda semántica y clasificación de textos, aprovechando los embeddings generados