# Guía rápida para subir ejercicios a GitHub desde CMD

## 1. Guardar cambios antes de empezar
- En VS Code, presiona **Ctrl + S** en todos los archivos `.py` (verifica que desaparezca el puntito blanco al lado del nombre).
- Revisa que los archivos no pesen 0 KB ni tengan `ñ` o tildes en el nombre.

## 2. Abrir CMD en la carpeta del examen
- Abre la carpeta donde están tus `.py` en el Explorador de Windows.
- Haz clic en la barra de dirección arriba, escribe `cmd` y presiona **Enter**.
- Verifica que ves tus archivos con:
```cmd
dir

git config --global user.name "juhormazabalm-hash"
git config --global user.email "tu-correo-de-github@ejemplo.com"

(Si es solo un ejercicio, cambia ejercicio1.py ejercicio2.py por el nombre exacto de tu archivo).

git init
git branch -M main
git add ejercicio1.py ejercicio2.py
git commit -m "first commit"

Si necesitas crear un token nuevo:

Ve a https://github.com/settings/tokens/new (Classic)

Pon un nombre cualquiera en Note

Marca la primera casilla grande: repo

Haz clic en Generate token y copia el código ghp_...

Ejecuta este comando reemplazando TU_TOKEN_AQUI y NOMBRE_DEL_REPO:

git push https://juhormazabalm-hash:TU_TOKEN_AQUI@github.com/juhormazabalm-hash/NOMBRE_DEL_REPO.git main

Abre una ventana de incógnito en el navegador.

Entra al link limpio del repositorio (sin .git al final):
https://github.com/juhormazabalm-hash/NOMBRE_DEL_REPO

Haz clic en cada archivo .py y comprueba que se ve todo tu código (no vacío).

Cierra tu sesión de GitHub y de correo en el PC del laboratorio antes de salir.
