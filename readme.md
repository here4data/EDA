##### **Ejercicio ficticio, sin datos reales**
### **Documento Confidencial: Para Distribución Limitada**

**Proyecto NextGen Data: Un Mandato Estratégico para PrimeView**

**Fecha:** 26 de octubre de 2023
**Preparado para:** Consultores Externos en Arquitectura Estratégica
**Asunto:** Solicitud de Propuesta para el Diseño de la Arquitectura de Datos de Próxima Generación y el Marco Operativo Asociado

---

### **1. El Imperativo Estratégico: Transición de la Hiper-Crecimiento a un Liderazgo Sostenible y Basado en Datos**

#### **1.1. Contexto del Mercado y Posicionamiento de PrimeView**

En los últimos cinco años, PrimeView ha ejecutado una estrategia de entrada al mercado altamente exitosa, posicionándose como un disruptor clave en el competitivo panorama del streaming global. Nuestro modelo de negocio híbrido (SVOD/AVOD) nos ha permitido capturar una base de usuarios diversa y en rápida expansión, superando consistentemente los objetivos de crecimiento trimestrales. La agilidad organizacional y una cultura de "innovación a toda velocidad" fueron los motores indiscutibles de este éxito inicial, permitiéndonos asegurar una cuota de mercado significativa en un tiempo récord.

#### **1.2. El Punto de Inflexión: Cuando la Deuda Técnica Sofoca el Potencial Estratégico**

PrimeView se encuentra ahora en un punto de inflexión crítico. La misma agilidad que impulsó nuestro crecimiento ha generado una deuda técnica masiva y sistémica, que se manifiesta como una brecha de capacidad fundamental en nuestra infraestructura y gestión de datos. El paradigma de "moverse rápido" alcanzó su punto de ruptura en la reunión del consejo de administración del Q3, donde la incapacidad de la dirección para presentar un conjunto coherente de KPIs operativos resultó en un mandato directo para que el CTO resolviera la "crisis de datos" como la máxima prioridad para la supervivencia a largo plazo de la empresa.

Nuestra infraestructura de datos ya no es un activo estratégico; se ha convertido en una fuente significativa de **fricción operacional**, un **inhibidor de la innovación** y un **multiplicador de riesgos**. La incapacidad de la organización para gestionar, analizar y proteger sus datos de manera efectiva está limitando directamente nuestras opciones estratégicas y erosionando nuestra ventaja competitiva. El mandato de este proyecto, por lo tanto, no es una simple actualización técnica, sino una transformación empresarial fundamental para realinear nuestras capacidades de datos con nuestras ambiciones de liderazgo en el mercado.

---

### **2. Diagnóstico Estratégico: Brechas de Capacidad y Fugas de Valor**

Nuestro análisis interno ha identificado tres áreas interconectadas de deficiencia crítica. Estas brechas no son problemas aislados, sino síntomas de una falta sistémica de diseño y gobernanza que están causando fugas de valor cuantificables en toda la organización.

#### **2.1. Erosión de la Ventaja Competitiva: La Fragmentación de la Inteligencia de Negocio**

La falta de un modelo de información unificado ha degradado nuestros datos, nuestro activo más valioso, a un conjunto de pasivos confusos. Esta fragmentación está impactando directamente nuestra capacidad para competir y ganar en el mercado.

*   **Parálisis en la Toma de Decisiones Estratégicas:** La ausencia de una "fuente única de la verdad" ha creado una cultura de desconfianza en los datos. Un ejemplo claro fue la "desconexión de KPIs del Q3", donde los equipos de Finanzas y Marketing presentaron cifras de "Suscriptores Activos" con una discrepancia de casi el 7%. Esta divergencia no es un mero error de cálculo; es una falla sistémica que llevó a una asignación de presupuesto de marketing ineficiente y a un debate interno paralizante sobre la salud real del negocio. Cuando los líderes no confían en los números, la organización pierde su capacidad para tomar decisiones audaces y basadas en evidencia **(ver Apéndice A.1)**.

