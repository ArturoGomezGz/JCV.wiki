# Especificación de API - Esquemas JSON para Gráficos

Este documento define los esquemas JSON requeridos para cada tipo de gráfico soportado por el sistema. Use estas especificaciones para diseñar las respuestas de su API.

## Estructura Base de Respuesta

Todas las respuestas de la API deben seguir esta estructura base:

```json
{
  "surveys": [
    {
      "id": "string", // Identificador único
      "title": "string", // Título del gráfico
      "category": "string", // Categoría del análisis
      "question": "string", // Pregunta original de la encuesta
      "chartType": "string", // Tipo de gráfico (ver tipos disponibles)
      "description": "string", // Descripción del propósito del gráfico
      "chartData": {
        // Estructura específica según el tipo de gráfico
      }
    }
  ]
}
```

## Tipos de Gráfico Disponibles

### 1. Gráfico de Barras (`bar`)

**Propósito**: Comparar valores entre diferentes categorías o períodos.
**Casos de uso**: Datos categóricos, comparaciones simples, análisis periódicos.

```json
{
  "chartType": "bar",
  "chartData": {
    "labels": ["Categoría 1", "Categoría 2", "Categoría 3"],
    "values": [12, 19, 15]
  }
}
```

**Campos requeridos**:
- `labels`: Array de strings con las etiquetas de las categorías
- `values`: Array de números con los valores correspondientes

### 2. Gráfico Circular (`pie`)

**Propósito**: Mostrar proporciones y porcentajes de un total.
**Casos de uso**: Distribuciones porcentuales, composición de datos, partes de un todo.

```json
{
  "chartType": "pie",
  "chartData": {
    "labels": ["Excelente", "Bueno", "Regular", "Malo"],
    "values": [28, 32, 25, 15]
  }
}
```

**Campos requeridos**:
- `labels`: Array de strings con las categorías
- `values`: Array de números representando las cantidades o porcentajes

### 3. Gráfico de Líneas (`line`)

**Propósito**: Mostrar tendencias y cambios a lo largo del tiempo.
**Casos de uso**: Series temporales, evolución de datos, comparación de tendencias múltiples.

**Opción 1 - Dataset único**:
```json
{
  "chartType": "line",
  "chartData": {
    "labels": ["Ene", "Feb", "Mar", "Abr", "May", "Jun"],
    "values": [18, 22, 19, 25, 23, 20]
  }
}
```

**Opción 2 - Datasets múltiples**:
```json
{
  "chartType": "line",
  "chartData": {
    "labels": ["Ene", "Feb", "Mar", "Abr", "May", "Jun"],
    "datasets": [
      {
        "name": "2023",
        "values": [18, 22, 19, 25, 23, 20]
      },
      {
        "name": "2024",
        "values": [20, 24, 21, 27, 25, 22]
      }
    ]
  }
}
```

### 4. Gráfico de Progreso (`progress`)

**Propósito**: Mostrar porcentajes de completitud o avance.
**Casos de uso**: KPIs, metas cumplidas, estados de progreso múltiples.

```json
{
  "chartType": "progress",
  "chartData": {
    "labels": ["Planificación", "Ejecución", "Evaluación", "Mejora"],
    "values": [0.75, 0.68, 0.58, 0.82]
  }
}
```

**Campos requeridos**:
- `labels`: Array de strings con las etiquetas
- `values`: Array de números entre 0 y 1 (decimales que representan porcentajes)

### 5. Gráfico de Contribución (`contribution`)

**Propósito**: Mostrar actividad o contribuciones en formato calendario.
**Casos de uso**: Actividad temporal, heatmaps de fechas, seguimiento de eventos.

```json
{
  "chartType": "contribution",
  "chartData": {
    "startDate": "2024-01-01",
    "endDate": "2024-03-31",
    "values": [
      { "date": "2024-01-15", "count": 3 },
      { "date": "2024-02-10", "count": 5 },
      { "date": "2024-03-05", "count": 2 }
    ]
  }
}
```

