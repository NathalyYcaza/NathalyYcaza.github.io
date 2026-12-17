# Wistia Analytics

**Materia:** Base de Datos II | **Periodo:** 2026-2 | **Estado:** Completado

## Descripción del proyecto

Dashboard analítico desarrollado para explorar reproducciones,
audiencias, tendencias y engagement de contenido multimedia
mediante un Data Warehouse con modelo dimensional estrella.

## Equipo de trabajo

- [Gina Nathaly Ycaza Laínez](https://github.com/NathalyYcaza)
- [Javier Alejandro Cifuentes Conde](https://github.com/Alejandro-Cifuentess)
- [Roberto Alejandro Falquez Guerrero](https://github.com/rfalquezg)
- [Juan Sebastián Araujo Pacheco](https://github.com/Juan04A)

## Repositorio original

[Consultar código fuente y documentación técnica](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia)

## Capturas / Demo

![Dashboard de Wistia Analytics](docs/screenshots/main.png)

## Funcionalidad

- [x] Conexión entre Python y PostgreSQL.
  [Commit](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia/commit/7997edb)
- [x] Indicadores generales del dashboard.
  [Commit](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia/commit/0ab6422)
- [x] Ranking de contenidos multimedia.
  [Commit](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia/commit/888140a)
- [x] Análisis de tendencias temporales.
  [Commit](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia/commit/eaaa834)
- [x] Análisis de países, dispositivos y cuentas.
  [Commit](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia/commit/08bc51a)
- [x] Análisis de engagement y retención.
  [Commit](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia/commit/8c7ae53)
- [x] Exportación de reportes CSV.
  [Commit](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia/commit/6bd5b85)
- [x] Validación de filtros y pruebas funcionales.
  [Commit](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia/commit/3bb11e3)

## Contribución individual

Los commits registrados como NathalyYcaza y Plum-n
corresponden a Gina Nathaly Ycaza Laínez.

Mis principales aportes fueron:

- Creación inicial del repositorio.
- Conexión entre PostgreSQL y Python.
- Rediseño visual del dashboard.
- Optimización de consultas SQL.
- Optimización de indicadores y tendencias.
- Optimización de 19 funciones SQL.
- Actualización de documentación, dependencias y pruebas.

[Historial de contribuciones](https://github.com/NathalyYcaza/Proyecto-II-Parcial-Wistia/commits/main/)

## Tecnologías

| Tecnología | Aplicación |
|---|---|
| Python | Desarrollo de la aplicación |
| PostgreSQL 18 | Data Warehouse |
| SQL | Consultas y funciones analíticas |
| Streamlit | Interfaz interactiva |
| Pandas | Procesamiento de datos |
| Altair | Visualización de información |
| Psycopg | Conexión con PostgreSQL |
| Git y GitHub | Control de versiones |

## Ejecución

### Requisitos

- Python.
- PostgreSQL 18.
- Data Warehouse wistia_dw disponible.
- Dependencias del archivo requirements.txt.

### Instalación

1. Clonar el repositorio original.
2. Abrir la carpeta del proyecto.
3. Instalar las dependencias con:

       pip install -r requirements.txt

4. Configurar la conexión a PostgreSQL utilizando
   la plantilla .streamlit/secrets.example.toml.
5. Preparar las funciones SQL según la documentación
   del repositorio original.
6. Ejecutar:

       streamlit run inicio.py

Las credenciales de conexión deben mantenerse privadas.

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 22 |
| Commits personales | 10 |
| Participación por cantidad de commits | 45,45 % |
| Ramas registradas | 1 |
| Issues cerrados / PRs fusionados | No verificado |
| Cobertura de pruebas | No medida |
| Inicio del proyecto | 2026-12-06 |
| Última actualización del proyecto | 2026-12-09 |
| Fecha de revisión | 2026-12-16 |

El porcentaje de commits representa actividad registrada
en Git, no necesariamente la proporción del trabajo
realizado por cada integrante.

## Reflexión y Aprendizajes

### Habilidades desarrolladas

Durante este proyecto reforcé mis conocimientos de SQL,
PostgreSQL y modelado dimensional. Aprendí a integrar
una base de datos con Python y a presentar información
mediante indicadores y gráficos interactivos.

### Qué funcionó bien

La separación entre las consultas SQL y la interfaz
del dashboard facilitó la organización del código.
El modelo estrella permitió estructurar la información
para realizar consultas analíticas.

### Qué podría mejorar

Incorporaría mediciones comparativas del rendimiento
de las consultas antes y después de optimizarlas.
También implementaría pruebas automatizadas con
medición de cobertura y una mejor organización
del trabajo mediante ramas independientes.

### Conceptos de la materia aplicados

- Data Warehouse.
- Modelado dimensional.
- Esquema estrella.
- Tablas de hechos y dimensiones.
- Funciones SQL.
- Optimización de consultas.
- Agregación de datos.
- Indicadores de rendimiento.
- Inteligencia de negocios.

---

[Volver al portafolio académico](https://nathalyycaza.github.io/)