*   **Estancamiento de la Innovación de Producto y Experiencia del Cliente:** Nuestra incapacidad para generar una visión de 360 grados del cliente está bloqueando directamente nuestra hoja de ruta de productos. Nuestro proyecto insignia, el "Motor de Recomendaciones v2.0", diseñado para reducir la tasa de abandono (churn) a través de la hiper-personalización, está estancado. Nuestros equipos de ciencia de datos, en lugar de desarrollar algoritmos de vanguardia, dedican más del 70% de su tiempo a tareas de bajo valor como la búsqueda, limpieza y unión manual de datos. Mientras tanto, competidores como "StreamVerse" ya han lanzado características de personalización dinámica ("Mood-Match"), convirtiendo sus datos en una ventaja competitiva tangible. Cada día que nuestro motor no está en el mercado es una oportunidad perdida para mejorar la retención y aumentar el valor de vida del cliente (LTV) **(ver Apéndice A.2)**.

*   **Causa Raíz Sistémica:** La causa subyacente es la ausencia total de un modelo de datos canónico. Operamos sin una definición acordada de nuestras entidades de negocio más críticas. Esta falta de una "lingua franca" de datos hace que la integración y el análisis coherente sean estructuralmente imposibles.

#### **2.2. El Freno Operacional: Ineficiencia Logística y Fuga de Valor Financiero**

Nuestros procesos para mover y preparar datos para el análisis son anacrónicos, frágiles y económicamente insostenibles. Constituyen un freno directo a la velocidad operativa del negocio.

*   **Pérdida de Agilidad Táctica:** Nuestros pipelines de datos críticos son lentos y poco fiables. El proceso de carga nocturna de interacciones, fundamental para la inteligencia de negocio diaria, incumple su SLA de forma crónica. Esto significa que los equipos de contenido y marketing toman decisiones sobre promociones y campañas basándose en el comportamiento del *anteayer*. En un mercado donde las tendencias pueden cambiar en horas, esta latencia nos posiciona sistemáticamente un paso por detrás de la competencia, eliminando cualquier ventaja de "primer movimiento" **(ver Apéndice B.1)**.

*   **Impacto Financiero Directo y Creciente:** Los costos asociados a nuestra infraestructura de datos en la nube se han triplicado en los últimos tres trimestres sin un aumento correspondiente en el rendimiento o el valor generado. Este descontrol de costos se debe directamente a ineficiencias arquitectónicas: el reprocesamiento masivo y redundante de datos, el uso de formatos de archivo costosos y de bajo rendimiento (CSV vs. Parquet/ORC), y la falta de orquestación inteligente. Estamos pagando una prima por una infraestructura que nos entrega resultados pobres, tarde y con errores **(ver Apéndice B.1)**.

*   **Incapacidad Estructural para Capitalizar el Tiempo Real:** La arquitectura actual, basada exclusivamente en lotes, nos excluye por completo de la economía del tiempo real. Oportunidades estratégicas como la detección de fraudes en transacciones, la optimización dinámica de la inserción de anuncios (AVOD) o la personalización instantánea de la interfaz de usuario están fuera de nuestro alcance técnico, a pesar de ser áreas clave de inversión para nuestros competidores más avanzados **(ver Apéndice B.2)**.

#### **2.3. El Campo Minado Regulatorio y de Seguridad: De Activo a Pasivo de Riesgo**

La negligencia sistémica en la gobernanza y la seguridad ha convertido nuestros datos en nuestro mayor pasivo de riesgo.

*   **Exposición Crítica a Riesgos Regulatorios y Sanciones Financieras:** Una evaluación legal externa ha confirmado lo que temíamos: PrimeView opera en un estado de incumplimiento material con regulaciones de privacidad de datos globales como GDPR y CCPA. Las deficiencias son fundamentales y abarcan desde el almacenamiento inseguro de datos personales hasta la incapacidad operativa para cumplir con los derechos de los titulares de datos. La probabilidad de una auditoría regulatoria o una queja de un consumidor con consecuencias significativas es alta. Las posibles sanciones financieras, que pueden alcanzar hasta el 4% de nuestros ingresos anuales globales, representan una amenaza existencial **(ver Apéndice A.3)**.

*   **Vulnerabilidades Sistémicas y Daño a la Confianza del Usuario:** Nuestra postura de seguridad es reactiva, no proactiva. La falta de "Seguridad por Diseño" ha creado un entorno con vulnerabilidades básicas. El reciente incidente de exposición de un bucket de almacenamiento **(ver Apéndice B.3)**, aunque contenido, demostró que nuestra superficie de ataque es amplia y está pobremente protegida. Una brecha de datos significativa no solo acarrearía las multas regulatorias mencionadas, sino que causaría un daño potencialmente irreparable a nuestra marca. La confianza del usuario es la moneda de nuestro negocio; una vez perdida, es casi imposible de recuperar.

