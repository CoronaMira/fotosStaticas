# Lista de Nombres con Fotografías al Hover

## Descripción del Proyecto

Este proyecto implementa una página web estática con un **diseño de dos columnas** que muestra una lista de nombres en la columna izquierda. Cuando el usuario pasa el cursor sobre un nombre, aparece la fotografía correspondiente en la columna derecha (desktop) o en la parte superior (mobile) con una transición suave. La página es completamente responsiva y está construida únicamente con **HTML5 y CSS3**.

## Estructura del Proyecto

```
proyecto/
├── index.html                      # Archivo HTML principal
├── styles.css                      # Hoja de estilos completa
├── images/                         # Carpeta de imágenes
│   ├── corona_mira_nayeli.jpeg    # Fotografía de Corona Mira Nayeli
│   └── logan.jpeg                 # Fotografía de Logan
└── README.md                      # Esta documentación
```

## Estructura HTML Detallada

### Anatomía del HTML

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lista de Nombres con Fotografías</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <!-- Header Section -->
        <header>
            <h1>Lista de Nombres</h1>
        </header>
        
        <!-- Main Content con Layout de Dos Columnas -->
        <main>
            <div class="content-layout">
                <!-- Columna Izquierda: Lista de Nombres -->
                <div class="nombres-column">
                    <ul class="nombres-lista">
                        <li class="nombre-item" data-image="corona_mira_nayeli">
                            <span class="nombre">Corona Mira Nayeli</span>
                        </li>
                        <li class="nombre-item" data-image="logan">
                            <span class="nombre">Logan</span>
                        </li>
                    </ul>
                </div>
                
                <!-- Columna Derecha: Display de Imágenes -->
                <div class="imagen-column">
                    <div class="foto-display">
                        <img id="foto-corona_mira_nayeli" 
                             src="images/corona_mira_nayeli.jpeg" 
                             alt="Fotografía de Corona Mira Nayeli" 
                             class="foto">
                        <img id="foto-logan" 
                             src="images/logan.jpeg" 
                             alt="Fotografía de Logan" 
                             class="foto">
                    </div>
                </div>
            </div>
        </main>
    </div>
</body>
</html>
```

### Explicación de la Estructura HTML

#### 1. **Contenedor Principal** (`container`)
- Envuelve todo el contenido de la página
- Proporciona el fondo y styling general

#### 2. **Header** (`header`)
- Contiene el título principal de la página
- Usa gradiente de fondo para impacto visual

#### 3. **Layout de Contenido** (`content-layout`)
- **Elemento clave**: Usa CSS Grid para crear el layout de dos columnas
- Se convierte en layout vertical en dispositivos móviles

#### 4. **Columna de Nombres** (`nombres-column`)
- **Lista de nombres** (`nombres-lista`): Lista no ordenada con los nombres
- **Items de nombre** (`nombre-item`): Cada elemento con atributo `data-image`
- **Atributo data-image**: Conecta cada nombre con su imagen correspondiente

#### 5. **Columna de Imagen** (`imagen-column`)
- **Display de foto** (`foto-display`): Área fija donde aparecen las imágenes
- **Imágenes**: Todas las fotos están presentes en el DOM pero ocultas por defecto
- **IDs únicos**: Cada imagen tiene un ID que corresponde con el `data-image`

## Arquitectura CSS y Manejo del Hover

### 1. **Layout de Dos Columnas** (Líneas 54-62)

```css
/* Layout de dos columnas */
.content-layout {
    display: grid;
    grid-template-columns: 1fr 1fr;  /* Dos columnas iguales */
    gap: 40px;
    align-items: start;
    max-width: 1000px;
    margin: 0 auto;
}
```

### 2. **Configuración de Columnas**

#### Columna de Nombres (Líneas 64-79)
```css
.nombres-column {
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.nombres-lista {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 30px;
    padding: 0;
    margin: 0;
}
```

#### Columna de Imagen (Líneas 92-113)
```css
.imagen-column {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 400px;
    position: sticky;      /* Se mantiene visible al hacer scroll */
    top: 20px;
}

.foto-display {
    width: 100%;
    height: 400px;
    display: flex;
    justify-content: center;
    align-items: center;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 20px;
    border: 2px dashed rgba(255, 255, 255, 0.3);
    position: relative;
}
```

### 3. **🎯 MECANISMO DE HOVER (Sección Clave)**

#### Estado Por Defecto de las Imágenes (Líneas 133-147)
```css
.foto {
    width: 300px;
    height: 380px;
    object-fit: cover;
    border-radius: 15px;
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.3);
    opacity: 0;           /* Invisible por defecto */
    visibility: hidden;   /* No ocupa espacio */
    transition: all 0.4s ease;
    position: absolute;   /* Posicionamiento absoluto */
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%) scale(0.8);  /* Centrado y pequeño */
}
```

#### **Selectores de Hover Específicos** (Líneas 149-161)
```css
/* Cuando se hace hover sobre Corona Mira Nayeli */
.content-layout:has(.nombre-item[data-image="corona_mira_nayeli"]:hover) #foto-corona_mira_nayeli {
    opacity: 1;
    visibility: visible;
    transform: translate(-50%, -50%) scale(1);
}

