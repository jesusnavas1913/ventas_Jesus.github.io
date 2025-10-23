# Publicar este proyecto en GitHub y GitHub Pages (Windows)

Proyecto estático con `marketin.html` e imágenes. Sigue estos pasos para subirlo a GitHub y publicarlo con GitHub Pages.

## Requisitos
- Cuenta en GitHub: https://github.com/
- Git instalado en Windows: https://git-scm.com/download/win
- Opcional: Visual Studio Code u otro editor

## 1) Inicializar el repositorio local
Ejecuta estos comandos en PowerShell dentro de la carpeta del proyecto `marketin empresa/`.

```powershell
# Configuración global (solo la primera vez en tu PC)
git config --global user.name "Tu Nombre"
git config --global user.email "tu-email@ejemplo.com"

# Inicializar repo y primer commit
git init
git add .
git commit -m "Primer commit: sitio de marketing"
```

## 2) Crear el repositorio en GitHub
1. Ve a GitHub > New repository.
2. Nombre del repo (ejemplo): `mi_proyecto_icfes` o el que prefieras.
3. Deja vacío (sin README/.gitignore/license) para evitar conflictos.
4. Crea el repositorio.

## 3) Conectar y subir a GitHub
Copia la URL HTTPS de tu repositorio (formato `https://github.com/TU_USUARIO/TU_REPO.git`). Luego:

```powershell
# Reemplaza TU_USUARIO y TU_REPO por los tuyos
$REMOTE = "https://github.com/TU_USUARIO/TU_REPO.git"

git branch -M main
git remote add origin $REMOTE
git push -u origin main
```

Si Git te pide autenticación, usa un Personal Access Token (PAT) en lugar de contraseña:
- Crea uno en GitHub: Settings > Developer settings > Personal access tokens > Fine-grained tokens.
- Permisos: contenido del repo (read/write).

## 4) Actualizar cambios en el futuro
```powershell
git add .
git commit -m "mensaje de cambio"
git push
```

## 5) Activar GitHub Pages
1. En GitHub, ve a `Settings` del repo.
2. Sección `Pages`.
3. En `Source`, selecciona `Deploy from a branch`.
4. Branch: `main`. Folder: `/ (root)`.
5. Guarda. GitHub generará una URL pública del estilo:
   `https://TU_USUARIO.github.io/TU_REPO/`

### Importante sobre la página de inicio
- Opción A (recomendada): renombra `marketin.html` a `index.html` para que sea la portada automática.
- Opción B: conserva `marketin.html` y entra con la URL completa:
  `https://TU_USUARIO.github.io/TU_REPO/marketin.html`

## 6) Verificar
- Espera 1–3 minutos tras activar Pages.
- Refresca la URL pública.

## Solución de problemas
- Cambios no se ven: verifica que estás en la rama `main` y que `Pages` apunta a `main` y `/ (root)`.
- 404: usa la ruta completa a `marketin.html` si no renombraste a `index.html`.
- Archivos grandes: evita subir recursos innecesarios.

## Estructura sugerida del repo
```
/ (raíz)
  marketin.html   # o renombrado a index.html
  gorra.png
  modelo.png
  1.png           # (si la usas en la galería)
  README.md
```

## Próximos pasos (opcional)
- Añadir `.gitignore` si incorporas herramientas que generen archivos temporales.
- Configurar un dominio personalizado en GitHub Pages (Settings > Pages > Custom domain).
