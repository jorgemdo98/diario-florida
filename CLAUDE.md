# FLORIDA · guía de la redacción

Periódico deportivo satírico del **Club Atlético de La Florida** (Oviedo, 3ª Asturfútbol, Grupo 2).
Una edición por semana, publicada el lunes/martes después de cada partido. Web estática en GitHub Pages:
sin build, todo se pinta en el navegador desde los JSON de `data/`.

## Estructura

```
index.html            portada de la última edición (o ?e=AAAA-MM-DD para una anterior)
liga.html             clasificación, calendario, resultados y goleadores (data/liga.json)
plantilla.html        fichas de jugadores + sagas (data/plantilla.json, data/sagas.json)
hemeroteca.html       todas las ediciones (data/ediciones/index.json)
memes.html            generador de memes (canvas + memegen.link, fotos de data/fotos.json)
buzon.html            buzón del lector (Supabase)
data/ediciones/AAAA-MM-DD.json   contenido de cada edición
img/ig/               fotos del Instagram del club
img/memes/            memes ya renderizados (AAAA-MM-DD-N.jpg)
img/mvp/              carteles «MVP del partido» (tools/mvp.sh)
img/escudos/          escudos de los rivales (asturfutbol.es)
tools/meme.sh         genera un meme con memegen.link → img/memes/
supabase/schema.sql   tablas `comentarios` y `votos`
```

## Cómo hacer una edición nueva (checklist)

1. **Leer el contexto**: la última edición en `data/ediciones/`, `data/sagas.json` (hilos abiertos)
   y `data/plantilla.json`. Lo que pasó antes condiciona el tono y los chistes de ahora.
2. **Leer las notas de la semana** en `redaccion/notas-edicion-N.md` (lo que el vestuario va contando entre partidos).
   **Leer el buzón** (si Supabase está activo): todo lo que haya en `comentarios` desde la edición
   anterior. Las propuestas buenas se convierten en piezas o breves; los comentarios a piezas se
   pueden citar ("Un lector nos escribe…"). Marcar `usado_en` con la fecha de la nueva edición.
3. **Actualizar `data/liga.json`** desde Asturfútbol (resultados de la jornada, `clasificacion_oficial`,
   `ultima_jornada`, `goleadores_florida`, `goleadores_liga`, `actualizado`). Asturfútbol pide
   sesión: abrirlo en un navegador real.
   - Clasificación: `NFG_VisClasificacion?cod_primaria=1000120&codcompeticion=22880347&codgrupo=23036375&codjornada=N`
   - Goleadores: `NFG_CMP_Goleadores?cod_primaria=1000120&codcompeticion=22880347&codtemporada=22&codgrupo=23036375`
   - Escudos: ficha de cada equipo `NFG_VisEquipos?cod_primaria=1000119&Codigo_Equipo=ID` → `pimg/Clubes/...`
4. **Fotos**: Instagram @clubatleticodelaflorida (se ve sin iniciar sesión). Guardar en `img/ig/`
   con nombre `jN-1.jpg`… y añadirlas a `data/fotos.json` para el generador.
5. **Memes**: `bash tools/meme.sh img/memes/AAAA-MM-DD-N.jpg <plantilla> "línea 1" "línea 2"`.
   Plantillas útiles: drake, db, fine, pigeon, harold, spiderman, pooh, exit, wonka, gru, both, stonks.
   Para memes sobre fotos propias, en el JSON de la edición usar `{ "foto", "arriba", "abajo" }`.
   **Cartel MVP** (estilo de los del Instagram del club): `bash tools/mvp.sh img/mvp/jN-nombre.jpg NOMBRE img/ig/foto.jpg x,y,w,h "línea 1" "línea 2" [escudo x,y,w]`
   (Chrome headless + `tools/mvp.html`; `x,y,w,h` = recorte del jugador en la foto). Se puede usar de foto de portada.
   **Foto de portada tapada por el titular**: el titular ocupa la mitad izquierda del hero. Si los jugadores están en el
   centro, reencuadrar con `tools/encuadre.html?foto=..&dx=..&dy=..&z=..` (Chrome headless 1600×1200; mueve la foto a la
   derecha y rellena con la misma foto difuminada) y guardar como `img/ig/jN-1-portada.jpg`. Ver el comentario del fichero.
   En móvil el titular ocupa todo el ancho: añadir en `portada` un `"foto_movil"` (recorte cerrado del grupo, p. ej.
   `img/ig/jN-1-movil.jpg`) y en pantallas ≤600 px la foto va entera arriba y el titular debajo, sin taparla.
6. **Escribir `data/ediciones/AAAA-MM-DD.json`** copiando la estructura de la anterior
   (`portada`, `ticker`, `piezas`, `breves`, `memes`, `encuesta`, `proximo`). La encuesta lleva un
   `id` nuevo. Incrementar `numero`. Poner `"publicada"` con la hora UTC de publicación (ISO) en la edición
   y en `index.json`: marca el corte de lo que sale en «La voz del lector» (todo lo recibido entre la
   publicación anterior y esta se publica automáticamente, sin revisión).
7. **Añadirla a `data/ediciones/index.json`** (la más reciente se muestra en portada).
8. **Actualizar sagas**: nuevo capítulo en las que avancen, actualizar contadores
   (p. ej. jornadas de sequía de Mingo), cerrar (`"estado": "cerrada"`) las que terminen.
9. **Publicar**: commit con mensaje `Edición nº N · J<jornada> · <titular>` y push a `main`.