**Campos requeridos**:
- `startDate`: Fecha de inicio en formato YYYY-MM-DD
- `endDate`: Fecha de fin en formato YYYY-MM-DD
- `values`: Array de objetos con `date` (string) y `count` (número)

### 6. Gráfico de Barras Apiladas (`stackedBar`)

**Propósito**: Mostrar composición de datos en múltiples categorías.
**Casos de uso**: Comparar totales y componentes internos, análisis multidimensional.

```json
{
  "chartType": "stackedBar",
  "chartData": {
    "labels": ["T1", "T2", "T3", "T4"],
    "series": ["Infraestructura", "Servicios", "Administración"],
    "values": [
      [45, 25, 15],
      [50, 30, 20],
      [42, 28, 18],
      [48, 32, 22]
    ]
  }
}
```

**Campos requeridos**:
- `labels`: Array de strings con las categorías principales
- `series`: Array de strings con los nombres de las series
- `values`: Array bidimensional donde cada sub-array corresponde a una categoría principal

### 7. Gráfico de Líneas Suaves (`bezierLine`)

**Propósito**: Resaltar tendencias y flujos naturales en los datos.
**Casos de uso**: Progresiones orgánicas, suavizado de fluctuaciones menores.

**Estructura idéntica al gráfico de líneas**:
```json
{
  "chartType": "bezierLine",
  "chartData": {
    "labels": ["Ene", "Feb", "Mar", "Abr", "May", "Jun"],
    "values": [3.8, 4.1, 4.0, 4.5, 4.3, 4.2]
  }
}
```

### 8. Gráfico de Área (`areaChart`)

**Propósito**: Enfatizar el volumen y magnitud de los datos a lo largo del tiempo.
**Casos de uso**: Acumulación, impacto total, áreas de influencia.

**Estructura idéntica al gráfico de líneas**:
```json
{
  "chartType": "areaChart",
  "chartData": {
    "labels": ["Ene", "Feb", "Mar", "Abr", "May", "Jun"],
    "values": [3.5, 3.8, 3.7, 4.0, 3.9, 3.8]
  }
}
```

### 9. Gráfico de Barras Horizontales (`horizontalBar`)

**Propósito**: Comparar múltiples categorías con nombres largos.
**Casos de uso**: Rankings, evaluaciones comparativas, datos categóricos extensos.

```json
{
  "chartType": "horizontalBar",
  "chartData": {
    "labels": ["Obras Públicas", "Servicios Sociales", "Hacienda", "Seguridad", "Ambiente"],
    "values": [4.2, 3.8, 3.5, 4.0, 3.9]
  }
}
```

## Notas Importantes

### Colores Automáticos
- **NO incluya configuraciones de color** en los datos JSON
- El sistema genera automáticamente colores consistentes para todos los gráficos
- Los colores se asignan de una paleta predefinida de 20 colores

### Flexibilidad de Datasets
Los gráficos de líneas, barras, bezier y área soportan tanto:
- **Dataset único**: Use `values` directamente
- **Datasets múltiples**: Use `datasets` con array de objetos que contienen `name` y `values`

### Validación de Datos
- Asegúrese de que `labels` y `values` tengan la misma longitud
- Para gráficos de progreso, los valores deben estar entre 0 y 1
- Para gráficos apilados, cada sub-array en `values` debe tener la misma longitud que `series`

### Ejemplo de Respuesta API Completa

```json
{
  "surveys": [
    {
      "id": "survey-001",
      "title": "Satisfacción con Servicios Públicos por Mes",
      "category": "Servicios Públicos Generales",
      "question": "¿Cómo calificaría la calidad general de los servicios públicos de su municipio?",
      "chartType": "bar",
      "description": "Gráfico de barras ideal para comparar valores entre diferentes categorías o períodos.",
      "chartData": {
        "labels": ["Ene", "Feb", "Mar", "Abr", "May", "Jun"],
        "values": [12, 19, 15, 22, 18, 17]
      }
    }
  ]
}
```

Esta estructura garantiza compatibilidad completa con el sistema de visualización y permite una implementación API limpia y mantenible.