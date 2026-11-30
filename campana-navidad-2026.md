# llumvre · campaña de navidad 2026

30 de noviembre de 2026 → 6 de enero de 2027 (empieza después del Black Friday)
Instagram @llumvre · venta por DM y PayPal · entrega en mano en Barcelona y Premià · envío a toda la península

Hecho con las skills ig-plan, ig-reel, ig-carousel, ig-story, ig-caption, ig-dm e ig-human.

**Sin precios en público.** Ni los reels, ni los captions, ni los carruseles, ni las stories llevan precios. Los precios solo se dan por DM, como ya dice tu web: "te digo el precio con el envío a tu ciudad".

---

## Antes de empezar: lo que necesito que rellenes

Todo lo que va entre `{{ }}` es un dato que no tengo y que no me he inventado:

- `{{fecha envío Navidad}}`: último día para pedir con envío a península y que llegue antes del 25. Sugerencia: 17 o 18 de diciembre, según tu transportista.
- `{{fecha envío Reyes}}`: lo mismo para el 6 de enero. Sugerencia: 30 de diciembre.
- `{{enlace precios}}`: la URL de tu página de precios, solo para mandarla por DM.
- Una historia real para el reel del domingo 13: un encargo raro, algo que se te derritió, la primera persona que te compró. Una escena con algo que costó.
- 10 cuentas con las que interactuar (ver "Ronda de interacción").

---

## La idea de la campaña

**"Piezas únicas, hechas una a una."** Después de una semana de Black Friday en la que todo el mundo ha rebajado, tú enseñas lo contrario: piezas que no se repiten y que no se hacen con prisa. Todo gira alrededor de tres cosas que tienes y que las velas en serie no tienen:

1. Cada pieza es única: el color se mezcla a ojo y no hay dos iguales.
2. Hay una pieza para cada persona: piña, moras, seta, roca, corona y guirnalda.
3. Si estás en Barcelona o Premià, te lo llevan en mano.

**Palabras clave para comentar o escribir** (todas llevan a un DM, y el precio va ahí):

| palabra | qué recibe la persona por DM |
| --- | --- |
| PIÑA | colores de piña que quedan + precio |
| MORAS | apartar un lote de 5 moras + precio |
| NAVIDAD | qué le puedes tener a tiempo antes del 25 |
| REYES | lo mismo, antes del 6 de enero |
| CATÁLOGO | el enlace a tu página de precios |

---

## Calendario

Hora de publicación: **entre las 19:30 y las 20:30** (hora de España). Tu público son personas, no empresas, y están en casa a esa hora.

Aviso de ig-plan: la hora importa mucho menos que los dos primeros segundos del reel. Si un reel funciona, Instagram lo sigue enseñando durante días. No pierdas tiempo afinando la hora; afina el hook.

Regla: nunca dos posts del mismo tipo seguidos. Mínimo 3 reels por semana, que es el único formato que llega a gente que no te sigue.

### Semana 1 (30 nov – 6 dic) · presentar las piezas

```
LUN 30  -      solo interacción (20 min). Es Cyber Monday: deja que pase el ruido.
MAR 1   20:00  REEL      REVEAL    #24 The Reveal        - "¿Piña de bosque o vela?"              [guion 1]
JUE 3   19:30  CARRUSEL  OFERTA         Catálogo de Navidad: 7 piezas hechas a mano            [carrusel 1]
SÁB 5   20:00  REEL      OPINIÓN   #22 Contrarian Flip   - "Todo el mundo ha rebajado. Yo no."   [guion 2]
DOM 6   20:00  REEL      OFERTA    #14 The Callout       - "Amigo invisible. Resuelto."          [guion 3]
```

### Semana 2 (7–13 dic) · romper objeciones

```
LUN 7   -      solo interacción
MAR 8   20:00  REEL      OPINIÓN   #12 The Objection     - "Es demasiado bonita para encenderla." Vale: también la hago sin mecha.
JUE 10  19:30  CARRUSEL  ENSEÑAR        Mesa de Navidad con 3 piezas                           [carrusel 2]
SÁB 12  20:00  REEL      REVEAL    #13 Before And After  - puerta vacía, corte, puerta con corona. Sin voz, solo el corte.
DOM 13  20:00  REEL      HISTORIA  #21 Mid-Sentence      - {{tu historia real}}
```

