% Paquetes esenciales







% Estableciendo la fuente a Arial
\setmainfont{Arial}

% Configuración de márgenes

 
 

% Definiendo título y autor para el documento
\begin{document}


\begin{figure}
	\centering
	![Image](logo-uniandes.png)
\end{figure}


\begin{center}
	**\LARGE Universidad de los Andes** \\
	\vspace{1cm}
	\Large Inteligencia de Negocios, 2023\\
	\vspace{0.3cm}

	\rule{\linewidth}{0.5pt} \\
	\vspace{0.2cm}
	**\LARGE Modelo de clasificación de textos según su ODS ** \\
	\vspace{0.1cm}
	\rule{\linewidth}{0.5pt} \\

	\vspace{1.5cm}

		*Author:\\* 
        Cuellar Argotty, Juan Esteban\\
        Ortiz Almanza, David Santiago\\
        Vargas Prada, David Santiago\\
        \vspace{1cm}
        

	\vspace{1cm}
	\date{}
\end{center}

% Personalización de la tabla de contenido
\renewcommand\cftsecfont{\normalfont\bfseries} % Secciones en negrita
\renewcommand\cftsubsecfont{\normalfont} % Subsecciones en normal
\renewcommand\cftsecpagefont{\normalfont\bfseries} % Páginas de las secciones en negrita

% Comenzando el documento



\newpage

% Tabla de contenido
\tableofcontents
\newpage

% Contenido del documento
## Introducción

Dentro del compromiso global de alcanzar un desarrollo sostenible, la Organización de las Naciones Unidas estableció la Agenda 2030, con objetivos enfocados en desafíos como la pobreza, salud y educación. En este contexto, el Fondo de Poblaciones de las Naciones Unidas (UNFPA), en alianza con la Universidad de los Andes, ha puesto énfasis en la clasificación y análisis de información textual vinculada a estas metas. Para potenciar este trabajo, en la etapa dos desarrollamos un enfoque centrado en la automatización de la analítica de textos. Esta fase busca integrar de manera efectiva a profesionales clave como el científico de datos, el ingeniero de datos y el ingeniero de software. El propósito es crear una herramienta basada en aprendizaje automático capaz de procesar textos y asociarlos con los objetivos de desarrollo sostenible de manera ágil. Además, se aspira a diseñar una aplicación intuitiva para que los usuarios interactúen con los resultados, facilitando decisiones basadas en el análisis proporcionado. Esta etapa es un paso crucial hacia la optimización y automatización de procesos, permitiendo una valoración más detallada de las percepciones y desafíos locales en torno al desarrollo sostenible.



## Fases de Automatización y Despliegue del Modelo
### Proceso de automatización del proceso de preparación de datos

El proceso de automatización se centra en la transformación y preparación de datos textuales para posterior análisis. Aquí se describe detalladamente el procedimiento:\\

