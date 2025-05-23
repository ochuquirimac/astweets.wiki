# **2. MARCO TEÓRICO**

El presente proyecto de análisis de sentimiento en tweets en español se apoya en una variedad de herramientas y librerías, cada una seleccionada por su idoneidad para las tareas específicas del proyecto y sus ventajas en términos de eficiencia, funcionalidad y rendimiento. 

## **2.1 Google Colab**

Google Colab es un entorno de desarrollo basado en la nube que permite escribir y ejecutar código Python a través de un navegador. Su principal ventaja radica en que es gratuito, ofrece acceso a unidades de procesamiento gráfico (GPU) y unidades de procesamiento tensorial (TPU), y no requiere configuración, lo que facilita enormemente la puesta en marcha de proyectos de ciencia de datos y aprendizaje automático (*Google Colab*, s. f.). La elección de Colab como entorno de desarrollo se fundamenta en su accesibilidad, que democratiza el acceso a recursos computacionales avanzados, y en su simplicidad, que permite centrarse en el desarrollo del proyecto en lugar de en la configuración del entorno.

## **2.2 Pandas**

Pandas es una librería de Python que proporciona estructuras de datos de alto rendimiento y herramientas para el análisis de datos.  Su estructura de datos principal es el DataFrame, que permite almacenar y manipular datos tabulares de manera eficiente (*pandas documentation — pandas 2.2.3 documentation*, s. f.). Pandas fue elegida por su capacidad para cargar, limpiar, transformar y analizar los datos de los tweets, facilitando la exploración y el preprocesamiento de los datos.

## **2.3 SQLite**

SQLite es una base de datos ligera, embebida y basada en archivos (*About SQLite*, s. f.). Se eligió SQLite para simular el almacenamiento y la gestión de los datos de los tweets en una base de datos relacional, lo que permite practicar operaciones comunes de bases de datos como la inserción, la consulta y la manipulación de datos, sin la complejidad de configurar un sistema de gestión de bases de datos (DBMS) más robusto.

## **2.4 NLTK (Natural Language Toolkit)**

NLTK es una librería de Python para el procesamiento del lenguaje natural (NLP) (*NLTK :: Natural Language Toolkit*, s. f.).  Aunque SpaCy se utiliza para muchas tareas de procesamiento de texto, NLTK se emplea específicamente para acceder a recursos lingüísticos como listas de "stopwords" (palabras comunes que se eliminan del texto) y para la tokenización (división del texto en unidades más pequeñas). La elección de NLTK se basa en su amplia gama de recursos y su larga trayectoria en la comunidad de NLP.

## **2.5 SpaCy**

SpaCy es una librería avanzada de Python para el procesamiento del lenguaje natural, diseñada para ser rápida y eficiente (*spaCy · Industrial-Strength Natural Language Processing in Python*, s. f.). En este proyecto, SpaCy se utiliza principalmente para la lematización, que es el proceso de reducir las palabras a su forma base o de diccionario (lema) (*Técnicas de limpieza de datos de texto en NLP | Cómo limpiar datos de texto*, s. f.). La lematización es crucial en español debido a la rica morfología de la lengua, donde las palabras pueden tener muchas formas flexivas (género, número, tiempo verbal, etc.). SpaCy fue elegido por su eficiencia y precisión en la lematización y otras tareas de procesamiento de texto.

## **2.6 FastText**

