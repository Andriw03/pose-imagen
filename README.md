# Gestos a imagen

App web que usa la cámara del celular para reconocer gestos de manos y expresiones de la cara en tiempo real, y muestra una imagen distinta según el gesto. Pensada para la cámara frontal a distancia de selfie (de los hombros hacia arriba).

## Gestos reconocidos

**Manos** (MediaPipe Gesture Recognizer)

| Gesto | Cómo hacerlo |
|---|---|
| Golpe | Puño cerrado, llévalo rápido hacia la cámara |
| Dos manos arriba / Mano arriba | Mano(s) sobre la cabeza |
| Puño, Pulgar arriba/abajo, Paz, Rock, Apuntar arriba, Mano abierta | Gestos estáticos frente a la cámara |

**Cara** (MediaPipe Face Landmarker, blendshapes)

| Gesto | Señal usada |
|---|---|
| Boca abierta | `jawOpen` |
| Beso | `mouthPucker` |
| Mejillas infladas | `cheekPuff` |
| Guiño | `eyeBlink` de un solo ojo |
| Ceño fruncido | `browDownLeft/Right` |
| Sonrisa | `mouthSmileLeft/Right` |
| Ojos cerrados | `eyeBlink` de ambos ojos |
| Cabeza ladeada | Ángulo entre las esquinas de los ojos |

Prioridad: gestos de mano antes que expresiones de cara; el golpe se muestra al instante y se mantiene 1,2 s.

## Uso

1. Abre la página publicada en GitHub Pages desde el celular (requiere HTTPS para usar la cámara).
2. Toca **Activar cámara** y acepta el permiso. **← Salir** (o el botón atrás del celular) cierra la cámara.
3. En **Ajustes** puedes activar/desactivar cada gesto y reemplazar su imagen por una propia (se guarda en el navegador).

## Imágenes y configuración predefinidas

- Las imágenes por defecto están en `img/` y se asignan en `DEF_IMG` (index.html). Golpe y Puño comparten imagen, igual que Mano arriba y Dos manos arriba.
- Rock, Apuntar arriba y Mano abierta vienen desactivados (`DEF_OFF`).
- Cada usuario puede cambiar imágenes y activar/desactivar gestos desde **Ajustes**; eso se guarda solo en su navegador. **Restaurar** vuelve a la imagen predefinida.

## Ajustes

Los umbrales están en el objeto `T` al inicio del script: súbelos si hay falsos positivos, bájalos si un gesto cuesta activarlo. Los modelos de cara y manos se ejecutan en frames alternados para mantener la fluidez en el celular.

## Diagnóstico

Agrega `?debug` a la URL para ver el botón **Log** con el registro de carga, cámara y errores.
