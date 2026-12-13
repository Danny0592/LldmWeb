# LLDM Cantos | Backend & iOS

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=nodedotjs)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript)
![Swift](https://img.shields.io/badge/Swift-iOS-F05138?logo=swift)
![Xcode](https://img.shields.io/badge/Xcode-iOS-147EFB?logo=xcode)
![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?logo=render)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)

## Descripción

LLDM Cantos es una plataforma desarrollada para facilitar
la búsqueda, consulta y visualización de cantos y partituras
digitales.

Este repositorio contiene el servidor API encargado de
proporcionar el catálogo de canciones y las rutas de acceso
a los documentos PDF.

Adicionalmente, contiene el código fuente de un proyecto
nativo para iOS desarrollado en Xcode.

## Enlaces del proyecto

- [Aplicación web](https://lldmcantos-web.vercel.app)
- [Repositorio frontend](https://github.com/Danny0592/lldmcantos-web)
- [Repositorio backend](https://github.com/Danny0592/LldmWeb)
- [API de canciones](https://lldmweb.onrender.com/canciones)
- [Estado del servidor](https://lldmweb.onrender.com/health)

## Tabla de contenidos

- [Funcionalidades](#funcionalidades)
- [Tecnologías](#tecnologías)
- [Arquitectura del sistema](#arquitectura-del-sistema)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Variables de entorno](#variables-de-entorno)
- [Documentación de la API](#documentación-de-la-api)
- [Base de datos](#base-de-datos)
- [Sistema de caché](#sistema-de-caché)
- [Administración de canciones](#administración-de-canciones)
- [Proyecto iOS](#proyecto-ios)
- [Despliegue](#despliegue)
- [CI/CD](#cicd)
- [Seguridad](#seguridad)
- [Documentación adicional](#documentación-adicional)
- [Flujo de trabajo con Git](#flujo-de-trabajo-con-git)
- [Roadmap](#roadmap)
- [Autor](#autor)

## Funcionalidades

### Backend

- API REST para consultar canciones y partituras.
- Lectura del catálogo desde archivos JSON.
- Generación de URLs para documentos PDF.
- Servicio de archivos estáticos.
- Sistema de caché en memoria.
- Detección de modificaciones en el catálogo.
- Manejo de errores del servidor.
- Endpoint de verificación del estado del servicio.
- Compatibilidad con solicitudes mediante CORS.
- Scripts para administrar canciones.

## Tecnologías

| Tecnología | Propósito |
|---|---|
| Node.js 18+ | Entorno de ejecución |
| Express 5 | Framework del servidor API |
| JavaScript | Lenguaje del backend |
| CommonJS | Sistema de módulos |
| CORS | Comunicación entre diferentes orígenes |
| JSON | Almacenamiento del catálogo |
| PDF | Formato de documentos |
| Swift | Desarrollo nativo iOS |
| Xcode | Entorno de desarrollo iOS |
| Render | Despliegue del backend |
| Git | Control de versiones |
| GitHub | Repositorio de código fuente |

## Arquitectura del sistema

La plataforma web utiliza una arquitectura cliente-servidor
con servicios independientes para la interfaz, autenticación,
datos del usuario y catálogo de canciones.

```mermaid
flowchart TD
    U[Usuario] --> WEB[Frontend React]
    WEB --> AUTH[Firebase Authentication]
    WEB --> DB[Cloud Firestore]
    WEB --> API[API REST - Express]
    API --> JSON[Catálogo JSON]
    API --> PDF[Archivos PDF y URLs]
    WEB --> VIEW[Visor PDF]
    PDF --> VIEW
```

### Frontend

Repositorio: `lldmcantos-web`

Responsable de:

- Interfaz de usuario.
- Búsqueda de canciones.
- Visualización de partituras.
- Autenticación mediante Firebase.
- Gestión de datos del usuario.
- Consumo de la API REST.

Desplegado en Vercel.

### Backend

Repositorio: `LldmWeb`

Responsable de:

- Exponer el catálogo de canciones.
- Procesar la información del archivo JSON.
- Generar las URLs de documentos.
- Servir archivos estáticos.
- Administrar el caché.
- Gestionar errores y disponibilidad del servicio.

Desplegado en Render.

### Arquitectura actual del backend

Actualmente, el servidor utiliza una estructura centralizada
en `index.js`, donde se concentran las rutas, configuración,
lectura de datos, caché y manejo de errores.

No se encuentra implementada una arquitectura por capas
completamente separada.

La separación de responsabilidades se contempla como una
mejora futura.

## Estructura del proyecto

```text
lldmcantos-server/
│
├── database/
│   └── songs.json
│
├── public/
│   └── Archivos estáticos y PDFs
│
├── scripts/
│
├── LldmCantos/
│   └── Código fuente iOS
│
├── LldmCantos.xcodeproj/
│
├── LldmCantosTests/
│
├── LldmCantosUITests/
│
├── Server/
│
├── index.js
├── add-song.js
├── remove-song.js
│
├── package.json
├── package-lock.json
├── render.yaml
├── .gitignore
├── README.md
│
├── AGREGAR_CANCION.md
├── ELIMINAR_CANCION.md
├── COMANDOS_RAPIDOS.md
├── APP_STORE_DESCRIPTION.md
├── SOLUCION_ERROR_404.md
├── SUBIR_A_GITHUB.md
└── SUGERENCIAS_MEJORAS.md
```

### Responsabilidad de los archivos principales

| Archivo | Responsabilidad |
|---|---|
| `index.js` | Configuración y ejecución del servidor |
| `songs.json` | Catálogo de canciones |
| `add-song.js` | Script para agregar canciones |
| `remove-song.js` | Script para eliminar canciones |
| `package.json` | Dependencias y comandos |
| `package-lock.json` | Control de versiones de dependencias |
| `render.yaml` | Configuración de despliegue |
| `.gitignore` | Exclusión de archivos de Git |
| `README.md` | Documentación principal |

## Requisitos

Para ejecutar el servidor localmente:

- Node.js 18 o superior.
- npm.
- Git.
- Editor de código.

Para trabajar con el proyecto iOS:

- macOS.
- Xcode.
- Simulador o dispositivo iOS compatible.

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/Danny0592/LldmWeb.git
```

### 2. Acceder al proyecto

```bash
cd LldmWeb
```

El nombre de la carpeta local puede ser diferente al nombre
del repositorio remoto.

### 3. Instalar dependencias

```bash
npm install
```

### 4. Ejecutar el servidor

```bash
npm start
```

También se encuentra disponible:

```bash
npm run dev
```

Actualmente, ambos comandos ejecutan `node index.js`.

### 5. Consultar el servidor local

```text
http://localhost:3000
```

### 6. Verificar el estado del servidor

```text
http://localhost:3000/health
```

### 7. Consultar el catálogo

```text
http://localhost:3000/canciones
```

## Variables de entorno

| Variable | Descripción | Valor predeterminado |
|---|---|---|
| `PORT` | Puerto del servidor | 3000 |
| `BASE_URL` | URL base para documentos | http://localhost:3000 |
| `NODE_ENV` | Entorno de ejecución | Configurado en Render |

Ejemplo de ejecución local:

```bash
PORT=3000 BASE_URL=http://localhost:3000 npm start
```

En producción, las variables se configuran desde Render.

No se deben almacenar credenciales privadas ni secretos
dentro del repositorio.

## Documentación de la API

### URL base de producción

```text
https://lldmweb.onrender.com
```

### Endpoints disponibles

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/health` | Verificar estado del servidor |
| GET | `/canciones` | Obtener catálogo de canciones |

### GET /health

Permite comprobar que el servidor se encuentra disponible.

Ejemplo de respuesta:

```json
{
  "status": "ok",
  "timestamp": "2026-01-01T00:00:00.000Z",
  "baseUrl": "https://lldmweb.onrender.com"
}
```

### GET /canciones

Devuelve un arreglo con las canciones disponibles.

Ejemplo ilustrativo de respuesta:

```json
[
  {
    "id": "001",
    "titulo": "Nombre de la canción",
    "url": "https://lldmweb.onrender.com/cancion.pdf",
    "categoria": null
  }
]
```

### Modelo de datos

| Campo | Descripción |
|---|---|
| `id` | Identificador de la canción |
| `titulo` | Nombre de la canción |
| `url` | Dirección del documento PDF |
| `categoria` | Clasificación opcional |

### Códigos de respuesta HTTP

| Código | Descripción |
|---|---|
| 200 | Solicitud exitosa |
| 404 | No se encontraron canciones |
| 500 | Error interno del servidor |

### Pruebas mediante terminal

Verificar disponibilidad:

```bash
curl http://localhost:3000/health
```

Consultar canciones:

```bash
curl http://localhost:3000/canciones
```

## Base de datos

El catálogo principal se encuentra en:

```text
database/songs.json
```

El servidor lee este archivo para obtener la información
de las canciones.

Cuando una canción contiene una URL absoluta, el servidor
conserva dicha dirección.

Cuando contiene una ruta relativa, el servidor construye
la URL utilizando la variable `BASE_URL`.

Si no existe un catálogo válido con canciones, el servidor
intenta generar un listado a partir de los archivos PDF
disponibles en el directorio `public/`.

El catálogo JSON no debe confundirse con Cloud Firestore,
utilizado por el frontend para gestionar datos del usuario.

## Sistema de caché

El backend implementa un sistema de caché en memoria para
reducir las lecturas repetidas del catálogo.

### Características

- Duración de caché de 60 segundos.
- Almacenamiento temporal en memoria.
- Detección de cambios en el archivo JSON.
- Invalidación del caché cuando se modifica el catálogo.
- Reducción de operaciones de lectura.

### Flujo de consulta

```mermaid
flowchart TD
    A[Solicitud GET /canciones] --> B{Archivo modificado}
    B -->|Sí| C[Invalidar caché]
    B -->|No| D{Caché válido}
    D -->|Sí| E[Devolver canciones]
    D -->|No| F[Leer catálogo JSON]
    C --> F
    F --> G{Catálogo disponible}
    G -->|Sí| H[Actualizar caché]
    G -->|No| I[Buscar PDFs locales]
    I --> J{PDFs disponibles}
    J -->|Sí| H
    J -->|No| K[Respuesta 404]
    H --> E
```

## Administración de canciones

El proyecto dispone de scripts para facilitar la
administración del catálogo.

### Agregar canciones

Script:

```text
add-song.js
```

Consultar la guía:

[Agregar canciones](AGREGAR_CANCION.md)

### Eliminar canciones

Script:

```text
remove-song.js
```

Consultar la guía:

[Eliminar canciones](ELIMINAR_CANCION.md)

### Comandos disponibles

Consultar:

[Comandos rápidos](COMANDOS_RAPIDOS.md)

## Proyecto iOS

El repositorio también contiene un proyecto nativo de iOS.

```text
LldmCantos/
LldmCantos.xcodeproj/
LldmCantosTests/
LldmCantosUITests/
```

Para abrirlo en Xcode desde macOS:

```bash
open LldmCantos.xcodeproj
```

El proyecto incluye directorios destinados a pruebas
unitarias y pruebas de interfaz.

La arquitectura interna, dependencias, requisitos específicos
y estado de las pruebas de iOS deberán documentarse después
de realizar un análisis independiente del código fuente.

## Despliegue

El servidor se encuentra desplegado en Render.

### Configuración

| Propiedad | Valor |
|---|---|
| Servicio | Web Service |
| Runtime | Node.js |
| Build Command | npm install |
| Start Command | npm start |
| Health Check | /health |
| Rama de producción | main (verificar en Render) |

La configuración del servicio se encuentra en:

```text
render.yaml
```

### Flujo de despliegue

```mermaid
flowchart LR
    A[Desarrollo local] --> B[Rama de trabajo]
    B --> C[Commit]
    C --> D[GitHub]
    D --> E[Pull Request]
    E --> F[Merge a main]
    F --> G[Render]
    G --> H[Servidor API]
```

El despliegue automático depende de la configuración
del servicio en Render.

## CI/CD

### Integración continua con GitHub Actions

El workflow [`Backend CI`](.github/workflows/ci.yml) se ejecuta en los pull requests dirigidos a `main` y en cada push a `main`. El job `Validate backend` usa Ubuntu y Node.js 22 para realizar estas comprobaciones.

1. Instala las dependencias con `npm ci`.
2. Ejecuta `npm audit --audit-level=moderate`. Una vulnerabilidad de severidad moderada o superior hace fallar ese paso.
3. Comprueba la sintaxis de `index.js` con `node --check index.js`.
4. Inicia el servidor con `npm start` y comprueba por HTTP `/health`, `/canciones` y `/A_donde_ire.pdf` en el puerto `3000`. La solicitud a `/health` reintenta la conexión mientras arranca el servidor.

### Despliegue y revisión en producción

Render se encarga del despliegue automático del backend cuando se integran cambios en `main`, según la configuración del servicio. El frontend se sirve desde Vercel.

1. En GitHub Actions, comprueba que la ejecución de `Backend CI` para el commit integrado terminó correctamente.
2. En Render, comprueba que el despliegue figura como `Live`. Abre [`/health`](https://lldmweb.onrender.com/health), [`/canciones`](https://lldmweb.onrender.com/canciones) y [`A_donde_ire.pdf`](https://lldmweb.onrender.com/A_donde_ire.pdf).
3. En [la aplicación web de Vercel](https://lldmcantos-web.vercel.app), busca el canto «A donde iré» y comprueba que su partitura abre en el visor.

En la validación del [PR #4](https://github.com/Danny0592/LldmWeb/pull/4), integrado con el commit `15d1f2a`, la ejecución #3 de GitHub Actions terminó correctamente en 9 segundos. Se observó el despliegue `Live` en Render y se comprobó el acceso a `/health`, al catálogo y al PDF en Render, así como la apertura de la partitura desde Vercel.

## Seguridad

Actualmente, el servidor utiliza CORS con acceso desde
cualquier origen.

Los endpoints de consulta no requieren autenticación.

### Mejoras recomendadas

- Restringir los orígenes permitidos mediante CORS.
- Implementar validación de datos.
- Incorporar límites de solicitudes.
- Evitar exponer detalles internos de errores.
- Mantener las dependencias actualizadas.
- Proteger las variables de entorno.
- Implementar pruebas automatizadas de la API.
- Incorporar monitoreo del servidor.

Estas mejoras se consideran propuestas y no funcionalidades
implementadas actualmente.

## Documentación adicional

| Documento | Descripción |
|---|---|
| [AGREGAR_CANCION.md](AGREGAR_CANCION.md) | Agregar canciones |
| [ELIMINAR_CANCION.md](ELIMINAR_CANCION.md) | Eliminar canciones |
| [COMANDOS_RAPIDOS.md](COMANDOS_RAPIDOS.md) | Comandos de administración |
| [SOLUCION_ERROR_404.md](SOLUCION_ERROR_404.md) | Solución de errores |
| [SUBIR_A_GITHUB.md](SUBIR_A_GITHUB.md) | Guía de GitHub |
| [APP_STORE_DESCRIPTION.md](APP_STORE_DESCRIPTION.md) | Documentación de App Store |
| [SUGERENCIAS_MEJORAS.md](SUGERENCIAS_MEJORAS.md) | Propuestas de mejora |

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

### Proceso recomendado

1. Actualizar la rama main.
2. Crear una rama de trabajo.
3. Implementar los cambios.
4. Realizar pruebas.
5. Crear un commit.
6. Publicar la rama.
7. Crear un Pull Request.
8. Revisar los cambios.
9. Realizar el merge.
10. Verificar el despliegue.

## Roadmap

### Fase 1 - Documentación

- [x] Identificar las responsabilidades del backend.
- [x] Documentar la estructura actual.
- [x] Documentar los endpoints.
- [x] Documentar la instalación.
- [x] Documentar el sistema de caché.
- [x] Crear documentación principal.
- [ ] Revisar la documentación existente.

### Fase 2 - Organización y arquitectura

- [ ] Analizar las responsabilidades de index.js.
- [ ] Separar rutas y controladores.
- [ ] Implementar una capa de servicios.
- [ ] Implementar una capa de repositorios.
- [ ] Centralizar la configuración.
- [ ] Separar los middlewares.
- [ ] Estandarizar el manejo de errores.

### Fase 3 - Calidad y seguridad

- [ ] Implementar pruebas unitarias.
- [ ] Implementar pruebas de integración.
- [ ] Mejorar la configuración de CORS.
- [ ] Incorporar validación de datos.
- [x] Implementar validación automática básica del backend con GitHub Actions.
- [ ] Incorporar monitoreo.

### Fase 4 - Proyecto iOS

- [ ] Analizar la arquitectura actual de iOS.
- [ ] Revisar las dependencias.
- [ ] Revisar las pruebas existentes.
- [ ] Documentar la comunicación con el backend.
- [ ] Evaluar la separación en un repositorio independiente.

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

## Autor

**Daniel Ortiz Millán**

Desarrollador de software.

- [GitHub - Danny0592](https://github.com/Danny0592)

---

LLDM Cantos | Backend & iOS