---

### **3. El Valor en Juego: Cuantificando el Costo de la Inacción y la Oportunidad de la Transformación**

Para enmarcar la magnitud de esta iniciativa, hemos realizado una estimación preliminar del valor en juego. La inacción no es una opción de costo cero; tiene un costo de oportunidad y un riesgo a la baja significativos y crecientes.

*   **Valor Ofensivo (Oportunidades de Crecimiento a Desbloquear):**
    *   **Reducción de la Tasa de Abandono (Churn):** Estimamos que una personalización efectiva, habilitada por una arquitectura de datos unificada, podría reducir el churn voluntario en 200-300 puntos básicos, lo que se traduce en un aumento sustancial del Valor de Vida del Cliente (LTV).
    *   **Aumento de la Eficiencia del Gasto en Marketing:** Una visión unificada del cliente y una atribución precisa podrían mejorar el ROI de nuestras campañas de adquisición y retención en un 15-20%.
    *   **Nuevas Líneas de Ingresos:** Una plataforma de datos robusta es la base para futuras iniciativas de monetización, como la inteligencia de mercado o las asociaciones de datos estratégicos.

*   **Valor Defensivo (Eficiencia Operacional y Optimización de Costos):**
    *   **Reducción de Costos de Infraestructura:** Una arquitectura optimizada podría reducir nuestros costos de cómputo y almacenamiento de datos en un 40-60% sobre la base actual.
    *   **Reasignación de Recursos de Alto Valor:** Estimamos que nuestro equipo de ciencia de datos y analistas de BI podrían reasignar hasta un 50% de su tiempo de tareas de "limpieza de datos" a actividades de alto impacto que impulsen el negocio.

*   **Mitigación de Riesgos (Valor Protegido):**
    *   **Evasión de Sanciones Regulatorias:** El costo de esta transformación es una fracción de las multas potenciales bajo GDPR/CCPA.
    *   **Protección del Valor de la Marca:** El valor de la confianza del cliente y la reputación de la marca, aunque difícil de cuantificar, es nuestro activo más preciado. Protegerlo es primordial.

---

### **4. El Mandato: Solicitud Formal de una Propuesta de Transformación Estratégica**

La dirección de PrimeView ha aprobado el "Proyecto NextGen Data" como la principal prioridad estratégica para los próximos 18-24 meses. Por la presente, emitimos una solicitud formal para recibir una propuesta de consultoría estratégica que diseñe el plan maestro ("blueprint") para esta transformación.

La propuesta debe ser un documento integral, riguroso y ejecutable. Debe trascender las recomendaciones puramente técnicas para definir una arquitectura de destino, un modelo operativo y un caso de negocio que se alinee directamente con los imperativos estratégicos de PrimeView.

Es crucial entender que, si bien buscamos una transformación audaz, existen ciertas restricciones operativas. **Nuestro sistema de facturación y gestión de suscripciones, que reside en la base de datos MySQL on-premise (ver Apéndice C.1), es considerado un sistema "intocable" para la Fase 1 de este proyecto** debido a su complejidad y al riesgo asociado a su migración. Por lo tanto, cualquier propuesta debe incluir una estrategia de integración robusta y de baja latencia con este sistema heredado, en lugar de su reemplazo inmediato.

La propuesta debe estructurarse en torno a los siguientes tres **pilares de trabajo estratégicos**:

1.  **Pilar de Trabajo 1: Modelo de Información y Activos de Datos Fundacionales.**
    *   **Entregable:** Un modelo de datos canónico (conceptual, lógico) para la empresa. Una arquitectura de almacenamiento de destino (Data Lake, Data Warehouse, Lakehouse) con una justificación clara de cómo soporta los diferentes perfiles de consumo de datos.

2.  **Pilar de Trabajo 2: Motor de Logística y Procesamiento de Datos.**
    *   **Entregable:** Un diseño detallado para una plataforma de procesamiento de datos moderna, que incluya arquitecturas para el procesamiento por lotes (batch) y en tiempo real (streaming). Debe incluir la selección de la pila tecnológica, los patrones de diseño para la optimización de costos y rendimiento, y una estrategia de migración desde los sistemas heredados.

