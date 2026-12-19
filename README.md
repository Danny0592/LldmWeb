# LLDM Cantos | Backend

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=nodedotjs)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript)
![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?logo=render)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Backend CI](https://github.com/Danny0592/lldmcantos-backend/actions/workflows/ci.yml/badge.svg?branch=main)

## Descripción

LLDM Cantos es una plataforma desarrollada para facilitar la búsqueda, consulta y visualización de cantos y partituras digitales.

Este repositorio contiene exclusivamente el backend compartido por las aplicaciones web e iOS.

El servidor proporciona una API REST para consultar el catálogo de canciones, generar URLs de acceso a las partituras y servir documentos PDF.

Las aplicaciones cliente se desarrollan y mantienen en repositorios independientes, permitiendo centralizar la información y separar las responsabilidades de cada proyecto.

## Enlaces del proyecto

- [Aplicación web](https://lldmcantos-web.vercel.app)
- [Repositorio frontend web](https://github.com/Danny0592/lldmcantos-web)
- [Repositorio aplicación iOS](https://github.com/Danny0592/lldmcantos-ios)
- [Repositorio backend](https://github.com/Danny0592/lldmcantos-backend)
- [API de canciones](https://lldmweb.onrender.com/canciones)
- [Estado del servidor](https://lldmweb.onrender.com/health)
- [GitHub Actions](https://github.com/Danny0592/lldmcantos-backend/actions)

## Arquitectura del sistema

```mermaid
flowchart LR
  W[Web · React · Vercel] -->|HTTPS| B[Node.js · Express 5 · Render]
  I[iOS · SwiftUI · MVVM · SQLite] -->|HTTPS| B
  B -->|Lectura| J[database/songs.json]
  B -->|Archivos estáticos| P[public]
  B <--> C[Caché en memoria]
```

Los clientes gestionan la búsqueda y visualización. El servidor expone el catálogo y los PDF mediante rutas públicas de lectura. La edición se realiza en el repositorio. El proceso usa JavaScript CommonJS, Express, cors y los módulos nativos fs y path.

## Estructura actual

```text
.
├── .github/workflows/ci.yml
├── .gitignore
├── index.js                     # Express, rutas, lectura y caché
├── package.json
├── package-lock.json
├── render.yaml
├── database/songs.json
├── public/                      # Partituras y .gitkeep
├── add-song.js
├── remove-song.js
├── scripts/
│   ├── add-categories-from-web.js
│   └── extract-categories.js
├── README.md
├── AGREGAR_CANCION.md
├── ELIMINAR_CANCION.md
├── COMANDOS_RAPIDOS.md
└── SOLUCION_ERROR_404.md
```

Los dos auxiliares de categorías se mantienen separados del arranque del servidor.

## Requisitos e instalación

Necesitas Git, npm y Node.js 18 o superior según el manifiesto. Usa Node.js 22 para reproducir CI y curl para las pruebas. Ejecuta el servidor desde la raíz porque Express resuelve `public` desde el directorio de trabajo.

```sh
git clone https://github.com/Danny0592/lldmcantos-backend.git
cd lldmcantos-backend
npm ci
npm start
```

`npm run dev` también ejecuta `node index.js`, sin recarga automática. En otra terminal sigue las [pruebas locales](COMANDOS_RAPIDOS.md).

## Variables de entorno

| Variable | Valor predeterminado o configuración |
|---|---|
| PORT | 3000 en local. Render proporciona el puerto. |
| BASE_URL | `http://localhost:<PORT>`. En Render configura `https://lldmweb.onrender.com` sin barra final. |
| NODE_ENV | Render declara `production`. El código de la aplicación no le asigna un valor. |

El proceso lee el entorno directamente. Para cambiar el puerto puedes ejecutar `PORT=3100 npm start`. El proyecto no carga archivos .env automáticamente.

## API REST y modelo de datos

Base de producción [https://lldmweb.onrender.com](https://lldmweb.onrender.com).

| Método y ruta | Respuesta |
|---|---|
| GET /health | 200 con `status` igual a `ok`, `timestamp` en ISO 8601 y `baseUrl`. No comprueba los archivos. |
| GET /canciones | 200 con un arreglo JSON, 404 si no hay canciones ni PDF de respaldo, 500 ante un error no recuperado. |
| GET /A_donde_ire.pdf | Ejemplo de archivo de public servido desde la raíz. 200 para una descarga completa, 404 si falta. |

El catálogo versionado contiene 618 entradas en esta revisión. La primera es

```json
{"id":"1","titulo":"A donde ire","url":"/A_donde_ire.pdf","categoria":"Petición"}
```

El ID y el título son cadenas. La API conserva las URL que empiezan por `http` y antepone BASE_URL a las rutas locales. La categoría es una cadena o `null` si falta o está vacía. Cada ruta local debe coincidir exactamente con el nombre del PDF. El servidor no verifica esa correspondencia al listar canciones.

## Sistema de caché

En cada petición de catálogo se consulta la fecha de modificación del JSON si existe. Si avanzó respecto a la última lectura registrada, se invalida la copia en memoria. En otro caso cada proceso puede reutilizarla hasta 60 segundos desde la carga.

Al recargar, si el JSON falta, falla su lectura o está vacío, el servidor busca PDF en public. Usa el nombre del archivo como ID, sustituye guiones y guiones bajos por espacios en el título sin extensión y devuelve categoría nula. También guarda esa lista en caché. Un 200 por sí solo no garantiza que se haya leído el JSON.

## Administración de canciones y documentación adicional

- [Agregar una canción y su PDF](AGREGAR_CANCION.md)
- [Eliminar una entrada y revisar referencias](ELIMINAR_CANCION.md)
- [Diagnosticar un PDF con error 404](SOLUCION_ERROR_404.md)
- [Comandos de desarrollo, pruebas y Pull Requests](COMANDOS_RAPIDOS.md)

## Despliegue en Render

[render.yaml](render.yaml) declara el servicio web Node `lldmcantos-server`, plan gratuito, compilación con `npm install`, inicio con `npm start` y control de salud en `/health`. Actualmente, el servicio activo en Render se llama `LldmWeb` y responde en [https://lldmweb.onrender.com](https://lldmweb.onrender.com); tanto `LldmWeb` (servicio en Render) como `lldmcantos-server` (nombre declarado en `render.yaml`) son distintos del repositorio de GitHub `Danny0592/lldmcantos-backend`. Configura BASE_URL manualmente (sync desactivado) y verifica que el servicio esté vinculado a la raíz de este repositorio y a main. El workflow solo valida el código. El despliegue depende de la configuración de Render.

## CI/CD

### Integración continua con GitHub Actions

El workflow [`Backend CI`](.github/workflows/ci.yml) se ejecuta en los pull requests dirigidos a `main` y en cada push a `main`. El job `Validate backend` usa Ubuntu y Node.js 22 para realizar estas comprobaciones.

1. Instala las dependencias con `npm ci`.
2. Ejecuta `npm audit --audit-level=moderate`. Una vulnerabilidad de severidad moderada o superior hace fallar ese paso.
3. Comprueba la sintaxis de `index.js` con `node --check index.js`.
4. Inicia el servidor con `npm start` y comprueba por HTTP `/health`, `/canciones` y `/A_donde_ire.pdf` en el puerto `3000`. La solicitud a `/health` reintenta la conexión mientras arranca el servidor.


### Protección de la rama principal

La rama `main` está protegida para mantener la estabilidad
del backend y reducir el riesgo de integrar cambios incorrectos.

Para integrar cambios se deben cumplir estos pasos.

- Trabajar en ramas independientes.
- Crear un Pull Request hacia `main`.
- Superar la validación obligatoria `Validate backend`.
- Revisar los cambios antes de realizar el merge.

La protección fue verificada mediante el Pull Request de
prueba [#6](https://github.com/Danny0592/lldmcantos-backend/pull/6),
confirmando que GitHub bloquea la integración cuando
la validación obligatoria falla.


### Despliegue y revisión en producción

Render se encarga del despliegue automático del backend cuando se integran cambios en `main`, según la configuración del servicio. El frontend se sirve desde Vercel.

1. En GitHub Actions, comprueba que la ejecución de `Backend CI` para el commit integrado terminó correctamente.
2. En Render, comprueba que el despliegue figura como `Live`. Abre [`/health`](https://lldmweb.onrender.com/health), [`/canciones`](https://lldmweb.onrender.com/canciones) y [`A_donde_ire.pdf`](https://lldmweb.onrender.com/A_donde_ire.pdf).
3. En [la aplicación web de Vercel](https://lldmcantos-web.vercel.app), busca el canto «A donde iré» y comprueba que su partitura abre en el visor.
4. En la aplicación iOS, comprueba la sincronización del catálogo, la búsqueda de canciones y la visualización de partituras PDF, verificando que se conservan los favoritos y el historial.


En la validación del [PR #4](https://github.com/Danny0592/lldmcantos-backend/pull/4), integrado con el commit `15d1f2a`, la ejecución #3 de GitHub Actions terminó correctamente en 9 segundos. Se observó el despliegue `Live` en Render y se comprobó el acceso a `/health`, al catálogo y al PDF en Render, así como la apertura de la partitura desde Vercel.

## Seguridad

El servidor escucha en todas las interfaces. CORS permite cualquier origen y anuncia GET, POST y OPTIONS. No hay rutas de escritura ni autenticación. Todo archivo accesible mediante el middleware estático es público. Mantén secretos y documentos privados fuera de public y de Git. Revisa los errores 500 porque pueden incluir mensajes internos.

## Flujo de trabajo con Git

Se recomienda utilizar ramas independientes para mantener
la estabilidad de la rama principal.

### Convención de ramas

| Prefijo | Propósito |
|---|---|
| `main` | Código estable |
| `feature/` | Nuevas funcionalidades |
| `fix/` | Corrección de errores |
| `refactor/` | Refactorización |
| `docs/` | Documentación |
| `test/` | Pruebas |

### Convención de commits

```text
feat: add new API endpoint
fix: resolve PDF URL issue
refactor: separate server responsibilities
docs: update backend README
test: add API unit tests
chore: update dependencies
```

## Roadmap

Ya se implementaron la separación de clientes, el catálogo compartido y la validación básica en CI. Quedan pendientes las siguientes mejoras.

- Validar el esquema, la unicidad de IDs y la correspondencia de cada PDF en CI.
- Añadir pruebas de caché, rutas de respaldo y errores.
- Limitar solicitudes y evitar exponer detalles internos en las respuestas de error.

### Propuesta de arquitectura futura del backend

```text
src/
│
├── config/
├── routes/
├── controllers/
├── services/
├── repositories/
├── models/
├── middlewares/
├── utils/
│
├── app.js
└── server.js

database/
public/
scripts/
tests/
```

Esta estructura es una propuesta de refactorización futura.
No representa la estructura implementada actualmente.

Las rutas delegarían el manejo HTTP en controladores. Los servicios gestionarían caché y reglas del catálogo. Los repositorios aislarían el acceso al JSON y a los PDF. Separar la creación de Express del inicio del puerto facilitaría las pruebas.

## Autor

**Daniel Ortiz Millán**

Desarrollador de software.

- [GitHub - Danny0592](https://github.com/Danny0592)

---

LLDM Cantos | Backend
