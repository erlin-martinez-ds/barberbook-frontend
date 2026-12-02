# Despliegue y estrategia

## Diagrama de despliegue

```mermaid
graph LR
    navegador[Navegador]
    frontend[Frontend en Render]
    backend[Backend en Render]
    mongo[MongoDB Atlas]
    cloudinary[Cloudinary]

    navegador -->|HTTPS| frontend
    frontend -->|API REST/JSON con JWT| backend
    backend -->|Driver MongoDB| mongo
    backend -->|API de subida de imágenes| cloudinary
```

El navegador carga el frontend publicado en Render (`https://barberbook-frontend-wu4d.onrender.com`). El frontend consume el backend publicado en `https://barberbook-api-eha8.onrender.com` mediante su API REST, intercambiando JSON y usando JWT para las solicitudes autenticadas. El backend se conecta a MongoDB Atlas mediante el driver de MongoDB y utiliza la API de Cloudinary para subir imágenes.

## Flujo de ramas

El trabajo se realiza en ramas `feature/*`. Al terminar una funcionalidad, se abre un pull request (PR) hacia `develop`. Los cambios se integran en `develop` y se prueban allí. Una vez validados, `develop` se fusiona en `prod`; esa fusión dispara el despliegue de la aplicación en Render.

## Estrategia de despliegue

Se utiliza una estrategia Rolling: la nueva versión se levanta y comienza a recibir tráfico antes de apagar la versión anterior. Así, la transición entre versiones se realiza sin caída del servicio.

## Recuperación ante fallos

Si un despliegue falla o la nueva versión presenta errores, Render conserva la versión anterior en ejecución. Se puede recuperar el servicio haciendo rollback a un deploy previo desde el panel de Render o revirtiendo en `prod` el commit que introdujo el problema.

## Capturas

Guarda las capturas en `docs/capturas/` con los siguientes nombres:

| Archivo | Descripción |
| --- | --- |
| `render-frontend.png` | Servicio del frontend en Render y su estado de despliegue. |
| `render-backend.png` | Servicio del backend en Render y su estado de despliegue. |
| `atlas.png` | Cluster de MongoDB Atlas utilizado por el backend. |
| `cloudinary.png` | Cuenta o panel de Cloudinary utilizado para las imágenes. |