3.  **Pilar de Trabajo 3: Marco de Gobernanza, Riesgo y Cumplimiento (GRC).**
    *   **Entregable:** Un modelo operativo de gobernanza de datos que defina políticas, estándares y roles. Una estrategia para la Gestión de Datos Maestros (MDM). Un marco de seguridad integrado ("Security by Design") y un plan de acción detallado y priorizado para remediar las brechas de cumplimiento regulatorio.

#### **Criterios Clave de Éxito para la Propuesta:**

*   **Escalabilidad:** La arquitectura propuesta debe ser capaz de soportar un crecimiento proyectado a 15 millones de suscriptores activos en 24 meses, con un volumen de interacciones de hasta 50 millones de eventos diarios.
*   **Rendimiento:** La latencia de los datos para los informes de BI estratégicos (end-to-end) debe reducirse de >12 horas a < 1 hora.
*   **Eficiencia de Costos:** El costo de procesamiento por millón de interacciones de usuario debe reducirse en al menos un 50% en comparación con la línea de base actual.
*   **Cumplimiento:** La arquitectura debe ser demostrablemente compatible con los principios de GDPR y CCPA, con un plan para remediar el 100% de los hallazgos críticos del Apéndice A.3 en 12 meses.

Esta iniciativa definirá la capacidad de PrimeView para competir y liderar en la próxima década. Buscamos un socio que comparta nuestra ambición y que pueda aportar el rigor estratégico y la profundidad técnica necesarios para asegurar nuestro éxito.

---

### **Apéndices: Dossier de Situación Interna**

#### **Apéndice A: Comunicaciones Internas Clave**

**Apéndice A.1**
**MEMORÁNDUM INTERNO**
**PARA:** David Chen (CTO)
**DE:** Maria Flores (Directora de Marketing)
**FECHA:** 12 de octubre de 2023
**ASUNTO:** URGENTE: Discrepancia en KPIs de Suscriptores y su Impacto en el ROI de Campañas

David,
Adjunto los informes de nuestro CRM y del equipo de Finanzas para el Q3. Como verás, hay una delta de casi 300,000 usuarios en la métrica de "Suscriptores Activos". Mi equipo basó la asignación de presupuesto de la campaña de reactivación en nuestras cifras, lo que significa que hemos gastado recursos significativos intentando contactar a usuarios que Finanzas considera "churned" (abandonados).

Esta inconsistencia hace imposible calcular un ROI fiable para nuestras iniciativas y pone en duda la validez de nuestros modelos de atribución. No podemos seguir operando en esta ambigüedad. Requerimos una definición única y gobernada para todas las métricas de negocio clave, accesible desde una fuente de datos centralizada y autorizada. Sin esto, la función de marketing está operando a ciegas.

**Apéndice A.2**
**MEMORÁNDUM INTERNO**
**PARA:** Comité de Dirección de Producto
**DE:** Dr. Elena Petrova (Líder, Ciencia de Datos)
**FECHA:** 15 de octubre de 2023
**ASUNTO:** Bloqueo del Proyecto "Motor de Recomendaciones v2.0" - Análisis de Causa Raíz

Este memo formaliza la situación de bloqueo del proyecto "Recomendaciones v2.0". Tras 6 semanas de trabajo, el equipo ha logrado un progreso mínimo en el desarrollo del modelo debido a impedimentos fundamentales de acceso a los datos.

El problema principal es la imposibilidad de unir de forma eficiente y fiable los datos de comportamiento del usuario (logs de visualización semi-estructurados en JSON) con los metadatos de nuestro catálogo de contenido (almacenados en una mezcla de archivos CSV y JSON con esquemas inconsistentes). El proceso de "Data Wrangling" (limpieza y unión) es manual, propenso a errores y consume actualmente más del 70% de las horas del ciclo de desarrollo.

Estimamos que la falta de un repositorio de datos unificado y listo para el análisis está retrasando el lanzamiento del proyecto en al menos dos trimestres. Recomendamos la suspensión del proyecto hasta que la infraestructura de datos subyacente pueda proporcionar un "Feature Store" o, como mínimo, una tabla de hechos consolidada y fiable.

**Apéndice A.3**
**MEMORÁNDUM CONFIDENCIAL - PRIVILEGIO LEGAL**
**PARA:** Aisha Sharma (CEO), David Chen (CTO)
**DE:** Ben Carter (Asesor Legal Externo, Carter & Associates LLP)
**FECHA:** 24 de octubre de 2023
**ASUNTO:** Evaluación Preliminar de Riesgos Regulatorios de Privacidad de Datos (GDPR/CCPA)

