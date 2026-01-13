# Changelog

Todos los cambios notables de este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/lang/es/).

## [4.0.0] - 2025-01-13

### Añadido
- **🎉 Importación Amazon Relay con OCR**: Nueva funcionalidad estrella
  - Botón "📸 Importar Amazon Relay" para cargar capturas de pantalla
  - Reconocimiento óptico de caracteres (OCR) con Tesseract.js
  - Extracción automática de: Load ID, Millas, Precio, Driver, Truck, Origen/Destino, Fecha
  - Modal de preview con campos editables antes de confirmar
  - Soporte para drag & drop de imágenes
  - Indicador de progreso durante el procesamiento
- **Nueva columna Load ID**: Para rastrear identificadores de carga de Amazon
- **Estimación automática de horas**: Basada en millas (50 mph promedio)
- **Badge "Amazon"**: Indicador visual en filas importadas desde Amazon Relay

### Cambiado
- Reorganización de la tabla con Load ID como segunda columna
- Botón "Agregar Entrada" renombrado a "Agregar Manual" para diferenciar de importación
- Actualización del sistema de guardado (V4) para incluir Load ID
- Footer actualizado con badge "Amazon Relay OCR"
- Mejoras en el responsive design del modal de importación

### Técnico
- Integración de Tesseract.js 4.x para OCR en navegador
- Parser especializado para formato de datos de Amazon Relay
- Sistema de extracción con múltiples patrones regex
- Nueva función `addRowWithData()` para inserción con datos pre-poblados
- Manejo de eventos drag & drop para zona de carga

### Dependencias
- Añadido: Tesseract.js v4 (CDN)

---

## [3.0.0] - 2025-01-13

### Añadido
- **Nueva columna "Precio Carga"**: Para registrar el valor total de cada carga
- **Cálculo automático Rate/Mile**: Precio Carga ÷ Millas
- **Cálculo automático Rate/HR**: Precio Carga ÷ Horas
- **Métrica Costo/Milla**: En el balance semanal (Total Gastos ÷ Total Millas)
- **Nueva tarjeta "Total Cargas"**: En el panel de estadísticas
- **Nueva tarjeta "Prom. Rate/Mile"**: Promedio general de tarifa por milla
- Documentación completa del proyecto
- Manual de usuario detallado

### Cambiado
- Reorganización de columnas en la tabla principal
- Mejora en el diseño de los campos calculados (colores distintivos)
- Actualización del sistema de guardado para la nueva estructura
- Optimización del responsive design

### Técnico
- Nueva versión de localStorage keys (v3) para evitar conflictos
- Refactorización de funciones de cálculo
- Mejora en la estructura de datos guardados

## [2.0.0] - 2025-01-10

### Añadido
- Sistema de filtros por Truck, Driver y Fechas
- Panel de estadísticas con tarjetas visuales
- Balance semanal con cálculo de ganancia neta
- Exportación a PDF con html2pdf.js
- Exportación a CSV
- Guardado automático cada 30 segundos
- Información de compañía editable (DOT#, MC#)
- Diseño glassmorphism moderno

### Cambiado
- Rediseño completo de la interfaz
- Mejora en la experiencia móvil
- Colores y gradientes actualizados

## [1.0.0] - 2025-01-05

### Añadido
- Versión inicial del sistema
- Registro básico de operaciones
- Campos: Fecha, Truck, Driver, Descripción, Millas, Horas, Rate, Total
- Cálculo manual de totales
- Guardado en localStorage
- Diseño básico responsive

---

## Tipos de Cambios

- `Añadido` para nuevas funcionalidades
- `Cambiado` para cambios en funcionalidades existentes
- `Obsoleto` para funcionalidades que serán removidas pronto
- `Eliminado` para funcionalidades removidas
- `Arreglado` para corrección de bugs
- `Seguridad` para vulnerabilidades corregidas
- `Técnico` para cambios internos sin impacto visible

---

## Roadmap Futuro

### Próximas versiones planificadas:

- [ ] Soporte multi-idioma (Inglés/Español)
- [ ] Gráficos de rendimiento semanal/mensual
- [ ] Sincronización con Google Drive
- [ ] Modo oscuro
- [ ] Calculadora de deadhead miles
- [ ] Integración con DAT/Truckstop rates
- [ ] App móvil nativa

---

*Desarrollado por Luis Maroto*
