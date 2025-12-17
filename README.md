# Mapa Bosque Abierto MTB V39

Mapa interactivo de senderos de Mountain Bike en el Bosque Abierto, Chile.

## 🆕 Novedades V39 - UX Móvil Optimizada

### Correcciones móviles
- **Panel oculto por defecto**: En móvil, el panel lateral está completamente oculto al cargar
- **Botón flotante único**: El botón "Ver Rutas MTB" es el único punto de acceso al menú
- **Sin superposición**: El panel y el botón flotante ya no se muestran simultáneamente
- **Transiciones suaves**: Animaciones fluidas al abrir/cerrar el panel

### Comportamiento mejorado
- Al tocar "Ver Rutas MTB" → Se abre el panel y se oculta el botón
- Al cerrar el panel (o seleccionar una ruta) → Reaparece el botón flotante
- En desktop → Funciona igual que antes (panel siempre visible)

## Funcionalidades (V38)

### 📍 Navegación GPS
- **Google Maps**: Navegación directa al punto de inicio
- **Waze**: Opción alternativa de navegación
- Disponible en popups y tarjetas

## Características principales

- **16 rutas MTB** documentadas
- **Lazy loading**: Rutas se cargan solo cuando es necesario
- **Descarga GPX**: Exporta rutas para tu GPS
- **Responsive**: Optimizado para móvil y desktop

## Estructura del proyecto

```
MAPA_ARAUCO_B39/
├── index.html
├── css/styles.css
├── js/app.js
├── data/trails.js
├── gpx/*.gpx
├── kmz/*.kmz
└── README.md
```

## Historial de versiones

### V39 (Actual)
- ✅ Panel oculto por defecto en móvil
- ✅ Fix superposición panel/botón flotante
- ✅ Transiciones suaves

### V38
- Navegación GPS (Google Maps + Waze)
- Botones en popups y tarjetas

### V37
- Lazy loading de rutas

## Créditos

Proyecto Guardianes del Bosque - ARAUCO Renovables
