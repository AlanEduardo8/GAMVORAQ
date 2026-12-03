# Colaboración

1. Clonar el repositorio público mediante su URL de GitHub y abrir la carpeta.
2. Ejecutar `npm ci` y `npm run dev`. Usar el modo demostración.
3. Actualizar `main` con `git pull origin main`.
4. Crear una rama: `git switch -c feature/nombre-tarea`.
5. Revisar los cambios con `git status` y `git diff`; ejecutar `npm test`, `npm run check:pwa` y `npm run build`.
6. Crear un commit y subir la rama: `git push -u origin feature/nombre-tarea`.
7. Abrir un pull request en GitHub y solicitar revisión.

No subir archivos de infraestructura, credenciales, datos reales, archivos de entorno, registros ni compilaciones. No conectar el repositorio a producción. Para pruebas reales, usar un proyecto de desarrollo independiente autorizado por el propietario.