### Semana 3 (14–20 dic) · fecha límite de envíos

```
LUN 14  20:00  REEL      URGENCIA  #19 The Deadline      - "Para Navidad, pídelo antes del {{fecha}}."  [guion 4]
MIÉ 16  20:00  REEL      ENSEÑAR   #11 Numbered + Favourite - "4 regalos pequeños. El cuarto es el que nadie espera: una seta."
VIE 18  19:30  CARRUSEL  OFERTA         Cómo comprar en 5 pasos (los mismos de tu web)
DOM 20  20:00  REEL      URGENCIA  #10 If This, Then Watch - "Si estás en Barcelona o Premià y no tienes regalo, llego hasta el 24."
```

### Semana 4 (21–27 dic) · Navidad, ritmo bajo

```
MAR 22  20:00  REEL      PRUEBA    #18 Cold Open Demo    - empaquetando los últimos pedidos, sin hablar
JUE 24  -      solo stories: "gracias", entregas en mano del día
VIE 25 a DOM 27  descanso
```

### Semana 5 (28 dic – 6 ene) · Reyes

```
LUN 28  20:00  REEL      URGENCIA  #19 The Deadline      - "Para Reyes, pídelo antes del {{fecha Reyes}}."
MIÉ 30  19:30  CARRUSEL  ENSEÑAR        Un regalo para cada persona (madre, amigo invisible, la que lo tiene todo, la que no enciende velas)
SÁB 2   20:00  REEL      URGENCIA  #10                   - "Si estás en Barcelona o Premià, aún llego antes de Reyes."
MAR 5   -      stories con cuenta atrás + entregas en mano
MIÉ 6   19:30  FOTO      CIERRE         Una foto de las piezas que han salido. Caption tipo B: qué viene en 2027.
```

---

## Reels

Notas de las herramientas, para que sepas cómo se han revisado:

- `beats.py` (tiempos): los cuatro guiones duran entre 20 y 27 segundos. Cada frase tarda 4 segundos o menos y la última línea repite una palabra del hook para que el reel enganche en bucle.
- `hookscore.py` (puntuación del hook): está hecho para inglés. No reconoce "tú", "euros" ni palabras con tilde, así que las notas en español salen bajas y no son fiables. He revisado yo los cinco criterios: hook corto, algo concreto, algo en juego, la idea al principio y hablar a una persona.
- Reglas de rodaje: movimiento en el primer fotograma (tu mano, no una cara quieta). Cambia de plano en cada línea. Texto en pantalla dentro de la zona segura: en 1080×1920, nada por encima de y=230 ni por debajo de y=1440, y deja libres los 230 px de la derecha. Subtítulos siempre, porque la mayoría lo ve sin sonido.

### Guion 1 · Piña o vela · MAR 1 dic · fórmula #24

```
0:00  ¿Piña de bosque o vela?
      Mira bien.
      Esta la cogí en la sierra.
      Esta la hice yo, con cera de soja.
      Le pongo mica para que brille con la luz.
      En la mesa de Navidad, nadie las distingue.
      Con aroma o sin aroma, tú eliges.
      Comenta PIÑA y te mando los colores.
0:22  ¿Ya sabes cuál era la vela?
```

Texto en pantalla: `¿piña o vela?` (0:00) · `cera de soja` (0:06) · `comenta PIÑA` (0:18)

Plano de apertura: las dos piñas juntas sobre la mesa y tu mano girándolas. Pon la vela a la derecha, porque el caption lo dice.

Caption (tipo A: el reel ya engancha, el caption pide y da contexto):

```
Comenta PIÑA y te mando los colores que quedan. Sí, la de la derecha es la vela.

Piñas serranillas: velas artesanas de cera de soja, hechas a mano una a una. Con mica para que brillen con la luz, como una piña de verdad en la mesa de Navidad.

Con aroma o sin aroma. Puedes encenderla o dejarla de decoración, las dos cosas funcionan.

Hago entrega en mano en Barcelona y Premià de Mar, y envío a toda la península. Si buscas regalos de Navidad que no parezcan comprados con prisa, empieza por aquí.

#velasartesanas #decoracionnavidena #regalosdenavidad
```

