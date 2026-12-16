---
name: Lailu3D
description: El banco del taller. Hueso cálido, cobre y piezas reales.
colors:
  primary: "#894d0d"
  primary-container: "#a76526"
  copper: "#c8873f"
  copper-hover: "#b87333"
  tertiary: "#8d4b00"
  surface: "#fbf9f5"
  surface-lowest: "#ffffff"
  surface-low: "#f5f2eb"
  surface-container: "#efebe2"
  on-surface: "#18191c"
  on-surface-variant: "#524439"
  outline-variant: "#e5e0d8"
  outline: "#857467"
  ink: "#0e0f11"
  ink-raised: "#16171a"
  ink-line: "#2c2f36"
  ink-text: "#a09b92"
  ink-strong: "#f2f0ec"
  error: "#ba1a1a"
  error-container: "#ffdad6"
  on-error-container: "#93000a"
  sand-1: "#f7f2e8"
  sand-2: "#efe6d6"
  sand-3: "#e9dec9"
typography:
  display-lg:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "56px"
    fontWeight: 600
    lineHeight: "64px"
    letterSpacing: "-0.03em"
  display-lg-mobile:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "38px"
    fontWeight: 600
    lineHeight: "46px"
    letterSpacing: "-0.02em"
  headline-lg:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "36px"
    fontWeight: 600
    lineHeight: "44px"
    letterSpacing: "-0.02em"
  headline-lg-mobile:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "28px"
    fontWeight: 600
    lineHeight: "36px"
    letterSpacing: "-0.015em"
  headline-md:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "24px"
    fontWeight: 500
    lineHeight: "32px"
    letterSpacing: "-0.01em"
  headline-sm:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 500
    lineHeight: "28px"
    letterSpacing: "0em"
  body-lg:
    fontFamily: "Hanken Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: "28px"
    letterSpacing: "0em"
  body-md:
    fontFamily: "Hanken Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: "24px"
    letterSpacing: "0em"
  body-sm:
    fontFamily: "Hanken Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: "20px"
    letterSpacing: "0em"
  label-md:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: "16px"
    letterSpacing: "0.06em"
  label-sm:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    lineHeight: "14px"
    letterSpacing: "0.08em"
  title-card:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 500
    lineHeight: "24px"
  numeral:
    fontFamily: "Space Grotesk Variable, ui-sans-serif, system-ui, sans-serif"
    fontSize: "64px"
    fontWeight: 600
    lineHeight: "64px"
rounded:
  sm: "2px"
  DEFAULT: "4px"
  lg: "8px"
  xl: "12px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "40px"
  margin-mobile: "20px"
  margin: "48px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.surface-lowest}"
    rounded: "{rounded.DEFAULT}"
    height: "44px"
    padding: "0 20px"
  button-primary-hover:
    backgroundColor: "{colors.primary-container}"
  button-secondary:
    backgroundColor: "{colors.surface-lowest}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.DEFAULT}"
    height: "44px"
    padding: "0 20px"
  button-ghost:
    textColor: "{colors.on-surface-variant}"
    rounded: "{rounded.DEFAULT}"
    height: "44px"
    padding: "0 20px"
  chip:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.sm}"
    padding: "2px 8px"
  card:
    backgroundColor: "{colors.surface-lowest}"
    rounded: "{rounded.lg}"
    padding: "24px"
  input:
    backgroundColor: "{colors.surface-lowest}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.DEFAULT}"
    height: "44px"
    padding: "0 12px"
---

# Design System: Lailu3D

## Overview

**Creative North Star: "El banco del taller"**

Lailu3D se ve como el banco de un taller donde se acaba de dejar una pieza: papel de boceto, cobre y la foto real encima. La precisión aparece en los detalles (reglas de milímetros, cuadrícula de cama, cifras tabulares) y la calidez en las superficies.

**Key Characteristics:**
- Fotografía real de piezas como protagonista.
- Superficies cálidas, solo modo claro, con un pie oscuro fijo.
- Cobre en dos funciones: leer y decorar.
- La regla de medición como firma.
- Movimiento solo con CSS.

## Colors

