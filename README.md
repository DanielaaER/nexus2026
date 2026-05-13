# ACM Nexus 2026 · Landing Page

Sitio web oficial del evento Nexus 2026 — ACM IT Orizaba.

## Despliegue en GitHub Pages

### Primera vez

1. Crea un repositorio en GitHub (puede ser público o privado con plan Pro)
2. Sube todos estos archivos a la rama `main`
3. Ve a **Settings → Pages**
4. En **Source** selecciona **GitHub Actions**
5. El workflow se ejecuta automáticamente y en ~1 minuto el sitio estará en línea

### URL del sitio

```
https://<tu-usuario>.github.io/<nombre-del-repo>/
```

### Actualizar el sitio

Cualquier `push` a `main` redespliega el sitio automáticamente.

## Archivos

```
.
├── index.html                  ← Página principal
├── .nojekyll                   ← Desactiva Jekyll (necesario)
└── .github/
    └── workflows/
        └── deploy.yml          ← Workflow de despliegue automático
```
