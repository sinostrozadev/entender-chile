Tarea: imagen
Salida: contenido/caratulas/externos/ruptura/2026-12-20-exiliado-golpe-caida-victoria.png
Prompt: prompts/imagen-caratula.md
Canal: Ruptura (externo, proyecto de videojuego; hoja de sprites, NO es una carátula)
Para: hoja de poses de un personaje de juego (tajo intermedio, golpe recibido, caída, victoria, agotado), 1536x1024

# Hoja de sprites: estados del Exiliado (6 poses en una sola imagen)

## El prompt (va tal cual al generador, no se reinterpreta)
Abre y usa como referencia EXACTA de personaje, estilo, proporciones y colores esta imagen del repositorio: contenido/caratulas/externos/ruptura/ref/exiliado-idle_01.png (raw: https://raw.githubusercontent.com/sinostrozadev/entender-chile/main/contenido/caratulas/externos/ruptura/ref/exiliado-idle_01.png). Es el mismo personaje en reposo; debes dibujar EXACTAMENTE ese personaje en otras poses, sin rediseñarlo. Respeta: el mismo turquesa de la capucha y los brazaletes que en la referencia (NO más saturado), la espada de madera TOSCA y ANCHA de la referencia (hoja ancha, clara, con vetas, guarda café), la misma cara y cicatriz, el mismo pelo revuelto, la proporción de cuerpo compacto (unas 3 cabezas de alto) y el contorno oscuro grueso.

Si no puedes abrir la referencia, el personaje es: "El Exiliado", joven compacto en estilo 3D estilizado de videojuego, cabeza grande, pelo castaño rojizo muy revuelto y voluminoso, cicatriz roja en la mejilla, ceño fruncido, capucha beige con borde turquesa, brazaletes turquesa, túnica raída beige con bordes en puntas, cinturón café ancho con banda diagonal, pantalón corto café raído, botas café gruesas, contorno oscuro grueso. Lleva una espada de madera tosca y ancha.

LO QUE DEBES PRODUCIR: UNA sola imagen de 1536x1024 píxeles, grilla invisible de 3 columnas x 2 filas (celdas de 512x512), 6 poses del MISMO personaje, mirando a la DERECHA, vista tres cuartos algo elevada como la referencia. Orden de lectura: izquierda a derecha, arriba a abajo.
 1. TAJO INTERMEDIO: un golpe de espada en pleno movimiento, a medio recorrido entre la anticipación (espada en alto, detrás de la cabeza) y el impacto (espada extendida al frente a la altura del pecho). La espada está en diagonal, bajando desde arriba-atrás hacia adelante, a la altura de la cabeza; el brazo de la espada medio flexionado y avanzando; el torso girando hacia el frente; la otra mano cerrada atrás en guardia; las piernas firmes y abiertas. SIN líneas de movimiento ni estelas.
 2. RECIBE UN GOLPE: el cuerpo se encoge hacia atrás por el impacto, el torso echado atrás, los hombros hacia arriba, una mueca de dolor contenido (ojos entrecerrados, dientes apretados; sin sangre), un brazo cruzado delante del pecho, la espada baja. Sin efectos de impacto ni estrellas.
 3. CAE DE RODILLAS: de rodillas en el suelo, una rodilla apoyada y la otra a punto, el torso inclinado hacia adelante, la cabeza gacha, una mano apoyada en el suelo y la otra con la espada clavada o apoyada en el suelo, agotado.
 4. CAÍDO EN EL SUELO: tendido de lado o boca arriba en el suelo, de perfil mirando a la derecha, inmóvil, la espada a su lado; todo el cuerpo ocupa una forma baja y ancha (unos 330 px de ancho y 150 de alto). Sin sangre.
 5. VICTORIA: de pie, piernas abiertas, la espada de madera levantada en alto con el brazo extendido hacia arriba, el pecho hacia adelante, la cabeza alta, expresión decidida y orgullosa, la otra mano en puño cerrado a un costado.
 6. DE PIE AGOTADO: de pie encorvado, la punta de la espada apoyada en el suelo y las dos manos sobre la empuñadura, la cabeza gacha, hombros caídos, jadeando.

REGLAS DE ENCUADRE OBLIGATORIAS:
- Fondo: un único color liso magenta puro #FF00FF en toda la imagen, sin degradado, sombras, viñeta ni textura. Ese color no debe aparecer en el personaje. Sin restos rosados en los bordes.
- Sin texto, números, rótulos, líneas de grilla ni marcos, sin líneas de movimiento, sin polvo, sin sombra en el suelo, sin suelo, sin efectos.
- ESCALA IDÉNTICA en las poses 1, 2, 3, 5 y 6: la anchura de la cabeza incluyendo el pelo mide 200 px en cada celda (misma altura de cabeza); en la pose 4 (caído) la cabeza mide también 200 px. No agrandes ni achiques ninguna pose.
- SUELO IMAGINARIO: una línea horizontal invisible a 1/8 del borde inferior de cada celda, es decir y = 448 dentro de la celda de 512. El punto más bajo de cada pose (suelas, rodilla, o el cuerpo tendido) toca esa línea.
- CENTRADO: el punto medio del cuerpo (la cadera / el cinturón) en el centro horizontal de cada celda (x = 256). Los brazos y la espada pueden sobresalir hacia los lados.
- Cada pose completa cabe en su celda sin tocar los bordes.
- Mismo rostro, pelo, colores y espada en las 6 poses.