## Estilo

- Tono Marca/AS de barrio: titulares en mayúsculas, cortos y con mala leche. Sátira entre compañeros,
  nunca hiriente de verdad. Nada de datos personales (teléfonos, direcciones, correos).
- **Hechos reales siempre**: resultados, goleadores y lo que cuente el vestuario. La exageración va en
  el tono, no en los datos. Si algo no está confirmado, se dice ("según fuentes del vestuario").
- Apodos antes que nombres. Si un apodo no está mapeado a la ficha federativa, `confirmar: true`.
- En `cuerpo` se puede usar `**negrita**` y `*cursiva*`.
- Colores: naranja `#ff6a00`, negro, blanco (granate del escudo como acento).

## Datos conocidos que conviene no olvidar

- Campo: **La Pixarra** (hierba sintética). Patrocinador: Omoda | Jaecoo · Resnovamotor.
- Lema: *Un barrio. Un equipo. Una familia.* Hashtag: #VamosFlorida
- Entrenador: Francisco Javier Mesa. Presidente (y jugador): Pedro Górriz.
- Dos Jorges: Jorge Moreno = **Giorgio** (redactor) y Jorge Álvarez.
- Porteros: Guty y Fran.
- **Club del Porro** (saga `club-del-porro`, escudo en `img/escudos/club-del-porro.jpg`): usar siempre estos motes de
  superhéroe cuando salga el club: **Peta-Man** = Edu · **Capitán Calada** = Pope · **Rayo Verde** = Iñaki ·
  **el Viajero Astral** = Luca · **Weederman** = sin asignar (para el próximo miembro).

## Turno del material

`data/material.json`: los cinco grupos que sacan y recogen el material en los entrenamientos (Vieyos → Porro → Mesa →
Comedia → Burpee + Llorón) y una semana de referencia. La portada calcula sola el grupo de cada semana (cuadro
«Material esta semana» del lateral). En cada edición, mencionar el grupo que toca (franja o breve). Si el vestuario
se salta o cambia un turno, ajustar `referencia` (lunes y grupo) en vez de tocar el código.

## Caché del navegador

GitHub Pages cachea CSS/JS ~10 min. Si cambias `css/` o `js/`, sube la versión en los HTML:
`sed -i -E 's/\?v=[0-9a-z]+"/?v=AAAAMMDDx"/g' *.html` (los JSON de `data/` ya se piden sin caché).

## Leer el buzón (Supabase)

Proyecto: `https://sueumjrcfmpzsdgaubzc.supabase.co` (clave pública en `js/config.js`).

```bash
U=https://sueumjrcfmpzsdgaubzc.supabase.co; K=$(grep -o 'sb_publishable_[^"]*' js/config.js)
# todo lo recibido desde la edición anterior
curl -s "$U/rest/v1/comentarios?select=created_at,edicion,pieza,tipo,nombre,titulo,texto,enlace&created_at=gte.AAAA-MM-DD&order=created_at" -H "apikey: $K" -H "Authorization: Bearer $K"
# resultados de una encuesta
curl -s "$U/rest/v1/votos?select=opcion&encuesta=eq.porteros-j8" -H "apikey: $K" -H "Authorization: Bearer $K"
```

Moderar (ocultar un comentario o marcar `usado_en`) se hace en el panel de Supabase → Table Editor;
la web solo puede leer e insertar.

## Actas de los partidos (leer SIEMPRE antes de escribir la crónica)

Cada partido tiene acta oficial con minutos de goles, alineaciones, cambios y tarjetas:
`https://www.asturfutbol.es/pnfg/NPcd/NFG_CmpPartido?cod_primaria=1000120&CodActa=<ID>&cod_acta=<ID>`

- El `CodActa` sale de los enlaces de resultados en la página de clasificación de la jornada.
- Asturfútbol pide sesión: abrirla en el navegador (no con curl).
- Guardar cada acta en `data/actas.json` (mismo formato que las existentes). La página de plantilla
  calcula sola partidos, titularidades, goles y amarillas de cada jugador a partir de ese fichero.
- Usar las actas para dar contexto a las crónicas: minuto de cada gol, quién entró por quién,
  tarjetas, titularidades de cada portero, etc. Lo que cuente el vestuario manda en el tono; el acta, en los datos.

## Apodos ↔ nombre federativo (ver data/plantilla.json)

Guty = Gutiérrez Llamazares, Alejandro · Fran = Artime Naveda, Francisco · Giorgio = Moreno de Orbe, Jorge ·
Jorge = Álvarez García, Jorge · Serra = Rodríguez Serrano, Daniel · Mingo (o Gabri) = Sandoval Sisa, Domingo Gabriel ·
Kurki = Valle Martínez, Marcos Jesús · Manute = López Fernández, Manuel · Iñaki = González Bayón, Ignacio ·
Duru = Prieto Álvarez, Pedro · Poli = Prieto Gabelas, Pablo · Pelayo = Eyaralar Baizán, Pelayo Vicente ·
Colli = Collar García, Sergio · Diego = González-Quirós, Diego · Kevin = Amado Rodríguez, Kevin ·
Lorenzana = Lorenzana Honorato, Miguel · Antón = Martínez Martínez, Antón.
Mel = Guinea Pavón, Mel · Pope = Pereira Alepuz, Pelayo · Lucho = García Marquínez, Luis · Ari = Ortigoza López, Ariel ·
José = Valdés Suárez, José Manuel · Edu (o Dudu) = Álvarez Luengo, Eduardo.
