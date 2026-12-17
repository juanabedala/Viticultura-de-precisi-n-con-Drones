# 🍇 Viticultura de Precisión con Drones: Estimación de Altura Vegetativa y Detección de Plantas Faltantes en Viñedos

Flujo de trabajo geoespacial y de visión artificial basado en imágenes capturadas por drones para estimar la **altura de la vegetación por zona** y detectar automáticamente **plantas faltantes en viñedos**. El objetivo es generar información accionable dentro de un marco de **viticultura de precisión** para definir estrategias de **fertilización diferenciada y prácticas de manejo** sitio-específico.

---

## 🌱 Problema Agronómico y Solución

* **El Problema:** En viñedos, evaluar la variabilidad del vigor vegetativo, la uniformidad en altura y el conteo de fallas (plantas faltantes) mediante recorridas manuales es lento, subjetivo y poco escalable, dificultando la toma de decisiones precisas sobre nutrición y manejo del canopeo.
* **La Solución:** Un flujo automatizado que procesa vuelos de dron sobre el viñedo para generar dos capas de decisión agronómica:
  1. **Mapa de altura de vegetación por zona** mediante álgebra de mapas a partir de modelos digitales de elevación, permitiendo zonificar el vigor del viñedo.
  2. **Detección georreferenciada de plantas faltantes** utilizando un modelo de segmentación entrenado a medida con **YOLOv8**.
* **Impacto en el Manejo:** Esta información respalda decisiones dentro de la **viticultura de precisión**, permitiendo ajustar la **fertilización por zonas** (en función del desarrollo vegetativo real) y planificar **prácticas de manejo** específicas (como replantes o labores diferenciadas por sector).

---

## 🏗️ Flujo de Trabajo y Arquitectura

1. **Captura y Fotogrametría (OpenDroneMap):**
   * Adquisición de imágenes aéreas con dron sobre el viñedo.
   * Procesamiento fotogramétrico en **OpenDroneMap (ODM)** para obtener el ortomosaico, el **Modelo Digital de Elevación (DEM / DSM)** y el **Modelo Digital de Terreno (DTM)**.
2. **Estimación de Altura por Zona (QGIS):**
   * Visualización y procesamiento geoespacial en **QGIS**.
   * Cálculo del **Modelo de Altura de Dosel (CHM)** mediante la resta de capas ráster:
     $$\text{Altura de Vegetación} = \text{DEM} - \text{DTM}$$
   * Análisis zonal para delimitar áreas homogéneas de desarrollo vegetativo orientadas a la prescripción de **fertilización y manejo**.
3. **Detección de Plantas Faltantes (YOLOv8):**
   * Etiquetado manual de imágenes aéreas de viñedos para construir el conjunto de datos de entrenamiento.
   * Entrenamiento de un modelo de **segmentación en YOLOv8** orientado a identificar huecos y plantas faltantes en las filas del viñedo.

---

## 💻 Stack Tecnológico

* **Teledetección y Fotogrametría:** Imágenes de dron, **OpenDroneMap (ODM)** (generación de DTM y DEM).
* **Sistemas de Información Geográfica (GIS):** **QGIS** (álgebra de mapas, análisis zonal y visualización de capas).
* **Inteligencia Artificial:** **YOLOv8** (segmentación de instancias / detección de plantas faltantes).
* **Aplicación:** **Viticultura de Precisión**, Fertilización Diferenciada, Planificación de Manejo y Fenotipado Aéreo.

---

## 📸 Resultados y Capas Procesadas

*Espacio para agregar capturas:*
* ![Vuelo de Dron](https://raw.githubusercontent.com/juanabedala/Viticultura-de-precisi-n-con-Drones/main/images/vueloDron.png)
* `![Detección de plantas faltantes en viñedo con YOLOv8](./ruta-a-captura-yolo.jpg)`

---

## 🔒 Nota sobre Propiedad Intelectual

> **Todos los derechos reservados.** Por motivos de propiedad intelectual, el dataset etiquetado, los pesos del modelo YOLOv8 entrenado y los flujos automatizados de procesamiento se mantienen en repositorios privados. Disponible para demostraciones técnicas bajo solicitud.

---

## 👤 Autor

**Juan Abedala**  
*Ingeniero Agrónomo | Posgrado en Robótica e Inteligencia Artificial*  
* GitHub: [@Juanabedala](https://github.com/Juanabedala)