\begin{enumerate}
    - Preparación de Datos:

    Función de Preprocesamiento de Texto: Esta función, llamada \texttt{preprocess\_text}, tiene como objetivo limpiar y normalizar los datos textuales. El preprocesamiento es esencial para garantizar que los datos ingresados al modelo analítico sean coherentes y representativos.
    Las etapas dentro de esta función son:\\

    \begin{enumerate}
        - Reemplazo de múltiples caracteres: Para esto, se ha creado un mapa \texttt{multi\_char\_map} que define ciertos caracteres o cadenas de caracteres que deben ser reemplazados.

        - Eliminación de URLs: Utilizando una expresión regular (\texttt{url\_pattern}), todas las URLs presentes en el texto son eliminadas.

        - Sustitución de ciertos caracteres: Se sustituyen los guiones y barras por espacios en blanco para separar palabras.

        - Eliminación de caracteres no alfabéticos: Se usan expresiones regulares para eliminar todos los caracteres que no son letras o espacios, asegurando la conservación de letras especiales como tildes o la letra 'ñ'.

        - Conversión a minúsculas: Esto asegura que el texto tenga una representación uniforme.

        - Tokenización y Lematización: Se divide el texto en palabras individuales o "tokens" y se lematizan para llevarlas a su forma base. Además, se eliminan las palabras que están en la lista \texttt{stop\_words} y aquellas que tienen una longitud inferior a 2 caracteres.

        - Sustitución de caracteres individuales: Por medio del mapa \texttt{single\_char\_map}, se realizan reemplazos de caracteres individuales.

        - Normalización del espacio: Se eliminan los espacios extra para que haya un único espacio entre cada palabra.
    \end{enumerate}

    - Vectorización:

    Para convertir el texto preprocesado en una forma que pueda ser analizada por algoritmos de aprendizaje automático, se utiliza la técnica de vectorización TF-IDF (Term Frequency-Inverse Document Frequency). Esta técnica transforma el texto en un vector donde cada palabra o término tiene un peso que refleja su importancia en el documento en relación con un conjunto de documentos. \\

    Para esto, se emplea \texttt{TfidfVectorizer} de la biblioteca \texttt{sklearn.feature\_extraction.text}. Esta herramienta permite transformar el texto en vectores numéricos que representan la importancia de cada palabra en el texto en relación con un corpus de documentos. \\

    - Pipeline:

    Un *pipeline* es una forma secuencial y ordenada de procesar los datos. En este caso, se han incorporado las dos etapas anteriores (preprocesamiento y vectorización) en el *pipeline*. Esto asegura que el texto ingresado sea transformado adecuadamente antes de ser analizado o utilizado por el modelo analítico.

    La ventaja de usar un *pipeline* es que permite automatizar y estandarizar el flujo de trabajo, asegurando que los datos pasen por todas las etapas necesarias en el orden correcto.
\end{enumerate}
### Construcción del
modelo
Para la construcción del modelo de clasificación de textos, se optó por utilizar la representación TFIDF (Term Frequency-Inverse Document Frequency) de los textos. TFIDF es una métrica que refleja la importancia de una palabra en un documento con respecto a una colección de documentos. Es ampliamente utilizada en la recuperación de información y clasificación de textos.

Una vez que se representaron los textos con TFIDF, se seleccionó el algoritmo Ridge Classifier para la construcción del modelo. Esta elección se basó en su alto desempeño y eficiencia, evidenciado en tiempos de entrenamiento y predicción reducidos en comparación con otros algoritmos.

Para garantizar que el modelo tuviera un desempeño óptimo y evitar el sobreajuste, se realizó una búsqueda exhaustiva de hiperparámetros en malla a través de la técnica de validación cruzada. Esta técnica asegura que el modelo sea evaluado en diferentes conjuntos de datos de entrenamiento y validación, lo que proporciona una evaluación más robusta y confiable.\\

Los hiperparámetros seleccionados para el Ridge Classifier fueron:

    - **random\_state:** 42
    - **alpha:** 1
    - **class\_weight:** 'balanced'
    - **fit\_intercept:** False
    - **positive:** True
    - **solver:** 'auto'
    - **tol:** 1e-06


Con estos parámetros, el modelo obtuvo un desempeño sobresaliente en las etapas de validación y prueba. Específicamente, el modelo alcanzó un F1-Score de 0.9887 en la etapa de validación y de 0.9933 en la etapa de prueba.
### Persistencia del modelo y acceso por medio de API
#### Creación del Pipeline


Se empleó la clase Pipeline de la biblioteca sklearn.pipeline para construir un flujo de trabajo secuencial que agrupa varios pasos del proceso de modelado. El pipeline construido consta de tres etapas principales:

    - **Preprocesador ('preprocessor')**: Utiliza un transformador de función, FunctionTransformer, que se encarga de aplicar la función process\_data del objeto DataProcessor al texto ingresado. Aquí, se asegura que los datos sean procesados de acuerdo con las reglas y transformaciones definidas en la función process\_data. La opción validate=False indica que no se realizarán comprobaciones de validación en los datos de entrada durante la transformación.
    - **Vectorizador ('vectorizer')**: Usa CountVectorizer, que es una herramienta de la biblioteca sklearn que convierte una colección de documentos de texto en una matriz de recuentos de tokens. Esta matriz numérica representa la frecuencia con la que aparece cada palabra o token en cada documento.
    - **Clasificador ('classifier')**:Emplea el algoritmo RidgeClassifier, que es un método de ensamblado basado en árboles de decisión. Para este clasificador, se especificaron diversos hiperparámetros como el estado aleatorio, alpha, class weight, entre otros.

