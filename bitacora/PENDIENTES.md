# Pendientes

Lista viva (regla 41). Lo hecho se borra, no se tacha: para saber qué pasó
están `REALIZADOS.md` y el archivo del día. Lo que salió de esta lista el
01-11-2026 (secciones históricas, entradas hechas y entradas que el modelo
nuevo dejó sin objeto) está en `bitacora/2026-11-01-pendientes-historia.md`.

Última actualización: 03-11-2026, sesión de la noche: salen el clasificador
de áreas, las URL de Interferencia, el cuadro del panel, la marca `[FUENTE] X`
de `parse.js`, la cama del piloto de Rabat y la Clave del tratado (descartada);
las dos tareas del 04-11 (carátulas descartadas y animación del cambio de día)
salen porque se ejecutan en encargos aparte esta misma noche.

---

## EL MODELO NUEVO (01-11-2026)

Decisiones de Santiago del 01-11-2026 (`estrategia/decisiones.md`, "Tomar el
control"; REGLAS-DURAS versión 2). Ninguna sesión vuelve a proponer lo que
aquí queda descartado:

1. **La meta es la audiencia, con los Shorts como producto principal.** No se
   persiguen las 4.000 horas (regla 39).
2. **La Clave es el LARGO POR TEMA**, sin calendario: uno o dos por día de
   temas distintos, o ninguno; cada uno cuenta un caso desde su origen, con
   actualización cuando el caso avanza; escenario, el diario escrito con zoom
   a la sección del día de cada noticia (regla 14). Sale a las 19:00.
3. **Estado al 04-11-2026** (decisión "El despegue"): el informe en video y
   los exprés están apagados. Sigue el diario escrito todos los días en
   https://entender.sinodev.cl; sigue el guion narrado del informe, del que
   salen el Short del día (se queda y se mejora: mediana 104 vistas, pero no
   sale todos los días) y el podcast, que hoy lee la voz de ese guion. Que el
   podcast lea el diario escrito está decidido y sin construir.
4. **La hora es la del workflow**: Short 12:00, largo por tema (Entender el
   caso) 19:00; `ideas/viralizacion.md` ya no manda.
5. **Sin gastos nuevos**: ni ElevenLabs ni clips generativos. La biblioteca de
   dibujos, el prompt del informe de la mañana y la interfaz `taller/` ya están
   en `archivo/`.

6. **El largo por tema se llama "Entender el caso"** y su piloto es la rebaja de
   condenas de Rabat y Silva (noticias del diario desde el 24-10-2026); diseño
   en `bitacora/2026-11-01-analisis-y-plan.md`, sección 6.

**En construcción** (desde el 04-11-2026 Claude decide y ejecuta; Santiago se
entera): el podcast
que lee el diario escrito, el Short del día todos los días; el largo por tema ya
tiene flujo y render desde el 02-11-2026 y está en piloto.

---

## DEPENDEN DE SANTIAGO

- [ ] **03-12, la compuerta del día 14 dio CERRAR y el apagado quedó sin
      ejecutar: dos decisiones que son tuyas.** La revisión semanal de hoy
      (`bitacora/semanal/2026-12-03.md`, primera línea `DECISIÓN: CERRAR`)
      aplicó la regla del 13-11-2026 con 0 de 7 criterios cumplidos: mediana de
      vistas de los Shorts nuevos a 72 h 38 contra meta 300, 0 Shorts sobre
      1.000 contra meta 2, % visto mediano 56,2 % contra meta 75 %, CTR de la
      carátula del largo del 25-11 a 72 h 2,81 % contra meta 4 %, retención a
      los 30 s sin dato en Analytics, 42 vistas del largo contra meta 800 y
      0,14 suscriptores por día contra meta 3. Lo que la rutina sí hizo: la
      revisión, la entrada en `estrategia/decisiones.md`, no escribir los
      guiones de la semana del 10-12-2026 y avisarte el mismo día. Lo que falta,
      y es tuyo: **(a)** las 8 piezas del 03-12 al 09-12-2026 están subidas y
      programadas en YouTube, privadas, y se publican solas si no las frenas
      desde Studio (regla 19); decide si las dejas correr o las paras, porque
      son las últimas. **(b)** apagar las tres rutinas, plan semanal
      `trig_01BLVuzow3cvDVY6ffn7okKL`, revisión diaria
      `trig_012bFrH9XnJMjV74uHxVYz8c` y observatorio
      `trig_01MzKjYwnyH8PfJfCBrtJvv4`, y `producir.yml`, más pasar el cupo a
      Línea Punteada y En Números Rojos. La rutina no las apagó a propósito:
      desmantelar la máquina de producción desde una sesión automática, sin
      nadie mirando y con las piezas programadas todavía en pie, deja el cierre
      a medias igual, y se apaga o se reanuda en un comando. Si no contestas no
      se produce nada nuevo igual: la revisión diaria y el plan semanal leen
      `DECISIÓN: CERRAR` y se detienen.

- [ ] **19-11, el plan semanal no puede abrir fuentes primarias: la red del
      entorno de la nube bloquea todos los dominios.** En la rutina del plan
      semanal del 19-11-2026 fallaron por DNS `www.puertosanantonio.com`,
      `www.observatoriologistico.cl` y `mindicador.cl`, y el proxy de salida
      rechazó la conexión con `connect_rejected`. O sea, la verificación del
      paso 3 de `prompts/plan-semanal.md` quedó hecha solo con búsqueda web
      (que sí lee la página y devuelve la cita), sin poder abrir ni el Banco
      Central ni el INE ni mindicador.cl. Consecuencia concreta medida ese
      día: hubo que reescribir cuatro piezas y cambiar el eje del largo porque
      las cifras colgaban de medios que el revisor numérico no acepta, y la
      serie de contenedores de las dos empresas portuarias quedó fuera de la
      voz del largo (está en `contenido/semana/2026-11-26/verificacion.md`,
      sección 6, "Lo que está verificado pero NO lo dice la voz"). Dueño:
      Santiago, porque es la configuración de red del entorno de la nube y no
      se cambia desde el repo. Lo mínimo que hay que permitir: `bcentral.cl`,
      `ine.gob.cl`, `mindicador.cl`, `contraloria.cl`, `camara.cl`,
      `senado.cl`, `puertosanantonio.com` y `puertovalparaiso.cl`.
      Evidencia: `contenido/semana/2026-11-26/verificacion.md` líneas 7 a 28 y
      `bitacora/semanal/2026-11-19.md`.
      **Pasó igual el 26-11-2026, segunda semana seguida**: `mindicador.cl`
      devolvió 403 en el proxy y `www.latercera.com` no resolvió por DNS, así
      que el plan de la semana del 03-12 se verificó otra vez solo con
      búsqueda web. Costo concreto de esta vez: el máximo histórico de la
      remolacha (56.618 hectáreas en 1986/87, serie del INE recopilada por
      Odepa) quedó fuera de la voz del largo porque la única fuente que lo
      cita no está en la lista del revisor y no se pudo abrir Odepa para
      confirmarlo. Suma a la lista de dominios que hay que permitir:
      `odepa.gob.cl`, `pjud.cl`, `www.latercera.com` y `www.emol.com`.
      Evidencia: `contenido/semana/2026-12-03/verificacion.md`, sección
      "Método, y los dos límites que vuelven a aparecer".

- [ ] **19-11, el revisor numérico no acepta a las empresas portuarias del
      Estado, y eso saca cifras verificadas del aire.** `OFICIAL` en
      `video/scripts/verificar-cifras.mts` línea 45 no incluye
      `puertosanantonio.com` ni `puertovalparaiso.cl`, que son empresas
      portuarias del Estado y publican ellas mismas las series de
      transferencia; tampoco `ex-ante.cl`, que el propio
      `contenido/barrido/README.md` nombra como medio de investigación de
      confianza junto a CIPER. El plan semanal del 19-11-2026 intentó
      agregarlos y el clasificador de permisos lo bloqueó, con razón: es una
      compuerta de calidad y no la amplía sola una rutina. Costo pagado ese
      día: el largo del 02-12 dice "menos de la mitad de los contenedores de
      su vecino" en vez de los 926.860 TEU de Valparaíso, que están
      verificados. Dueño: Santiago aprueba o rechaza la ampliación de esa
      lista; la sesión principal la aplica si la aprueba.


- [ ] **16-11, HOY: el informe del 15-11-2026 sigue publicado en
      entender.sinodev.cl con los defectos de su única vuelta de corrección,
      que nunca se aplicó.** La cadena de esa madrugada quedó varada en
      `reparar_informe` (ver el bullet de la cuota más abajo) y el workflow
      Web publicó igual la versión sin corregir (`contenido/informes/2026-11-15.md`,
      push "edición 2026-11-15: informe", run `43695243554`, 2026-11-15T08:35:42Z).
      Dos defectos visibles: línea 104, "durante el cierre de esta edición"
      (nota de proceso en el cuerpo público, prohibida); línea 169, el `[C]`
      de Sernac sobre motos Gas Gas sin la línea obligatoria "FUERA DE LA
      OLLA:". Las otras cuatro correcciones de
      `contenido/veredictos/2026-11-15-informe.md` tampoco se aplicaron.
      Corregirlo exige editar un archivo de una fecha anterior, que la regla
      general prohíbe: esa regla protege ediciones ya aprobadas y publicadas
      correctamente, no un error de validación que nunca se corrigió y sigue
      en línea, pero la excepción la decide Santiago, igual que con el Short
      del 24-10-2026 (ver más abajo). Dueño: Santiago decide si se corrige in
      situ o se baja la página mientras se corrige; noche ejecuta.
      `bitacora/2026-11-16-auditoria.md`. Segunda mañana marcada
      (17-11-2026): sigue igual, verificado de nuevo hoy en
      `contenido/informes/2026-11-15.md` (línea 104 y la línea del Sernac),
      `bitacora/2026-11-17-auditoria.md`. Tercera mañana marcada
      (18-11-2026): sigue igual, verificado de nuevo hoy en
      `contenido/informes/2026-11-15.md` (línea 104 y la línea 169 del
      Sernac), `bitacora/2026-11-18-auditoria.md`.

- [ ] **Redirigir la copia vieja de GitHub Pages (repo `entender-chile-web`) a
      https://entender.sinodev.cl y apagar esa publicación**, cuando el dominio
      lleve una semana estable. Ojo: Spotify tiene registrado el feed en la
      dirección vieja (`podcast.xml`); antes de apagarla hay que cambiar el
      feed en Spotify for Creators o dejar una redirección que lo siga
      sirviendo. Evidencia: cabecera de `.github/workflows/web.yml`. Dueño:
      Santiago.

- [ ] **16-10, HOY: la alarma vive en el mismo recurso que se puede caer.** El
      14 y el 15-10 el canal no publicó nada porque la cuenta de Claude se
      quedó sin uso (lo dijo Santiago el 16-10; se restauró la noche del
      15). El apagón en sí es ajeno, pero que nadie se enterara en dos días es
      nuestro: la vigía y la guardia también son rutinas de Claude. (Desde el
      01-11, `.github/workflows/guardia.yml` tiene cron de red de GitHub, que
      termina en rojo si el reloj de la guardia perdió una pasada entera; eso
      cubre la guardia, no la edición del día, que sigue sin aviso.) Es la
      tercera vez que una cuota ajena apaga el canal (GPT cinco días a
      principios de octubre, Claude estos dos), así que conviene tratarlo como
      la forma del sistema y no como un incidente.
      **Lo que NO sirve**: un cron de GitHub más denso en `reintento.yml`. La
      sesión de día lo propuso antes de saber la causa y está descartado: sin
      cuota la cadena se detiene igual en `validar_*`, porque el validador y el
      suplente también son Claude. Medido: el 14 y el 15 el cron propio de
      `reintento.yml` sí corrió 2 veces cada día y no sirvió de nada.
      **Propuesta, necesita el sí de Santiago**: un workflow de GitHub Actions
      con cron propio que a una hora fija mire si existe el video del día y, si
      no, abra un issue en el repo. Actions no depende de la cuota de Claude y
      un issue llega al teléfono por las notificaciones de GitHub, sin secrets
      nuevos. Alcance: un archivo de workflow y unas 30 líneas. Detalle y
      números en `bitacora/2026-10-16-auditoria.md`, sección de corrección de
      la sesión de día.
      **05-11: cuarta vez, y la primera con el motivo exacto de la API en vez
      de inferido.** `get_trigger` sobre la rutina del Observatorio de plata
      pública (`trig_01MzKjYwnyH8PfJfCBrtJvv4`) devolvió
      `failure_reason: ROUTINE_RUN_FAILURE_REASON_USAGE_LIMIT_REACHED` a las
      01:45:44 Chile; la misma ventana (01:41 a 04:11) dejó sin pushear a los
      tres relojes del reintento y atrasó la preselección 2 h 41 min, aunque
      la cadena se recuperó sola. `bitacora/2026-11-05-auditoria.md`.
      **06-11: quinta vez.** `get_trigger` sobre el Reloj del barrido
      (`trig_01W5KEjHbr5wWPsmmJ4ygNEh`) devolvió el mismo
      `failure_reason: ROUTINE_RUN_FAILURE_REASON_USAGE_LIMIT_REACHED` a las
      01:39:54 Chile; el barrido real no corrió hasta las 02:37, 67 minutos
      sobre el cron, disparado por uno de los relojes de reintento de 20
      minutos. La cadena se recuperó sola y sin vueltas extra.
      `bitacora/2026-11-06-auditoria.md`.
      **15-11: sexta vez, y la más ancha hasta ahora dentro de una misma
      madrugada (sin perder el día, a diferencia del 12 y el 13-11).**
      `get_trigger` sobre el Reloj del barrido devolvió el mismo
      `failure_reason: ROUTINE_RUN_FAILURE_REASON_USAGE_LIMIT_REACHED` a las
      01:39:48 Chile; el barrido real no corrió hasta las 04:51:53, más de
      tres horas sobre el cron. El `git log` no tiene ningún commit
      `reintento: despertador HH:MM [reloj]` entre la 01:10 y las 04:51
      Chile, pese a que los tres relojes de reintento deberían pushear uno
      cada 6 a 7 minutos en ese tramo, y `get_trigger` sobre el Reloj B
      confirma al menos un intento fallido con el mismo motivo a las
      04:36:34 Chile: la cuota faltó para varias rutinas a la vez, no solo
      para el reloj del barrido. La cadena se recuperó sola, con una sola
      vuelta de corrección en la preselección. `bitacora/2026-11-15-auditoria.md`.
      **Corrección del 16-11: esa vez SÍ se perdió el día**, al revés de lo
      que esta misma entrada decía ("sin perder el día, a diferencia del 12 y
      el 13-11"). La cadena quedó varada en `reparar_informe` y nunca llegó al
      guion, a la revisión ni al video: no hay
      `contenido/guiones/informe/2026-11-15.md`, no hay
      `contenido/revisiones/2026-11-15.md` y `contenido/podcast/episodios.json`
      salta del 14-11 al 16-11. Edición diaria corrió por su cron de mediodía
      (12:25:50 Chile, run `43729832590`) y falló. `bitacora/2026-11-16-auditoria.md`.

- [ ] **01-11: borrar en GitHub los secrets `ELEVENLABS_API_KEY` y
      `VOICE_ID`, ya sin uso.** La limpieza del 01-11 sacó los restos de
      ElevenLabs de `.github/workflows/edicion-diaria.yml` (commits faf7bad9 y
      a0cfa35e) y la decisión 5 deja la voz en Azure. Santiago dio el sí, pero
      una sesión no puede tocar secrets desde el entorno: se borran en
      Settings, Secrets and variables, Actions, icono de la papelera.
      Dueño: Santiago.

- [ ] **PR #5, abierto desde el 11-09: fusionarlo o cerrarlo.** Trae la
      corrección completa de la cifra del 11-09 en los cuatro archivos, escrita
      por la revisión editorial que rechazó esa edición. Decidiste dejar el
      texto como está, pero la corrección está lista y fusionarla es un clic; si
      no se fusiona, conviene cerrarlo para que no se pudra ahí. Ojo con lo
      segundo: mientras siga abierto, hay una rutina en la nube que despierta
      cada 4 horas a mirarlo y se vuelve a agendar sola (26-09: ya no es un
      ID fijo, es una cadena de recordatorios de un solo disparo, dieciocho
      entre el 23 y el 26, sesión persistente
      `session_01GZbDrbTYnw545j1wKZXtt1`; el vivo hoy es
      `trig_01Jw1QAE68ZZ1NQsnshyBgez` para las 19:30Z). Se corta cerrando o
      fusionando el PR.
- [ ] **Abrir la red de salida de la sesión de día** a `suseso.gob.cl`,
      `bcn.cl`, `dipres.gob.cl` y `support.google.com` (pedido del 06-10). Son
      las fuentes de las que dependen la Clave y la revisión de carátulas, y
      hoy el proxy las bloquea enteras: por eso la política de miniaturas se
      delegó a GPT (`.github/workflows/doc-youtube.yml`). Es política de red
      del entorno, no un secreto. Dueño: Santiago.

- [ ] **PROPUESTA, necesita el sí de Santiago: borrar las pruebas del mural que
      ya quedaron atrás.** En `public/claves/licencia-medica/` conviven las
      cuatro etapas: `1.jpg` a `4.jpg` (748 KB, imágenes de sección sueltas, el
      formato anterior), `mural.jpg` (813 KB, mural sintético), `panel-1.jpg` y
      `mural-real.jpg` (1,4 MB, la prueba de dos paneles) y `mural6.jpg`
      (2,1 MB, la de seis). Las primeras cuatro cosas son 3 MB que no se usan
      más. Borrarlas obliga a sacar también las composiciones `ClaveMuestra`,
      `ClaveMural` y `ClavePanel` de `src/Root.tsx`, que son las que las
      apuntan. Propongo dejar `mural6.jpg` hasta que Santiago vea el de catorce
      y borrar el resto. Alcance: 7 archivos y unas 30 líneas de `src/Root.tsx`.
      Prueba: render de `ClaveMural14` después de sacarlas.

- [ ] **Reservar el handle** @entenderchile en TikTok e Instagram (no
      implica publicar).
- [ ] **Funciones avanzadas de YouTube**: Settings → Channel → Feature
      eligibility → Advanced (cédula o video). Desbloquea enlaces externos,
      pruebas A/B de miniaturas y la postulación a monetización.
- [ ] **Facebook**: el Reel diario de la fase 1 (dos semanas midiendo antes
      de automatizar; plan en `ideas/facebook.md`).
- [ ] **Tagline**: sigue en duda "El resumen sin gritos"; alternativas en
      `ideas/tagline-alternativas.md`.
- [ ] **Música de los Shorts**: elegir una pista en la Biblioteca de audio
      de YouTube, si se quiere música (hoy salen sin ella y funcionan).
- [ ] **Notificaciones**: permitir que la app de Claude se salte el modo
      silencio en Android, si quieres que las alertas de madrugada
      despierten.

### 24-10-2026, URGENTE: el Short exprés de las rebajas de condena salió publicado con errores

**Dueño: Santiago (decide si lo deja o lo baja) y noche (corrige, necesita secrets de YouTube).**
El hallazgo que dejó la sesión de día para pedir una lectura a GPT
(`contenido/urgente/2026-10-24-1105-rebajas-condena-gobiernos-anteriores.md`) lo tomó la guardia,
que procesa todo archivo `contenido/urgente/AAAA-MM-DD-*.md` sin guion; dio la lectura por perdida
a la hora y redactó y subió el Short (`KWY4GglxXOY`, programado a las 12:27 de Chile del 24-10-2026,
guion en `contenido/urgente/GUION-2026-10-24-1105-rebajas-condena-gobiernos-anteriores.md`).
Errores del guion: (1) "no se aplicó hacia atrás" mezcla la pausa de Rabat (que sí se aplica hacia
adelante) con la Ley 21.421, cuya aplicación a condenas anteriores es justo la disputa jurídica;
(2) "sin pasar por tribunales / ninguna vino obligada por un tribunal" se dice como hecho del
canal y viene de fuentes citadas por Interferencia, mientras Rabat dice que recogió la doctrina de
la Corte Suprema; (3) "salieron casi libres" no es lo que pasó (rebajas de condena, no libertad) y
Rabat dice que la mayoría ya habría salido; (4) omite lo más nuevo, que el 23-10-2026 Rabat
suspendió nuevas rebajas; (5) las Fuentes públicas dicen "recogido en el hallazgo de la sesión de
día", lenguaje interno. Cómo evitarlo: un pedido manual NO se deja como `contenido/urgente/FECHA-*.md`
si no se quiere que la guardia lo tome; ponerlo en otra carpeta o con un `pausa` explícito.
Acción: bajar el video a privado (`node scripts/youtube-privacidad.js --id KWY4GglxXOY --privacidad private`
o Studio) si Santiago lo decide, y rehacer el guion con la lectura de GPT si llega.
- [ ] **02-11: aprobar la pauta del piloto Entender el caso (Rabat)**, `contenido/claves/flujo/rabat-rebajas-de-condena/pauta.md`, con los dos cambios pedidos (duración 8 a 10 minutos; carátula 1 sin "salieron antes"). Se aprueba con `node scripts/clave.js aprobar rabat-rebajas-de-condena --fecha AAAA-MM-DD` o pidiendo cambios con `cambiar --nota`. Dueño: Santiago.

---

## PARA LA SESIÓN DE LA NOCHE (necesita secrets o rutinas)

- [ ] **19-12, AGUANTA: el cron de `metricas.yml` (06:30 Chile) ya no llegó a
      tiempo cuatro días seguidos.** `bitacora/diaria/2026-12-17.md`,
      `2026-12-18.md`, `2026-12-19.md` y `2026-12-20.md` tuvieron que tocar
      `bitacora/metricas/despertador.txt` a las 10:31 Chile porque
      `bitacora/metricas/2026-12-17.json` a `2026-12-20.json` no existían
      todavía (`git log` del 20-12-2026 confirma el commit `métricas
      2026-12-20 [bot]` llegando recién después del push del despertador).
      El botón a demanda (`.github/workflows/metricas.yml`, comentario de
      cabecera) está pensado justo para esto y funcionó las cuatro veces, así
      que no se perdió ningún dato y por eso estas revisiones no mandan
      notificación. Pero ya dejó de ser una excepción: conviene mirar por qué
      el cron de las 09:30 UTC no dispara solo (cuota de GitHub Actions, el
      cron en sí). Dueño: noche.

- [ ] **14-11, AGUANTA: el render automático de la Clave de Codelco ya gastó
      sus tres reintentos antes de que llegue su fecha de producción.**
      Auditoría del 14-11 (`bitacora/2026-11-14-auditoria.md`).
      `contenido/estado/ultimo-render-clave-codelco-produccion-inflada.txt`
      dice `2026-11-18 3 1794635803`: `.github/workflows/estado-clave.yml:234-251`
      dispara el render de cualquier Clave en etapa `aprobada` cada tres
      horas sin mirar si `FECHAP` (18-11-2026, cuatro días adelante de hoy)
      ya llegó, así que los tres intentos (el de hoy, commit `cc798a1`, y uno
      anterior) fallaron igual con "ERROR: no existe
      contenido/guiones/informe/2026-11-18.md". Como `M_INT` solo se resetea
      cuando cambia `FECHAP`, el 18-11 el flujo no va a tener ningún
      reintento disponible. Propuesta concreta: en la línea 234, exigir
      además que `FECHAP` sea hoy o anterior antes de contar un intento, y
      resetear a mano (o borrar) la marca de Codelco para que llegue al
      18-11 con sus tres intentos intactos.

- [ ] **08-11, HOY: las noticias [C] escritas como encabezado rompen el
      renderizado en la web, y hoy se publicaron nueve así.** Auditoría del
      08-11 (`bitacora/2026-11-08-auditoria.md`, falla 1).
      `contenido/informes/2026-11-08.md`, líneas 23, 27, 31, 77, 81, 85, 99,
      117 y 127: cada una es `### [C] <titular>` en vez de una viñeta dentro
      de una sección "Además, hoy" (que no existe en esta edición), como
      pide `prompts/informe.md:100`. `web/src/lib/contenido.ts:165` solo da
      `data-nivel="C"` (chip y ancla) a un `[C]` dentro de `<li>`, y la línea
      171 borra cualquier marca `[ABC]` restante, encabezados incluidos: las
      nueve quedan en la web sin chip, sin ancla propia y fuera del listado
      `noticias`, ya publicadas. El propio validador lo dejó escrito en
      `contenido/veredictos/2026-11-08-informe.md`: "Viene de mi corrección 1
      de la vuelta 1, que pidió corchetes 'y lo mismo para cada [B] y cada
      [C]' sin mirar la estructura." Propuesta: (a) en
      `contenido/informes/2026-11-08.md`, convertir esas nueve líneas en
      viñetas `- [C] <titular>` bajo una sección `## Además, hoy` nueva,
      edición del mismo día, permitida por el contrato; (b) en
      `prompts/validador.md:213` (el formato "Dónde / Regla / Debe quedar"),
      agregar que una corrección que pide envolver una noticia en `[A]`,
      `[B]` o `[C]` tiene que decir también DÓNDE debe quedar la línea
      resultante (encabezado, viñeta o línea de "Además, hoy"), no solo
      pedir el corchete. Primera vez que se marca en esta lista:
      08-11-2026.

- [ ] **07-11, HOY: "ninguna cifra llegó verificada desde la preselección" se
      repite por tercer día seguido y hoy costó un defecto publicado.**
      `contenido/revisiones/2026-11-05.md` ("ninguna de las 57 candidatas vino
      verificada"), `contenido/revisiones/2026-11-06.md` ("Ninguna cifra llegó
      verificada desde la preselección") y `contenido/revisiones/2026-11-07.md`
      (la misma frase, sobre el IPC de octubre, los 37 grados de la alerta de
      calor, las 2.136 expulsiones de 2026 y las 115 rebajas que cifra
      Interferencia) dicen lo mismo tres mañanas seguidas. Hoy el patrón ya no
      es solo una observación: `contenido/revisiones/2026-11-07.md` marca que
      el 8% de reajuste en las tarifas de transporte de la línea 68 del
      informe "no viene de la entrada" y "sigue en el informe publicado sin
      respaldo verificable dentro del repo", además de un nombre de pila y un
      sector preciso que la línea 72 agrega sin que la entrada los traiga.
      Propuesta: que `prompts/preseleccion.md` declare explícitamente,
      candidata por candidata, cuáles cifras no pudo verificar contra su
      fuente primaria, en vez de dejar que el informe las confirme solo.
      Primera vez que se marca en esta lista: 07-11-2026 (lleva tres mañanas
      seguidas señalada en las revisiones). `bitacora/2026-11-07-auditoria.md`.
      **08-11: cuarta mañana seguida.** `contenido/revisiones/2026-11-08.md`:
      "las cifras de la preselección entran sin verificar por diseño, así
      que el informe tiene que confirmarlas contra la fuente antes de
      usarlas." Sin un defecto publicado nuevo hoy, pero `prompts/preseleccion.md`
      sigue sin el campo de verificación por candidata que pide la propuesta.
      `bitacora/2026-11-08-auditoria.md`.
      **09-11: quinta mañana seguida, y el informe la atrapó bien dos veces.**
      `contenido/veredictos/2026-11-09-preseleccion.md`: "ninguna de las 45
      candidatas trae cifra verificada, porque esta etapa lo prohíbe." El
      informe fijó el balance del choque de Santo Domingo en 11 fallecidos y
      15 lesionados contra las dos cifras distintas del barrido, y nombró a
      la Superintendencia de Pensiones donde el barrido solo decía "la
      Superintendencia" (`contenido/veredictos/2026-11-09-informe.md`). Sin
      defecto publicado, pero `prompts/preseleccion.md` sigue sin el campo
      de verificación por candidata. `bitacora/2026-11-09-auditoria.md`.
      **10-11: sexta mañana seguida.** `contenido/veredictos/2026-11-10-preseleccion.md`:
      "ninguna de las cifras de las 56 candidatas viene verificada, porque
      esta etapa lo prohíbe." El informe volvió a resolverlo bien, sin
      defecto publicado: fijó el balance de la Ruta de la Fruta en 11
      fallecidos de la colisión de Santo Domingo contra 12 del fin de semana
      completo, y resolvió la alerta amarilla de Senapred en 19 comunas con
      la fuente oficial, no con el promedio de los medios
      (`contenido/veredictos/2026-11-10-informe.md`). `prompts/preseleccion.md`
      sigue sin el campo de verificación por candidata. `bitacora/2026-11-10-auditoria.md`.

- [ ] **01-11: el prompt del reloj del barrido debe fallar si el push no entró** (texto propuesto en bitacora/2026-11-01.md)

- [ ] **01-11: sacar el camino de pintura de la biblioteca, que quedó sin
      alimento.** La biblioteca de dibujos se archivó el 01-11 (decisión 5),
      pero el video todavía trae su rama: `src/fondo-biblioteca.tsx`, la rama
      `ev.imagen` de `src/tarjetas.tsx` (líneas 655 a 667) y el filtro de
      `src/Informe.tsx:182`. Pide render de comparación antes y después para
      probar que el informe sale igual. Dueño: noche.

### 23-10-2026: cambiar título y carátula del informe del 23-10 ya publicado

**Dueño: noche (necesita los secrets de YouTube).** La carátula publicada ("¿Quién las autorizó?
/ La firma decisiva") no dice qué se autorizó. Santiago eligió el gancho nuevo: **"El ministro
firmó / 56 rebajas a condenados por abuso y violación de menores"**. Pasos:

0. **Cifra comprobada** el 23-10-2026 desde la sesión de día: los 56 decretos son 27 por abuso
   sexual y 29 por violación de menores (Interferencia: entre el 11-03-2026 y el 13-09-2026, una
   sola solicitud rechazada; también Chilevisión, T13 y Pauta). Ninguna fuente que abrí menciona
   a los internos de Punta Peuco (secuestro y tortura), así que no hay motivo para creer que
   estén dentro de los 56, pero EL PAÍS no abre desde la nube y no se confirmó contra él.
1. **Carátula elegida por Santiago el 23-10-2026: la b**, la que él generó a mano
   (`contenido/caratulas/2026-10-23-v2-b.jpg`), no la de GPT (`2026-10-23-v2.png`, que trae un
   rostro realista, la silueta de un niño y una fachada inventada rotulada MINISTERIO DE
   JUSTICIA; no se usa). Revisada con la skill `caratula`: sin problemas contra la política de
   Miniaturas de YouTube (23-10-2026); su única debilidad es que "por abuso y violación de
   menores" se lee chico a 168 px.
2. **Ya está lista con la etiqueta puesta**: `contenido/caratulas/listas/2026-10-23-informe-v2.png`
   (1280x720, 1,3 MB, entera; "El día en 3 minutos" abajo a la izquierda, sin tapar texto,
   comprobado a la vista). No hay que renderizar nada.
3. Ponerla con `node scripts/youtube-caratula.js --imagen contenido/caratulas/listas/2026-10-23-informe-v2.png --fecha 2026-10-23 --pieza informe`.
4. Cambiar el título del video a **"Rabat firmó 56 rebajas de condena a condenados por abuso y
   violación de menores"** (la frase sale del informe; no usar "violadores" ni "abusadores" a
   secas) y actualizar `Título sugerido:` del guion y la descripción.

La regla de fondo ya quedó en `prompts/guion-informe.md`: el gancho y el título nombran el
objeto de la noticia.

### 16-10-2026: rendir de nuevo la Clave de licencias, con voz, y reemplazar la que está en YouTube

**La pieza que está subida no es la que Santiago aprobó.** Se rindió con un
armador que descartaba las `[TESIS]`, así que salió con 91 bloques y CERO
tesis narradas: 180 palabras, el 10% de lo hablado, y la idea central de cada
sección. Está en privado (https://youtu.be/CvRf1NBm_cg), así que no salió al
aire, pero no se puede publicar así.

**Ya está todo en `main`, no hay que arreglar nada:** la tesis narrada, la
fuente al pie donde hay cifra de dato, la regla 42 con `cifraCorta` (los
montos salen "$31.572 millones" y no con once dígitos), la carátula de GPT en
vez de la generada por código, y `REMOTION_BROWSER_EXECUTABLE` en los dos
renders de `dia.js`. El día lo verificó corriendo el armador: **105 bloques,
14 tesis, 10 planos con fuente al pie**, typecheck limpio y `numerales.js` con
sus 65 casos verdes.

Lo único que falta es la voz, y el día no la tiene: no hay `AZURE_SPEECH_KEY`
en la sesión de la nube.

```
node scripts/dia.js contenido/guiones/claves/2026-10-07-licencia-medica-fiscalizacion-y-sumario.md --clave --voz --render
```

Qué comprobar antes de subir:

1. Que el log diga `Miniatura de la Clave: la carátula de GPT`. Si dice "SIN
   carátula de GPT" algo se rompió, porque el archivo existe en
   `contenido/caratulas/claves/`.
2. Que el video dure claramente más que los 10:20 de la pieza vieja. Con las
   tesis puestas y la voz real, el día estimó alrededor de 11 minutos.
3. **Regenerar la descripción**: `contenido/descripciones/2026-10-07-clave.txt`
   tiene los capítulos de la versión sin tesis y todos se corrieron.
4. Regla 19: el audio completo lo escucha Santiago antes de publicar.

Y una advertencia que no es menor: **la carátula que está puesta Santiago la
dio por mala el 16-10 y ya le pidió a GPT que la rehaga.** Si la nueva llegó,
va esa; si no, la pieza puede esperar. No subir con la vieja dando por hecho
que estaba aprobada.

- [ ] **27-10, HOY: `scripts/metricas.js` pierde videos completos de la
      lista sin avisar, confirmado siete veces en el último mes.**
      Auditoría del 27-10 (`bitacora/2026-10-27-auditoria.md`). Cruzando
      `bitacora/metricas/AAAA-MM-DD.json` de todo octubre, título por
      título, un video que estaba presente un día desaparece entero al día
      siguiente y casi siempre vuelve solo uno a tres días después: pasó
      entre el 01 y 02-10, el 02 y 03-10, el 11 y 12-10, el 12 y 13-10
      (tres días afuera), el 16 y 17-10, el 17 y 18-10, y hoy entre el 26 y
      27-10, con dos videos a la vez por primera vez ("Clave: Cómo leer el
      IPoM del Banco Central #Shorts" y "Concepción en Alerta Roja por el
      aumento del río Andalién"). Verificado que no es un video borrado o
      pasado a privado: `canal.videos` (de `channels.list`, solo cuenta
      públicos) subió de 194 a 195, un solo video más, el que corresponde
      al Short nuevo de la guardia; y `subidos.length` (la lista paginada
      completa de `playlistItems.list`) también creció en uno, de 201 a
      202, sin disparar el AVISO de `scripts/metricas.js:53`. Los dos
      videos siguen existiendo y públicos; lo que falta es que
      `yt.videos.list` (línea 56) haya devuelto sus datos en la tanda de 50
      que les tocaba, y nada compara los id pedidos contra los id que
      realmente llegaron. Esto perdió datos reales (vistas, me gusta e
      impresiones de esos video día que no quedan escritos en ningún
      archivo) y hoy además explica la baja de 45 vistas totales que el
      encabezado de `bitacora/metricas/2026-10-27.md` marca como la
      primera baja de la semana: sin esas dos filas, la suma cae aunque el
      resto del canal haya crecido. Propuesta concreta: en
      `scripts/metricas.js`, dentro del bucle de la línea 55, después de
      `yt.videos.list(...)` (línea 56), comparar el largo de
      `r.data.items` contra el de la tanda pedida
      (`subidos.slice(i, i + 50)`) y, si faltan id, reintentar esa tanda
      una vez antes de seguir; si siguen faltando, imprimir un AVISO con
      los id exactos que faltaron, mismo patrón que la línea 53.

      **06-11: octava vez, y la propuesta está implementada en el PR 8.**
      Hoy se fueron dos a la vez, `FVu5s1yBu7Q` (169 vistas) y `nvG_C4evsL8`
      (314 vistas), y la suma del día cayó 443 vistas: sin esas dos filas,
      el resto del canal igual creció 40. La prueba de que no están borrados
      la trae la misma medición: `canal.videos`, que viene de
      `channels.list` y no cuenta borrados ni privados, **subió** de 219 a
      220 mientras la tabla medía 218 públicos. Esta mañana la auditoría lo
      leyó al revés y lo escaló a Santiago como posible sanción de cuenta
      (`bitacora/2026-11-06-auditoria.md`, falla 2, y su propuesta 2); esa
      entrada en DEPENDEN DE SANTIAGO se borró, porque no es de Santiago.
      El arreglo (comparar id pedido contra recibido, reintentar la tanda y
      nombrar lo que falte en la consola, en el md y en un campo `perdidos`
      del json, más un chequeo de públicos medidos contra `canal.videos`)
      está probado contra un doble de la API y espera fusión en
      https://github.com/sinostrozadev/entender-chile/pull/8. Se cierra
      cuando el PR esté fusionado y una corrida real de Métricas lo use.
      **07-11: novena vez, y los dos de ayer volvieron solos.** Comparando
      `bitacora/metricas/2026-11-06.json` contra
      `bitacora/metricas/2026-11-07.json` por id: hoy falta `GJMefzqOaqk`
      ("¿Cómo funciona la regla fiscal y el balance estructural?", público,
      32 vistas, presente ayer); `canal.videos` se mantuvo en 221 los dos
      días mientras los públicos medidos subieron de 219 a 220, el mismo
      patrón de siempre. Los dos videos que la auditoría del 06-11 marcó
      como desaparecidos (`FVu5s1yBu7Q`, `nvG_C4evsL8`) volvieron solos hoy
      con sus vistas y comentarios intactos, confirmando que tampoco eran
      un borrado. El PR #8 sigue abierto y sin fusionar (`state: open`,
      `merged: false`, verificado hoy). `bitacora/2026-11-07-auditoria.md`.
      **08-11: décima vez.** Comparando `bitacora/metricas/2026-11-07.json`
      contra `bitacora/metricas/2026-11-08.json` por id: hoy falta
      `W1wDcuuG7tI` ("La economía chilena no logra repuntar: el Imacec cayó
      otra v...", público, 8 vistas, presente ayer); `canal.videos` se
      mantuvo en 222 los dos días mientras los públicos medidos siguen en
      221, el mismo patrón de siempre. El PR #8 sigue abierto y sin
      fusionar (`state: open`, `merged: false`, `updated_at` sin cambios
      desde el 06-11-2026). `bitacora/2026-11-08-auditoria.md`.
      **18-11: el PR #8 quedó fusionado** a las 18:06 de Chile, commit
      `4dd2b08` en `main` (verificado con `git log`, no por el aviso de
      GitHub). Como la corrida de Métricas es a las 05:00, ninguna medición
      lo ha usado todavía: las del 07 al 18-11 salieron con el código viejo,
      así que sus cero avisos no prueban nada. La primera corrida con el
      arreglo es la del 19-11-2026 a las 05:00. Esta entrada se cierra
      cuando esa medición exista y se pueda decir si apareció un AVISO con
      id, un campo `perdidos` en el json, o ninguno de los dos porque la
      API respondió completa.

- [ ] **23-10, HOY: el 22-10-2026 se perdió el día completo (ni informe, ni
      video, ni podcast) porque ningún reloj de Claude disparó esa
      madrugada, y nada fuera del sistema de rutinas lo detectó.** Auditoría
      del 23-10 (`bitacora/2026-10-23-auditoria.md`). El barrido recién
      corrió a las 06:03 (contra ~01:31 esperado, +272 min), disparado por
      `workflow_dispatch` de `github-actions[bot]` y no por el reloj de
      Claude de las 01:30; el suplente (Claude, dueño permanente de la
      preselección desde el 06-10) fue despachado a las 06:41 y nunca
      escribió `contenido/preseleccion/2026-10-22.md`; y no existen
      informe, guion, revisión, video ni podcast de esa fecha
      (`contenido/estado/2026-10-22.md` quedó congelado en "FALTA:
      Preselección, Informe, Guion del informe, Revisión, Videos y
      descripciones"). No hay ningún commit `reintento: despertador HH:MM
      [reloj]` ese día, a diferencia de los nueve a quince que sí aparecen
      el 21 y el 23-10, lo que apunta a un apagón de las rutinas de Claude
      (reloj del barrido, los tres relojes del reintento, el reloj de
      métricas y la propia Auditoría matinal, que tampoco escribió
      `bitacora/2026-10-22-auditoria.md`) y no a un problema de código de
      este repo. Propuesta concreta, la única que sí es código: que
      `reintento.yml` (cron nativo de GitHub, no depende de las rutinas de
      Claude) escriba una alerta en el repo y notifique por un canal
      independiente si a las 07:00 UTC `contenido/estado/FECHA.md` todavía
      no llegó a `preseleccion_lista`, para que un apagón total de rutinas
      no vuelva a pasar sin aviso.
      **25-10: segunda mañana, y esta vez más angosta, lo que demuestra que
      la alerta propuesta no basta.** `bitacora/2026-10-24-auditoria.md`
      nunca se escribió (verificado listando `bitacora/`: la lista de
      archivos `*-auditoria.md` salta del 23-10 al 25-10) y no existe
      ningún commit `"auditoría matinal 2026-10-24"` en toda la rama
      principal (`search_commits`). A diferencia del 22-10, el 24-10 la
      cadena de producción corrió completa y a tiempo (video y podcast
      listos a las 03:38 Chile, métricas a las 05:05): lo que se apagó fue
      solo la capa de autovigilancia, auditoría de las 05:30 e informe de
      la mañana de las 06:00, sin dejar ningún commit entre las 05:05 y las
      08:10 Chile de ese día (`list_commits` sobre el repo real, no el clon
      superficial de esta sesión). La alerta propuesta el 23-10 (avisar si
      `contenido/estado/FECHA.md` no llega a `preseleccion_lista`) no habría
      servido aquí, porque ese estado sí llegó, hasta `videos_listos`.
      Propuesta nueva y distinta: en `.github/workflows/reintento.yml`,
      junto al paso de la línea 70, agregar una comprobación propia que a
      las 08:50 UTC (05:50 Chile) revise si `bitacora/<FECHA>-auditoria.md`
      existe para la fecha de hoy en Chile, y si no, escriba
      `contenido/estado/alerta-auditoria-faltante.txt` y lo pushee, para que
      la falta de auditoría quede visible sin depender de que otra
      auditoría la encuentre días después. Auditoría del 25-10
      (`bitacora/2026-10-25-auditoria.md`).
      **14-11: tercera y cuarta mañana, la propuesta sigue sin construirse y
      ahora hay causa confirmada.** `bitacora/` salta de
      `2026-11-11-auditoria.md` a hoy (sin `12` ni `13-11`), `bitacora/mejoras/`
      salta de `2026-11-11.md` a hoy, y no existen `bitacora/2026-11-12.md` ni
      `bitacora/2026-11-13.md`; la cadena de producción sí corrió los dos días
      (hay preselección, informe, guion, veredictos y métricas de ambas
      fechas). Causa confirmada, no conjeturada: el `last_run` de la rutina
      "Mejora diaria" (`trig_012bFrH9XnJMjV74uHxVYz8c`) quedó
      `ROUTINE_RUN_STATUS_FAILED` / `ROUTINE_RUN_FAILURE_REASON_USAGE_LIMIT_REACHED`
      el 13-11-2026 a las 07:31 de Chile. `reintento.yml` sigue sin la
      comprobación propuesta el 25-10 (verificado hoy, sin mención a
      "auditoria" en el archivo). Auditoría del 14-11
      (`bitacora/2026-11-14-auditoria.md`).

- [ ] **23-10, AGUANTA: "Carátula 3" sale como una segunda pregunta en vez
      de "cifra con referencia", la variante de A/B que decidió Santiago
      (`estrategia/decisiones.md:388`), y nunca se anotó en esta lista a
      pesar de llevar cinco mañanas documentadas.** Auditoría del 23-10
      (`bitacora/2026-10-23-auditoria.md`). Apariciones: 17-10
      (`contenido/revisiones/2026-10-17.md:80`, "segundo giro"), 18-10
      (`bitacora/2026-10-20-auditoria.md:75`, cita la revisión del 18-10),
      19-10 (`contenido/revisiones/2026-10-19.md:81-83`), 20-10 (la propia
      auditoría de ese día ya la cuenta como "cuarta repetición seguida") y
      hoy 23-10 (`contenido/revisiones/2026-10-23.md`, "igual que el 17-10
      y el 19-10-2026"). No bloquea ninguna pieza, pero deja la prueba A/B
      de carátulas de YouTube Studio comparando dos enfoques en vez de tres,
      justo la prueba que `bitacora/PENDIENTES.md` (sección CARÁTULA 4) ya
      marca como "no está andando". Propuesta: decidir en el prompt que
      genera las tres carátulas por qué la tercera variante sigue cayendo en
      pregunta y no en cifra con referencia, y corregirlo ahí.

- [ ] **20-10, HOY: el informe cita rutas internas del repo
      (`contenido/casos/hitos.md`) como fuente para el lector, y ya salió
      así a la web.** Auditoría del 20-10 (`bitacora/2026-10-20-auditoria.md`).
      `contenido/informes/2026-10-20.md` líneas 57, 141, 143 y 145: cada una
      cierra con "(contenido/casos/hitos.md, 20-10-2026)" en vez de la fuente
      pública real que el propio hito ya registra. Es nuevo: no hay mención
      de "hitos.md" en las revisiones del 17, 18 ni 19-10. `prompts/guion-informe.md:316`
      ya tiene la regla correcta ("NUNCA listes archivos internos del
      sistema... cita la fuente PÚBLICA original del hecho") desde que el
      30-08 se coló lo mismo en el guion; `prompts/informe.md:159-160` (la
      sección "¿En qué quedó?") no tiene esa misma regla. Propuesta:
      agregar en `prompts/informe.md:159-160` una línea equivalente a la del
      guion.
      **21-10: segundo día seguido, y subió de cuatro a cinco citas.**
      `contenido/informes/2026-10-21.md` líneas 57, 89, 91, 187 y 189 (más su
      línea en "Fuentes consultadas", línea 236) repiten "(contenido/casos/hitos.md, ...)"
      como fuente para el lector, ya republicado en la web (`web.yml` run
      366, revisión 2026-10-21 empujada a las 05:43 UTC). Verificado en
      `contenido/revisiones/2026-10-21.md`, hallazgo 2: "Es el segundo día
      seguido con este hallazgo". `prompts/informe.md:159-160` sigue sin la
      línea propuesta el 20-10. Auditoría del 21-10
      (`bitacora/2026-10-21-auditoria.md`).
      **23-10: tercera vez (el 22-10 no tuvo edición), y ahora ni el
      validador lo marcó.** `contenido/informes/2026-10-23.md` líneas 37,
      168 y 179 repiten "(contenido/casos/hitos.md, 23-10-2026)", pero a
      diferencia del 20 y el 21-10, `contenido/revisiones/2026-10-23.md` no
      lo menciona: se le escapó también a la validación y salió publicado
      sin que nadie lo señalara en el repo hasta esta auditoría.
      `prompts/informe.md:159-160` sigue idéntico, verificado de nuevo hoy.
      Propuesta nueva, además de la del 20-10: agregar en
      `prompts/validador.md` un punto que revise, en la vuelta 1 del
      informe, que ninguna cita del cuerpo ni de "Fuentes consultadas"
      apunte a una ruta de `contenido/`. Auditoría del 23-10
      (`bitacora/2026-10-23-auditoria.md`).

- [ ] **16-10, AGUANTA: las seis fuentes institucionales sin feed propio
      nunca entran a la preselección desde que pasó al suplente (06-10), y
      ya son tres revisiones seguidas que lo marcan sin que nada cambie.**
      Auditoría del 16-10 (`bitacora/2026-10-16-auditoria.md`). Mismo texto,
      mismo motivo, en `contenido/revisiones/2026-10-12.md:61`,
      `2026-10-13.md:73` y `2026-10-16.md` (hallazgo 9): "las seis fuentes
      institucionales sin feed de `contenido/barrido/fuentes.json` no se
      abrieron, porque el turno de la preselección fue del suplente y el
      suplente no navega". Contraloría, Senado, Dirección Meteorológica,
      Banco Central, Ministerio Público y, según la revisión de hoy, la
      Cámara de Diputados quedan sin cobertura institucional directa todos
      los días desde que `contenido/estado/reparto.txt` hizo permanente el
      cambio. La decisión del 06-10-2026 (`estrategia/decisiones.md:792`)
      que movió la preselección al suplente se apoyó en que "la preselección
      es el único turno que no necesita (...) entrar a las páginas (...) el
      barrido ya está en el repo"; la realidad de tres revisiones seguidas
      es que hay un residuo que antes sí entraba por la navegación de GPT y
      hoy no entra por nadie. No es una decisión de no hacer nada (esa
      decisión no habla de este residuo en particular), así que sigue sin
      dueño. Propuesta concreta: agregar feed propio (RSS o scraping) para
      esas fuentes en `contenido/barrido/fuentes.json`, para que entren al
      barrido sin necesitar navegación, que es exactamente la premisa con la
      que se decidió el cambio del 06-10.
      **14-11: sigue igual, casi un mes después, y hoy la propia revisión
      nombra la causa exacta.** `contenido/revisiones/2026-11-12.md`,
      `2026-11-13.md` y `2026-11-14.md` repiten el mismo hallazgo; el de hoy
      lo dice más preciso que nunca: "es una incompatibilidad entre dos
      prompts del repo, no un descuido de la pieza, y no se arregla
      reescribiéndola", exactamente `prompts/seleccion.md:59-62` ("Ábrelos
      tú") contra `prompts/suplente.md:116` ("No navegas"). Mientras no se
      elija entre el feed propio de arriba o marcar la fuente como no
      cubierta en vez de pedir que se abra, el hallazgo sigue repitiéndose
      sin aprender. Auditoría del 14-11 (`bitacora/2026-11-14-auditoria.md`).

- [ ] **12-10: shorts y exprés con imagen propia** (plan propuesto a Santiago,
      falta su sí): el Short del día usa la portada del informe recortada en
      vertical; cada exprés pide una imagen a GPT con el tema, que sirve de
      fondo y de carátula, con caída al fondo de sección si no llega; texto en
      bloques y sonido de la casa en los dos. Ojo con el tope del generador
      (23-09: seis imágenes en dos horas).

- [ ] **12-10, AGUANTA: `contenido/casos/hitos.md` registra el mismo hecho
      dos veces bajo dos dossiers distintos, y el guion de hoy lo narró dos
      veces hasta que el validador lo fusionó a mano.** Auditoría del 12-10
      (`bitacora/2026-10-12-auditoria.md`). Líneas 42 y 44 de
      `contenido/casos/hitos.md`, ambas fechadas 2026-10-11: la 42 (dossier
      `fonasa-licencias-falsas.md`) y la 44 (dossier
      `licencias-medicas-funcionarios.md`) cuentan el mismo par de recursos
      de nulidad contra el juicio de Fonasa, con las mismas fechas y la
      misma jueza. El informe de hoy los copió como dos entradas de "¿En qué
      quedó?" y el guion los narró dos veces; el veredicto de la vuelta 1 los
      fusionó, así que no llegó al aire duplicado, pero si los dos hitos
      siguen separados en `hitos.md`, el mismo trabajo de fusión se paga de
      nuevo la próxima vez que alguno de los dos dossiers se actualice.
      Propuesta: fusionar las líneas 42 y 44 en una sola entrada (el dossier
      de fondo es `fonasa-licencias-falsas.md`; si se quiere mantener el
      cruce en `licencias-medicas-funcionarios.md`, dejar ahí una referencia
      corta en vez de repetir el hecho completo).

- [ ] **10-10, AGUANTA: la ambigüedad de "La noticia del día" (¿el tope de
      25-35 palabras cuenta la [TESIS] narrada o solo el párrafo?) lleva al
      menos cuatro ediciones seguidas marcada en las revisiones y nunca había
      bajado a esta lista.** Auditoría del 10-10
      (`bitacora/2026-10-10-auditoria.md`). `contenido/revisiones/2026-10-09.md`
      ya la llama "tercera edición seguida con la misma observación" y hoy
      `contenido/revisiones/2026-10-10.md` la marca otra vez. Nunca bloqueó un
      veredicto, pero es exactamente el patrón que esta auditoría debe
      detectar: un hallazgo que se repite sin bajar a la lista viva no se
      corrige porque nadie lo ve como tarea. Buscado explícitamente en
      `estrategia/decisiones.md` y `bitacora/REALIZADOS.md`: no hay ninguna
      decisión de NO resolverlo. Propuesta: en `prompts/guion-informe.md` o
      `prompts/informe.md`, fijar explícitamente si el tope de "La noticia
      del día" cuenta o no la [TESIS] narrada.
      **12-10: van al menos seis ediciones marcada (09, 10, 11 y 12-10
      confirmadas por auditoría o revisión, más las dos anteriores que el
      10-10 ya contaba).** `contenido/revisiones/2026-10-11.md` y
      `contenido/revisiones/2026-10-12.md` la vuelven a marcar, ambas como
      "pregunta que vuelve cada día y conviene cerrar". Auditoría del 12-10
      (`bitacora/2026-10-12-auditoria.md`). Sigue sin tocarse
      `prompts/guion-informe.md:94` ("Dos frases, 25 a 35 palabras en total,
      con su [TESIS] o su [DATO] principal como tarjeta").

- [ ] **22-09, HOY: contradicción de prompt en `prompts/guion-informe.md`
      entre el ejemplo de `comparacion` (línea 229, etiquetas de una
      palabra, "fallecidos: 797 ; desaparecidos: 3048") y el piso de 3 a 8
      palabras de la ETIQUETA CON CONTEXTO (línea 237), en su sexta
      aparición sin anotarse.** Auditoría del 05-10
      (`bitacora/2026-10-05-auditoria.md`). Vista en 22-09, 26-09, 02-10,
      03-10 y 04-10 (esta última la clasificó AGUANTA en
      `bitacora/2026-10-04-auditoria.md`, propuesta 3, y por eso nunca bajó
      acá) y hoy de nuevo: las tres tarjetas `comparacion` del guion de hoy
      quedaron con etiquetas de una palabra. Nunca bloqueó un veredicto.
      Arreglo de una línea: en `prompts/guion-informe.md:237` o
      inmediatamente después, decir si el piso de 3 a 8 palabras rige por
      cada lado de una `comparacion` o solo para la etiqueta única de una
      tarjeta `cifra` o `cambio`.

- [ ] **26-09: `contenido/README.md` describe el flujo viejo** (veredicto de la
      revisión editorial, Clave diaria). La limpieza del 26-09 reescribió los
      README de las subcarpetas pero no este mapa. Reescribirlo corto,
      apuntando a los README de cada subcarpeta.

- [ ] **23-09, HOY: expandir siglas que se pintan en pantalla: la "DMC" lleva
      3 días repitiéndose sin corregirse ni anotarse.** Auditoría del 23-09
      (`bitacora/2026-09-23-auditoria.md`, punto 3). Las marcas `[FUENTE DMC
      vía ...]` y `[DATO ... DMC ...]` de `prompts/guion-informe.md` pintan la
      sigla sin expandir donde no se explica sola (la narración sí dice
      "Dirección Meteorológica de Chile"). `contenido/revisiones/2026-09-23.md`
      dice "Viene repitiéndose desde el 21-09"; `contenido/revisiones/2026-09-22.md`
      dice "misma observación del 21-09"; `contenido/revisiones/2026-09-21.md`
      la describe de cero. Tres veredictos seguidos la aprobaron como no
      bloqueante y ninguno bajó tarea aquí. Propuesta: en
      `prompts/guion-informe.md`, agregar que toda sigla en una marca que se
      pinta en pantalla vaya expandida la primera vez que aparece. Primera vez
      que se marca en esta lista: 23-09-2026 (lleva 3 mañanas seguidas
      señalada en las revisiones).
      **27-09: sigue sin cerrarse, ya van cinco mañanas.** El 25 y el 26-09
      la sigla fue Senapred (`contenido/revisiones/2026-09-26.md`: "cuarto
      día seguido"); hoy `contenido/revisiones/2026-09-27.md` marca "quinto
      día con la misma observación" y ya no es solo DMC: se pintan sin
      expandir SEC, Senapred y DW. La regla que se agregó a
      `prompts/guion-informe.md` el 23-09 no cerró el problema de fondo,
      solo cubrió el caso puntual de esa sigla: sigue faltando una lista de
      exentas o una regla general para cualquier sigla nueva.
      **28-09: sexto día, y la superficie cambió.** Hoy `contenido/revisiones/2026-09-28.md`
      marca SAG y CONAF sin expandir, pero ya no en `[FUENTE]`/`[DATO]`
      (lo que cubre la regla del 23-09) sino en el titular de la línea 118
      del guion: un titular no incumple la letra del prompt aunque se pinta
      en pantalla igual, así que la revisión no bloqueó por una razón de
      forma. La propia revisión de hoy dice textual: "o entra a la lista de
      exentas o empieza a bloquear". Auditoría del 28-09
      (`bitacora/2026-09-28-auditoria.md`).
      **29-09: sube a HOY, tercera superficie.** Hoy `contenido/revisiones/2026-09-29.md`
      marca "Fogape" sin expandir dentro de un `[ESQUEMA]` de
      `contenido/guiones/informe/2026-09-29.md` (ni `[FUENTE]`/`[DATO]` ni
      titular). Causa encontrada en `prompts/guion-informe.md`: la regla de
      la línea 211-212 restringe el alcance a "(en esta marca o en el pie de
      un [DATO])", pero el checklist ítem 17b (línea 273) pide lo mismo sin
      esa restricción, así que la validación se queda con la lectura más
      estrecha. Propuesta: en `prompts/guion-informe.md`, líneas 211-212,
      quitar la restricción entre paréntesis y dejar la regla igual de
      ancha que el ítem 17b, para cualquier marca del guion (titulares,
      [TESIS], [ESQUEMA], [FUENTE], pie de [DATO]). Auditoría del 29-09
      (`bitacora/2026-09-29-auditoria.md`).
      **30-09: séptima mañana, y esta vez NO es un hueco de la regla.**
      `contenido/revisiones/2026-09-30.md` marca "Confusam" (línea 67 del
      guion) y "CIPER" (línea 73) sin expandir en el pie de dos tarjetas
      `[FUENTE]`, la marca exacta que la regla del 23-09 ya cubre. La causa
      hoy no es de alcance: el validador no lo revisó en su propia vuelta 1,
      y `prompts/validador.md:158` ("Convergencia") le impidió sumarlo en la
      vuelta 2, así que llegó al aire. Propuesta nueva, distinta de la del
      29-09: en `prompts/validador.md`, línea 157 (entre "Antes de afirmar
      que algo falta…" y "Convergencia"), agregar un punto propio: "Siglas en
      pantalla: revisa en la vuelta 1, sin excepción, cada marca [FUENTE] y
      el pie de cada [DATO] contra la regla de siglas del prompt de la pieza
      que estés validando; no dependas de notarlo por casualidad." Auditoría
      del 30-09 (`bitacora/2026-09-30-auditoria.md`). La propuesta del 29-09
      sobre `prompts/guion-informe.md:211-212` sigue sin aplicarse.
      **10-10: vuelve a aparecer, ahora con "Senapred".**
      `contenido/revisiones/2026-10-10.md` marca "Senapred" sin expandir en
      una marca [FUENTE]/[DATO] del guion de hoy (el 09-10 había sido
      Mineduc/REDIMIN/CIPER). Auditoría del 10-10
      (`bitacora/2026-10-10-auditoria.md`). La propuesta del 29-09 sobre
      `prompts/guion-informe.md:211-212` (quitar la restricción de alcance)
      sigue sin aplicarse y sigue siendo la que resuelve de fondo las dos
      recurrencias.
      **12-10: vuelve a aparecer, ahora con "SHOA" en un titular.**
      `contenido/revisiones/2026-10-12.md` marca "'SHOA' se pinta en un
      titular sin expansión previa, fuera del alcance de la regla de siglas,
      que está escrita para las marcas [FUENTE] y el pie de un [DATO]".
      Auditoría del 12-10 (`bitacora/2026-10-12-auditoria.md`). La regla
      sigue en `prompts/guion-informe.md:230` (la línea se corrió de 211-212
      a 230 porque el archivo creció), todavía con la restricción "(en esta
      marca o en el pie de un [DATO])" sin generalizar a titulares y
      [TESIS].
      **21-10: tercera aparición de la variante "siglas contra el tope de seis
      palabras", después del 10-10 y de la vuelta 1 de hoy mismo.**
      `contenido/revisiones/2026-10-21.md`, hallazgo 3: "Senapred" se pinta
      sin expandir en la [FUENTE] de la línea 29 del guion porque expandirla
      rompería el tope de seis palabras de `prompts/guion-informe.md:238` y
      `:258`. No bloquea ninguna pieza (ambas reglas se cumplen por separado,
      solo entran en conflicto cuando coinciden en la misma marca) y "no se
      arregla en la pieza: hay que decidirlo en el prompt" (palabras de la
      propia revisión). Sigue sin tocarse ninguna de las dos reglas citadas.
      Auditoría del 21-10 (`bitacora/2026-10-21-auditoria.md`).
      **23-10: cuarta aparición, ahora con "GLP vehicular" y "ENAP".**
      `contenido/revisiones/2026-10-23.md` marca las dos siglas sin expandir
      en una etiqueta y en una marca [FUENTE]/[TESIS] del guion de hoy.
      Ninguna de las dos reglas citadas se tocó. Auditoría del 23-10
      (`bitacora/2026-10-23-auditoria.md`).
      **07-11: quinta aparición, la propia revisión del día ya la cuenta
      como tercera vez de la variante del tope de seis palabras.**
      `contenido/revisiones/2026-11-07.md`: "'ABC Color/EFE' se pinta en el
      [FUENTE] del guion sin que EFE quede expandida antes (...) Es el
      tercer día con el mismo choque (CIPER el 04-11-2026, la misma cadena
      el 06-11-2026): el tope de seis palabras de esas marcas no deja
      expandirla." Verificado contra `contenido/guiones/informe/2026-11-04.md:9,17`
      y `contenido/guiones/informe/2026-11-06.md:10,19,31` ("vía CIPER").
      Ninguna de las dos reglas (`prompts/guion-informe.md:211-212` sin
      generalizar, ni una lista de siglas de agencia exentas) se tocó.
      Auditoría del 07-11 (`bitacora/2026-11-07-auditoria.md`).

- [ ] **21-10, AGUANTA: `scripts/validar-tarjetas.js:153` cuenta líneas de
      encabezado ("Carátula N:", "Título sugerido:", "Descripción sugerida:")
      como si fueran narración, y dispara falsos positivos de "cifra exacta
      en voz".** Auditoría del 21-10 (`bitacora/2026-10-21-auditoria.md`).
      El filtro de `narradas` (línea 90) sí excluye esas cabeceras
      (`!/^(\[|## |#|Título sugerido:|Descripción sugerida:|Guion:)/`), pero
      el bloque de cifra exacta usa `narrables.forEach` (línea 152) con un
      filtro más angosto (`!/^(\[|## |#)/`, línea 153) que no excluye
      "Carátula sugerida:", "Carátula N:" ni "Descripción sugerida:".
      Reproducido hoy: `contenido/guiones/informe/2026-10-21.md:5` dice
      "Carátula 3: Por cada millón / 103.900 pesos menos" (un gancho de
      miniatura, no narración) y el script lo marca con "línea 5: cifra
      exacta en voz (\"103.900\")" (`node scripts/validar-tarjetas.js --fecha
      2026-10-21`). `contenido/revisiones/2026-10-21.md`, hallazgo 4, confirma
      que no es la primera vez hoy: "es el segundo veredicto del día que
      tiene que explicar el mismo falso positivo". Arreglo de una línea: en
      `scripts/validar-tarjetas.js:153`, copiar la misma exclusión de cabeceras
      que ya usa la línea 90.

- [ ] **EL ARMAZÓN NO ES UNA LISTA, ES UN REGEX CON AGUJEROS (28-09).**
      `scripts/parse.js:31` decide con un regex escrito a mano cuáles bloques
      son estructura (Apertura, Cierre, Agenda, En titulares, La noticia del
      día, ¿En qué quedó?) y por lo tanto no se anuncian con voz ni llevan
      color de tema. Deja fuera variantes que los guiones YA escribieron
      (`Agenda de hoy`, la familia `En qué quedó...` con el caso pegado atrás),
      y un bloque del armazón leído como tema **el locutor lo anuncia en voz
      alta** desde el 28-09 (`ENTRADA_VOZ`). Son listas que no hablan entre
      sí: `parse.js:31` y `NO_NOTICIA` en `scripts/short.js` (qué no entra al
      Short); la tercera, la de la muestra corta de voz, se archivó el
      04-11-2026. La de `short.js` **no está
      anclada y ya falla**: descarta el titular "Cierre de Orionx" porque
      contiene la palabra cierre. Con la interfaz `taller/` retirada el
      01-11-2026, la salida es anclar y unificar los regex en el código.
      Dueño: el día propone, con el sí de Santiago.

- [ ] **EL ARCHIVO DE PROMPTS DE SECCIÓN MIENTE (28-09).**
      `contenido/secciones/PROMPTS-PARA-PEGAR.md` describe en su bloque fijo
      versión 3 un fondo de color apagado con el motivo en blanco hueso, y las
      imágenes que están al aire son papel casi blanco con el dibujo oscuro
      (medido: #F1F0F1, #EAEBE8, #ECEDE9). Quien pegue ese prompt genera algo
      que no calza. Arreglarlo es media hora. **Dueño: el día.**

- [ ] **Revisar qué MÁS depende de un push del bot.** El 14-09 se descubrió que
      `estado.yml` no se enteraba del barrido porque los pushes con
      GITHUB_TOKEN no disparan workflows. Se arregló con `workflow_run`, pero
      la misma trampa puede estar en otros lados: `web.yml` escucha rutas de
      contenido y hay piezas que commitea el bot (descripciones, podcast,
      métricas). Listar qué workflow escucha a qué, y cuál de esos disparos
      viene de un push de bot. Una noche.
---

## PARA LA SESIÓN DE DÍA

- [ ] **01-11: GPT entregó dos carátulas inservibles (31-10 corrupta, 01-11 truncada)**: el .png del 31-10 no tiene firma PNG (bytes al azar, igual que `contenido/caratulas/2026-10-24.png`, que sigue en el repo) y el del 01-11 se cortó en 786.445 bytes sin IEND, como el 28-09. Ninguna de las dos falló por diseño: el texto dentro de la imagen es lo que pide `prompts/caratula-pedido.txt` desde el 05-10 y la del 01-11 medía 1672x941, que es 16:9. Revisar en `prompts/imagen-caratula.md` (paso 3 bis) y en el pedido por qué GPT no comprueba bytes e IEND antes de dar por subida la imagen, y si conviene que el validador mire la carátula (`caratulaUsable` de `scripts/imagen-entera.js`) antes del render. Dueño: día.

### Clave de la AFP: antes de la revisión final de Santiago, revisar carátulas y paneles

**Dueño: día.** Santiago aprobó la pauta el 23-10-2026 y su única intervención prevista es
la revisión del video al final (acordado ese día). El flujo de paneles valida por código
(archivo entero, proporción, juntura) y nada juzga si la imagen sirve a su sección: el
panel 6 de licencias estaba mal y lo vio él. Y la carátula que se pone es la primera de
las tres, sin revisión. Por eso, cuando existan los paneles (`contenido/claves/flujo/
afp-multifondos-perdidas-fondo-e/paneles/`) y las tres carátulas, y ANTES de que Santiago
mire el video, la sesión de día: (1) revisa las tres carátulas con la skill `caratula` y
deja su recomendación, y (2) mira cada panel contra su sección del guion y anota los que
no sirven. Evidencia de que hace falta: la carátula de licencias salió mal el 16-10-2026
("se supone que debemos validar eso antes"). Mirar `contenido/estado/clave-*.md` para
saber en qué etapa va. Se borra al cumplirse.
- [ ] **23-10: lo que la primera corrida real de los paneles tiene que mirar.**
      La Clave `afp-multifondos-perdidas-fondo-e` está en la etapa `paneles`
      (`contenido/estado/clave-afp-multifondos-perdidas-fondo-e.md`). Es la
      primera vez que se le piden a GPT diez imágenes con nombres de archivo
      exactos. Si en la primera tanda faltan imágenes, el sistema reabre por
      las que falten; si tras dos reintentos siguen faltando, deja
      `paneles/NO-PUDE.md` y la Clave queda en `bloqueado_humano`. Detalle en
      `contenido/claves/flujo/README.md`. Dueño: día.

- [ ] **`contenido/casos/por-verificar.md` lleva 64 líneas y nadie lo vacía.**
      Crece unas 5 por día desde el 27-08 y las más viejas, de hace diecisiete
      días, siguen ahí (JUNAEB-SOSER, Democracia Viva). Su README dice "la
      rutina de la mañana lo revisa": o la rutina no lo está revisando o lo
      revisa y no puede cerrar nada, y en los dos casos la lista dejó de ser
      una lista. Decidir cuál de las dos es, y si el que verifica debe ser la
      sesión local (la nube no abre varios medios chilenos por el proxy).
      Dueño: sesión de día para el diagnóstico, noche para el arreglo.
- [ ] **`estrategia/hoja-de-ruta.md` tiene 23 casillas sin marcar** y varias ya
      están hechas hace semanas (identidad de cuentas, escaparate del canal).
      Revisarla entera una vez, marcar lo hecho, y bajar a esta lista lo que
      siga vivo y sea accionable. Después la hoja de ruta se queda como mapa
      del proyecto, no como lista de tareas (regla 41). Dueño: sesión de día.

- [ ] **12-10: las Claves sobre 11:30 retienen mal.** Medido sobre
      `bitacora/metricas/2026-10-06.json`: las seis Claves que duran entre 9:11
      y 11:26 retienen entre 34% y 50%; las tres que pasan de 11:28 retienen
      15%, 0,7% y 15%. La de licencias dura 12:53. Son tres videos y está
      confundido con el tema, así que no es para decidir todavía: es para mirar
      cuando haya dos o tres Claves de mural publicadas. Lo que sí está medido y
      no necesita más muestra: la Clave retiene 39,7% mediana contra 20,6% del
      informe, y convierte mejor (CTR 2,06% contra 1,59%). El problema de la
      Clave no es la pieza, es la exposición: 1.720 impresiones contra 16.893.

- [ ] **02-11: la captura reescribe la fecha de cabecera según la clase `.cab-fecha` de la web.** `scripts/largo-diario.js` depende de ese nombre; si la web la cambia, la línea de la fecha se esconde en el render. Solo actuar si la web cambia (agregar una prueba o fijar el selector). Dueño: día.

- [ ] **06-12, HOY: la revisión diaria del 05-12 no marcó un Short que ya
      pasaba 1.000 vistas.** `bitacora/metricas/2026-12-05.json` (video
      `Dl6mmj8AosI`, "El Ejército corta 46 mil millones con Airbus por los
      Cougar") tenía 1048 vistas ese día, pero `bitacora/diaria/2026-12-05.md`
      cierra con "Nada cruzó 1.000 vistas". Hoy sigue sobre el umbral: 1102
      vistas en `bitacora/metricas/2026-12-06.json`, notificado en esta
      revisión. `prompts/revision-diaria.md` paso 5 dice "si un Short pasó
      las 1.000 vistas" sin aclarar si es el cruce de ese día o cualquier
      Short que esté sobre el umbral; conviene que diga explícitamente que
      revisa el estado actual de todos los Shorts del formato nuevo, no solo
      los que cruzaron hoy. Dueño: noche, para aclarar el paso 5.

---

## Ideas para retomar (no son tareas todavía)

- **Nota de arquitectura**: plata pública, historias abiertas y promesas
  son el mismo mecanismo (entidad con estado, evidencia fechada y una
  pregunta que la cierra). Construirlo una vez, usarlo tres veces.
- **Retención fase 2** (`ideas/retencion.md`, `ideas/formato-video.md`):
  cold open del Short, versión 15 s en días de noticia enorme, comentario
  fijado con el link al informe.

## Diferido

Palabra del día · canal de WhatsApp · Ko-fi. (Los indicadores del país
dejaron de estar diferidos: son DATOS 1.)