Aisha, David,
Mi evaluación inicial revela una exposición significativa y de alto riesgo al incumplimiento de normativas de privacidad de datos. Resumo los hallazgos más críticos:
1.  **Procesamiento de PII sin Base Legal Adecuada:** Se procesan datos personales (incluyendo direcciones IP, que son consideradas PII bajo GDPR) para análisis y marketing sin un mecanismo granular y auditable de consentimiento del usuario.
2.  **Violación de los Derechos de los Titulares de Datos:** PrimeView carece de los mecanismos técnicos para cumplir de manera eficiente con las solicitudes de acceso, rectificación y, crucialmente, supresión ("derecho al olvido", Art. 17 GDPR). La arquitectura de datos dispersa hace que la eliminación completa de los datos de un individuo sea operativamente inviable.
3.  **Falta de Medidas de Seguridad Técnicas y Organizativas:** El almacenamiento de PII en texto claro en múltiples sistemas, incluyendo logs, constituye una violación directa del principio de "integridad y confidencialidad" (Art. 5 GDPR).
4.  **Incumplimiento del Principio de "Privacy by Design":** Los sistemas no han sido diseñados con la privacidad como requisito fundamental.

Las posibles sanciones financieras por incumplimiento de GDPR pueden alcanzar el 4% de la facturación anual global. Recomiendo la asignación inmediata de recursos para un programa de remediación y la designación de un Delegado de Protección de Datos (DPO).

---

#### **Apéndice B: Reportes Técnicos y Operacionales**

**Apéndice B.1: Extracto del Reporte de Rendimiento de Infraestructura - Q3 2023**
| Métrica | Valor Q3 2023 | SLA / Objetivo | Estado | Notas |
| :--- | :--- | :--- | :--- | :--- |
| Tiempo de Ejecución (ETL-Interacciones-Diarias) | 11.5 horas | < 4 horas | **Crítico** | Crecimiento lineal con el volumen de datos. |
| Costo de Cómputo (Procesamiento de Datos) | $120,000/mes | < $40,000/mes | **Crítico** | +250% vs Q2. Correlacionado con ineficiencia del script ETL. |
| Tasa de Duplicados en DWH (Tabla Interacciones) | 1.5% | < 0.1% | **Alerta** | Falla en la lógica de idempotencia del script. |
| Disponibilidad de Informes de BI Diarios | 12:30 PM (promedio) | 8:00 AM | **Crítico** | Impacto directo en las operaciones de negocio. |

**Apéndice B.2: Notas de la Reunión de Ingeniería - "Iniciativa de Personalización en Tiempo Real"**
*   **Fecha:** 20 de octubre de 2023
*   **Asistentes:** David Chen, Maria Flores, Dr. Elena Petrova, Equipo de Ingeniería de Datos.
*   **Punto de Discusión (M. Flores):** Se necesita la capacidad de identificar y reaccionar a tendencias de visualización en un plazo de 5-10 minutos.
*   **Análisis Técnico (D. Chen/Equipo):** La arquitectura actual basada en lotes no puede cumplir este requisito. Se requeriría una arquitectura de streaming end-to-end (ej. Kafka -> Flink/Spark Streaming -> Redis/Cassandra).
*   **Conclusión:** La brecha entre el requisito de negocio y la capacidad técnica actual es fundamental. Se necesita un diseño arquitectónico completo y un análisis de costo/beneficio antes de proceder.

**Apéndice B.3: Reporte de Incidente de Seguridad PMV-SEC-2023-007**
*   **ID de Incidente:** PMV-SEC-2023-007
*   **Fecha de Detección:** 25 de octubre de 2023, 10:00 AM UTC
*   **Descripción:** Se detectó que un bucket de almacenamiento en la nube (us-east-1-primeview-raw-logs) que contenía logs de interacción de usuarios era públicamente legible.
*   **Impacto:** Exposición de logs de los últimos 7 días, conteniendo `userId`, `contentId`, `timestamp`, y `ipAddress` en texto plano.
*   **Causa Raíz:** Error humano durante un despliegue manual que aplicó una política de acceso incorrecta. Ausencia de una política de "Infrastructure as Code" (IaC) y de escaneos de configuración automatizados.
*   **Remediación Inmediata:** Se corrigió la política del bucket y se rotaron las credenciales de acceso.
*   **Acción a Largo Plazo:** Se recomienda la implementación de controles preventivos y de detección para la configuración de la infraestructura.

