# 📚 Manual de Usuario - MarLogistics Control

## Sistema de Control de Logística de Transporte

**Versión 3.0** | Enero 2025

---

## 📋 Índice

1. [Introducción](#introducción)
2. [Requisitos](#requisitos)
3. [Instalación](#instalación)
4. [Primeros Pasos](#primeros-pasos)
5. [Configuración de la Compañía](#configuración-de-la-compañía)
6. [Registro de Operaciones](#registro-de-operaciones)
7. [Entendiendo los Cálculos Automáticos](#entendiendo-los-cálculos-automáticos)
8. [Uso de Filtros](#uso-de-filtros)
9. [Balance Semanal](#balance-semanal)
10. [Guardar y Cargar Datos](#guardar-y-cargar-datos)
11. [Exportar Reportes](#exportar-reportes)
12. [Preguntas Frecuentes](#preguntas-frecuentes)
13. [Solución de Problemas](#solución-de-problemas)

---

## 🎯 Introducción

¡Bienvenido al Sistema MarLogistics Control!

Este sistema te permite llevar un control completo de las operaciones de tu negocio de trucking. Podrás:

- Registrar cada viaje con todos sus detalles
- Calcular automáticamente cuánto ganas por milla y por hora
- Llevar el balance semanal de ingresos y gastos
- Saber exactamente cuánto te cuesta operar por milla
- Generar reportes profesionales en PDF y CSV

**Lo mejor**: Todo funciona en tu navegador, sin necesidad de internet después de cargar la página.

---

## 💻 Requisitos

### Navegadores Compatibles
- ✅ Google Chrome (recomendado)
- ✅ Mozilla Firefox
- ✅ Microsoft Edge
- ✅ Safari

### Dispositivos
- Computadora de escritorio o laptop
- Tablet
- Teléfono móvil (funcionalidad limitada por tamaño de pantalla)

---

## 📥 Instalación

### Método Simple (Recomendado)

1. **Descarga el archivo** `index.html`
2. **Guárdalo** en una carpeta fácil de encontrar (ej: `Documentos/MarLogistics`)
3. **Haz doble clic** en el archivo para abrirlo en tu navegador
4. **¡Listo!** Ya puedes empezar a usar el sistema

### Crear Acceso Directo

**En Windows:**
1. Clic derecho en `index.html`
2. Selecciona "Crear acceso directo"
3. Mueve el acceso directo al Escritorio

**En Mac:**
1. Arrastra `index.html` al Dock mientras presionas `Cmd + Option`

---

## 🚀 Primeros Pasos

### Pantalla Principal

Al abrir el sistema verás:

```
┌─────────────────────────────────────────────────┐
│           MarLogistics LLC                       │
│   Sistema Profesional de Control de Logística   │
│   DOT #: ______  MC #: ______  Período: ______  │
├─────────────────────────────────────────────────┤
│ [➕ Agregar] [📊 CSV] [📄 PDF] [💾 Guardar]...  │
├─────────────────────────────────────────────────┤
│ Filtros: Truck | Driver | Desde | Hasta         │
├─────────────────────────────────────────────────┤
│ 📊 Estadísticas: Entradas | Horas | Millas...   │
├─────────────────────────────────────────────────┤
│              TABLA DE REGISTROS                  │
├─────────────────────────────────────────────────┤
│              BALANCE SEMANAL                     │
└─────────────────────────────────────────────────┘
```

---

## 🏢 Configuración de la Compañía

### Datos de la Empresa

En la parte superior, ingresa:

| Campo | Qué poner | Ejemplo |
|-------|-----------|---------|
| **Nombre** | Nombre de tu compañía | MarLogistics LLC |
| **DOT #** | Tu número DOT | 1234567 |
| **MC #** | Tu número MC | MC-987654 |
| **Período** | Semana actual | 01/13/2025 - 01/19/2025 |

> 💡 **Tip**: Estos datos se guardan automáticamente y aparecerán en tus reportes.

---

## 📝 Registro de Operaciones

### Agregar una Nueva Entrada

1. Haz clic en **➕ Agregar Entrada**
2. Aparecerá una nueva fila en la tabla
3. Completa los campos:

### Campos de la Tabla

| Campo | Descripción | Ejemplo |
|-------|-------------|---------|
| **📅 Fecha** | Día del viaje | 01/15/2025 |
| **🚛 Truck** | ID del camión | T001, T002 |
| **👤 Driver** | Nombre del conductor | Juan Pérez |
| **📝 Descripción** | Ruta o trabajo | Miami → Atlanta |
| **🛣️ Millas** | Distancia recorrida | 662 |
| **💲 Precio Carga** | Lo que te pagan por la carga | 1500.00 |
| **📊 Rate/Mile** | ⚡ AUTOMÁTICO | $2.27 |
| **⏰ Horas** | Horas de manejo | 10 |
| **⏱️ Total H** | Horas totales del día | 12 |
| **💰 Rate/HR** | ⚡ AUTOMÁTICO | $150.00 |
| **💵 Total Diario** | ⚡ AUTOMÁTICO | $1500.00 |
| **✅ Pagado** | ¿Ya te pagaron? | ☑️ / ☐ |
| **📝 Notas** | Observaciones | Carga refrigerada |

### Eliminar una Entrada

- Haz clic en el botón **🗑️** rojo al final de la fila

---

## 🔢 Entendiendo los Cálculos Automáticos

### Rate/Mile (Tarifa por Milla)

```
Rate/Mile = Precio de la Carga ÷ Millas

Ejemplo:
Precio Carga: $1,500
Millas: 662
Rate/Mile: $1,500 ÷ 662 = $2.27/milla
```

**¿Por qué es importante?**
- Te ayuda a comparar qué cargas son más rentables
- La industria considera buen rate: $2.00+ por milla
- Rates menores a $1.50 generalmente no son rentables

### Rate/HR (Tarifa por Hora)

```
Rate/HR = Precio de la Carga ÷ Horas

Ejemplo:
Precio Carga: $1,500
Horas: 10
Rate/HR: $1,500 ÷ 10 = $150.00/hora
```

**¿Por qué es importante?**
- Te dice cuánto ganas por hora de trabajo
- Útil para comparar con trabajos por hora

### Costo por Milla

```
Costo/Milla = Total de Gastos ÷ Total de Millas

Ejemplo:
Gastos totales: $800 (diesel + seguro + fees)
Millas totales: 1,500
Costo/Milla: $800 ÷ 1,500 = $0.53/milla
```

**¿Por qué es importante?**
- Es tu costo de operación real
- Para ser rentable: Rate/Mile debe ser MAYOR que Costo/Milla
- Si tu Rate/Mile es $2.27 y tu Costo/Milla es $0.53, tu ganancia es $1.74/milla

---

## 🔍 Uso de Filtros

### Filtrar por Truck
1. Selecciona un truck del menú desplegable
2. Solo verás las entradas de ese camión

### Filtrar por Driver
1. Selecciona un driver del menú desplegable
2. Solo verás las entradas de ese conductor

### Filtrar por Fechas
1. Selecciona fecha "Desde"
2. Selecciona fecha "Hasta"
3. Solo verás entradas en ese rango

### Quitar Filtros
- Selecciona "Todos los Trucks" o "Todos los Drivers"
- Borra las fechas

> 💡 **Tip**: Los totales se actualizan automáticamente según los filtros activos.

---

## 💼 Balance Semanal

### Sección de Balance

En la parte inferior encontrarás el cálculo de tus ganancias:

| Campo | Tipo | Descripción |
|-------|------|-------------|
| **Ingresos Totales** | Automático | Suma de todos los Precios de Carga |
| **Gastos Diesel** | Manual | Cuánto gastaste en diesel |
| **Seguro Semanal** | Manual | Costo del seguro |
| **11% del Gross** | Automático | Porcentaje para dispatch/factoring |
| **Admin Fee** | Manual | Fees administrativos |
| **Otros Gastos** | Manual | Peajes, comidas, etc. |
| **Costo/Milla** | Automático | Costo operativo por milla |
| **Ganancia Neta** | Automático | Lo que realmente ganas |

### Ejemplo de Balance

```
Ingresos Totales:        $5,000.00
- Gastos Diesel:         -$800.00
- Seguro Semanal:        -$200.00
- 11% del Gross:         -$550.00
- Admin Fee:             -$50.00
- Otros Gastos:          -$100.00
─────────────────────────────────
Ganancia Neta Final:     $3,300.00
Costo/Milla:             $0.567
```

---

## 💾 Guardar y Cargar Datos

### Guardado Automático
- El sistema guarda automáticamente cada **30 segundos**
- Los datos se guardan en tu navegador (localStorage)

### Guardar Manualmente
1. Haz clic en **💾 Guardar**
2. Verás mensaje: "Datos guardados exitosamente"

### Cargar Datos Guardados
1. Haz clic en **📂 Cargar**
2. Se cargarán los últimos datos guardados

### Limpiar Todo
1. Haz clic en **🗑️ Limpiar Todo**
2. Confirma que quieres borrar
3. ⚠️ **CUIDADO**: Esta acción no se puede deshacer

> ⚠️ **IMPORTANTE**: Los datos se guardan en TU navegador. Si usas otro navegador o computadora, no verás los mismos datos. Para respaldo, exporta a CSV regularmente.

---

## 📤 Exportar Reportes

### Exportar a CSV

1. Haz clic en **📊 Exportar CSV**
2. Se descargará un archivo `.csv`
3. Puedes abrirlo en Excel o Google Sheets

**Nombre del archivo**: `MarLogistics_LLC_2025-01-15.csv`

### Exportar a PDF

1. Haz clic en **📄 Exportar PDF**
2. Espera unos segundos mientras se genera
3. Se descargará automáticamente

**El PDF incluye**:
- Logo y datos de la compañía
- Tabla completa de operaciones
- Balance semanal detallado

> 💡 **Tip**: El PDF es perfecto para enviar a contadores o para tus registros.

---

## ❓ Preguntas Frecuentes

### ¿Necesito internet para usar el sistema?
No, solo necesitas internet la primera vez para cargar la página. Después funciona sin conexión.

### ¿Dónde se guardan mis datos?
En el almacenamiento local de tu navegador (localStorage). Es seguro pero específico de ese navegador.

### ¿Puedo usar el sistema en mi teléfono?
Sí, pero la experiencia es mejor en computadora o tablet debido al tamaño de la tabla.

### ¿Cómo hago respaldo de mis datos?
Exporta regularmente a CSV. Ese archivo puedes guardarlo en Google Drive, Dropbox, o USB.

### ¿Qué pasa si borro el caché del navegador?
Perderás los datos guardados. Por eso es importante exportar a CSV regularmente.

### ¿Puedo cambiar el porcentaje del 11%?
En esta versión está fijo. Si necesitas cambiarlo, contacta al desarrollador.

---

## 🔧 Solución de Problemas

### El sistema no carga
1. Verifica que el archivo se llame `index.html`
2. Intenta abrir con otro navegador
3. Asegúrate de no haber modificado el archivo

### Los cálculos no funcionan
1. Verifica que ingresaste números válidos
2. El campo Millas debe ser mayor a 0 para Rate/Mile
3. El campo Horas debe ser mayor a 0 para Rate/HR

### No puedo exportar PDF
1. Permite las descargas en tu navegador
2. Verifica que no tengas bloqueador de pop-ups
3. Intenta con Google Chrome

### Perdí mis datos
1. Si limpiaste el caché, los datos no son recuperables
2. Para el futuro: exporta a CSV regularmente
3. Guarda los CSV en la nube (Google Drive, Dropbox)

### La página se ve mal
1. Actualiza tu navegador a la última versión
2. Intenta hacer zoom (Ctrl + 0 para resetear)
3. Prueba en pantalla completa (F11)

---

## 📞 Contacto y Soporte

Si tienes problemas o sugerencias:

1. **Revisa este manual** - La mayoría de respuestas están aquí
2. **Pregunta a tu tío Luis** - Él puede ayudarte directamente
3. **Abre un Issue en GitHub** - Para problemas técnicos

---

## 📝 Notas Finales

### Mejores Prácticas

1. **Registra cada viaje el mismo día** - No dejes acumular
2. **Exporta a CSV cada semana** - Es tu respaldo
3. **Revisa tu Costo/Milla** - Si sube mucho, revisa gastos
4. **Compara Rate/Mile** - Rechaza cargas con rate muy bajo

### Métricas Importantes

| Métrica | Valor Bueno | Valor Preocupante |
|---------|-------------|-------------------|
| Rate/Mile | > $2.00 | < $1.50 |
| Costo/Milla | < $0.80 | > $1.00 |
| Margen | > 40% | < 20% |

---

<p align="center">
  <strong>¡Éxito en tu negocio de trucking! 🚛</strong><br><br>
  Manual creado por Luis Maroto<br>
  Versión 3.0 - Enero 2025
</p>
