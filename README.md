# Fotogrametría con Drones: Principios, Datos y Aplicaciones en el Análisis Espacial

## 1. Introducción

En los últimos años, el uso de vehículos aéreos no tripulados (UAV, por sus siglas en inglés) ha transformado significativamente la forma en que se obtienen datos espaciales de alta resolución. La integración de estas plataformas con técnicas de **fotogrametría digital** ha permitido generar productos geoespaciales precisos como ortomosaicos, modelos digitales de superficie y modelos tridimensionales del terreno con costos significativamente menores en comparación con métodos tradicionales de levantamiento topográfico o sensores aerotransportados tripulados.

![Matrix350 Enterprase](https://enterprise.godron.mx/wp-content/uploads/2022/02/matrice-300-1536x1075.jpeg)

**Figura 1**. *El DJI Matrice 300 RTK con la cámara Zenmuse P1, ideal para trabajos de fotogrametría*.

## 2. Principios de la Fotogrametría con Drones

La fotogrametría con drones se basa en la **captura sistemática de imágenes superpuestas** del terreno mediante sensores ópticos montados en plataformas aéreas de bajo costo. Posteriormente, estas imágenes se procesan mediante algoritmos de reconstrucción tridimensional y correlación automática que permiten generar modelos espaciales detallados. Esta metodología se ha convertido en una herramienta fundamental en disciplinas como la geomática, ingeniería civil, agricultura de precisión, monitoreo ambiental, gestión territorial y planificación urbana (Colomina & Molina, 2014).

![Cantura de imagenes superpuestas](https://aerodrones.pe/wp-content/uploads/2023/02/topografia.webp)

**Figura 2**. *Captura de imagenes superpuestas*.

El desarrollo de software especializado basado en técnicas de visión computacional, como el algoritmo Structure from Motion (SfM), ha permitido automatizar gran parte del proceso fotogramétrico, facilitando la generación de modelos tridimensionales a partir de imágenes digitales capturadas desde múltiples perspectivas (Westoby et al., 2012).

La fotogrametría es una técnica que permite obtener información geométrica y métrica de objetos o superficies a partir de fotografías. El principio fundamental consiste en utilizar la geometría de la visión estereoscópica para reconstruir la posición tridimensional de puntos del terreno mediante la intersección de rayos provenientes de múltiples imágenes tomadas desde diferentes posiciones.

En el caso de la fotogrametría con drones, el proceso inicia con la planificación del vuelo, donde se definen parámetros como altura de vuelo, porcentaje de traslape longitudinal y transversal entre imágenes, velocidad de desplazamiento y resolución espacial deseada. Generalmente, se recomienda un traslape frontal superior al 70% y un traslape lateral cercano al 60% para garantizar una correcta reconstrucción del modelo tridimensional (Turner, Lucieer & Watson, 2012).

Durante el vuelo, el dron captura imágenes georreferenciadas mediante sensores GNSS integrados en la plataforma. Posteriormente, las imágenes son procesadas mediante software especializado que identifica puntos homólogos entre fotografías, generando una nube de puntos densa que representa la superficie del terreno.

A partir de esta nube de puntos se derivan diversos productos cartográficos, entre los que destacan:

1. Ortofotos o ortomosaicos georreferenciados
2. Modelos digitales de superficie (DSM)
3. Modelos digitales del terreno (DTM)
4. Modelos tridimensionales (3D)
5. Curvas de nivel
6. Cálculos volumétricos

Estos productos permiten realizar análisis espaciales detallados con niveles de precisión centimétrica cuando se utilizan puntos de control terrestre (GCP) medidos mediante equipos topográficos de alta precisión.

![Productos](https://www.researchgate.net/profile/Marc-Solano/publication/348480502/figure/fig32/AS:979961896783874@1610652531117/Imagen-comparativa-entre-los-diferentes-productos-fotogrametricos-Imagen-cortesia-de.png)

**Figura 23**. Productos obtenidos de un vuelo fotogramétrico

## 3. Datos Utilizados en Fotogrametría con Drones

### 3.1 Imágenes Aéreas

El insumo principal en los proyectos de fotogrametría con drones corresponde a las imágenes capturadas por cámaras digitales montadas en la plataforma aérea. Estas imágenes suelen ser capturadas en formato RGB de alta resolución, aunque también pueden utilizarse sensores multiespectrales o térmicos dependiendo de los objetivos del estudio.

Las principales variables asociadas a las imágenes incluyen:
-Resolución espacial o Ground Sampling Distance (GSD)
-Coordenadas geográficas de captura
-Orientación de la cámara
-Parámetros internos de calibración de la cámara
-Traslape entre imágenes
-La calidad de estos datos es determinante para la precisión final de los productos generados.

### 3.2 Datos de Posicionamiento

Los drones modernos integran sistemas de posicionamiento GNSS que permiten registrar la ubicación aproximada de cada fotografía capturada. Sin embargo, para aplicaciones que requieren mayor precisión es común utilizar sistemas RTK (Real Time Kinematic) o PPK (Post Processed Kinematic), los cuales permiten mejorar la precisión del posicionamiento hasta niveles centimétricos.

Adicionalmente, se utilizan puntos de control terrestre (Ground Control Points o GCP), que son marcadores colocados en el terreno y medidos con equipos topográficos como estaciones totales o receptores GNSS geodésicos.

Las variables principales asociadas a estos datos incluyen:
-Coordenadas X, Y, Z de los puntos de control
-Sistema de referencia espacial utilizado
-Precisión de medición del equipo topográfico
-Error cuadrático medio (RMSE) del ajuste fotogramétrico.

### 3.3 Nube de Puntos y Modelos Derivados

Durante el procesamiento fotogramétrico se genera una nube de puntos tridimensional que representa la geometría del terreno y los objetos presentes en la superficie. Cada punto posee información espacial y, en muchos casos, atributos de color provenientes de las imágenes originales.

A partir de esta nube de puntos se generan diferentes modelos digitales que permiten representar la topografía del área de estudio. Estos modelos son ampliamente utilizados para análisis geomorfológicos, cálculos volumétricos, planificación territorial y estudios ambientales.


## 4. Problemas y Preguntas que se Buscan Resolver con la Fotogrametría con Drones

El uso de fotogrametría con drones permite abordar una amplia variedad de problemas relacionados con la obtención y análisis de información geoespacial de alta resolución. Entre las principales aplicaciones se encuentran el levantamiento topográfico de terrenos, la generación de modelos tridimensionales para planificación urbana, el monitoreo de cambios en el paisaje y la cuantificación de volúmenes en proyectos de construcción o minería.

En el ámbito de la ingeniería civil y la topografía, la fotogrametría con drones permite resolver problemas relacionados con la generación rápida de modelos digitales del terreno en áreas extensas, reduciendo significativamente el tiempo de trabajo de campo y los costos asociados al levantamiento tradicional.

En estudios ambientales, esta tecnología permite analizar procesos como la erosión del suelo, cambios en la cobertura vegetal o afectaciones en cuerpos de agua mediante comparaciones temporales de modelos digitales generados en diferentes fechas.

Asimismo, en proyectos de infraestructura, la fotogrametría con drones facilita la supervisión del avance de obras, la medición de volúmenes de material y la generación de modelos tridimensionales que pueden integrarse en entornos de modelado BIM o sistemas de información geográfica.

Entre las principales preguntas que pueden abordarse mediante el análisis de estos datos destacan:

-¿Cuál es la topografía detallada del área de estudio y cómo se distribuyen sus elementos superficiales?
-¿Qué cambios se han producido en el terreno a lo largo del tiempo?
-¿Cuál es el volumen de material presente en un relleno o excavación?
-¿Cómo se distribuyen los elementos constructivos dentro de un proyecto de infraestructura?
-¿Qué información espacial puede derivarse para apoyar procesos de planificación territorial?

La capacidad de generar información geoespacial de alta resolución en períodos cortos de tiempo convierte a la fotogrametría con drones en una herramienta estratégica para la toma de decisiones basadas en datos en múltiples áreas del conocimiento.

## 5. Conclusión

La fotogrametría con drones representa una evolución significativa en las metodologías de levantamiento geoespacial, permitiendo obtener información detallada del terreno mediante técnicas relativamente accesibles y eficientes. La combinación de plataformas UAV, sensores de alta resolución y algoritmos avanzados de reconstrucción tridimensional ha permitido democratizar la generación de datos espaciales de alta precisión.

Su aplicación en diversas disciplinas demuestra el potencial de esta tecnología para mejorar procesos de planificación, monitoreo y gestión territorial. A medida que continúan avanzando las capacidades de los sensores, los sistemas de posicionamiento y los algoritmos de procesamiento, se espera que la fotogrametría con drones continúe ampliando su campo de aplicación y su relevancia dentro del ámbito de la geomática y las ciencias geoespaciales.

## 6. Referencias

-Colomina, I., & Molina, P. (2014). Unmanned aerial systems for photogrammetry and remote sensing: A review. ISPRS Journal of Photogrammetry and Remote Sensing, 92, 79–97. **https://doi.org/10.1016/j.isprsjprs.2014.02.013**

-Luhmann, T., Robson, S., Kyle, S., & Boehm, J. (2019). Close-range photogrammetry and 3D imaging (2nd ed.). De Gruyter.
-Turner, D., Lucieer, A., & Watson, C. (2012). An automated technique for generating georectified mosaics from ultra-high resolution UAV imagery. Remote Sensing, 4(5), 1392–1410. **https://doi.org/10.3390/rs4051392**

-Westoby, M. J., Brasington, J., Glasser, N., Hambrey, M., & Reynolds, J. (2012). Structure-from-Motion photogrammetry: A low-cost, effective tool for geoscience applications. Geomorphology, 179, 300–314. **https://doi.org/10.1016/j.geomorph.2012.08.021**

-Wolf, P., Dewitt, B., & Wilkinson, B. (2014). Elements of photogrammetry with applications in GIS (4th ed.). McGraw-Hill Education.