---

#### **Apéndice C: Dossier Técnico: Sistemas de Datos Heredados**

**C.1: Esquema de la Base de Datos de Suscripciones (MySQL - On-Premise)**
```sql
CREATE TABLE Suscripciones_Activas (
    ID_Suscripcion VARCHAR(50) PRIMARY KEY,
    ID_Usuario VARCHAR(50) NOT NULL,
    Tipo_Plan VARCHAR(50) NOT NULL, -- e.g., 'Premium', 'Básico', 'Familiar'
    Fecha_Inicio DATE,
    Fecha_Fin DATE,
    Estado_Suscripcion VARCHAR(20), -- e.g., 'Activa', 'Cancelada'
    Metodo_Pago VARCHAR(50),
    Pais_Registro VARCHAR(50) -- Contiene inconsistencias: 'US', 'USA', 'Estados Unidos', 'Mexico', 'MX'
);
```

**C.2: Formatos del Catálogo de Contenido (Archivos Planos)**
*   **Archivo `peliculas.csv`:**
    ```csv
    ID_Contenido,Titulo,Genero,Duracion_Minutos,Clasificacion_Edad,Fecha_Lanzamiento
    MOV001,La Gran Aventura,Accion/Aventura,120,PG-13,2022-05-10
    MOV002,El Misterio del Bosque,Drama,95,PG,2021-11-20
    MOV003,Viaje Estelar,SciFi,150,PG-13,2023-01-01
    ```
*   **Archivo `series.json`:**
    ```json
    [
      {
        "id_serie": "SER001",
        "titulo_serie": "Historias de la Ciudad",
        "metadata": {
          "genero_principal": "Drama Urbano",
          "episodios_totales": 10,
          "temporadas": 1,
          "clasificacion_tv": "TV-14"
        }
      },
      {
        "id_serie": "SER002",
        "titulo_serie": "El Lado Oscuro",
        "metadata": {
          "genero_principal": "Thriller/Misterio",
          "episodios_totales": 8,
          "temporadas": 1,
          "clasificacion_tv": "TV-MA"
        }
      },
      {
        "id_serie": "SER003",
        "titulo_serie": "Archivos Perdidos",
        "metadata": {
          "genero_principal": "Documental",
          "episodios_totales": "Seis", 
          "clasificacion_tv": "TV-PG"
        }
      }
    ]
    ```
    > *Nota: El registro SER003 es un ejemplo de los problemas de inconsistencia estructural (tipos de datos incorrectos, claves ausentes) que enfrentan nuestros ingenieros.*

**C.3: Especificación de la API de Interacción de Usuarios (REST API)**
*   **Endpoint:** `GET https://api.primeview.com/v1/user_interactions?date={YYYY-MM-DD}`
*   **Volumen Estimado:** 10-12 millones de eventos por día. Pico de ~500,000 eventos/hora.
*   **Muestra de Objeto de Respuesta JSON (por interacción):**
    ```json
    {
      "interactionId": "INT987654321",
      "userId": "USR-a1b2c3d4",
      "contentId": "MOV001",
      "eventType": "PLAY_START",
      "timestamp": "2023-10-26T14:30:00.123Z",
      "deviceInfo": {
        "type": "SmartTV",
        "os": "AndroidTV",
        "appVersion": "v3.2.1"
      },
      "ipAddress": "203.0.113.75"
    }
    ```

**C.4: Diagrama Simplificado de la Arquitectura de Seguridad Actual (Descripción Textual)**
1.  **Perímetro de la Nube:** Un bucket de almacenamiento (`us-east-1-primeview-raw-logs`) es mostrado con una línea de puntos hacia una nube con la etiqueta "Internet (Acceso Público)", indicando la política de acceso abierta.
2.  **Flujo de Datos Interno:** Una flecha desde un componente "API Gateway" hacia un componente "Servicio de Ingesta" está etiquetada con "HTTP", indicando la falta de cifrado en tránsito.
3.  **Acceso a Datos:** Un icono de "Usuario Genérico de Marketing" tiene una flecha de acceso directo a una base de datos "Data Warehouse" con permisos explícitos de "LECTURA/ESCRITURA" sobre una tabla etiquetada como "USUARIOS_PII". No hay componentes intermedios como roles o grupos de seguridad.