### Guion 2 · "Yo no rebajo" · SÁB 5 dic · fórmula #22

Sale una semana después del Black Friday, cuando todo el mundo ya ha visto cien descuentos.

```
0:00  Todo el mundo ha rebajado. Yo no.
      Esta piña sale de un molde. Una a una.
      Cera de soja y polvo de mica.
      El color lo mezclo a ojo.
      Por eso no hay 2 iguales.
      ¿Hacerla más rápido?
      Entonces ya no es esta piña.
      Te la llevo en mano a Barcelona o Premià.
      Escríbeme PIÑA y te digo qué colores quedan.
0:23  Todo el mundo ha rebajado. Esta piña, no.
```

Texto en pantalla: `0% rebajas` (0:00) · `una a una` (0:04) · `no hay 2 iguales` (0:10) · `en mano` (0:16) · `escribe PIÑA` (0:19)

Plano de apertura: tu mano sacando la piña del molde.

Caption (tipo A):

```
Escríbeme PIÑA y te digo qué colores me quedan. Aquí no ha habido rebajas, hay piezas únicas.

Hago velas artesanas de cera de soja a mano, con polvo de mica y el color mezclado a ojo. Por eso ninguna piña sale igual, y por eso son buenos regalos de Navidad.

Vienen con una bandeja metálica de base mientras queden.

Entrega en mano en Barcelona y Premià, y envío a toda la península.

#velasartesanas #regalosdenavidad #premiademar
```

### Guion 3 · Amigo invisible · DOM 6 dic · fórmula #14

```
0:00  Amigo invisible. Resuelto.
      5 moras de cera de soja.
      Con aroma y con mecha.
      Cada una de un color.
      ¿No quieres que las enciendan?
      También las hago sin mecha.
      En Barcelona o Premià te las doy en mano.
      Al resto de la península, te las envío.
      Escríbeme MORAS, que los lotes se acaban.
0:22  Amigo invisible, resuelto.
```

Texto en pantalla: `amigo invisible` · `5 moras` · `también sin mecha` · `escribe MORAS`

Plano de apertura: las 5 moras cayendo de tu mano a la mesa.

Caption (tipo A):

```
Escríbeme MORAS y te aparto un lote para el amigo invisible.

Lote de 5 moras silvestres, velas artesanas de cera de soja, con aroma y con mecha, cada una de un color. Si prefieres que no se enciendan, también las hago sin mecha.

En Barcelona y Premià te las doy en mano. Al resto de la península te las envío.

Los lotes son cortos porque las hago a mano, así que cuando se acaban, se acaban. Si buscas regalos de Navidad pequeños para el amigo invisible, este es el lote.

#amigoinvisible #velasartesanas #regalosdenavidad
```

### Guion 4 · Fecha límite · LUN 14 dic · fórmula #19

```
0:00  Para Navidad, pídelo antes del {{fecha}}.
      Después no te aseguro el envío.
      Lo hago todo yo. Pieza a pieza.
      Un encargo personalizado tarda más.
      Si quieres un color concreto, pídelo ya.
      Fuera de plazo, entrega en mano.
      Barcelona y Premià, hasta el 24.
      Escríbeme NAVIDAD y miramos qué llega.
0:23  Para Navidad, el {{fecha}} es el último día.
```

Texto en pantalla: `último día: {{fecha}}` · `hecho a mano = tarda` · `en mano hasta el 24` · `escribe NAVIDAD`

Plano de apertura: tu mano tachando la fecha en un calendario o en un papel.

Para Reyes (LUN 28 dic) reutilizas este mismo guion: cambias "Navidad" por "Reyes", "el 24" por "el 5" y NAVIDAD por REYES.

Caption (tipo A):