/* Cuando se hace hover sobre Logan */
.content-layout:has(.nombre-item[data-image="logan"]:hover) #foto-logan {
    opacity: 1;
    visibility: visible;
    transform: translate(-50%, -50%) scale(1);
}
```

#### **Cómo Funciona el Hover:**

1. **Selector `:has()`**: CSS moderno que detecta si un elemento contiene otro elemento con cierta condición
2. **`data-image` attribute**: Conecta cada nombre con su imagen específica
3. **Estado de hover**: Cambia `opacity`, `visibility` y `transform` simultáneamente
4. **Transición suave**: `transition: all 0.4s ease` crea el efecto de aparición

#### Efecto Visual en los Nombres (Líneas 162-165)
```css
.nombre-item:hover {
    transform: translateX(10px);  /* Desplazamiento sutil a la derecha */
}
```

#### Texto Placeholder (Líneas 167-185)
```css
.foto-display::before {
    content: "Pasa el cursor sobre un nombre para ver la foto";
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    color: rgba(255, 255, 255, 0.7);
    font-size: 16px;
    text-align: center;
    pointer-events: none;
    transition: opacity 0.3s ease;
    z-index: 1;
}

/* Ocultar texto cuando hay hover */
.content-layout:has(.nombre-item:hover) .foto-display::before {
    opacity: 0;
}
```

### 4. **Sistema Responsive**

#### Desktop (Por defecto)
- Layout de dos columnas lado a lado
- Columna de imagen con `position: sticky`

#### Tablet (≤768px) - Líneas 189-240
```css
@media (max-width: 768px) {
    .content-layout {
        grid-template-columns: 1fr;  /* Una sola columna */
        gap: 30px;
    }
    
    .imagen-column {
        order: -1;           /* Imagen aparece primero */
        min-height: 300px;
        position: static;    /* No sticky en tablet */
    }
}
```

#### Mobile (≤480px) - Líneas 242-287
```css
@media (max-width: 480px) {
    .foto {
        width: 200px;
        height: 250px;      /* Imagen más pequeña */
    }
    
    .foto-display::before {
        font-size: 14px;    /* Texto más pequeño */
    }
}
```

## Tecnologías y Técnicas Utilizadas

### **CSS Moderno**
- **CSS Grid**: Para el layout de dos columnas
- **`:has()` pseudo-clase**: Para el sistema de hover avanzado
- **CSS Custom Properties**: Para valores reutilizables
- **Sticky Positioning**: Para mantener la imagen visible
- **Transform y Transition**: Para animaciones suaves

### **HTML5 Semántico**
- **Data Attributes**: Para conectar nombres con imágenes
- **Elementos semánticos**: `header`, `main`, `ul`, `li`
- **IDs significativos**: Para identificar imágenes específicas

## Cómo Agregar Nuevos Nombres

### 1. Agregar la imagen
```bash
# Colocar la nueva imagen en la carpeta images/
images/nuevo_nombre.jpeg
```

### 2. Actualizar el HTML
```html
<!-- En nombres-column -->
<li class="nombre-item" data-image="nuevo_nombre">
    <span class="nombre">Nuevo Nombre</span>
</li>

<!-- En imagen-column -->
<img id="foto-nuevo_nombre" 
     src="images/nuevo_nombre.jpeg" 
     alt="Fotografía de Nuevo Nombre" 
     class="foto">
```

### 3. Agregar el CSS hover
```css
.content-layout:has(.nombre-item[data-image="nuevo_nombre"]:hover) #foto-nuevo_nombre {
    opacity: 1;
    visibility: visible;
    transform: translate(-50%, -50%) scale(1);
}
```

## Compatibilidad de Navegadores

- **Chrome 105+** ✅ (soporte completo para `:has()`)
- **Firefox 103+** ✅ 
- **Safari 15.4+** ✅
- **Edge 105+** ✅

## Rendimiento y Optimización

- **Todas las imágenes se cargan una vez**: No hay carga dinámica
- **Transiciones optimizadas**: Usa `transform` en lugar de propiedades que causan reflow
- **CSS Grid eficiente**: Layout moderno y optimizado
- **Imágenes optimizadas**: Formato JPEG comprimido

---

**Desarrollado por**: Corona Mira Nayeli  
**Tecnologías**: HTML5, CSS3  
**Características**: Layout de dos columnas, Hover avanzado con `:has()`, Responsive Design  
**Estado**: Completado ✅