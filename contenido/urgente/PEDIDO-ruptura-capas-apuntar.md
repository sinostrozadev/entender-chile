Tarea: imagen
Salida: contenido/caratulas/externos/ruptura/2026-12-20-exiliado-capas-apuntar.png
Prompt: prompts/imagen-caratula.md
Canal: Ruptura (externo, proyecto de videojuego; hoja de sprites por capas, NO es una carátula)
Para: cuerpos sin brazo y brazos sueltos de un personaje de juego, 1536x768

# Hoja de sprites por capas: cuerpos sin brazo + brazos sueltos del Exiliado (8 celdas)

## El prompt (va tal cual al generador, no se reinterpreta)
Abre y usa como referencia EXACTA de personaje, estilo, proporciones y colores esta imagen del repositorio: contenido/caratulas/externos/ruptura/ref/exiliado-idle_01.png (raw: https://raw.githubusercontent.com/sinostrozadev/entender-chile/main/contenido/caratulas/externos/ruptura/ref/exiliado-idle_01.png). Mismo turquesa, misma espada de madera tosca y ancha, misma cara y cicatriz, mismo pelo, cuerpo compacto de unas 3 cabezas, contorno oscuro grueso. No rediseñes al personaje.

PARA QUÉ ES: en el juego el personaje dispara hacia cualquier dirección. Para lograrlo se arma por capas: un cuerpo dibujado SIN el brazo que apunta, y ese brazo como pieza suelta que el programa gira desde el hombro. Por eso necesito cuerpos sin brazo y brazos sueltos.

LO QUE DEBES PRODUCIR: UNA sola imagen de 1536x768 píxeles, grilla invisible de 4 columnas x 2 filas (celdas de 384x384), 8 elementos, todos mirando o apuntando a la DERECHA, vista tres cuartos algo elevada como la referencia.

FILA SUPERIOR: CUERPO SIN EL BRAZO LIBRE. En las cuatro celdas el personaje está de pie y lleva la espada de madera BAJA en su mano de la espada. El OTRO brazo (el que apuntaría) NO se dibuja: el hombro termina en la manga raída de la túnica, cerrado y limpio, sin muñón, sin hueco ni corte visible, como si el brazo estuviera oculto.
 1. De pie en reposo, torso recto, mirando a la derecha.
 2. De pie con el torso girado levemente hacia ARRIBA, mirando arriba a la derecha.
 3. De pie con el torso inclinado levemente hacia ABAJO, mirando abajo a la derecha.
 4. De pie en postura firme de tiro, piernas abiertas y flexionadas, torso recto, mirando a la derecha.
FILA INFERIOR: PIEZAS SUELTAS, centradas en su celda, en horizontal apuntando a la derecha:
 5. El BRAZO LIBRE completo y extendido: desde el hombro, con su trozo de manga raída beige, hasta el puño cerrado y vacío, con el brazalete turquesa en la muñeca. El hombro a la izquierda de la celda, el puño a la derecha. Unos 170 px de largo.
 6. El mismo brazo algo FLEXIONADO (codo doblado unos 45 grados), puño cerrado y vacío, mismo tamaño.
 7. LOS DOS BRAZOS juntos, sin cuerpo, sosteniendo un arma larga invisible: una mano adelantada y otra atrasada, ambos puños cerrados y vacíos, los dos hombros a la izquierda.
 8. El CUERPO de pie SIN NINGÚN brazo (los dos hombros terminan limpios en la manga) y con la espada de madera colgada a la ESPALDA.

REGLAS OBLIGATORIAS:
- Fondo: un único color liso magenta puro #FF00FF, sin degradado, sombras, viñeta ni textura. Ese color no aparece en el personaje.
- Sin texto, números, rótulos, líneas de grilla, marcos, sombras en el suelo ni efectos. Ningún arma de disparo dibujada: los puños van vacíos.
- ESCALA: en las celdas de cuerpo (1, 2, 3, 4 y 8) la cabeza con el pelo mide 125 px de ancho y el personaje completo unos 300 px de alto. Las piezas de la fila inferior (5, 6 y 7) están dibujadas al DOBLE de esa escala (como si la cabeza midiera 250 px): son el mismo brazo del cuerpo pero ampliado exactamente 2 veces, con el mismo grosor relativo, el mismo color y el mismo brazalete turquesa. No las hagas de otro tamaño.
- Mismos colores de piel, tela y turquesa en cuerpos y brazos.
- En las celdas de cuerpo, las suelas de las botas quedan sobre una línea invisible a 1/8 del borde inferior de la celda (y = 336) y la cadera en el centro horizontal (x = 192).
- Cada elemento cabe completo en su celda sin tocar los bordes.