```
Escríbeme NAVIDAD antes del {{fecha}} si lo quieres en casa antes del 25.

Todo lo de llumvre lo hago yo a mano: velas artesanas de cera de soja (rocas, piñas, setas y moras), coronas y guirnaldas. Los encargos personalizados llevan más tiempo, así que si quieres un color concreto, mejor pídelo ya.

Después del {{fecha}} ya no te puedo asegurar el envío a península. La entrega en mano en Barcelona y Premià de Mar sigue hasta el 24.

Si todavía te faltan regalos de Navidad, escríbeme y miramos qué llega a tiempo.

#regalosdenavidad #velasartesanas #coronasdenavidad
```

Revisión de los captions con `caption.py`: todos pasan en longitud, primera línea, hashtags, enlaces y emojis, y los tres términos de búsqueda ("velas artesanas", "cera de soja", "regalos de navidad") aparecen en todos. Llevan 3 hashtags: el máximo de Instagram son 5, pero el humanizador marca 5 como "muro". El linter avisa de "sin llamada a la acción", pero es un falso aviso: solo reconoce verbos en inglés. "Escríbeme PIÑA" es la petición.

---

## Carruseles

Formato 1080×1350. Usa el azul de tu web (`#1a1aa6`) como único color de acento, la tipografía en minúsculas como en la web, letra de 32 px como mínimo y @llumvre pequeño en la esquina de cada slide. Los archivos los genero cuando me des el visto bueno al texto.

### Carrusel 1 · Catálogo de Navidad · JUE 3 dic

```
1  PORTADA   7 regalos, ninguno repetido
             todo hecho a mano, en cera de soja
2  POR QUÉ   cada pieza es única: el color se mezcla a ojo           2/9
3            piña         con o sin aroma. con bandeja metálica
4            moras        lote de 5, con o sin mecha
5            seta         por encargo, en el color que quieras
6            coronas      pequeña o mediana, con o sin lazo
7            guirnaldas   pequeña o grande
8            roca         pieza única, con base de pizarra
9  ACCIÓN    comenta CATÁLOGO y te paso colores y precios por DM
```

Alt text de la portada: "Velas artesanas de cera de soja con forma de piña, mora, seta y roca, junto a una corona y una guirnalda navideñas."

Caption (tipo B: aquí el caption sí tiene que enganchar, porque la portada ya ha gastado sus seis palabras):

```
7 regalos hechos a mano, y ninguno sale igual dos veces.

Son velas artesanas de cera de soja con forma de piña, mora, seta y roca, más coronas y guirnaldas. Todo hecho por mí, una pieza detrás de otra.

Desliza y elige. Si lo mandas al grupo de regalos de Navidad, ya tienes medio problema resuelto.

Comenta CATÁLOGO y te paso por DM los colores que me quedan.

#regalosdenavidad #velasartesanas #coronasdenavidad
```

### Carrusel 2 · Mesa de Navidad con 3 piezas · JUE 10 dic

```
1  PORTADA   mesa de navidad con 3 piezas
2  POR QUÉ   un centro de mesa no tiene que ser enorme              2/7
3  PASO 1    la base: una corona pequeña, plana en el centro
4  PASO 2    dentro, una piña. la vela queda a la altura justa
5  PASO 3    alrededor, 5 moras. sin mecha si no las vas a encender
6  RESUMEN   corona + piña + 5 moras. ya está.
7  ACCIÓN    guárdalo para cuando montes la mesa
```

Antes de publicarlo, comprueba que la piña cabe dentro de la corona pequeña. Si no cabe, usa la mediana.

---

## Stories

Cada día, de 3 a 5 historias. La pregunta o encuesta siempre en la 4.ª, no en la última: a la 7.ª ya no llega casi nadie. En el primer frame, siempre tu mano o tu cara; un texto sobre fondo de color se salta. Texto dentro de y=250 a y=1600.

### Secuencia de venta (una vez por semana, por ejemplo los miércoles)

```
1  [vídeo, tu mano vertiendo cera]     "hoy toca piñas verdes"
2  [la piña recién desmoldada]          "esta sale con el verde más oscuro que he hecho"
3  [las piezas del día en fila]         "me quedan {{N}} de este color"
4  [ENCUESTA]                           "¿la quieres con aroma o sin?"   con / sin
5  [foto con la piña en una mesa]       "responde y te cuento por DM cómo pedirla"
```

Después: contesta por DM a todas las personas que voten. Ese es todo el embudo, y funciona porque ellas han hablado primero.

