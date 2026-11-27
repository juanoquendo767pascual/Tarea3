# Red Social Estudiantil Pascualina

### Tarea 3 · Implementación del modelo físico (DDL)

**Asignatura:** Bases de Datos I  
**Institución:** Institución Universitaria Pascual Bravo  
**Estudiante:** Juan José Oquendo Sánchez  
**Sistema de gestión:** PostgreSQL 16

## Descripción del proyecto

Este repositorio presenta el diseño físico de la base de datos propuesta para la **Red Social Estudiantil Pascualina**, cuyo objetivo es facilitar la conexión entre estudiantes, el intercambio de conocimientos, la publicación de contenidos, la participación en grupos y la organización de eventos.

La Tarea 3 transforma el modelo lógico relacional en un conjunto de definiciones DDL (`CREATE SCHEMA`, `CREATE TABLE`, restricciones e índices) con criterios explícitos de integridad y nomenclatura. Se documentan las decisiones de diseño y su justificación técnica.

## Entregables

```text
Tarea3/
├── README.md
├── SQL/
│   └── 01_modelo_fisico_tarea3_postgresql16.sql
├── Informe/
│   └── Informe_Tarea3_RedSocial_Pascualina.pdf
├── Diagramas/
│   ├── modelo_logico_tarea2.png
│   └── modelo_fisico.png
└── Video/
    └── README.md
```

| Entregable | Contenido |
|---|---|
| [Script DDL](SQL/01_modelo_fisico_tarea3_postgresql16.sql) | Definiciones de tablas, claves, restricciones y 13 índices complementarios. |
| [Informe técnico](Informe/Informe_Tarea3_RedSocial_Pascualina.pdf) | Comparación de SGBD, justificación de campos y relaciones, reflexiones y bibliografía. |
| [Modelo lógico (Tarea 2)](Diagramas/modelo_logico_tarea2.png) | Estructura relacional de referencia. |
| [Modelo físico](Diagramas/modelo_fisico.png) | Diagrama del modelo propuesto para PostgreSQL. |
| [Sustentación individual](Video/README.md) | Espacio preparado para publicar el enlace del video en YouTube. |

## Características del modelo

- **12 tablas** que cubren las funcionalidades relacionales de la red social.
- **57 columnas** con tipos y tamaños identificados.
- **12 claves primarias**, de las cuales **5 son compuestas**.
- **18 claves foráneas** con acciones `ON UPDATE` y `ON DELETE` definidas.
- **3 restricciones UNIQUE** adicionales y **20 restricciones CHECK**.
- **13 índices B-tree** complementarios.

El alcance de esta tarea es el **modelo físico relacional original**. No se incluyen ampliaciones con JSONB, IoT o análisis de Big Data, que corresponden a actividades posteriores.

## Elección del SGBD

Se propone **PostgreSQL 16** por sus capacidades para gestionar restricciones de integridad, relaciones entre entidades, transacciones, concurrencia y tipos temporales. El informe compara esta elección con **MySQL 8.4 (InnoDB)** y **SQLite**, señalando ventajas y limitaciones de cada alternativa frente al caso de uso.

## Consulta del script

El archivo `SQL/01_modelo_fisico_tarea3_postgresql16.sql` está destinado a una **base de práctica nueva y vacía** en PostgreSQL 16. Contiene las sentencias para crear el esquema `red_social_pascualina` y sus tablas, restricciones e índices.

**Alcance de validación:** se verificó la correspondencia estructural del DDL con el informe. No se presenta una ejecución en el motor ni una prueba de rendimiento, pues no forman parte de las evidencias preparadas para esta entrega.

## Video de sustentación

El enlace de YouTube se añadirá en **[Video/README.md](Video/README.md)** después de grabar la explicación del repositorio, el modelo físico y las decisiones técnicas. Este apartado queda deliberadamente reservado para completar.

## Contenido del informe

1. Resumen y necesidad de la plataforma.
2. Selección y comparación de PostgreSQL, MySQL y SQLite.
3. Transformación del modelo lógico al físico.
4. Inventario, diagrama y nomenclatura.
5. Diccionario completo de las doce tablas.
6. Relaciones, claves y acciones referenciales.
7. Organización del DDL e índices.
8. Limitaciones, conclusiones individuales y referencias.

---

**Trabajo académico individual · Bases de Datos I · Institución Universitaria Pascual Bravo**
