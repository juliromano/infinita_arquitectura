# 🏗️ Galería de Proyectos - Portfolio

Este paquete contiene una galería de proyectos completa con filtros, animaciones y lightbox, lista para usar en cualquier proyecto web.

## 📁 Archivos Incluidos

- `galeria-proyectos.html` - Estructura HTML completa
- `galeria-proyectos.css` - Estilos CSS personalizados
- `galeria-proyectos.js` - Funcionalidad JavaScript
- `README-galeria-proyectos.md` - Este archivo de documentación

## 🚀 Instalación Rápida

### 1. Copiar Archivos
Copia los archivos `galeria-proyectos.html`, `galeria-proyectos.css` y `galeria-proyectos.js` a tu proyecto.

### 2. Dependencias Requeridas
Asegúrate de tener estas librerías en tu proyecto:

```html
<!-- CSS Dependencies -->
<link rel="stylesheet" href="css/bootstrap.min.css">
<link rel="stylesheet" href="css/font-awesome.min.css">
<link rel="stylesheet" href="css/animate.css">
<link rel="stylesheet" href="css/magnific-popup.css">
<link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">

<!-- JavaScript Dependencies -->
<script src="js/jquery-2.1.4.min.js"></script>
<script src="js/bootstrap.min.js"></script>
<script src="js/isotope.pkgd.min.js"></script>
<script src="js/magnific-popup.min.js"></script>
<script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
```

### 3. Estructura de Carpetas
```
tu-proyecto/
├── css/
│   ├── bootstrap.min.css
│   ├── font-awesome.min.css
│   ├── animate.css
│   └── magnific-popup.css
├── js/
│   ├── jquery-2.1.4.min.js
│   ├── bootstrap.min.js
│   ├── isotope.pkgd.min.js
│   └── magnific-popup.min.js
├── img/
│   └── portfolio/
│       ├── social/
│       └── viviendas/
├── galeria-proyectos.html
├── galeria-proyectos.css
└── galeria-proyectos.js
```

## 🎨 Personalización

### Cambiar Imágenes
Edita las rutas de las imágenes en el HTML:

```html
<article class="grid-item set-bg social" data-setbg="ruta/a/tu/imagen.jpg">
    <a class="img-popup" href="ruta/a/tu/imagen.jpg"></a>
</article>
```

### Cambiar Categorías/Filtros
Modifica los botones de filtro:

```html
<button class="filter" data-filter=".tu-categoria">
    Tu Categoría
</button>
```

Y actualiza las clases en los artículos:

```html
<article class="grid-item set-bg tu-categoria" data-setbg="imagen.jpg">
```

### Personalizar Colores
Edita las variables CSS en `galeria-proyectos.css`:

```css
/* Colores principales */
.filter:hover::before,
.filter.active::before {
    background: linear-gradient(45deg, #TU_COLOR_1, #TU_COLOR_2);
}

.grid-item::before {
    background: rgba(TU_COLOR_R, TU_COLOR_G, TU_COLOR_B, 0.8);
}
```

## 🔧 Funcionalidades

### ✨ Características Principales
- **Filtros dinámicos** con Isotope.js
- **Lightbox con navegación** usando Magnific Popup
- **Animaciones suaves** con AOS
- **Responsive design** completo
- **Navegación por teclado** (Escape, flechas)
- **Accesibilidad** mejorada

### 🎯 Controles Disponibles
- **Filtros**: Clic en botones para filtrar proyectos
- **Lightbox**: Clic en imagen para ver en grande
- **Navegación**: Flechas para cambiar imagen en lightbox
- **Teclado**: Escape para cerrar, flechas para navegar

## 📱 Responsive Design

La galería se adapta automáticamente a diferentes tamaños de pantalla:

- **Desktop** (>1024px): 4 columnas
- **Tablet** (768px-1024px): 3 columnas  
- **Mobile** (480px-768px): 2 columnas
- **Small Mobile** (<480px): 1 columna

## 🎨 Tamaños Especiales

Puedes usar clases especiales para diferentes tamaños:

```html
<!-- Ancho doble -->
<article class="grid-item set-bg grid-wide">

<!-- Alto doble -->
<article class="grid-item set-bg grid-long">
```

## 🔧 API JavaScript

El script expone funciones para control programático:

```javascript
// Recargar portfolio
GaleriaProyectos.reload();

// Cambiar layout
GaleriaProyectos.changeLayout('masonry');

// Obtener información
const info = GaleriaProyectos.getInfo();
console.log(info.totalItems, info.visibleItems);

// Debug (solo en localhost)
GaleriaProyectos.debug();
```

## 🐛 Solución de Problemas

### Las imágenes no se cargan
- Verifica que las rutas de las imágenes sean correctas
- Asegúrate de que las carpetas `img/portfolio/` existan

### Los filtros no funcionan
- Verifica que Isotope.js esté cargado
- Comprueba que las clases de filtro coincidan

### El lightbox no se abre
- Verifica que Magnific Popup esté cargado
- Comprueba que los enlaces tengan la clase `img-popup`

### Las animaciones no funcionan
- Verifica que AOS esté cargado
- Comprueba la consola del navegador por errores

## 📋 Checklist de Implementación

- [ ] Archivos copiados al proyecto
- [ ] Dependencias CSS incluidas
- [ ] Dependencias JS incluidas
- [ ] Estructura de carpetas correcta
- [ ] Imágenes en las rutas correctas
- [ ] Clases de filtro personalizadas
- [ ] Colores personalizados aplicados
- [ ] Pruebas en diferentes dispositivos

## 🎯 Ejemplo de Uso Completo

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Portfolio</title>
    
    <!-- Dependencies -->
    <link rel="stylesheet" href="css/bootstrap.min.css">
    <link rel="stylesheet" href="css/font-awesome.min.css">
    <link rel="stylesheet" href="css/animate.css">
    <link rel="stylesheet" href="css/magnific-popup.css">
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <link rel="stylesheet" href="galeria-proyectos.css">
</head>
<body>
    <!-- Copia aquí el contenido de galeria-proyectos.html -->
    
    <!-- Scripts -->
    <script src="js/jquery-2.1.4.min.js"></script>
    <script src="js/bootstrap.min.js"></script>
    <script src="js/isotope.pkgd.min.js"></script>
    <script src="js/magnific-popup.min.js"></script>
    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script src="galeria-proyectos.js"></script>
</body>
</html>
```

## 📞 Soporte

Si tienes problemas o necesitas ayuda:

1. Revisa la consola del navegador por errores
2. Verifica que todas las dependencias estén cargadas
3. Comprueba que las rutas de archivos sean correctas
4. Usa `GaleriaProyectos.debug()` para información de debug

¡Tu galería de proyectos está lista para usar! 🚀✨
