# Proyectos de Bases de Datos No Relacionales

## 📁 Contenido del Repositorio

### 1. **Proyecto SQL - Gestión de Club de Básquet**
**Archivo:** `PROYECTO-SQL.pdf`

Sistema completo de gestión para un club de básquet que incluye:

- **Diseño Conceptual (E/R)**: Modelado de entidades como jugadores, equipos, partits, árbitros, instalaciones y material deportivo
- **Diseño Lógico**: Transformación a esquema relacional con normalización completa
- **Implementación**: Scripts SQL para creación de tablas e inserción de datos
- **Consultas**: 8 consultas SQL complejas para obtener estadísticas, planificación de partidos, rendimiento de jugadores y gestión de recursos

**Entidades principales**: Material, Campo, Horario, Club, Personal, Staff, Jugadores, Categoría, División, Partit, Árbitros, Estadísticas

---

### 2. **Proyecto MongoDB - Gestión Hospitalaria**
**Archivo:** `Proyecto MONGODB.pdf`

Base de datos NoSQL orientada a documentos para gestionar ingresos en una red de hospitales:

- **Diseño de Documentos**: Implementación de patrones embedded y referenciales según casos de uso
- **Colecciones**: Pacientes, Hospitales, Personal médico, Ingresos y Tratamientos
- **Patrones de Diseño**:
  - Referencial extensa para pacientes-ingresos
  - Embedded para ingresos-tratamientos
  - Referencias para hospitales y personal médico
- **Consultas MongoDB**: Agregaciones complejas usando `$lookup`, `$group`, `$unwind` y `$match`
- **Optimización**: Dos esquemas diferentes adaptados según el tipo de aplicación (operativa vs gerencial)
- **Indexación**: Creación de índices para optimizar consultas temporales

---

### 3. **Proyecto Neo4j - Padrones Municipales**
**Archivo:** `Proyecto-NEO4J.pdf`

Base de datos de grafos para análisis de padrones municipales históricos:

- **Modelo de Grafos**: Nodos Person y Habitatge con relaciones VIU, FAMILIA y SAME_AS
- **Consultas Cypher**: Búsqueda de habitantes, relaciones familiares, estadísticas por año y municipio
- **Analítica de Grafos**:
  - Componentes conexas con `gds.wcc.stream`
  - Similitud entre nodos con `gds.nodeSimilarity`
  - Detección de duplicados mediante relaciones MATEIX_HAB
- **Comparativa de Esquemas**: Propuesta alternativa con temporalidad (nodos CapdeFamilia y Parentesc) para optimizar consultas específicas
- **Ventajas del nuevo esquema**: Mejor representación temporal, reducción de memoria y mayor integridad

---

## 🎯 Objetivos de Aprendizaje

- Dominio de **SQL** y diseño relacional normalizado
- Comprensión de **patrones de diseño NoSQL** en MongoDB (embedded vs referencial)
- Uso de **bases de datos de grafos** con Neo4j y lenguaje Cypher
- Análisis comparativo entre diferentes paradigmas de bases de datos
- Optimización de esquemas según casos de uso específicos