### Ideas para el resto de días

- **Caja de preguntas** (semana 1): "¿Qué te frena de regalar una vela hecha a mano?" Las respuestas, tal y como las escriban, son hooks para reels con la fórmula #16.
- **Quiz** (semana 2): "¿De qué está hecha esta piña?" cera de soja / parafina / resina. Enseña la diferencia.
- **Cuenta atrás** (desde el 7 dic): "último día de envíos para Navidad". La gente puede suscribirse y le llega el aviso.
- **Cuenta atrás de Reyes** (desde el 28 dic).
- **Entregas en mano** (del 20 al 24 dic y del 2 al 5 ene): un frame por cada entrega en el que se vea el paquete o la calle, nunca la cara de nadie sin su permiso.
- **No compartas tu reel en stories sin decir nada.** Si lo enseñas, cuenta qué ha pasado en los comentarios.

---

## DMs (aquí sí van los precios)

Regla de ig-dm: la otra persona se mueve primero (comenta, vota o responde) y tú contestas. Nada de mensajes en frío a desconocidos. Puedes usar las respuestas automáticas de Instagram para las palabras clave, pero solo para eso.

### Cuando alguien comenta PIÑA, MORAS o CATÁLOGO

Manda lo prometido en el primer mensaje, sin pedir nada antes:

```
{nombre}, aquí tienes los colores de piña que me quedan: [fotos].
13 € sin aroma, 17 € con aroma.
¿Es para ti o para regalar?
```

```
{nombre}, te aparto un lote de 5 moras: [foto]. 14 €, con o sin mecha.
¿Te lo llevo en mano en Barcelona/Premià o te lo envío?
```

```
{nombre}, aquí tienes los precios: {{enlace precios}}.
Como todo es pieza única, dime cuál te gusta y te confirmo si la tengo.
```

### Cuando ya te ha dicho qué quiere (los 5 pasos de tu web, en dos mensajes)

```
La tengo. Con envío a {ciudad} son {precio + 5} €, o sin gastos de envío si te la doy en mano en Barcelona o Premià.
Si te va bien, te paso el enlace de PayPal.
```

### Seguimientos (solo si te había preguntado y luego no contesta)

Dos como máximo:

- **A los 4 días**, algo nuevo: "Acabo de desmoldar dos piñas en el verde que te gustaba, te paso foto por si quieres elegir."
- **A los 10 días**, cerrar: "No te escribo más con esto. Si para Reyes te sigue apeteciendo, aquí estoy."

Y ya está. Un tercer mensaje no vende y estropea la relación.

### Propuesta de colaboración (opcional)

Una tienda o floristería de Barcelona o del Maresme cuya cuenta ya sigas y en la que ya hayas comentado:

```
Llevo semanas viendo tus montajes de {algo concreto que hayan publicado}.
Se me ocurre un post a medias: tu {producto} con una corona y piñas de llumvre en la misma mesa, publicado en las dos cuentas.
Tú tienes la foto de Navidad hecha y yo las piezas, las llevo yo.
¿Te encaja la semana del 14?
```

---

## Ronda de interacción (20 min al día, antes de publicar)

Necesito tu lista. Ten 10 cuentas de este tipo:

- **5 de alcance**: cuentas con el público que quieres, por ejemplo de decoración, tiendas de regalo de Barcelona y el Maresme o mercadillos navideños. Comenta pronto, antes de que haya 200 comentarios.
- **3 iguales**: artesanas de tu tamaño (cerámica, velas, flor seca). Son las que te devuelven el comentario.
- **2 compradoras**: personas o tiendas que podrían comprarte o revenderte. Comenta durante semanas antes de escribirles por DM, y nunca vendas en un comentario.

Pásame las 10 y te escribo los comentarios con ig-comment.

---

## Lo que no se ha hecho

- No se ha publicado ni programado nada. Tú lo publicas o lo programas en Meta Business Suite.
- Los archivos de los carruseles no se han generado todavía; se hacen cuando apruebes el texto.
- Los reels que van en una sola línea en el calendario están pendientes de guion. Dime "escribe el del martes 8" y lo hago.