#### Persistencia del Modelo
Después de entrenar el modelo (o pipeline en este caso), se guardó la estructura y los parámetros aprendidos para poder reutilizarlos en el futuro sin tener que reentrenar desde cero. En este contexto:

    - **Formato .pkl (Pickle)**:Se eligió guardar el modelo en formato .pkl utilizando la serialización de Python, comúnmente conocida como "pickling". Esta técnica permite guardar objetos de Python en un formato binario que puede ser cargado posteriormente para recuperar el objeto en su estado original. Es especialmente útil para modelos de aprendizaje automático, ya que permite una rápida recuperación del modelo sin pérdida de información.
    - **Uso Posterior**:Una vez que el modelo ha sido guardado en el formato .pkl, puede ser cargado en cualquier momento para hacer predicciones con nuevos datos o incluso para continuar con el proceso de entrenamiento si es necesario.


#### Implementación del Servicio Web con FastAPI



    - Inicialización y Configuración: Se creó una instancia de FastAPI y se configuró el middleware CORS para permitir solicitudes de varios orígenes.

    - Carga del Modelo: Al iniciar el servicio, se carga el *pipeline* guardado usando \texttt{joblib} y se entrena con un conjunto de datos preexistente.

    - EndPoints del API:

    \begin{enumerate}
        - Predicción: Los usuarios pueden enviar textos y recibir predicciones del modelo.

        - Métricas: Permite recuperar métricas del modelo.

        - Reentrenamiento: Los usuarios pueden cargar un nuevo conjunto de datos para reentrenar el modelo. Tras este proceso, se calculan y almacenan nuevas métricas.

        - Matriz de Confusión: Tras el reentrenamiento, los usuarios pueden visualizar la matriz de confusión generada para evaluar el rendimiento del modelo.
    \end{enumerate}


## Desarrollo de la aplicación y justificación
### El Rol del UNFPA y la Conexión Estratégica con la Aplicación de Clasificación de Textos

El UNFPA, con su compromiso hacia la promoción y seguimiento de los Objetivos de Desarrollo Sostenible (ODS), desempeña un papel vital en la esfera global de desarrollo sostenible. Una parte fundamental de su misión es el equipo encargado de clasificar y analizar textos relacionados con los ODS. Sin embargo, la clasificación manual de estos textos puede ser un proceso largo y propenso a errores.

Es aquí donde nuestra aplicación se posiciona como una solución esencial. Una vez que el usuario accede a la herramienta, se encuentra con una breve introducción del proyecto, ofreciendo una comprensión clara del propósito y alcance de la aplicación. Además, se presenta una definición detallada de los tres ODS específicos a clasificar: ODS 6, 7 y 16, proporcionando un contexto para el trabajo que se llevará a cabo.

En cuanto a la funcionalidad, la aplicación ofrece una gama de opciones diseñadas para facilitar y optimizar el proceso de clasificación. El usuario puede optar por clasificar textos manualmente, ingresando datos uno por uno, lo que es especialmente útil para pequeñas cantidades de información. Sin embargo, para volúmenes más grandes, la aplicación permite la carga de archivos, posibilitando la clasificación automática de múltiples textos simultáneamente, lo que maximiza la eficiencia y reduce el tiempo de espera.

Más allá de la simple clasificación, entendemos la importancia de la mejora continua. Por ello, ofrecemos a los usuarios la opción de contribuir al crecimiento y refinamiento del modelo subiendo más datos de entrenamiento. Esta función de reentrenamiento permite que el modelo evolucione y se adapte, garantizando resultados cada vez más precisos a medida que se procesa más información.

