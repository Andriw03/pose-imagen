# Pose a imagen

App web que usa la cámara del celular para detectar poses del cuerpo en tiempo real (MediaPipe Pose Landmarker) y muestra una imagen distinta según la pose.

## Poses reconocidas

| Pose | Cómo hacerla |
|---|---|
| Brazos arriba | Ambas manos sobre la cabeza |
| Una mano arriba | Solo una mano sobre la cabeza |
| Pose T | Brazos estirados a los lados |
| Brazos cruzados | Cruza los brazos frente al pecho |
| Manos en la cintura | Manos en la cadera, codos hacia afuera |

## Uso

1. Abre la página publicada en GitHub Pages desde el celular (requiere HTTPS para usar la cámara).
2. Toca **Activar cámara** y acepta el permiso.
3. Aléjate hasta que se vean cabeza, hombros y cintura.
4. En **Imágenes** puedes reemplazar la imagen de cada pose por una propia (se guarda en el navegador).

## Detalles técnicos

- Un solo archivo: `index.html`, sin build.
- Modelo: `pose_landmarker_lite` de MediaPipe, cargado desde CDN; todo el procesamiento ocurre en el dispositivo.
- Clasificación por reglas geométricas sobre los landmarks (escala relativa al ancho de hombros) y estabilización de 6 frames antes de cambiar la imagen.
- Los umbrales están en la función `classify()`.
