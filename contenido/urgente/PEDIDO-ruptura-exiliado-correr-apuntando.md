Tarea: imagen
Salida: contenido/caratulas/externos/ruptura/2026-12-19-exiliado-correr-apuntando.png
Prompt: prompts/imagen-caratula.md
Canal: Ruptura (externo, proyecto de videojuego; hoja de sprites, NO es una carátula)
Para: hoja de poses de un personaje de juego (correr apuntando), 1536x1024

# Hoja de sprites: ciclo de CORRER APUNTANDO del Exiliado (6 poses en una sola imagen)

## El prompt (va tal cual al generador, no se reinterpreta)
Abre y usa como referencia EXACTA de personaje, estilo, proporciones y colores esta imagen del repositorio: contenido/caratulas/externos/ruptura/ref/exiliado-idle_01.png (raw: https://raw.githubusercontent.com/sinostrozadev/entender-chile/main/contenido/caratulas/externos/ruptura/ref/exiliado-idle_01.png). Es el mismo personaje en reposo; debes dibujar EXACTAMENTE ese personaje corriendo mientras apunta, sin rediseñarlo. Respeta: el mismo turquesa de la capucha y los brazaletes que en la referencia (NO más saturado ni brillante), la espada de madera TOSCA y ANCHA de la referencia (hoja ancha, clara, con vetas, guarda café; no más fina ni más puntiaguda), la misma cara y cicatriz, el mismo pelo revuelto, la proporción de cuerpo compacto (unas 3 cabezas de alto) y el contorno oscuro grueso.

Si no puedes abrir la referencia, el personaje es: "El Exiliado", joven compacto en estilo 3D estilizado de videojuego, cabeza grande, pelo castaño rojizo muy revuelto y voluminoso, cicatriz roja en la mejilla, ceño fruncido, capucha beige con borde turquesa, brazaletes turquesa, túnica raída beige con bordes en puntas, cinturón café ancho con banda diagonal, pantalón corto café raído, botas café gruesas, contorno oscuro grueso.

LO QUE DEBES PRODUCIR: UNA sola imagen de 1536x1024 píxeles, grilla invisible de 3 columnas x 2 filas (celdas de 512x512), 6 poses del MISMO personaje formando un ciclo de CORRER fluido y repetible, mirando a la DERECHA, vista tres cuartos algo elevada como la referencia. Orden de lectura: izquierda a derecha, arriba a abajo (1, 2, 3 arriba; 4, 5, 6 abajo). La pose 6 enlaza con la pose 1.

PIERNAS: ciclo de carrera con zancada larga y dinámica, igual que una carrera rápida: 1 contacto (pie delantero apenas toca el suelo), 2 hundimiento (peso sobre la pierna delantera), 3 impulso (pierna trasera extendida), 4 vuelo (ambos pies en el aire, zancada máxima), 5 contacto con la otra pierna, 6 impulso con la otra pierna que enlaza con la 1. El torso va algo más ERGUIDO que en una carrera normal (casi vertical, ligera inclinación), con muy poca oscilación.

BRAZOS (lo más importante): la mano que NO lleva la espada va extendida al frente, a la altura del hombro, brazo casi recto, el puño cerrado como sosteniendo una empuñadura invisible. Es el brazo que apunta: debe estar FIRME, casi sin balanceo, a la MISMA altura y con el mismo ángulo en las 6 poses (solo se mueve el cuerpo y las piernas debajo). NO dibujes ningún arma de fuego ni de disparo en esa mano: el puño va VACÍO (el arma se añade después por código). La otra mano lleva la espada de madera, BAJA y hacia ATRÁS, a un costado, sujeta con firme agarre; la espada es visible en las 6 poses.

REGLAS DE ENCUADRE OBLIGATORIAS:
- Fondo: un único color liso magenta puro #FF00FF en toda la imagen, sin degradado, sin sombras, sin viñeta, sin textura. Ese color no debe aparecer en el personaje.
- Sin texto, sin números, sin rótulos, sin líneas de grilla ni marcos, sin líneas de movimiento, sin polvo, sin sombra en el suelo, sin suelo, sin fogonazos ni efectos.
- ESCALA IDÉNTICA en las 6 poses: la anchura de la cabeza incluyendo el pelo mide 190 px en cada celda. No agrandes ni achiques ninguna pose.
- SUELO IMAGINARIO: una línea horizontal invisible a 1/8 del borde inferior de cada celda, es decir y = 448 dentro de la celda de 512. En las poses de CONTACTO e IMPULSO (1, 2, 3, 5, 6) la suela del pie que apoya toca exactamente esa línea. En la pose de VUELO (4) ningún pie toca el suelo: queda POR ENCIMA de esa línea (aprox. 25 px), NO apoyada.
- CENTRADO: el punto medio del cuerpo (la cadera / el cinturón) está en el centro horizontal de cada celda (x = 256 dentro de la celda), en las 6 poses. Los brazos y las piernas pueden sobresalir hacia los lados; la cadera no se mueve.
- Cada pose completa cabe en su celda sin tocar los bordes.
- Mismo rostro, pelo, colores y espada en las 6 poses.
