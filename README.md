# API REST: Inventario de videojuegos

API CRUD en Node.js sin dependencias externas, documentada con OpenAPI 3.0.

## Publicar en línea

Reemplaza `TU-USUARIO` en el enlace y haz clic en el botón (usa `render.yaml`):

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/TU-USUARIO/api-videojuegos)

## Ejecutar en local

Requiere Node.js 20 o superior.

    npm start      # http://localhost:3000/docs
    npm test

## Endpoints

| Verbo  | Ruta                   | Acción                          | Códigos            |
|--------|------------------------|---------------------------------|--------------------|
| GET    | /api/videojuegos       | Listar (filtro `?plataforma=`)  | 200, 400, 500      |
| POST   | /api/videojuegos       | Crear                           | 201, 400, 500      |
| GET    | /api/videojuegos/{id}  | Consultar uno                   | 200, 400, 404, 500 |
| PUT    | /api/videojuegos/{id}  | Reemplazar (todos los campos)   | 200, 400, 404, 500 |
| DELETE | /api/videojuegos/{id}  | Eliminar                        | 200, 400, 404, 500 |

Otras rutas: `/api/simular-error` (provoca un 500 de demostración), `/docs` (Swagger UI), `/openapi.json` (especificación) y `/health`.

## Ejemplo de cuerpo (POST y PUT)

```json
{ "titulo": "Hollow Knight", "plataforma": "PC", "genero": "Metroidvania", "precio": 299.5, "stock": 10 }
```

`plataforma`: PS5, Xbox, Switch o PC.

## Simular todos los casos

    npm run simular                                   # servidor local temporal
    npm run simular -- https://TU-SERVICIO.onrender.com   # contra producción

En GitHub se ejecuta solo en cada `push`: pestaña **Actions > Pruebas y simulación**.

## Subir a GitHub

Crear en https://github.com/new un repositorio vacío (sin README) y, dentro de esta carpeta:

    git init
    git add .
    git commit -m "API REST de inventario de videojuegos"
    git branch -M main
    git remote add origin https://github.com/TU-USUARIO/api-videojuegos.git
    git push -u origin main

## Publicar en Render

1. Subir el proyecto a GitHub (sección anterior).
2. En https://render.com iniciar sesión y elegir **New > Web Service**, conectando el repositorio.
3. Configurar: Runtime `Node`, Build Command `npm install`, Start Command `npm start`, plan gratuito.
4. Crear el servicio y esperar a que el despliegue termine.
5. Abrir `https://TU-SERVICIO.onrender.com/docs` y probar los endpoints con **Try it out**.
6. Entregar en la plataforma la URL de producción.

## Limitaciones

- Los datos viven en memoria: se pierden al reiniciar o redesplegar. Para persistencia se puede conectar una base de datos (por ejemplo, Supabase).
- En el plan gratuito, el servicio puede suspenderse por inactividad y la primera petición tarda más. Ábrelo antes de la revisión.
- La API no tiene autenticación: cualquiera con la URL puede modificar los datos.
