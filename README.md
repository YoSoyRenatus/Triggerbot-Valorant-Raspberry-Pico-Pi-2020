Triggerbot Valorant - Pico HID por serial
Este repositorio contiene un script de bot de disparo para el juego Valorant. El bot utiliza un adaptador de mouse y teclado para consola (MACMCM V3) y un puerto serial para enviar comandos de disparo al dispositivo.

Requisitos del sistema
VALORANT en "Pantalla completa" con "Optimizaciones de pantalla completa" activadas en VALORANT-Win64-Shipping.exe.
HDR apagado en Windows.
Juego en el monitor especificado (0 = primario).
Script ejecutado como administrador.
Configuración
CAJA: Tamaño del área de captura en píxeles (20x20).
RADIO_MIN: Radio mínimo para detectar disparos (5 píxeles).
MIN_PX: Número mínimo de píxeles para confirmar un disparo (16 píxeles).
CONFIRMA: Número de confirmaciones necesarias para disparar (2).
CADENCIA_MS: Cadencia de disparo en milisegundos (250 ms).
B_MIN, R_MIN, G_MAX, DR_MAX: Umbrales de color para detectar disparos (B: 200, R: 185, G: 160, DR: 70).
VID: ID del dispositivo serial (0x239A).
MONITOR: Índice del monitor (0 = primario).
TARGET_FPS: FPS objetivo para la captura de video (100 fps).
AVISO_NEGRO: Tiempo en segundos para avisar si hay frames negros (2.0 s).
CSV_SALIDA: Archivo CSV para guardar los registros de disparos ("disparos.csv").
Funcionalidades
F6: Activa/Desactiva el bot.
F7: Activa/Desactiva el modo debug.
F9: Lee el color BGR del centro del área de captura.
F10: Recalibra el área de captura.
Uso
Ejecuta el script como administrador.
Asegúrate de que el juego esté en pantalla completa con las optimizaciones activadas y el HDR apagado.
Presiona F6 para activar/desactivar el bot.
Presiona F7 para activar/desactivar el modo debug.
Presiona F9 para leer el color BGR del centro del área de captura.
Presiona F10 para recalibrar el área de captura.
Dependencias
bettercam: Para capturar el área de la pantalla.
numpy: Para manejar arrays numéricos.
opencv-python-headless: Para procesamiento de imágenes.
pyserial: Para comunicación serial.
keyboard: Para manejar entradas de teclado.
Notas
El script utiliza un área de captura de 20x20 píxeles para detectar disparos.
Los disparos se confirman cuando se detectan al menos 16 píxeles morados dentro del área de captura durante 250 ms.
El modo debug muestra información adicional en la consola.
Contribuciones
Las contribuciones son bienvenidas. Por favor, abre un issue o envía un pull request para cualquier mejora o corrección.
