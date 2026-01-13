# 🚛 MarLogistics - Sistema de Control de Logística de Transporte

<p align="center">
  <img src="https://img.shields.io/badge/version-3.0-blue.svg" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/status-active-success.svg" alt="Status">
  <img src="https://img.shields.io/badge/language-Spanish-orange.svg" alt="Language">
</p>

Sistema profesional de control y gestión de logística para empresas de transporte de carga (trucking). Aplicación web standalone que funciona completamente en el navegador sin necesidad de servidor.

## 📋 Características Principales

- ✅ **📸 Importación Amazon Relay**: OCR para extraer datos automáticamente de capturas de pantalla
- ✅ **Registro de Operaciones**: Fecha, Load ID, truck, driver, ruta, millas, horas
- ✅ **Cálculo Automático de Rates**: Rate/Mile y Rate/HR calculados automáticamente
- ✅ **Precio de Carga**: Registro del valor de cada carga transportada
- ✅ **Balance Semanal**: Cálculo de ganancias netas con deducciones
- ✅ **Costo por Milla**: Métrica clave para análisis de rentabilidad
- ✅ **Filtros Avanzados**: Por truck, driver y rango de fechas
- ✅ **Exportación**: CSV y PDF para reportes profesionales
- ✅ **Persistencia Local**: Guardado automático cada 30 segundos
- ✅ **Responsive**: Funciona en desktop, tablet y móvil
- ✅ **100% Offline**: Funciona sin internet después de cargar

## 🚀 Inicio Rápido

### Opción 1: Uso Directo
1. Descarga el archivo `index.html`
2. Ábrelo en cualquier navegador moderno (Chrome, Firefox, Edge, Safari)
3. ¡Listo para usar!

### Opción 2: Clonar Repositorio
```bash
git clone https://github.com/tu-usuario/marlogistics-control.git
cd marlogistics-control
# Abre index.html en tu navegador
```

### Opción 3: GitHub Pages
Visita: `https://tu-usuario.github.io/marlogistics-control`

## 📖 Manual de Usuario

Consulta el [Manual Completo de Usuario](docs/MANUAL_USUARIO.md) para instrucciones detalladas.

## 🖥️ Capturas de Pantalla

### Panel Principal
- Header con información de la compañía (DOT#, MC#)
- Controles de acción (Agregar, Exportar, Guardar)
- Filtros por Truck, Driver y Fechas
- Tarjetas de estadísticas en tiempo real

### Tabla de Registros
| Campo | Descripción |
|-------|-------------|
| Fecha | Fecha de la operación |
| Truck | Identificador del camión |
| Driver | Nombre del conductor |
| Descripción/Ruta | Detalle del viaje |
| Millas | Distancia recorrida |
| Precio Carga | Valor total de la carga ($) |
| Rate/Mile | **Automático**: Precio ÷ Millas |
| Horas | Horas trabajadas |
| Total H | Horas totales del día |
| Rate/HR | **Automático**: Precio ÷ Horas |
| Total Diario | Ingreso del día |
| Pagado | Checkbox de estado de pago |
| Notas | Observaciones adicionales |

### Balance Semanal
- Ingresos Totales (suma de precios de carga)
- Gastos: Diesel, Seguro, 11% Gross, Admin Fee, Otros
- **Costo/Milla**: Total gastos ÷ Total millas
- **Ganancia Neta Final**

## 🔧 Tecnologías Utilizadas

- **HTML5**: Estructura semántica
- **CSS3**: Estilos modernos con gradientes y glassmorphism
- **JavaScript ES6+**: Lógica de aplicación
- **LocalStorage API**: Persistencia de datos
- **html2pdf.js**: Generación de PDFs

## 📁 Estructura del Proyecto

```
marlogistics-control/
├── index.html          # Aplicación principal
├── README.md           # Este archivo
├── LICENSE             # Licencia MIT
├── .gitignore          # Archivos ignorados por Git
├── CHANGELOG.md        # Historial de cambios
└── docs/
    └── MANUAL_USUARIO.md   # Manual detallado
```

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Haz fork del repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -m 'Añade nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

## 👨‍💻 Autor

**Luis Maroto**

- Desarrollado para MarLogistics LLC
- Versión 3.0 - Enero 2026

## 📞 Soporte

Si encuentras algún problema o tienes sugerencias:
1. Abre un [Issue](https://github.com/tu-usuario/marlogistics-control/issues) en GitHub
2. Describe el problema detalladamente
3. Incluye capturas de pantalla si es posible

---

<p align="center">
  <strong>Sistema Profesional de Control de Logística de Transporte</strong><br>
  Desarrollado con ❤️ por Luis Maroto
</p>