En resumen, nuestra aplicación no solo busca optimizar un proceso, sino que se esfuerza por ser una herramienta dinámica y en constante evolución. Al proporcionar al UNFPA una solución que es tanto eficiente como adaptativa, esperamos potenciar su capacidad de actuar de manera efectiva y significativa en la promoción y seguimiento de los ODS.
### Contacto con grupo de estadística
Al buscar colaboración con el grupo de estadística para el trabajo transdisciplinario, intentamos establecer contacto con Sofia Garcia Peña, quien es parte de dicho grupo. Su dirección de correo electrónico es s.garciap2@uniandes.edu.co. A continuación, presentamos capturas de los correos enviados en nuestros intentos de comunicarnos con ella; sin embargo, no recibimos respuesta por su parte.
\begin{figure}[H]
    \centering
    \includegraphics[scale=0.6]{evidencia.png}
    \caption{Correos enviados al grupo de estadística}
    \label{fig:enter-label}
\end{figure}
A pesar de esto decidimos aplicar algunas mejoras al modelo que serán explicadas con profundidad en la sección de resultados.







## Resultados

### Resultados cuantitativos del modelo
Tras analizar los resultados obtenidos en la etapa anterior, se identificó que, aunque el algoritmo Random Forest con representación TF-IDF mostró un destacado desempeño, el tiempo requerido para su entrenamiento y clasificación de nuevos textos era considerablemente alto. Por ello, se exploraron alternativas, destacando el algoritmo Ridge Classifier. Este no solo superó el rendimiento de Random Forest en las etapas de validación y prueba, sino que además demostró ser notablemente más eficiente en términos de tiempo, siendo 45 veces más rápido al reducir el tiempo de 9,13 segundos a tan solo 0,2 segundos. Dado este hallazgo, hemos optado por el Ridge Classifier con TF-IDF como nuestro modelo de predicción seleccionado.
\begin{table}[H]
\begin{tabular}{|c|c|ccc|c|}
\hline
 &
   &
  \multicolumn{3}{c|}{**F1 Score**} &
   \\ \cline{3-5}
\multirow{-2}{*}{**Algorithm**} &
  \multirow{-2}{*}{**Representation**} &
  \multicolumn{1}{c|}{**\begin{tabular**[c]{@{}c@{}}Validation Set\\ (K-Fold C=5)\end{tabular}}} &
  \multicolumn{1}{c|}{**\begin{tabular**[c]{@{}c@{}}Test \\ Set\end{tabular}}} &
  **\begin{tabular**[c]{@{}c@{}}Difference\\ Validation\\ Test\end{tabular}} &
  \multirow{-2}{*}{**\begin{tabular**[c]{@{}c@{}}Time\\ \\ (600 Predictions)\end{tabular}}} \\ \hline
**Random Forest** &
  **TF-IDF** &
  \multicolumn{1}{c|}{98,41\%} &
  \multicolumn{1}{c|}{99,17\%} &
  0,76\% &
  9,13 segundos \\ \hline
\rowcolor[HTML]{92D050} 
**Ridge Classifier** &
  **TF-IDF** &
  \multicolumn{1}{c|}{\cellcolor[HTML]{92D050}98,87\%} &
  \multicolumn{1}{c|}{\cellcolor[HTML]{92D050}99,33\%} &
  0,46\% &
  0,2 segundos \\ \hline
\end{tabular}
\end{table}

\begin{figure}[H]
    \centering
    \includegraphics[scale=0.5]{modelperformance.png}
    \caption{Comparación de todos los algoritmos}
    \label{fig:enter-label}
\end{figure}
En la anterior gráfica, podemos observar una comparación detallada de diversos modelos que utlizamos en el proyecto utilizando dos representaciones de texto: TF-IDF y BOW (Bag of Words). El gráfico de dispersión nos muestra, en el eje horizontal, el F1 Score, que es una métrica de desempeño, y en el eje vertical, el tiempo de ejecución en segundos. Lo más resaltante de la gráfica es el desempeño del modelo Ridge Classifier con TF-IDF, representado por un punto naranja. Este modelo destaca no solo por su alto F1 Score, acercándose al extremo derecho del gráfico, sino también por su eficiencia en tiempo, siendo uno de los modelos que se ejecuta más rápidamente. Esta combinación lo posiciona como el modelo más equilibrado, ofreciendo alta precisión con una rapidez impresionante en comparación con los demás modelos presentados. Es por esto que para la aplicación web optamos por este modelo.
\begin{figure}[H]
    \centering
    \includegraphics[scale=0.7]{confusion_matrix_inicial.png}
    \caption{Matriz de confusión de Ridge Classifier con TF-IDF}
    \label{fig:enter-label}
