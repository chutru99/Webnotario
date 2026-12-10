# Webnotario

Web estática de la notaría. `index.html` es el punto de entrada y contiene los estilos, las imágenes y el menú. No requiere dependencias ni compilación.

## Ver en local

Descarga el repositorio y abre `index.html` en el navegador. Si prefieres servirlo por HTTP, ejecuta `py -m http.server 8000 --bind 127.0.0.1` desde la carpeta del proyecto en Windows (`python3` en lugar de `py` en macOS o Linux), y abre `http://localhost:8000`.

## Desarrollo

`main` conserva la versión de referencia. Los cambios se preparan en `desarrollo` y se pasan a `main` mediante una solicitud de cambios tras revisarlos.

## Antes de publicar

- [ ] Confirmar dirección, teléfono, correo y horario con la notaría.
- [ ] Confirmar los horarios de Aznalcóllar y Gerena o retirar los provisionales.
- [ ] Revisar fotos, permisos de uso, atribuciones y textos legales.
- [ ] Comprobar menú, teléfono, correo y «Cómo llegar» desde Safari o Chrome en un móvil, fuera de la vista previa del chat.
- [ ] Acordar alojamiento y dominio. No activar el despliegue ni retirar `noindex` hasta aprobar la versión pública.