Una paleta de materiales: papel, piedra, cobre y la noche del taller.

### Primary

- **Cobre de boquilla** (#894d0d): Acción y texto cobre sobre claro: botones, enlaces, precios, etiquetas (6,38:1).
- **Cobre de boquilla templado** (#a76526): Hover del botón principal.

### Secondary

- **Filamento cobre** (#c8873f): Puntos, filetes, iconos y resplandores; texto solo sobre Noche de taller (6,39:1).
- **Filamento cobre denso** (#b87333): Adorno y hover; no se usa para texto sobre claro.

### Tertiary

- **Ámbar de extrusión** (#8d4b00): Punto de estado "Bajo pedido".

### Neutral

- **Papel de boceto** (#fbf9f5): Fondo de todas las páginas.
- **Papel nuevo** (#ffffff): Tarjetas, inputs y botón secundario.
- **Papel usado** (#f5f2eb): Secciones alternas y bandejas de imagen.
- **Cartón de mesa** (#efebe2): Chips y hover del botón fantasma.
- **Grafito** (#18191c): Texto principal.
- **Grafito tostado** (#524439): Texto secundario.
- **Piedra de banco** (#e5e0d8): Bordes y divisores.
- **Piedra oscura** (#857467): Iconos inactivos y punto "Agotado".
- **Noche de taller** (#0e0f11): Pie de página y velos sobre fotos.
- **Noche alzada** (#16171a): Botones de redes en el pie.
- **Junta nocturna** (#2c2f36): Bordes en el pie.
- **Ceniza** (#a09b92): Texto secundario en el pie (6,94:1).
- **Hueso nocturno** (#f2f0ec): Títulos en el pie.

- **Rojo de aviso** (#ba1a1a): Borde del campo con error.
- **Rojo suave** (#ffdad6): Fondo del mensaje de error.
- **Rojo tinta** (#93000a): Texto del mensaje de error.
- **Arena clara** (#f7f2e8): Degradado del cierre.
- **Arena media** (#efe6d6): Degradado del cierre.
- **Arena honda** (#e9dec9): Degradado del cierre.

### Named Rules

**The La regla de los dos cobres.** Lo que se lee sobre claro va en Cobre de boquilla; Filamento cobre solo decora, salvo sobre Noche de taller. La segunda línea del titular de portada va en Cobre de boquilla, sin degradado.

## Typography

**Display:** Space Grotesk (títulos, cifras, botones y etiquetas). **Body:** Hanken Grotesk. Ambas servidas desde `/fonts`.

### Hierarchy

- **display-lg** (600, 56px / 64px, -0.03em): Titular de portada y cierre en escritorio.
- **display-lg-mobile** (600, 38px / 46px, -0.02em): Titular de portada en móvil.
- **headline-lg** (600, 36px / 44px, -0.02em): Títulos de sección en escritorio.
- **headline-lg-mobile** (600, 28px / 36px, -0.015em): Títulos de sección en móvil.
- **headline-md** (500, 24px / 32px, -0.01em): Cifras y tarjetas anchas.
- **headline-sm** (500, 20px / 28px, 0em): Nombre de tarjeta y precio.
- **body-lg** (400, 18px / 28px, 0em): Entradillas.
- **body-md** (400, 15px / 24px, 0em): Texto corrido y campos.
- **body-sm** (400, 13px / 20px, 0em): Notas y resúmenes.
- **label-md** (600, 12px / 16px, 0.06em): Etiquetas en mayúsculas.
- **label-sm** (600, 11px / 14px, 0.08em): Chips, insignias y micro-datos en mayúsculas.

Los botones usan 15px (17px en grande) con peso 500. Fuera de la rampa: 17px en el título de tarjeta de galería y 64px en los numerales de los pasos.

### Named Rules

**The La regla de la placa grabada.** Las mayúsculas se reservan a etiquetas técnicas; los titulares van en frase normal y sin cursiva.

## Layout

Contenedor centrado (`max-w-6xl`; `max-w-7xl` en cabecera y pie) con márgenes de 20px en móvil y 48px desde 768px.
Secciones con 48px verticales en móvil y 80px en escritorio. Escala de 8pt. Rejillas de 1 a 4 columnas según el
contenido; la portada usa 7 + 5 sobre 12 desde 1024px. Galería
con la pieza más reciente a doble tamaño. Puntos de corte de Tailwind: 640, 768 y 1024px.

## Elevation & Depth

Botones y tarjetas se sienten piezas apoyadas sobre el banco: sombra en reposo, se levantan al pasar el cursor y se hunden al presionar.

**Shadow Vocabulary**

- **elev-1:** sin sombra; fondo Papel usado y borde.
- **relieve** (`shadow-relieve`, incluido en `elev-2`): `0 1px 2px rgb(24 25 28 / 0.1), 0 8px 18px -6px rgb(82 68 57 / 0.24)`. Reposo de botones con relleno y tarjetas.
- **relieve alto:** `0 2px 4px rgb(24 25 28 / 0.1), 0 20px 40px -12px rgb(137 77 13 / 0.32)`. Hover.
- **hundido:** `0 1px 2px rgb(24 25 28 / 0.16)`. Botón presionado.
- **elev-3:** `0 16px 40px -8px rgb(137 77 13 / 0.12), 0 4px 12px rgb(26 27 30 / 0.06)`. Foto de portada, menú móvil, botón flotante.

### Named Rules

**The La regla de la pieza elevada.** Tarjetas y botones con relleno se sienten como objetos apoyados sobre el banco. Fantasma, contorno y pie oscuro quedan planos.

## Shapes

Chaflán mecánico: 2px en chips, 4px en botones e inputs, 8px en tarjetas, 12px en fotos y bloques grandes.
El círculo se reserva a puntos de estado y nodos de la línea de tiempo.

## Components

### Buttons

Firmes y rectos. 44px (48px en grande), radio 4px. Principal en Cobre de boquilla con hover templado; secundario
blanco con borde que pasa a cobre; fantasma sin fondo. Variantes `inverso`, `inverso-outline` y `tinta` (pie).
Foco: anillo de 1px con separación. Deshabilitado al 40%.

### Chips

Lectura técnica: mayúsculas, fondo Cartón de mesa, borde fino, muestra opcional del color del filamento. No son interactivos.

### Cards

Blancas, borde de piedra, radio 8px, 24px de relleno. La de producto pone la pieza en una bandeja con regla al pie,
sube 2px y tiñe el borde al pasar el cursor.

### Inputs

44px, blancos, borde Piedra oscura, etiqueta en mayúsculas. Foco con borde y anillo de 1px en cobre.

### Navigation

Cabecera fija translúcida de 64px. Enlaces con subrayado cobre que crece; la página actual queda marcada.
En móvil, menú desplegable con `details`, que se cierra al tocar un enlace. Botón de WhatsApp flotante en todas las páginas.

### Signature: regla de medición y galería

`regla` marca cada 8px y 40px; se usa en portada, tarjetas, cierre y pie. La galería lleva foto a sangre,
velo oscuro y texto siempre visible. Cada foto enlaza al cotizador con la pieza ya escrita. Servicios en mosaico 2+1, 1+2 y uno a todo el ancho.

## Do's and Don'ts

### Do:

- **Do** usar clases de token (`bg-primary`, `border-outline-variant`), nunca hex en un componente.
- **Do** mantener el texto en contraste 4,5:1 o más.
- **Do** usar radios de 4px en botones e inputs, 8px en tarjetas y 12px en contenedores grandes.
- **Do** poner cifras tabulares en precios y medidas.
- **Do** terminar cada página sobre Papel de boceto, para que el pie funda sin costura.
- **Do** apagar las animaciones con `prefers-reduced-motion`.

### Don't:

- **Don't** añadir modo oscuro ni clases `dark:`.
- **Don't** usar botones o inputs en forma de píldora.
- **Don't** poner texto blanco sobre Filamento cobre (3:1).
- **Don't** usar grises lila, azules digitales ni negro puro como lienzo.
- **Don't** publicar cifras, clientes, testimonios o materiales que no sean reales.