\end{figure}
Finalmente, tenemos la nueva matriz de confusión obtenida con el nuevo modelo utilizado.

### Resultado final de la aplicación
La página de inicio destaca la colaboración con las Naciones Unidas, subrayando la relevancia de nuestro proyecto para la UNFPA. Se brinda una descripción sucinta del proyecto, enfatizando su capacidad para clasificar textos según tres Objetivos de Desarrollo Sostenible (ODS) específicos: "Agua limpia y saneamiento", "Energía asequible y no contaminante", y "Paz, justicia e instituciones sólidas". Cada ODS se presenta con un ícono distintivo, ofreciendo una vista visualmente agradable y directa de la aplicación, además de ofrecer el botón para direccionar a la vista de predicción directamente. A continuación, se puede observar como quedó esta vista de inicio.
\begin{figure}[H]
    \centering
    \includegraphics[scale=0.3]{inicio_pagina.png}
    \caption{Página de inicio}
    \label{fig:enter-label}
\end{figure}

En la página 'Predecir', los usuarios tienen dos opciones interactivas para clasificar textos según los Objetivos de Desarrollo Sostenible (ODS). Primero, pueden introducir un texto individualmente en el espacio provisto. Al pulsar el botón 'Enviar', se resalta el ícono correspondiente al ODS relacionado con el contenido del texto. Alternativamente, los usuarios pueden cargar un archivo .csv que contenga múltiples textos. Tras procesarlos, la plataforma devuelve un archivo con cada texto junto a su clasificación ODS correspondiente, facilitando la categorización en masa. Esta interfaz, visualmente intuitiva y funcional, maximiza la eficiencia y la accesibilidad para los usuarios.
\begin{figure}[H]
    \centering
    \includegraphics[scale=0.3]{predecir_pagina.png}
    \caption{Página de predecir}
    \label{fig:enter-label}
\end{figure}
Finalmente, en la sección de reentrenamiento del modelo, los usuarios tienen la oportunidad de subir un archivo con nuevos datos etiquetados. Esta funcionalidad permite que el modelo se adapte y mejore con la introducción de estos nuevos datos. Al hacerlo, se generará y mostrará una matriz de confusión actualizada, así como las métricas revisadas del modelo. Esta característica es especialmente valiosa para los usuarios de UNFPA, ya que les permite observar en tiempo real cómo el modelo se optimiza y refina con la incorporación de nuevos conjuntos de datos. Es esencial asegurarse de que los datos proporcionados estén en el formato correcto para garantizar una integración sin problemas y un reentrenamiento eficaz del modelo.
\begin{figure}[H]
    \centering
    \includegraphics[scale=0.3]{reentrenar_pagina.png}
    \caption{Página de reentrenamiento}
    \label{fig:enter-label}
\end{figure}










% Referencias (esto es solo un ejemplo simple, podrías usar Bibtex o Biblatex para una mejor gestión)

## Trabajo en equipo
### Roles y Responsabilidades

\begin{enumerate}
    - **Líder de proyecto:** 
    
        - **Responsable:** David Santiago Vargas Prada
        - **Funciones:** 
        
            - Gestionar el proyecto en su totalidad.
            - Definir fechas de reuniones y pre-entregables del grupo.
            - Verificar asignaciones de tareas asegurando una distribución equitativa.
            - Encargado de subir la entrega del grupo.
            - Tomar decisiones finales en caso de falta de consenso.
        
    
    
    - **Ingeniero de datos:** 
    
        - **Responsable:** David Santiago Ortiz Almanza
        - **Funciones:** 
        
            - Velar por la calidad del proceso de automatización en relación con la construcción del modelo analítico.
        
    
    
    - **Ingeniero de software (Diseño de aplicación y resultados):** 
    
        - **Responsable:** Juan Esteban Cuellar Argotty
        - **Funciones:** 
        
            - Liderar el diseño de la aplicación.
            - Generar el video con los resultados obtenidos.
        
    
    
    - **Ingeniero de software (Desarrollo de la aplicación final):** 
    
        - **Responsable:** David Santiago Ortiz Almanza
        - **Funciones:** 
        
            - Gestionar el proceso de construcción de la aplicación.
        
    
