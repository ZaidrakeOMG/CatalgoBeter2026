# Catálogo Septiembre 2026 · Astro

Sitio de catálogo estilo marketplace, creado con Astro a partir del catálogo proporcionado.

## Incluye

- 387 fichas de producto con foto recortada desde la página original del catálogo.
- Nombre, código, precio y, cuando se detectó con claridad, precio promocional sujeto a condición.
- Buscador, categorías, orden por precio/nombre y carga progresiva de productos.
- Diseño responsive para celular y escritorio, inspirado en la experiencia de un marketplace.
- Sin carrito: todos los botones **“Pedir este producto”** abren WhatsApp al número `871 505 0630`.
- El mensaje de WhatsApp incluye nombre, código, precio, página del catálogo y un enlace directo al producto.
- Los enlaces compartidos usan `?producto=CODIGO`; al desplegar el sitio en un dominio real, el enlace del pedido usa automáticamente ese dominio.
- Modal de detalle y visor de la página original del catálogo.

## Ejecutar

```bash
npm install
npm run dev
```

## Compilar

```bash
npm run build
npm run preview
```

## Cambiar el número de WhatsApp

En `src/pages/index.astro`, cambia:

```js
const phoneDisplay = '871 505 0630';
const phoneWa = '528715050630';
```

`phoneWa` debe llevar código de país, sin `+`, espacios ni guiones.