FastText es una librería para aprender representaciones de palabras (word embeddings) y realizar clasificación de texto (*fastText*, s. f.). Los word embeddings son representaciones vectoriales de las palabras que capturan su significado semántico y sus relaciones con otras palabras. FastText fue seleccionado porque, a diferencia de TF-IDF (que asigna pesos a las palabras según su frecuencia en el documento y en el corpus), FastText captura la semántica de las palabras, lo que permite que el modelo comprenda mejor el significado del texto. Esto es especialmente importante en el análisis de sentimientos, donde el contexto y los matices del lenguaje son cruciales.  
Para este proyecto, se utilizó un modelo FastText pre-entrenado en un gran corpus de texto en español (cc.es.300.bin). Dada la naturaleza y el tamaño considerable de este modelo (aproximadamente 7 GB), para optimizar los tiempos de ejecución y asegurar una demostración fluida, se recomienda descargar el archivo cc.es.300.bin manualmente desde la página oficial de FastText (https://fasttext.cc/docs/en/crawl-vectors.html) y subirlo a una carpeta específica en Google Drive (ej., Mi unidad/Colab Notebooks/TFM/fasttext\_models/). De esta manera, el notebook puede cargar el modelo directamente desde Drive, evitando la larga descarga por internet en cada sesión.

## **2.7 Scikit-learn (sklearn)**

Scikit-learn es una librería de Python para el aprendizaje automático.  Proporciona herramientas para el modelado (como la Regresión Logística), la división de datos en conjuntos de entrenamiento y prueba, y la evaluación de modelos (mediante métricas como la precisión, el informe de clasificación y la matriz de confusión) (*scikit-learn: machine learning in Python — scikit-learn 1.6.1 documentation*, s. f.).  Scikit-learn fue elegida por su facilidad de uso, su amplia gama de algoritmos y su eficacia para construir y evaluar modelos de clasificación.

## **2.8 Matplotlib / Seaborn / WordCloud**

Matplotlib y Seaborn son librerías de Python para la visualización de datos.  Matplotlib permite crear gráficos estáticos, animados e interactivos (*Matplotlib — Visualization with Python*, s. f.), mientras que Seaborn se basa en Matplotlib y proporciona una interfaz de alto nivel para crear gráficos estadísticos atractivos e informativos (Waskom, 2021\). WordCloud es una librería para generar nubes de palabras, que representan visualmente la frecuencia de las palabras en un texto (*WordCloud for Python documentation — wordcloud 1.8.1 documentation*, s. f.). Estas librerías se eligieron para crear visualizaciones que faciliten la comprensión de los datos y los resultados del análisis de sentimientos.

## **2.9 Flask**

Flask es un microframework web de Python, ligero y flexible, que permite construir aplicaciones web de forma rápida y sencilla (*Welcome to Flask — Flask Documentation (3.1.x)*, s. f.). Se eligió Flask para crear una interfaz de usuario web que permita a los usuarios interactuar con el modelo de análisis de sentimientos, ingresando tweets y viendo los resultados de la predicción.

## **2.10 pyngrok**

pyngrok es una librería de Python que permite exponer una aplicación web de Flask que se ejecuta localmente en Colab a una URL pública (*Pyngrok \- A Python Wrapper for Ngrok*, s. f.). Esto facilita la demostración y el acceso a la aplicación web sin necesidad de implementarla en un servidor web tradicional. Es fundamental para el funcionamiento de pyngrok la configuración de un authtoken personal, el cual se obtiene al registrarse gratuitamente en el panel de control de ngrok (https://dashboard.ngrok.com/get-started/your-authtoken). Para una ejecución fluida y segura del proyecto, es necesario que este authtoken se guarde en un archivo de texto llamado token\_ngrok dentro de la carpeta ngrok\_config en el Google Drive del usuario (ej., Mi unidad/Colab Notebooks/TFM/ngrok\_config/token\_ngrok)

## **2.11 joblib / pyarrow**

joblib es una librería de Python para guardar y cargar objetos de Python de manera eficiente (*Joblib: running Python functions as pipeline jobs — joblib 1.5.0 documentation*, s. f.). Se utiliza para guardar el modelo de aprendizaje automático entrenado, lo que permite reutilizarlo sin tener que volver a entrenarlo. pyarrow es una librería que proporciona un formato de datos columnar eficiente y se utiliza para guardar y cargar DataFrames de Pandas en formato Parquet, lo que mejora el rendimiento y reduce el uso de espacio en disco (*Reading and Writing the Apache Parquet Format — Apache Arrow v20.0.0*, s. f.). Ambas librerías se eligieron para optimizar el almacenamiento y la carga de datos y modelos, mejorando la eficiencia del proyecto.