\end{enumerate}

### Reuniones Propuestas

\begin{enumerate}
    - **Reunión de lanzamiento y planeación:** 
    
        - **Objetivo:** Definir roles, establecer la forma de trabajo del grupo y generar ideas sobre cómo abordar el proyecto. Es esencial integrar al grupo de estadística asignado y contactar al estudiante de estadística lo antes posible para garantizar el logro de los objetivos.
    
    
    - **Reunión de seguimiento inicial:**
    
        - **Objetivo:** Monitorear el progreso del proyecto, identificar posibles obstáculos y definir acciones correctivas.
    
    
    - **Reunión de revisión intermedia:**
    
        - **Objetivo:** Evaluar los resultados obtenidos hasta el momento, reajustar el plan de trabajo si es necesario y definir las tareas pendientes.
    
    
    - **Reunión de cierre:**
    
        - **Objetivo:** Finalizar el proyecto, revisar todos los entregables, discutir lecciones aprendidas y prepararse para la presentación final.
    
\end{enumerate}

### Distribución de Puntos

Dada la contribución y el compromiso de cada integrante, la distribución de los 100 puntos es:

    - David Santiago Ortiz Almanza: $33.\overline{3}$ puntos.
    - David Santiago Vargas Prada: $33.\overline{3}$ puntos.
    - Juan Esteban Cuellar Argotty: $33.\overline{3}$ puntos.


### Puntos a mejorar 


    - Asegurarse de que todos los procesos, decisiones y metodologías estén adecuadamente documentados facilitará la replicabilidad y el mantenimiento del proyecto en el futuro.

    - Implementar un sistema de pruebas continuas para la aplicación puede ayudar a identificar y corregir problemas en tiempo real, mejorando la robustez y confiabilidad del sistema.




% CAMBIAR LOS PUNTOS AL FINAL DESPUES DE QUE TODOS TERMINEN SU PARTE
## Conclusiones

    -  Gracias a la aplicación web, UNFPA podrá optimizar sus procesos de clasificación y análisis de textos relacionados con los ODS, lo que permitirá un seguimiento más efectivo y eficiente de los mismos.
    - La opción de reentrenamiento del modelo brinda al UNFPA la capacidad de mejorar continuamente la precisión de la clasificación de textos, lo que a largo plazo puede resultar en un seguimiento más preciso y contextualizado de los ODS.
    - Con esta herramienta, el UNFPA podrá responder más rápidamente a las tendencias emergentes o problemas identificados relacionados con los ODS, lo que es fundamental para mantener un progreso constante hacia los objetivos de desarrollo sostenible.


\newpage
\begin{thebibliography}{9}

\bibitem{ejemplo1}
  ¿Qué son los objetivos de desarrollo sostenible -ODS? - rendición de cuentas - función pública. (s.f.).\url{https://www.funcionpublica.gov.co/web/murc/que-son-los-objetivos-de-desarrollo-sostenible-ods-1}
\bibitem{ejemplo2}
  Sklearn.decomposition.PCA. (s. f.). scikit-learn. \url{https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html}
\bibitem{ejemplo3}
  Nkitgupta. (2021). Text-Representations. Kaggle. \url{https://www.kaggle.com/code/nkitgupta/text-representations}
\bibitem{ejemplo4}
  The 17 Goals - Sustainable Development. (s.f.). United Nations. \url{https://sdgs.un.org/goals}
\bibitem{ejemplo5}
  React - A JavaScript library for building user interfaces. (s.f.). React. \url{https://react.dev}

\end{thebibliography}

\end{document}