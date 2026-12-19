Tarea: imagen
Salida: contenido/caratulas/externos/ruptura/2026-12-19-exiliado-disparo.png
Prompt: prompts/imagen-caratula.md
Canal: Ruptura (externo, proyecto de videojuego; hoja de sprites, NO es una carátula)
Para: hoja de poses de un personaje de juego (disparo), 1536x1024

# Hoja de sprites: poses de DISPARO del Exiliado (6 poses en una sola imagen)

## El prompt (va tal cual al generador, no se reinterpreta)
Abre y usa como referencia EXACTA de personaje, estilo, proporciones y colores esta imagen del repositorio: contenido/caratulas/externos/ruptura/ref/exiliado-idle_01.png (raw: https://raw.githubusercontent.com/sinostrozadev/entender-chile/main/contenido/caratulas/externos/ruptura/ref/exiliado-idle_01.png). Es el mismo personaje en reposo; debes dibujar EXACTAMENTE ese personaje en poses de disparo, sin rediseñarlo. Respeta: el mismo turquesa de la capucha y los brazaletes que en la referencia (NO más saturado ni más brillante), la espada de madera TOSCA y ANCHA de la referencia (hoja ancha, clara, con vetas, guarda café; no la dibujes más fina ni más puntiaguda), la misma cara y cicatriz, el mismo pelo, la misma proporción de cuerpo compacto (unas 3 cabezas de alto) y el mismo contorno oscuro grueso.

Si no puedes abrir la referencia, el personaje es: "El Exiliado", joven compacto en estilo 3D estilizado de videojuego, cabeza grande, pelo castaño rojizo muy revuelto y voluminoso, cicatriz roja en la mejilla, ceño fruncido, capucha beige con borde turquesa, brazaletes turquesa, túnica raída beige con bordes en puntas, cinturón café ancho con banda diagonal, pantalón corto café raído, botas café gruesas, contorno oscuro grueso.

LO QUE DEBES PRODUCIR: UNA sola imagen de 1536x1024 píxeles, grilla invisible de 3 columnas x 2 filas (celdas de 512x512), 6 poses del MISMO personaje, mirando a la DERECHA, vista tres cuartos algo elevada como la referencia. Orden de lectura: izquierda a derecha, arriba a abajo.

IMPORTANTE: NO dibujes ningún arma de fuego ni de disparo, ni proyectiles, ni fogonazos: las manos que "disparan" quedan VACÍAS, con los dedos cerrados como sujetando una empuñadura o un arma larga invisible. El arma se añade después por código.

FILA SUPERIOR (poses 1, 2, 3): disparo a UNA mano. La espada de madera sigue en su mano de siempre, baja junto al cuerpo (punta hacia abajo/atrás). La otra mano va extendida al frente a la altura del hombro, el puño cerrado como sosteniendo una empuñadura invisible, brazo casi recto.
 1 = apuntar (brazo extendido firme). 2 = disparo: leve retroceso, el brazo extendido sube y se echa un poco hacia atrás. 3 = recuperación: el brazo vuelve a la posición de apuntar.
FILA INFERIOR (poses 4, 5, 6): arma a DOS manos. La espada de madera va envainada o colgada a la ESPALDA, claramente visible (empuñadura asomando sobre el hombro o la hoja cruzada en la espalda). Las dos manos al frente sosteniendo un arma larga invisible: una mano adelantada (brazo casi extendido) y la otra atrasada junto al pecho/hombro, ambos puños cerrados en la misma línea.
 4 = sostener/apuntar. 5 = disparo: retroceso del torso, el cuerpo se echa un poco hacia atrás y los brazos suben. 6 = recuperación.

Reglas de encuadre obligatorias (muy importantes):
- Fondo: un único color liso magenta puro #FF00FF en toda la imagen, sin degradado, sin sombras, sin viñeta, sin textura. Ese color no debe aparecer en el personaje.
- Los pies están QUIETOS y bien plantados (no camina ni corre): piernas separadas en postura estable, las 6 poses con los pies en la misma posición horizontal relativa.
- En cada celda, la caja del personaje va CENTRADA horizontalmente en la celda, y el punto MÁS BAJO del personaje (suela de las botas) está exactamente a 1/8 del borde inferior de la celda, es decir 64 px sobre el borde inferior de cada celda (y = 448 dentro de la celda de 512), en las 6 poses.
- ESCALA IDÉNTICA en las 6 poses: la anchura de la cabeza incluyendo el pelo mide 180 px en cada celda (misma altura de cabeza exacta), y el personaje completo mide unos 420 px de alto de la suela a lo más alto del pelo. No agrandes ni achiques ninguna pose, ni siquiera en el retroceso.
- Sin texto, sin números, sin rótulos, sin líneas de grilla ni marcos, sin líneas de movimiento, sin polvo, sin sombra en el suelo, sin suelo, sin efectos de disparo, sin fogonazos.
- Mismo rostro, pelo, colores y espada en todas las poses.
