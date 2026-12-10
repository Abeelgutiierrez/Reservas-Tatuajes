# Reservas de tatuajes · ANAX Citas

Prototipo de reservas para un estudio de tatuaje. El cliente pide cita en un chat guiado y el estudio recibe la solicitud completa, con el tiempo y el precio ya calculados y un hueco reservado en la agenda.

Es una sola página (`index.html`) en HTML, CSS y JavaScript, sin dependencias ni proceso de compilación.

## Cómo verlo

Abre `index.html` en el navegador. También sirve cualquier servidor estático, por ejemplo:

```bash
npx serve .
```

## Desplegar en Easypanel

El repositorio incluye un `Dockerfile` que sirve la página con nginx en el puerto 80.

1. En Easypanel, crea un proyecto y dentro un servicio de tipo **App**.
2. En **Source**, elige **GitHub** con este repositorio y la rama `main` (o **Git** con la URL del repo).
3. En **Build**, elige **Dockerfile** (ruta `Dockerfile`).
4. Pulsa **Deploy**.
5. En **Domains**, añade tu dominio (o usa el que da Easypanel) apuntando al puerto **80**. Easypanel gestiona el HTTPS.

No necesita variables de entorno ni volúmenes: los datos viven en el navegador de cada usuario. El contenedor responde en `/healthz` para la comprobación de salud.

Para probarlo en local con Docker:

```bash
docker build -t reservas-tatuajes .
```

```bash
docker run --rm -p 8080:80 reservas-tatuajes
```

Y abre http://localhost:8080.

## Qué incluye

**Para el cliente: "Pedir cita"**
- Un chat paso a paso: nombre, idea, imágenes de referencia, estilo, zona del cuerpo, tamaño, relleno, tipo de trabajo, disponibilidad y contacto.
- La zona se elige tocando una figura humana o con botones, primero la parte del cuerpo y después el lado.
- El tatuaje se ve a escala real sobre la figura, y la ficha se va rellenando mientras contesta.
- Al terminar ve el tiempo aproximado, el precio orientativo y el hueco que se le ha guardado.

**Para el estudio: "Panel del estudio"**
- **Bandeja:** cada solicitud llega completa, con un resumen para copiar en el calendario y el tiempo y precio según cada tatuador.
- **Agenda:** vista de semana y de día por tatuador. Cada solicitud nueva entra sola como *por confirmar* en el primer hueco libre que encaja con el cliente, y se confirma con un clic.
- **Precios y tiempos:** se puede ajustar todo:
  - por tatuador: lo que tarda en cada relleno, su precio por hora y su ritmo con cada estilo;
  - para todo el estudio: el peso de cada estilo, de cada zona del cuerpo y del tipo de trabajo, además del precio mínimo, la duración máxima de una sesión y el margen de la estimación;
  - un simulador para probar cualquier combinación.

## Cómo se calcula el tiempo

```
minutos = 30 + tamaño² · 0,75 · relleno · estilo · zona · tipo · ritmo del tatuador
```

Después se da un rango (±15 % por defecto), redondeado a cuartos de hora. Si la pieza supera la duración máxima de una sesión, se divide en varias. El precio es el tiempo por la tarifa por hora del tatuador, con un mínimo.

## Datos

Todo se guarda en el `localStorage` del navegador y no hay servidor. El estudio (Tinta Norte Studio), los tatuadores y los clientes son ficticios. Para usarlo de verdad haría falta un backend que reciba las solicitudes de los clientes.

El botón **Restablecer datos de ejemplo** del panel vuelve a los datos iniciales.
