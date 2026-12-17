# 🗺️ Mapa JSON

Aplicación web que muestra sobre un mapa de Google las capitales de Euskadi y su información turística, utilizando un fichero JSON local como fuente de datos.

[![GitHub](https://img.shields.io/badge/GitHub-jsersan%2FmapaJSON-181717?logo=github)](https://github.com/jsersan/mapaJSON)
[![Licencia](https://img.shields.io/badge/Licencia-GPL--3.0-blue.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![Google Maps](https://img.shields.io/badge/Google%20Maps-API-4285F4?logo=googlemaps&logoColor=white)](https://developers.google.com/maps)

## 📋 Descripción

**Mapa JSON** es una aplicación web estática que representa en un mapa interactivo las tres capitales de Euskadi: **Vitoria-Gasteiz**, **Donostia-San Sebastián** y **Bilbao**.

La aplicación carga un fichero JSON local con las coordenadas, el nombre, el territorio y una descripción turística de cada capital. Después coloca un marcador por ciudad y asocia una ventana de información con su descripción.

El proyecto está pensado como un ejercicio práctico de integración de Google Maps con datos JSON. No utiliza backend, base de datos, frameworks ni proceso de compilación: toda la lógica se ejecuta en el navegador con HTML, CSS y JavaScript.

## ✨ Características

- 🗺️ Mapa interactivo centrado en Euskadi.
- 🏙️ Marcadores para Vitoria-Gasteiz, Donostia-San Sebastián y Bilbao.
- 📍 Coordenadas geográficas cargadas desde un fichero JSON local.
- 🪟 Ventana emergente con el nombre y la descripción turística de cada capital.
- 🏛️ Icono específico para las capitales.
- 📦 Datos locales, sin dependencia de una API externa de datos.
- 🚀 Sin dependencias, sin instalación de paquetes y sin build.
- 🧩 Código sencillo y fácil de adaptar a otras ciudades o puntos de interés.

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la página y contenedor del mapa |
| CSS3 | Estilos del mapa y diseño a pantalla completa |
| JavaScript (ES6+) | Carga de datos, creación del mapa y gestión de marcadores |
| Google Maps JavaScript API | Renderizado del mapa, marcadores y ventanas de información |
| JSON | Almacenamiento local de las capitales y sus descripciones |
| XMLHttpRequest | Lectura del fichero `datoscapitales.json` |

## 📁 Estructura del proyecto

```text
mapaJSON/
├── css/
│   └── styles.css          # Estilos del mapa y de la página
├── script/
│   └── app.js              # Lógica del mapa, marcadores y ventanas
├── datoscapitales.json     # Datos de las capitales de Euskadi
├── index.html              # Página principal y carga de Google Maps
├── LICENSE                 # Licencia GPL-3.0
└── README.md               # Documentación del proyecto
```

## 🚀 Puesta en marcha

### Requisitos previos

- Un navegador web moderno (Chrome, Firefox, Edge o Safari).
- Una clave válida de Google Maps JavaScript API.
- Python 3, Node.js o cualquier servidor HTTP local para servir los archivos.

> No es necesario instalar dependencias ni ejecutar `npm install`.

### 1. Clonar el repositorio

```bash
git clone https://github.com/jsersan/mapaJSON.git
cd mapaJSON
```

### 2. Configurar la clave de Google Maps

Abre `index.html` y sustituye `APIKEY` por tu clave real:

```html
<script
  src="https://maps.googleapis.com/maps/api/js?key=TU_API_KEY&callback=initMap"
  async
  defer>
</script>
```

Es recomendable restringir la clave en Google Cloud Console por:

- Dominios o direcciones IP desde las que se va a utilizar.
- API de Maps JavaScript.
- Cuotas y alertas de facturación.

No publiques una clave sin restricciones en un repositorio público.

### 3. Arrancar un servidor local

La aplicación carga el JSON mediante `XMLHttpRequest`, por lo que conviene servir los archivos por HTTP en lugar de abrir `index.html` directamente con el protocolo `file://`.

Con Python:

```bash
python3 -m http.server 8000
```

Con Node.js:

```bash
npx serve .
```

Después abre:

```text
http://localhost:8000
```

## 🔧 Cómo funciona

1. `index.html` carga la hoja de estilos, el script `script/app.js` y la API de Google Maps.
2. Al cargarse la página, `app.js` solicita el fichero `datoscapitales.json` mediante `XMLHttpRequest`.
3. Cuando el JSON se recibe correctamente, se inicializa el mapa centrado en Euskadi.
4. Se recorren todos los elementos del array de datos.
5. De cada capital se obtienen la latitud, la longitud, el nombre, el territorio y la descripción.
6. Las coordenadas con coma decimal se convierten a punto decimal y después a valores numéricos.
7. Se crea un marcador con el icono de capital por cada ciudad.
8. Cada marcador se asocia a una ventana de información con el nombre y la descripción.
9. Al pulsar un marcador, se abre su ventana y se cierra la que estuviera abierta.

## 📊 Datos de las capitales

El fichero `datoscapitales.json` contiene un array con las tres capitales vascas:

| Capital | Territorio | Latitud | Longitud |
|---|---|---|---|
| Vitoria-Gasteiz | Álava | 42,84641 | -2,667893 |
| Donostia-San Sebastián | Gipuzkoa | 43,32074 | -1,98421 |
| Bilbao | Vizcaya | 43,25696 | -2,923441 |

Cada elemento utiliza la siguiente estructura:

```json
{
  "latwgs84": "42,84641",
  "lonwgs84": "-2,667893",
  "territory": "Alava",
  "documentName": "Vitoria-Gasteiz",
  "touristmDescription": "Descripción turística de la ciudad...",
  "paginaWeb": "https://www.vitoria-gasteiz.org/"
}
```

Los campos utilizados por la aplicación son:

| Campo | Descripción |
|---|---|
| `latwgs84` | Latitud en formato decimal con coma |
| `lonwgs84` | Longitud en formato decimal con coma |
| `territory` | Territorio histórico o provincia |
| `documentName` | Nombre de la capital |
| `touristmDescription` | Descripción turística |
| `paginaWeb` | Página web oficial de la ciudad |

> El campo `paginaWeb` está disponible en el JSON, pero la versión actual de la ventana de información no lo muestra.

## 🗺️ Configuración del mapa

El mapa se inicializa en `script/app.js` con las siguientes coordenadas y nivel de zoom:

```javascript
const LatLong = {
    lat: 43.2603479,
    lng: -2.933411
};

this.mapa = new google.maps.Map(document.getElementById("mapa"), {
    center: LatLong,
    zoom: 9
});
```

Puedes modificar `lat`, `lng` y `zoom` para centrar la vista en otra zona o ampliar el área visible.

## 🎨 Personalización

### Añadir una nueva ciudad

Añade un nuevo objeto al array de `datoscapitales.json`:

```json
{
  "latwgs84": "43,2631",
  "lonwgs84": "-2,9385",
  "territory": "Bizkaia",
  "documentName": "Ejemplo",
  "touristmDescription": "Descripción de la ciudad...",
  "paginaWeb": "https://example.com"
}
```

La aplicación creará automáticamente un marcador y su ventana de información.

### Cambiar el icono de los marcadores

En `script/app.js`:

```javascript
var iconBase = "https://maps.google.com/mapfiles/kml/shapes/";
var icons = {
    capital: {
        name: "capital",
        icon: iconBase + "capital_big_highlight.png"
    }
};
```

Puedes sustituir la URL por un icono propio, un marcador SVG o una imagen alojada en el proyecto.

### Mostrar la página web en la ventana

Actualmente `crearInfoWindow` solo recibe el nombre y la descripción. Para incluir el enlace web, pasa también `paginaWeb` desde `colocarPines` y añade un enlace al HTML de la ventana.

### Cambiar el fichero de datos

Modifica la variable `fichero` al principio de `script/app.js`:

```javascript
let fichero = 'datoscapitales.json';
```

El nuevo fichero debe ser un array de objetos con los campos que utiliza la aplicación.

## 🌐 Despliegue

Al tratarse de una web estática, puede publicarse en cualquier servicio de alojamiento de archivos estáticos:

- GitHub Pages.
- Netlify.
- Vercel.
- Cloudflare Pages.
- Un servidor web propio con Nginx o Apache.

Pasos generales para GitHub Pages:

1. Sube los cambios a la rama principal.
2. Entra en **Settings → Pages** del repositorio.
3. Selecciona la rama y la carpeta raíz.
4. Guarda la configuración y espera a que se publique el sitio.
5. Restringe la clave de Google Maps al dominio de GitHub Pages.

## ⚠️ Limitaciones y notas técnicas

- La aplicación depende completamente de Google Maps JavaScript API.
- La clave incluida en el código debe sustituirse antes de usar el proyecto.
- El fichero JSON es local y estático: los datos no se actualizan solos.
- La ventana de información no muestra actualmente la página web ni el territorio.
- Las descripciones contienen etiquetas HTML y deben revisarse si se cambia la fuente de datos.
- El proyecto no incluye pruebas automatizadas ni proceso de compilación.
- El mapa debe servirse por HTTP para evitar problemas al cargar el JSON con `XMLHttpRequest`.

## 🧭 Posibles mejoras

- [ ] Mostrar el territorio y la página web en la ventana de información.
- [ ] Añadir más capitales o puntos de interés.
- [ ] Incluir imágenes de cada ciudad.
- [ ] Añadir una lista lateral con las ciudades.
- [ ] Permitir buscar por nombre o territorio.
- [ ] Añadir geolocalización del usuario.
- [ ] Calcular la ruta hasta una capital.
- [ ] Sustituir `XMLHttpRequest` por `fetch`.
- [ ] Gestionar errores de red y respuestas vacías.
- [ ] Externalizar la clave de API y la configuración.
- [ ] Añadir pruebas y validación del JSON.
- [ ] Mejorar el diseño responsive.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para proponer una mejora:

1. Haz un fork del repositorio.
2. Crea una rama con un nombre descriptivo:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza los cambios y prueba la aplicación en local.
4. Haz commit de tus cambios:

```bash
git commit -m "Añade nueva funcionalidad"
```

5. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

6. Abre una pull request describiendo el cambio.

También puedes abrir una issue para reportar errores, sugerir mejoras o comentar cualquier aspecto del proyecto.

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0**. Consulta el fichero [LICENSE](LICENSE) para obtener el texto completo.

## 👤 Autor

**jsersan**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [jsersan/mapaJSON](https://github.com/jsersan/mapaJSON)

## ⚖️ Aviso legal

Este proyecto es una herramienta independiente y no está afiliado al Gobierno Vasco, a las capitales vascas ni a Google. La información turística pertenece a sus autores y debe verificarse siempre en las fuentes oficiales antes de tomar cualquier decisión basada en ella.

---

Hecho con ❤️ para explorar las capitales de Euskadi sobre un mapa.
