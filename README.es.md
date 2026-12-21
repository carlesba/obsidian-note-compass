# Note Compass

[English](README.md) · **Español** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

Este manual es una traducción automática; la referencia es el README en inglés.

Note Compass ofrece selectores para navegar, editar propiedades, rellenar formularios y ejecutar tus propios comandos de tareas.

![El selector Establecer propiedades, con Guardar y cerrar y Cancelar arriba, los valores actuales de la nota marcados con una marca de verificación y más valores para añadir debajo](docs/images/set-properties.png)

## Instalación

Cuando Note Compass aparezca en el catálogo de complementos comunitarios, abre Ajustes → Complementos comunitarios → Buscar, busca "Note Compass", instálalo y actívalo.

Para instalarlo a mano, descarga `main.js`, `manifest.json` y `styles.css` de la última versión publicada en GitHub:

https://github.com/carlesba/obsidian-note-compass/releases/latest

Coloca los tres archivos en `<vault>/.obsidian/plugins/note-compass/`, recarga Obsidian y activa Note Compass en Ajustes → Complementos comunitarios.

Note Compass necesita Obsidian 1.13.0 o posterior y funciona tanto en escritorio como en móvil.

## Primeros pasos

Los comandos están pensados para usarse con el teclado, así que lo primero es asignar un atajo a cada uno. Abre Ajustes → Atajos de teclado, busca "Note Compass" y asigna teclas a "Navegación: Predeterminado", "Establecer propiedades" y "Rellenar formulario". También puedes ejecutarlos desde la paleta de comandos.

Un uso típico sería este. Abres la nota diaria de hoy y pulsas el atajo de "Navegación: Predeterminado" para pasar a la nota de ayer o a una nota que enlazaste desde ella. En una nota en la que estás trabajando, pulsas el atajo de "Establecer propiedades", escribes unas letras del nombre de una persona, la eliges y pulsas "Guardar y cerrar". Para las notas que creas a menudo, como las personas, añade un formulario en Ajustes → Note Compass → Formularios.

La configuración predeterminada incluye las cuatro listas de relación en el selector de navegación "Predeterminado" y un conjunto de propiedades habituales de casilla de verificación y de enlace en "Establecer propiedades". Abre Ajustes → Note Compass para desactivar lo que no uses y para apuntar las propiedades de enlace a tus propias carpetas y notas.

Añade un comando en Ajustes → Note Compass → Tareas, abre una nota con tareas pendientes y ejecuta "Procesar tareas abiertas". Intro prepara la finalización y `🏁 Terminar` guarda.

## Navegación

Un selector de navegación muestra notas a las que moverte. Al elegir una fila, la nota se abre en la pestaña activa, o en una pestaña nueva si no hay ninguna abierta.

Puedes crear varios selectores de navegación con nombre en Ajustes → Note Compass → Navegación, cada uno con sus propias listas. Cada uno aparece en la paleta de comandos como "Navegación: <nombre>", así que puedes darle su propio atajo. Una instalación nueva empieza con uno llamado "Predeterminado", y las listas guardadas antes de que existieran pasan a él sin cambios. "Elegir selector de navegación" pregunta "¿Qué selector de navegación abrir?", muestra todos los selectores activados y abre el que elijas.

![Un selector de navegación sobre una nota diaria, con el día anterior y el siguiente, sus enlaces salientes, una nota del mismo día, esta semana, este mes y este año, los proyectos activos y las personas](docs/images/jump-to-note.png)

Cada selector muestra las listas que configures en su página de los ajustes, en el orden que elijas. Cuatro de las listas disponibles dependen de la nota Markdown activa, y se omiten cuando el foco está en otra cosa o no hay ninguna pestaña abierta:

- Fechas adyacentes muestra las notas de fecha justo antes y después de la nota activa, para cada periodo: el día, la semana, el mes, el trimestre y el año anterior y siguiente, como en `📅 day 2024-03-06 (día siguiente - miércoles)` o `📅 day 2024-W09 (semana anterior - semana 9)`. Los periodos más cortos que la nota activa se omiten, así que una nota semanal no muestra días. En la página de la lista eliges qué entradas mostrar, en qué orden y si se ofrecen las que faltan.
- Enlaces salientes muestra las notas a las que enlaza la nota activa, incluidos los enlaces en propiedades.
- Enlaces entrantes muestra las notas que enlazan a la nota activa.
- Mismo día muestra las notas creadas el mismo día que la nota activa. Para una nota diaria usa la fecha de su nombre en lugar de la fecha en que se creó el archivo.

Las demás listas no dependen de la nota activa:

- Filtro muestra las notas que cumplen un conjunto de condiciones, como `status es active`, las notas con la etiqueta `#project`, las notas enlazadas desde tu revisión semanal o las notas de `work` modificadas en la última semana. Usa los campos y los operadores de Obsidian Bases, y las condiciones se pueden agrupar, como se explica en "Páginas de lista".
- Enlaza a una nota muestra las notas que enlazan a una nota elegida, en su texto o en una propiedad.
- Modificadas hoy muestra las notas cambiadas desde medianoche.
- Notas de fecha actuales muestra las notas de fecha de hoy, esta semana, este mes, este trimestre y este año, cada una de las que actives. Siguen el orden de la página de la lista, de hoy a este año si no lo cambias, en lugar de ordenarse por nombre, y cada fila indica de qué periodo se trata, como `esta semana - semana 10`. Una nota que todavía no existe aparece como `crear la nota de esta semana`, salvo que desactives "Mostrar notas que aún no existen", y al elegirla se crea y se abre como lo haría tu complemento de notas de fecha, con la misma plantilla: Date Compass, Periodic Notes, o el complemento principal Notas diarias para los días. Los periodos que vienen de los formatos personalizados empiezan como una nota vacía. Una propiedad de enlace con este origen solo ofrece las notas que existen.

Una nota aparece en cada lista que la contiene, en el orden de tus listas. La nota activa también aparece, en cada lista que la contiene, con ➡️ delante de su nombre, como en `🔅 ctx ➡️ 2024-03-05`; insertar enlaces al escribir y "Establecer propiedades" la siguen omitiendo, porque una nota nunca se enlaza a sí misma. Dentro de cada lista, las notas se ordenan por nombre. Si ninguna lista tiene notas, el comando muestra "No hay notas a las que ir." en lugar de abrir un selector vacío.

Cada fila empieza con el prefijo de su lista, que se muestra como un pequeño chip para que se distinga del nombre. Todos los chips de un selector comparten el ancho del más ancho, hasta unos doce caracteres, para que los nombres queden alineados, y una lista con color de prefijo tiñe sus chips. Una nota de fecha añade su periodo después del nombre: el día de la semana para una nota diaria, `semana N` para una nota semanal, `mes - <mes>` para una nota mensual y `año` para una nota anual.

Para abrir una nota en una pestaña nueva, pulsa ⌘↵ (Ctrl+Intro en Windows y Linux) sobre su fila, o haz ⌘-clic en ella. La pestaña nueva se une al grupo de la pestaña activa, así que las pestañas apiladas siguen apiladas en lugar de dividir el panel.

Para editar las propiedades de una nota sin abrirla, pulsa ⌥↵ (Alt+Intro) sobre su fila, o toca el icono de controles deslizantes al final de la fila, que aparece en la fila resaltada en escritorio y en todas las filas en el teléfono. Cualquiera de las dos opciones abre "Establecer propiedades" para esa nota en lugar de para la nota activa. Las filas que crearían una nota de fecha que falta no tienen icono. Escape, `🛑 Cancelar` y `🏁 Guardar y volver a la lista` en ese "Establecer propiedades" te devuelven a la lista de notas con lo que habías escrito, así que puedes editar varias notas seguidas.

Al escribir, las filas se filtran por coincidencia en orden. Una fila se mantiene cuando los caracteres que escribiste aparecen en ella en el mismo orden, sin distinguir mayúsculas y con cualquier cosa entre medias. El prefijo forma parte de la fila, así que escribir parte de un prefijo reduce el selector a esa lista.

Para insertar un enlace sin salir del editor, añade una fila con + en "Insertar enlaces al escribir", en Ajustes → Note Compass → Navegación. Cada fila une un selector de navegación con el activador que lo abre, así que puedes usar `@` para personas y `!` para proyectos. Al escribir un activador, como `@`, al principio de una línea o tras un espacio, las notas de ese selector aparecen en una lista bajo el cursor que se filtra igual que el selector. Intro, o tocar una fila, sustituye el activador y lo que escribiste por un enlace a la nota con el formato de enlace de Obsidian, y una nota de fecha que falta se crea antes. Espacio o Escape dejan el activador como texto. El activador puede tener varios caracteres, como `;;`, y la lista no se abre dentro de una palabra, como en una dirección de correo, ni dentro de código o del frontmatter.

### Notas de fecha

Una nota es una nota de fecha cuando está directamente en la carpeta configurada para su periodo y su nombre coincide exactamente con el formato de ese periodo. Hay cinco periodos, día, semana, mes, trimestre y año, y cada uno tiene su propia carpeta, su formato y su interruptor.

El ajuste "Origen de las notas de fecha", en la página principal de los ajustes, elige de dónde salen esos formatos. "Automático" usa el complemento Date Compass cuando está activado, después Periodic Notes, después el complemento principal Notas diarias y, por último, los formatos personalizados del propio complemento. Notas diarias solo cubre los días, así que los demás periodos vienen de Personalizado. Siempre que un periodo viene de Personalizado, un lápiz junto a "Origen de las notas de fecha" abre sus formatos, donde configuras la carpeta de cada periodo y su formato como formato de Moment:

https://momentjs.com/docs/#/displaying/format/

De forma predeterminada todos los periodos están en `on/`, como `2024-03-05`, `2024-W10`, `2024-03` y `2024`, y los trimestres, como `2024-Q1`, están desactivados.

## Establecer propiedades

"Establecer propiedades" edita las propiedades de la nota Markdown activa desde un único selector. Solo aparece en la paleta de comandos cuando hay una nota Markdown activa.

No se escribe nada mientras trabajas en el selector. Las dos primeras filas son siempre `🏁 Guardar y cerrar`, que escribe solo las propiedades que cambiaste, y `🛑 Cancelar`, que descarta todos los cambios. Escape hace lo mismo que Cancelar. ⌘↵, o Ctrl+Intro en Windows y Linux, guarda lo que lleves hasta ese momento y cierra el selector desde cualquier punto, incluido el selector propio de una propiedad.

A continuación aparecen los valores con los que se guardará la nota, cada uno marcado con `✓`: una fila por cada nota enlazada y una fila por cada casilla, texto, número o fecha, con su valor al lado. Un valor que cambiaste en esta sesión se marca además con `•`. Elegir un enlace ya establecido lo quita, de modo que una propiedad de enlaces pierde esa nota. Elegir un texto, número o fecha ya establecido abre su propio selector, y una casilla ya establecida hace lo que indique el ajuste "Comportamiento de las casillas".

Debajo de los valores establecidos, cada propiedad activada ofrece lo que puede añadir, en el orden de tus ajustes:

- Una propiedad de enlace o de enlaces muestra las notas de su origen que todavía no están establecidas, primero las modificadas más recientemente. Elegir una la añade a una propiedad de enlaces, o sustituye la nota que tiene una propiedad de enlace. Los enlaces se guardan como una lista, como `["[[Alice]]", "[[Bob]]"]`, y se conservan los enlaces que la propiedad ya tiene aunque su origen no los ofrezca.
- Una propiedad de texto, número, fecha o fecha y hora que no está establecida muestra una fila con su nombre, que abre su propio selector. Los valores que ya existen en la bóveda se ofrecen allí, no aquí.
- Una propiedad de texto o de número muestra también aquí los valores predefinidos que tienen activado el interruptor del menú principal, para fijar el valor con una sola elección.
- Una propiedad de texto ofrece además `✏️ <propiedad>: usar "<lo que escribiste>"` cuando escribes algo que no es uno de esos valores predefinidos.
- Una casilla que no está establecida muestra una fila con su nombre. De forma predeterminada abre su propio selector. Con "Alternar entre true y sin valor", elegirla la pone en `true`, y elegirla de nuevo mientras vale `true` la borra. Con "Recorrer true, false y sin valor", cada elección la avanza un paso: de sin valor a `true`, luego a `false` y de nuevo a sin valor.

Sin nada escrito, cada propiedad muestra como máximo cinco valores, seguidos de `… N más, escribe para filtrar`, que escribe por ti el prefijo de la propiedad. En cuanto escribes, se muestran todas las filas que coinciden. Después de elegir un valor, el selector se vuelve a abrir con el filtro vacío, de modo que `🏁 Guardar y cerrar` vuelve a estar arriba y el valor que acabas de elegir aparece debajo como establecido.

![Establecer propiedades después de escribir "joan": Joan Puig ya está establecido y marcado como cambiado, y la propiedad status ofrece usar "joan" como valor nuevo](docs/images/set-properties-search.png)

Una fila en modo "Varias propiedades" escribe varias propiedades con una sola elección, como `status: done`, `archived: true` y sin `active`. Sus valores se fijan en su página de propiedad, así que el selector nunca los pregunta. La fila es una sola opción del selector, con su "Nombre" o, si está vacío, un resumen de sus valores como `status done, archived ✓, active borrada`, con cada propiedad en el color normal y su valor atenuado. Mientras la nota no tiene todos esos valores, la fila aparece entre los valores para añadir, y elegirla los aplica todos a la vez y vuelve a abrir el selector con el filtro vacío. Cuando la nota ya los tiene todos, la fila aparece entre los valores establecidos marcada con `✓`, y con `•` si no los tenía al abrir el selector, y elegirla no cambia nada. Un valor de enlaces añade su nota y conserva los demás enlaces, un valor de enlace sustituye la nota y un valor borrado quita la propiedad. Hoy y Ahora se calculan al abrir el selector. La fila es todo o nada: solo cuenta como establecida cuando se cumplen todos sus valores, y no se escribe nada hasta que guardas.

El selector propio de una propiedad marca su valor actual con `✓` y termina con `🗑️ Borrar`, que quita la propiedad, o la deja vacía si "Quitar cuando esté vacía" está desactivado. Escape vuelve al selector principal sin cambiar esa propiedad, y los cambios que ya hiciste allí se conservan.

- Una casilla ofrece `true` y `false`.
- Un texto ofrece `✏️ Usar "<lo que escribiste>"` para un valor nuevo, luego sus valores predefinidos y después los demás valores que la propiedad ya tiene en la bóveda, primero los más usados, con cuántas veces se usa cada uno.
- Un número ofrece `✏️ Usar "<lo que escribiste>"` para un número, luego sus valores predefinidos y después los demás números que la propiedad ya tiene en la bóveda, primero los más usados.
- Una fecha ofrece "Usar" para una fecha escrita como `YYYYMMDD` o `YYYY-MM-DD`, luego Hoy, Mañana, El próximo lunes y En una semana, y se guarda como `YYYY-MM-DD`.
- Una fecha y hora ofrece "Usar" para `YYYYMMDDHHmm`, `YYYYMMDD HHmm`, `YYYY-MM-DD HH:mm` o `YYYY-MM-DDTHH:mm`, luego Ahora, y se guarda como `YYYY-MM-DDTHH:mm`.

![El selector de valores de una propiedad de fecha, con Hoy, Mañana, El próximo lunes, En una semana y Borrar](docs/images/set-properties-date.png)

Las propiedades de enlace nunca ofrecen la nota activa ni las notas de las carpetas excluidas de la propiedad. Para ocultar notas como las archivadas, usa un origen de filtro con un grupo "Ninguno de los siguientes son verdaderos" que contenga `archived es verdadero`. El selector solo enlaza notas que ya existen, así que para enlazar una nota nueva, créala primero con un formulario.

## Formularios

Un formulario crea una nota nueva a partir de unas pocas preguntas, como una entrada de un registro de lectura que pregunta por el libro y su autor, o una nota de reunión que pregunta por el tema y las personas. Los formularios se definen en Ajustes → Note Compass → Formularios. "Rellenar formulario" lista tus formularios activados y ejecuta el que elijas, y cada formulario activado es además un comando propio, con el nombre del formulario, para que puedas asignarle un atajo. Como los demás comandos, funciona con o sin una nota activa. Si no hay formularios, "Rellenar formulario" muestra "Aún no hay formularios. Añade uno en Ajustes → Note Compass → Formularios."

Un formulario hace una pregunta por cada campo preguntado, en el orden de su lista "Campos". Escape vuelve a la pregunta anterior, y Escape en la primera pregunta cierra el formulario sin crear ninguna nota. Las respuestas que ya diste se conservan al volver atrás y se muestran con una marca de verificación.

Tras la última pregunta se abre un resumen. Su primera fila es `✅ Crear "<nombre>"`, con el nombre de la nota calculado a partir de tus respuestas; después hay una fila por campo con el valor que recibirá, u `omitido`, y al final `🛑 Cancelar`. Al elegir un campo preguntado se vuelve a abrir su pregunta y, cuando la respondes, se vuelve al resumen. Escape en el resumen vuelve a la última pregunta, o cierra el formulario si no hace ninguna pregunta. ⌘↵, o Ctrl+Intro en Windows y Linux, crea la nota desde cualquier pregunta en cuanto todas las preguntas obligatorias tienen respuesta.

La nota va a la "Carpeta" del formulario o, si está vacía, adonde Obsidian coloca las notas nuevas. Si ya existe allí una nota con ese nombre, sin distinguir mayúsculas, la nueva recibe un número, como en `Dune 2`. Primero se escribe el texto de la nota y después sus propiedades, en el orden de los campos. Luego Note Compass indica dónde se creó la nota, como en `Se creó "Dune" en reading.`, y la abre salvo que "Abrir la nota después de crearla" esté desactivado.

### Páginas de formulario

La página de un formulario tiene:

- "Activado", que ofrece el formulario en "Rellenar formulario" y como comando.
- "Nombre", que se muestra en "Rellenar formulario" y como nombre del comando.
- "Nombre de la nota", el patrón del nombre de la nota nueva, como `{{date:YYMMDDHHmm}} {{book}}`. Los espacios repetidos por un marcador vacío se reducen a uno, y un nombre que queda vacío o con caracteres que Obsidian no puede usar en un nombre de archivo se rechaza con un mensaje, y te quedas en el resumen.
- "Contenido de la nota", el texto de la nota nueva, con los mismos marcadores.
- "Carpeta", adonde van las notas nuevas.
- "Abrir la nota después de crearla", activado de forma predeterminada.
- "Campos", los valores que el formulario rellena o pregunta. Su orden es el orden de las preguntas.

La lista de campos funciona como las demás listas de los ajustes: arrastra el asa para reordenar, el icono de copiar duplica un campo justo debajo, la cruz elimina un campo y el `+` de la cabecera añade uno. El `+` abre un selector con búsqueda, "¿Qué campo añadir?", con dos grupos: "Personalizados", tus campos personalizados en el orden de su lista, e "Integrados". Entre los integrados, "Campo vacío" añade un campo de texto preguntado vacío, mientras que "Fecha", "Hora", "Marca de tiempo" y "Marca de tiempo ISO" añaden un campo fijo que toma su valor al crear la nota, con la clave `date`, `time`, `timestamp` o `iso-timestamp` y el formato `YYYY-MM-DD`, `HH:mm`, `YYYY-MM-DDTHH:mm` o ISO 8601. Cada uno muestra lo que escribiría en este momento, y una clave que ya está en uso recibe un número, como en `timestamp-2`. "Confirmar fecha de la entrada" y "Confirmar hora de la entrada" añaden variables preguntadas `entry-date` y `entry-time`; puedes usar ambas. Su fila muestra lo que confirman en lugar de una clave, y su editor explica que sustituyen la hora de creación. "Bloque condicional" añade un bloque, y no se ofrece desde el `+` de dentro de un bloque. Si "Pregunta" está vacía, el texto de ejemplo del editor y la pregunta al ejecutar usan "Confirmar fecha de la entrada", "Confirmar hora de la entrada" o "Confirmar fecha y hora de la entrada". Una pregunta personalizada sustituye ese texto; la opción de conservar sigue mostrando la marca de tiempo.

Un campo personalizado es una plantilla que defines una sola vez en la lista "Campos personalizados", debajo de la lista de formularios en Ajustes → Note Compass → Formularios, como un `rating` con sus cinco opciones o una lista `people` que se responde con tus notas de personas. La lista funciona como la lista "Campos" de un formulario, y su editor es el mismo que el de un campo con una fila "Nombre" delante: el nombre que se muestra en el selector, que si está vacío es la clave. Al elegirlo en el selector se inserta una copia independiente en el formulario, que desde entonces se edita allí como cualquier otro campo; editar o eliminar después el campo personalizado no cambia ningún formulario, y eliminarlo solo lo quita del selector. Una clave que el formulario ya tiene se conserva, porque las claves pueden repetirse. En sus valores fijos y opciones, `@` ofrece `today`, `tomorrow`, `yesterday`, `date`, `time` y su propia clave.

Las confirmaciones usan texto compacto: `YYYYMMDD` para la fecha y `HHmm` para la hora. Las opciones de debajo muestran `YYYY-MM-DD HH:mm` completo; Intro conserva el valor mostrado. Cambiar la fecha conserva la hora y cambiar la hora conserva la fecha, también tras editar ambas en la revisión final. La fecha y hora combinadas se usan en `{{date}}`, `{{time}}`, el nombre y los campos fijos «Al crear». Los campos guardados con esta opción siguen funcionando; los de fecha y hora cambian el instante completo. Solo se avisa si dos campos cambian la misma parte. Cada fila muestra la clave del campo, seguida de pequeñas insignias que indican dónde se guarda, su modo y su tipo, como en `book` `variable` `preguntar` `texto`. Las insignias de propiedad son azules y las de variable son moradas. Haz clic en la fila o en su flecha para editar el campo justo debajo, y vuelve a hacer clic para cerrarlo. Solo hay un campo abierto a la vez, y un campo nuevo se abre directamente.

El nombre, el contenido, los valores de texto fijos y los elementos de las listas entienden estos marcadores:

- `{{date}}` y `{{time}}` son el momento en que empezó el formulario, con los formatos configurados en el complemento principal Plantillas. `{{date:FORMAT}}` y `{{time:FORMAT}}` usan el formato indicado.
- `{{key}}` es el valor del campo llamado `key`. Las listas se unen con comas, y un campo omitido queda vacío.
- `{{key:FORMAT}}` da formato a un campo de fecha u hora con el formato indicado, como `{{started:dddd}}`.
- `{{title}}`, solo en el contenido, es el nombre de la nota nueva.
- `{{today}}`, `{{tomorrow}}` y `{{yesterday}}` son la fecha de la entrada, el día siguiente y el día anterior, en el formato de las notas diarias de la fuente de Date notes, o `YYYY-MM-DD` si no hay ninguno. `{{today:FORMAT}}` usa el formato indicado, y un campo llamado `today` gana al marcador.
- Un marcador dentro de un enlace, como `[[{{today}}]]`, enlaza la nota que nombra, así que se convierte en `[[2026-10-31]]`.

Cualquier otro marcador se deja tal cual.

En esas entradas, escribe `@` al principio o después de un espacio, `[` o `(` para abrir un menú con los marcadores que conoce el formulario, filtrado por lo que escribas después de la `@`: `today`, `tomorrow` y `yesterday` con la fecha que escribirían ahora, cada clave del formulario, incluidas las de los bloques condicionales, `date`, `time` y, en el contenido, `title`. Cada entrada aparece dos veces, tal cual, como `today`, y como enlace, como `[[today]]`. Al elegir una, la `@` y lo escrito se sustituyen por una píldora: un bloque único que el cursor salta y que Retroceso o Suprimir eliminan entero. Escape cierra el menú y conserva el texto. Un marcador escrito o pegado a mano, como `{{book}}`, también se muestra como píldora, `[[{{book}}]]` como una sola píldora de enlace, y una clave que el formulario no tiene se dibuja con borde discontinuo y se deja tal cual. Los ajustes guardan texto plano con `{{…}}`; las píldoras son solo cómo lo muestran las entradas.

### Campos

Cada campo tiene "Clave", "Se guarda como", "Lo rellena", "Pregunta" en los campos preguntados, "Tipo de dato" y, en los textos, números y listas preguntados, "Origen". "Clave" es el nombre de la propiedad o de la variable, que se usa como `{{key}}` en ambos casos. "Se guarda como" es "Propiedad", el valor predeterminado, para escribir el valor en las propiedades de la nota nueva con su clave, o "Variable" para un valor que solo rellena marcadores en el nombre y el contenido y nunca se escribe. "Lo rellena" es "Valor fijo" o "Pregunta". "Tipo de dato" es lo que se escribe: texto, número, casilla de verificación, lista, fecha, hora o fecha y hora. "Origen" es de dónde sale la respuesta: "Texto escrito", "Opciones fijas" o "Notas".

Un campo fijo puede ser texto, número, casilla de verificación, lista, fecha, hora o fecha y hora. Un número solo admite números, y una casilla tiene un interruptor. Una lista tiene un cuadro donde cada elemento aparece como un chip: escribe un elemento y pulsa Intro para añadirlo, y usa su × para quitarlo. Los elementos pueden ser enlaces, así que `[[Books]]` y `[[Reading]]` escriben `categories: ["[[Books]]", "[[Reading]]"]`, que es como un formulario enlaza sus notas con otras notas. En un valor de texto fijo o en el cuadro de la lista, escribir `[[` sugiere las notas de la bóveda, y elegir una escribe su enlace, como `[[Books]]`, con la carpeta solo cuando dos notas comparten el nombre. En el cuadro de la lista, el enlace elegido se convierte en un chip al momento. Un valor de texto fijo y cada elemento de una lista también pueden componerse con los demás campos del formulario y con la fecha, con los mismos marcadores que el nombre de la nota, en cualquier orden: una lista `dates` con el elemento `[[today]]` escribe `dates: ["[[2026-10-31]]"]` y enlaza la nota nueva con la nota diaria de hoy, y un texto `summary` con `{{book}} rated {{rating}}` escribe `Dune rated 4`. Un elemento que queda vacío o como `[[]]` porque su campo se omitió se descarta, un texto que queda vacío no se escribe, y las condiciones de los bloques comparan el valor ya compuesto.

Un campo preguntado puede ser texto, número, casilla de verificación, lista, fecha, hora o fecha y hora. "Pregunta" es el texto que se muestra, y, si está vacía, la etiqueta de confirmación para las variables de confirmación de entrada o la clave para los demás campos. "Opcional" pone `⏭️ Omitir` en primer lugar en la pregunta; una propiedad omitida no se escribe en absoluto, y una variable omitida queda vacía. Con "Texto escrito", el origen predeterminado, una pregunta de texto o número acepta cualquier cosa que escribas, y una propiedad ofrece además los valores que ya tiene en la bóveda; una lista añade cada elemento que escribes o eliges, marcado con una marca de verificación, hasta que eliges `🏁 Listo`. Las casillas, fechas y horas no tienen origen.

"Opciones fijas" muestra una lista de "Opciones", cada una con un valor y una etiqueta opcional. El `+` de la cabecera de "Opciones" añade una, la cruz quita una, y arrastrar el asa de una opción la reordena. La pregunta muestra la etiqueta, o el valor si no la tiene, y la nota recibe el valor: un número lo escribe como número, así que una opción con el valor `4` y la etiqueta `4 · Genial` escribe el número 4, y una lista escribe los valores elegidos como elementos. Un valor puede llevar marcadores escritos con `@`, como `[[{{today}}]]`, que se rellenan al ejecutar el formulario. "Notas" ofrece las notas de un origen "Notas de", que se elige como una lista de un selector de navegación: un filtro, las notas que enlazan a una nota, las modificadas hoy, o las enlazadas desde, las que enlazan a o las del mismo día de la nota activa. La nota recibe el enlace de la nota elegida, como `[[Dune]]`; un texto escribe un enlace y una lista escribe los enlaces de todas las notas elegidas. En el nombre y el contenido, `{{key}}` es el nombre de la nota sin corchetes y `[[{{key}}]]` la enlaza. Al cambiar el tipo de dato a uno que no admite el origen, el origen vuelve a "Texto escrito".

Los campos de fecha, hora y fecha y hora tienen "Formato": `YYYY-MM-DD`, `HH:mm`, `YYYY-MM-DDTHH:mm`, ISO 8601 o un formato personalizado de Moment.js. Uno fijo toma su "Valor" de "Al crear", el momento en que empezó el formulario, de "En una fecha fija", una fecha que escribes debajo, o de "Del campo …", el valor de otro campo de fecha u hora del formulario. Una fecha fija se escribe con dígitos, `YYYYMMDD` para una fecha, `HHmm` para una hora y `YYYYMMDDHHmm` para una fecha y hora, o con guiones y dos puntos, y la línea de debajo muestra cómo se ha leído, como `✓ Mon 30 Oct 2028, 09:00`. Así, una sola hora preguntada puede alimentar varias propiedades, como un `day` con `YYYY-MM-DD` y un `timestamp` con ISO 8601. Si se omite el campo del que viene, también se omite. Uno preguntado ofrece "Ahora", y una fecha ofrece además "Hoy", "Mañana", "El próximo lunes" y "En una semana". También puedes escribir `20240311`, `2024-03-11`, `0930`, `09:30`, `202403110930` o `20240311 0930`, como en los selectores de fecha de "Establecer propiedades". Una hora es esa hora de hoy.

Un bloque agrupa campos que el formulario solo usa cuando una respuesta anterior coincide, por ejemplo preguntar las páginas solo si la nota es de un libro. "Bloque condicional" en el menú `+` de "Campos" añade uno vacío al final, y el `+` de la parte inferior de un bloque añade un campo dentro. Arrastra un campo entre la cabecera de un bloque y su fila inferior para meterlo, y sácalo arrastrándolo fuera; arrastrar la cabecera mueve todo el bloque, que no puede ir dentro de otro. Borrar un bloque conserva sus campos en la lista. Haz clic en la cabecera para editar sus condiciones: cada una elige un campo de encima del bloque, una comprobación como "es", "contiene", "=", "antes de" o "no está vacío" según el tipo del campo y, casi siempre, un valor; un campo con opciones fijas las ofrece como valor, y una fecha u hora se escribe como `YYYYMMDD`, `HHmm` o `YYYYMMDDHHmm`. Las comprobaciones usan las mismas palabras que los filtros, y una casilla de verificación conserva "es verdadero" y "es falso". Las condiciones guardadas por versiones anteriores con "tiene valor", "no tiene valor", "tiene el elemento" o "no tiene el elemento" se abren con "no está vacío", "está vacío", "contiene" o "no contiene", y funcionan como antes. El bloque solo se usa cuando se cumplen todas sus condiciones. Si no se usa, sus preguntas no se hacen, sus campos no aparecen en el resumen, no se escriben y sus marcadores quedan vacíos. Varios campos pueden compartir clave, como un `categories` en cada uno de dos bloques: gana el último campo con valor, y un campo omitido no borra el valor de uno anterior.

Un campo sin clave, unas opciones fijas sin ninguna opción, un origen de notas sin su nota o carpeta, o una fecha tomada de un campo que no es una fecha muestran un aviso en la fila del campo y en el formulario. Un bloque sin condiciones o sin campos, una condición sin campo o sin valor, una condición sobre un campo que no está encima del bloque o una que no se aplica al tipo de su campo muestran un aviso en la fila del bloque y en el formulario. Un formulario que esta versión de Note Compass no puede leer se queda en la lista desactivado, con un aviso y sin lápiz, como una lista ilegible, y su configuración guardada se conserva hasta que lo eliminas. Un campo personalizado ilegible se queda en su lista con un aviso y sin icono de copiar, no se ofrece en el selector `+` y conserva su configuración hasta que lo eliminas.

## Comandos de tareas

Procesa las tareas de la nota Markdown activa con comandos de la paleta que defines tú.

### Primeros pasos

Añade un comando con `+` en Ajustes → Note Compass → Tareas y dale un nombre. Abre una nota Markdown y ejecuta ese nombre desde la paleta de comandos; también puedes asignarle un atajo. Solo se ofrecen comandos activados con al menos una acción. Si ninguna tarea coincide, aparece un aviso en vez de un selector vacío.

![El selector de tareas sobre una nota diaria, con ⚡ Aplicar a las 5 tareas en primer lugar, las tareas pendientes debajo, y después 🏁 Terminar con su recuento de cambios y 🛑 Cancelar al final](docs/images/task-picker.png)

### Página del comando

| Ajuste | Qué hace |
| --- | --- |
| Activado | Ofrecer este comando de tareas como su propio comando. |
| Nombre | Se muestra como nombre del comando en la paleta de comandos. |
| Tareas que listar | Déjalo vacío para listar todas las tareas. |
| Tareas que omitir | Se omiten aunque estén listadas. Déjalo vacío para no omitir ninguna. |
| Modo por lotes | Prepara las acciones sin guardar hasta que termines o no queden tareas. Cancelar o Escape descarta todos los cambios pendientes. |
| Filas del selector | Arrastra `⚡ Aplicar a todas`, Tareas y `🏁 Terminar · 🛑 Cancelar` al orden en que las muestra el selector; la fila superior queda seleccionada al abrirlo. El interruptor de `⚡ Aplicar a todas` la activa. `🏁 Terminar · 🛑 Cancelar` solo aparece en modo por lotes. |
| Teclas | Asigna Intro, Cmd+Intro (Ctrl+Intro en Windows y Linux), Alt+Intro o Shift+Intro a una acción, a "Mostrar el menú de acciones" o, en modo por lotes, a `🏁 Terminar`. Añade con `+` y elimina con ×. Cada tecla aparece una sola vez; una tecla sin entrada abre el menú de acciones, así que con la lista vacía cualquier tecla lo abre. Al borrar una acción se quitan sus teclas. |

"Añadir estado" ofrece Pendiente `[ ]`, Completada `[x]`, Cancelada `[-]`, Migrada `[>]`, Programada `[<]`, En curso `[/]` y "Personalizado…". Para uno personalizado, escribe un carácter y pulsa Intro. La × de una píldora lo elimina. Se distinguen mayúsculas y minúsculas; las exclusiones tienen prioridad.

Las filas de Formularios y Tareas muestran solo el nombre; la segunda línea aparece únicamente para avisos, no para un resumen de la configuración.
Un comando ilegible se conserva desactivado con un aviso hasta que lo eliminas.

### Acciones

Cada acción tiene "Etiqueta", un tipo de "Acción" y un "Estado" de un carácter. Usa `+` para añadirla, arrastra para reordenar, copia para duplicar y × para eliminar; haz clic en una fila para editarla debajo.

#### Cambiar estado

Cambia el carácter de la casilla original. "Fecha de finalización" puede añadir un sufijo:

| Fecha de finalización | Texto añadido |
| --- | --- |
| Desactivada | Nada. |
| Fecha | ` ✅ 2028-10-30` |
| Fecha como enlace | ` ✅ [[2028-10-30]]` |
| Fecha y hora | ` ✅ 2028-10-30 09:00` |

Los ejemplos usan el formato diario de "Notas de fecha"; la fecha es hoy, no la de la nota original. La fecha y hora añade el formato de hora del complemento principal Plantillas. Un enlace de fecha no crea su nota.

#### Copiar a una nota

Añade una tarea abierta `[ ]` al final de otra nota y cambia "Estado" en la original. Solo copia la línea de la tarea, no las subtareas ni las líneas de continuación; no copia la sangría ni los prefijos de cita.

- "Destinos" abre una página independiente: añade con `+`, arrastra para reordenar y elimina con ×. La flecha de vuelta abre el comando.
- El prefijo y sufijo de la tarea copiada se aplican literalmente solo al cuerpo de la copia, antes del identificador de bloque y del enlace al origen. Incluye los espacios; están vacíos por defecto y funcionan tanto al instante como por lotes.
- "Enlazar el destino" añade ` → [[destino]]` a la original; "Enlazar el origen" añade ` ← [[origen]]` a la copia.
- Los periodos se cuentan desde hoy, no desde la fecha de la nota, y usan los periodos activados, carpetas y formatos de "Notas de fecha". Un destino disponible se ejecuta directamente; varios abren "¿A qué nota copiar?" en el orden configurado. Nunca se ofrece la nota original ni destinos duplicados.
- Las notas concretas inexistentes se omiten con un aviso. Si no queda ningún destino, no cambia nada.
- Las notas periódicas que faltan se crean al guardar. Si "Notas de fecha" usa Date Compass o Periodic Notes, primero se pide a ese complemento que cree la nota con su plantilla. Si su API no está disponible, falla o no crea la ruta esperada, se crea una nota vacía. Los demás orígenes, incluidas Notas diarias y Personalizado, empiezan vacíos antes de añadir la tarea.

![¿A qué nota copiar? para Migrar, que ofrece Mañana, Esta semana, La semana que viene marcada como nota nueva y Este mes, cada una con el nombre de su nota](docs/images/task-destinations.png)

### Selector y modo por lotes

![El menú de acciones, ¿Qué acción aplicar?, con ✅ Completar, 🚫 Cancelar, ➡️ Migrar y 📅 Programar](docs/images/task-actions.png)

- Escribe para filtrar el texto de las tareas, sin distinguir mayúsculas y con coincidencia en orden. Cada tecla de "Teclas" ejecuta lo que tiene asignado; cualquier otra tecla, o ⚙, abre todas las acciones.
- El interruptor `⚡ Aplicar a todas` de "Filas del selector" añade `⚡ Aplicar a las N tareas` cuando el selector muestra más de una tarea. Aplica a todas las tareas del selector, sea cual sea la búsqueda. Lo que escribes filtra todas las filas, también estas: escribir `ter` encuentra `🏁 Terminar`.
- Con "Modo por lotes" activado, cada elección queda pendiente y el selector vuelve a abrirse con las tareas restantes y la búsqueda vacía. `🏁 Terminar` · N cambios guarda todo. `🛑 Cancelar` o Escape en el selector de tareas descarta todo. Escape en el selector de acciones o destinos solo vuelve atrás y conserva los cambios pendientes.
- Procesar la última tarea termina automáticamente. Elegir `⚡ Aplicar a las N tareas` también termina de inmediato.
- Sin "Modo por lotes", una elección se guarda de inmediato y cierra el selector; Escape no la deshace. En ambos modos, las líneas originales modificadas desde que se abrió el selector se omiten con un aviso.

### Valores de un comando nuevo

Cada comando nuevo empieza con una configuración Bullet Journal llamada "Procesar tareas abiertas": activado, solo tareas Pendiente `[ ]`, sin exclusiones, "Modo por lotes" activado y "Filas del selector" en el orden `⚡ Aplicar a todas` (desactivada), Tareas, `🏁 Terminar · 🛑 Cancelar`. "Teclas" asigna Intro a "✅ Completar", así que Alt+Intro, Cmd+Intro y Shift+Intro abren el menú de acciones.

| Acción | Estado original | Otros ajustes |
| --- | --- | --- |
| ✅ Completar | `[x]` | Fecha de finalización Desactivada. |
| 🚫 Cancelar | `[-]` | Fecha de finalización Desactivada. |
| ➡️ Migrar | `[>]` | Mañana, Esta semana, La semana que viene, Este mes; Solo enlaza el destino. |
| 📅 Programar | `[<]` | El mes que viene, El trimestre que viene, El año que viene; Enlaza destino y origen. |

Estos destinos predeterminados solo se aplican a comandos nuevos; los guardados no cambian.

### Estados

Define los estados que usan tus tareas, recorre los básicos con un clic y elige cualquiera desde un comando, en escritorio y en el móvil.

1. Abre Ajustes → Note Compass → Tareas → Estados y elige un estado para abrir su página.
2. Dale un "Símbolo", el carácter entre corchetes, y un "Nombre". Deja el símbolo vacío para un elemento de lista sin casilla.
3. Activa "En el ciclo" en los estados que recorre un clic y arrastra las filas para ordenarlas.
4. Activa "Ciclar al hacer clic".

| Tú | Qué pasa |
| --- | --- |
| Haces clic o tocas una casilla en Vista previa en vivo o en Vista de lectura | La tarea pasa al siguiente estado del ciclo. Después del último vuelve al primero. |
| Ejecutas "Ciclar estado de la tarea" | Cada tarea y elemento de lista de la selección, o de la línea del cursor, pasa a su siguiente estado del ciclo. |
| Ejecutas "Establecer estado de la tarea" | Un selector lista todos los estados, con ➡️ en el actual. El estado elegido se aplica a cada tarea y elemento de lista de la selección, o de la línea del cursor. |

Una instalación nueva tiene Pendiente `[ ]`, En curso `[/]`, Completada `[x]` y Cancelada `[-]` en el ciclo, además de Migrada `[>]` y Programada `[<]`.

- Una tarea cuyo estado no está en el ciclo pasa al primer estado.
- Un clic se salta el elemento de lista, así que la tarea conserva la casilla y pasa del último estado con casilla al primero. Los comandos sí incluyen el elemento de lista.
- Un símbolo no válido o repetido muestra un aviso y el estado se omite.
- Solo cambia la casilla; no se añade fecha de finalización. Una línea de texto o vacía se convierte en elemento de lista o tarea cuando un comando se ejecuta solo sobre ella, o dentro de una selección si tiene texto; las líneas vacías de una selección se omiten, y un clic nunca convierte una línea.
- Con "Ciclar al hacer clic" desactivado, un clic alterna la casilla como hace Obsidian, y los dos comandos siguen funcionando.
- Las casillas dentro de una nota incrustada mantienen el comportamiento de Obsidian.
- Asigna atajos a los comandos en Ajustes → Atajos de teclado.

#### Iconos de estado

El tema predeterminado de Obsidian dibuja todos los estados salvo `[ ]` como una casilla marcada, así que `[/]` y `[-]` se ven igual que `[x]`. "Dibujar iconos de estado" lo resuelve, y el "Tipo" de cada estado decide cómo se dibuja.

| Tipo | Se dibuja como |
| --- | --- |
| Pendiente, Hecha | La casilla de tu tema, sin redibujar. |
| En curso | Una casilla medio llena. |
| Cancelada | Una casilla con un guion, y la línea tachada como una tarea hecha. |
| Otro | El "Icono" que elijas: cualquiera de los 324 [Heroicons](https://heroicons.com) sólidos que incluye el complemento, el conjunto que usa Minimal, buscado por nombre con vista previa, o "Predeterminado del tema". |

- "Dibujar iconos de estado" está desactivado por defecto. Déjalo así si tu tema ya da estilo a estos estados, como hace Minimal.
- "Color" fija el color del dibujo para En curso, Cancelada y Otro: Predeterminado del tema, Acento, Gris, o uno de los colores del tema (rojo, naranja, amarillo, verde, cian, azul, morado y rosa), así que sigue el modo claro y el oscuro.
- Una instalación nueva tiene Pendiente como Pendiente, En curso como En curso, Completada como Hecha, Cancelada como Cancelada, y Migrada y Programada como Otro con `paper-airplane` y `calendar`.

### Comportamiento conocido
- Las escrituras en varias notas no son atómicas: un fallo puede dejar algunas actualizadas y otras sin cambiar.
- La copia conserva el texto de la línea, incluidos sufijos existentes e identificadores de bloque; estos se duplican, no se regeneran.

## Ajustes

Los ajustes caben en una ventana estrecha y funcionan igual en móvil. La página principal empieza con una breve nota sobre lo que contiene cada una de sus cuatro páginas, "Navegación", "Propiedades", "Formularios" y "Tareas", que vienen a continuación; después, el grupo "Integraciones" con "Origen de las notas de fecha", y al final "Restablecer todos los ajustes".

![La página principal de los ajustes, con una nota sobre cómo se organiza Note Compass arriba, después las páginas Navegación, Propiedades, Formularios y Tareas, Origen de las notas de fecha en Integraciones, y Restablecer todos los ajustes al final](docs/images/settings.png)

Haz clic en cualquier punto de una de las cuatro filas para abrir su página, y usa la flecha de vuelta de arriba para regresar. La página propia de una fila se abre dentro de su sección, así que al volver desde la página de una lista aterrizas en la página de su selector de navegación, y al volver otra vez, en la página Navegación. Esa página lista tus selectores de navegación con los mismos controles de añadir, reordenar, activar, editar, copiar y eliminar; cada uno tiene "Activado", "Nombre", un "Filtro principal" y sus listas. El filtro principal se aplica a todas sus listas, además de la fuente y el filtro de cada una, así que solo aparecen las notas que lo cumplen; vacío, no oculta nada. Cada lista ofrece las notas de una fuente, como las notas que enlazan a una nota, las modificadas hoy o un filtro, y las muestra con su propio prefijo; el selector muestra todas las listas activas en orden, así que una nota puede aparecer en más de una lista. Un selector nuevo empieza sin listas y con el filtro principal vacío, y el icono de copiar lo duplica con su filtro y todas sus listas.

![La página de un selector de navegación, con cada lista como una fila con su chip de prefijo, un interruptor, un icono de copiar, un lápiz y un botón de eliminar](docs/images/settings-jump-to-note.png)

### Formularios y Tareas

Usa los mismos controles para añadir, reordenar, activar, editar, duplicar y eliminar. La página Formularios tiene debajo de los formularios la lista "Campos personalizados", las plantillas de campo que ofrece el `+` de cualquier formulario. La página de un comando contiene Comando, Tareas que listar, Tareas que omitir, Opciones y Acciones. No hay comandos de tareas hasta que añades uno; los nuevos empiezan con acciones Bullet Journal.

Las filas de Formularios y Tareas muestran solo el nombre; la segunda línea aparece únicamente para avisos, no para un resumen de la configuración.

### Listas y propiedades

La página de un selector de navegación y la de Propiedades son listas de filas, y sus filas funcionan igual. Cada fila muestra su chip de prefijo y lo que muestra o escribe, como `status es active` o `people · enlaces`.

- Arrastra el asa de la izquierda para reordenar las filas. El orden es el del selector.
- Usa el interruptor para mostrar u ocultar una fila en el selector sin perder su configuración.
- Usa el lápiz para abrir la página de la fila y la cruz para eliminarla.
- Usa el icono de copiar para duplicar una fila. La copia aparece justo debajo con la misma configuración, y la copia de un formulario se llama `<nombre> copia`.
- Usa el `+` de encima de la lista para añadir una fila. Su página se abre al momento para que la completes, y la fila nueva empieza activada.

Una fila que esta versión de Note Compass no puede leer, por ejemplo una guardada por una versión más reciente, se queda en la lista con un aviso: "Esta versión de Note Compass no puede leer esta lista. Elimínala y crea una nueva." Su interruptor está desactivado y deshabilitado y no tiene lápiz, así que nunca añade notas a un selector, pero su configuración guardada se conserva tal cual hasta que la elimines.

Haz clic en un chip de prefijo, tócalo, o ponle el foco y pulsa Intro para abrir el selector de prefijos. Tiene un cuadro "Buscar…": escribe para filtrarlo, muévete con las flechas y pulsa Intro para elegir. Primero aparecen "Sin prefijo" y "Nuevo prefijo…", y después cada prefijo en uso en todos los selectores de navegación y en la página Propiedades, cada uno como su chip con cuántas filas lo usan, como un chip `📅 due` con `3 filas`, primero los más usados. El prefijo actual de la fila aparece marcado. Elige un prefijo para dar a esta fila su texto y su color, sin cambiar ninguna otra fila. "Sin prefijo" borra su texto y su color, y aparece marcado cuando la fila no tiene prefijo. "Nuevo prefijo…" abre la página de la fila con el editor de prefijo vacío, así que el prefijo que guardes solo cambia esta fila. Un prefijo vacío se muestra como un chip `prefijo` atenuado y nunca aparece en la lista.

Dos filas comparten un prefijo cuando su texto y su color son iguales, así que `👤 peop` en rojo y `👤 peop` sin color son dos prefijos distintos.

### Páginas de lista

La página de una lista tiene "Activado" y "Prefijo", y después "Origen", que elige qué contiene la lista: fechas adyacentes, enlaces salientes, enlaces entrantes, mismo día, un filtro, notas que enlazan a una nota, notas modificadas hoy o notas de fecha actuales. Para las notas de una carpeta, usa un filtro con `archivo en la carpeta`. Fechas adyacentes y Notas de fecha actuales añaden dos ajustes debajo del origen. "Mostrar notas que aún no existen" desactivado muestra solo las notas de fecha que existen; activado muestra también las que faltan, como `crear semana siguiente`, y al elegir una se crea. Está desactivado de forma predeterminada para las fechas adyacentes y activado para las notas de fecha actuales. "Notas que mostrar" tiene una fila por entrada, todas activadas de forma predeterminada: de "Día anterior" y "Día siguiente" a "Año anterior" y "Año siguiente" para las fechas adyacentes, y de "Hoy" a "Este año" para las notas de fecha actuales. Arrastra el asa de una fila para cambiar el orden en que las muestra el selector, y desactiva una fila para dejarla fuera. Una nota adyacente que falta se crea con Periodic Notes y su plantilla cuando ese complemento es el origen de las notas de fecha, y como una nota vacía en los demás casos.

![La página de una lista de Fechas adyacentes, con Mostrar notas que aún no existen desactivado y después Notas que mostrar con Día anterior, Día siguiente, Semana anterior, Semana siguiente y los demás periodos, cada uno con un interruptor y un asa para arrastrar](docs/images/list-adjacent-dates.png)

En la página de una lista o de una propiedad, "Prefijo" muestra el mismo selector y, cuando la fila tiene un prefijo, un lápiz. Si el prefijo es compartido, la descripción nombra las otras filas, como en "Lo usan 2 filas más: people · enlaces, Enlaces salientes".

El lápiz abre el editor: la vista previa del chip, su texto, su color y un botón de marca de verificación. Nada cambia hasta que haces clic en la marca o pulsas Intro, y entonces el nuevo texto y el nuevo color cambian esta fila y todas las que compartían el prefijo. La flecha circular quita el color. Guardar un texto vacío borra solo el prefijo de esta fila. Elegir "Nuevo prefijo…" abre el mismo editor vacío, y al guardarlo solo cambia esta fila.

Un filtro muestra las notas que cumplen un conjunto de condiciones. Ofrece los mismos campos, operadores y grupos que los filtros de Obsidian Bases y tiene el mismo aspecto. Es un grupo que empieza con "Todos los siguientes son verdaderos", "Cualquiera de los siguientes son verdaderos" o "Ninguno de los siguientes son verdaderos", de modo que una nota aparece cuando cumple todos los filtros del grupo, al menos uno o ninguno. Cada fila de filtro tiene dos selectores, como en Bases. El primero elige lo que comprueba: enumera los campos de archivo de abajo y después las propiedades de la bóveda, cada una con el icono de su tipo, y su cuadro "Buscar…" acota la lista o sirve para usar una propiedad que todavía no tiene ninguna nota. El segundo ofrece solo los operadores del tipo de ese campo. Después escribe el valor, como `archivo en la carpeta projects`, `enlaces de retorno del archivo contiene Weekly review` o `modificado después de hace 7 días`. "Añadir filtro" añade una fila al grupo, y "Añadir grupo de filtros" añade dentro un grupo con su propia elección. Los grupos pueden anidarse hasta tres niveles de profundidad, contando el propio filtro. El botón de la papelera de una fila o de un grupo interior lo elimina, y al eliminar la última fila de un grupo interior se elimina también el grupo. Un filtro nuevo no tiene filas y no muestra nada hasta que añadas una, y un grupo vacío dentro de un filtro no cuenta para la coincidencia. La elección de cómo coincide el grupo aparece en cuanto el grupo tiene una fila.

Los campos de archivo son estos:

- `archivo` es la propia nota, con los operadores es, enlaza a, en la carpeta, tiene la etiqueta y tiene la propiedad, y sus negaciones.
- `nombre de archivo` y `nombre de archivo base` son el nombre de la nota sin `.md`, y `nombre de archivo completo` es el nombre con `.md`. Usan los operadores de texto.
- `ruta del archivo` es la ruta de la nota desde la raíz de la bóveda, con `.md`; `carpeta` es la carpeta en la que está la nota, o `/` en la raíz de la bóveda; y `extensión` es `md`. Usan los operadores de texto.
- `creado` y `modificado` son el día en que se creó o se cambió por última vez la nota, con los operadores de fecha.
- `tamaño de archivo` es el tamaño de la nota en bytes, con los operadores de número.
- `enlaces de archivo` son las notas a las que enlaza la nota, `enlaces de retorno del archivo` las notas que enlazan a ella, y `adjuntos del archivo` las notas y archivos que incrusta, nombrados por su ruta, o por su nombre en el caso de las notas. Usan los operadores de lista.
- `etiquetas del archivo` son las etiquetas de la nota, de sus propiedades y de su texto, sin `#`, con los operadores de lista.

Los operadores dependen del tipo del valor, en el orden en que los ofrece Bases:

- Texto: es, no es, empieza por, termina en, está vacío, contiene, contiene alguno de, contiene todos, y sus negaciones.
- Lista: es exactamente, no es exactamente, está vacío, contiene, contiene alguno de, contiene todos, y sus negaciones.
- Número: =, ≠, <, ≤, >, ≥, está vacío, no está vacío.
- Fecha: en, no en, antes de, en o antes de, después de, en o después de, está vacío, no está vacío. Cada comparación aparece dos veces: con un día fijo escrito como `YYYY-MM-DD` y relativa a hoy, como `en o después de hoy ±` con `-7` días. El día relativo se calcula cada vez que se abre el selector.
- Casilla de verificación: es, no es, con una casilla para verdadero o falso.

"Enlaza a una nota" se escribe como `archivo enlaza a <nota>`, y "enlazada desde una nota" como `enlaces de retorno del archivo contiene <nota>`. Para "contiene alguno de" y "contiene todos", escribe los valores separados por comas.

Algunos detalles de la coincidencia:

- Como en Bases, en los textos "contiene", "contiene alguno de" y "contiene todos" no distinguen mayúsculas, mientras que "es", "empieza por" y "termina en" sí las distinguen.
- En las listas, "contiene" compara elementos completos. Los wikienlaces se comparan por el texto del enlace, así que `[[Project]]` coincide con el valor `Project`, y las notas de `enlaces de archivo`, `enlaces de retorno del archivo` y `adjuntos del archivo` pueden nombrarse por su nombre o por su ruta.
- `archivo tiene la etiqueta` coincide también con las subetiquetas, así que `project` coincide con `#project/website`, y no importan ni las mayúsculas ni un `#` inicial. `etiquetas del archivo contiene` compara etiquetas completas.
- `archivo en la carpeta` incluye las subcarpetas de la carpeta.
- Una fila sin valor no muestra nada, y su negación muestra todas las notas.
- "Está vacío" coincide también con una propiedad que se dejó en blanco o que falta.
- Los operadores negados, como "no es" o "no contiene", coinciden con todas las notas con las que no coincide el operador positivo, incluidas las notas que no tienen la propiedad.

La fila de una lista muestra la única condición del filtro, como `status es active` o `archivo tiene la etiqueta project`, o cuenta sus condiciones, como en `Cumple las 3 condiciones`.

Una condición de propiedad pide la propiedad, sugiriendo las propiedades de la bóveda con sus tipos, y después ofrece los operadores de ese tipo: los de texto para los textos, los de lista para las listas, las etiquetas y los alias, los de número, los de fecha para las fechas y las fechas con hora, y los de casilla de verificación.

Los filtros guardados por versiones anteriores siguen funcionando:

- Los filtros guardados antes de los operadores de Bases se abren con el operador nuevo equivalente y muestran las mismas notas: "tiene valor" pasa a "no está vacío", "tiene el elemento" a "contiene", "es verdadero" a "es" con la casilla marcada, `carpeta está en` a `archivo en la carpeta`, `etiquetas tiene la etiqueta` a `archivo tiene la etiqueta` y `enlaces contiene` a `archivo enlaza a`.
- Las filas de nombre de archivo y de ruta siguen ahora las reglas de Bases de arriba, así que "empieza por" y "termina en" distinguen mayúsculas, y una ruta incluye `.md`. A una fila de ruta guardada que terminaba en un texto se le añade `.md`, así que sigue coincidiendo.
- Las listas guardadas por versiones anteriores como "Notas con una propiedad" se abren como un filtro con esa única condición de propiedad.
- Las listas, los orígenes de propiedad, los "Notas de" de los formularios y los orígenes de tareas guardados con el origen "En una carpeta" se abren como un filtro con la única fila `archivo en la carpeta <carpeta>`, y muestran las mismas notas.

### Páginas de propiedad

La página de una propiedad tiene "Activado" y el grupo "Etiqueta", con "Prefijo" como en la página de una lista y, en el modo "Varias propiedades", el "Nombre" de la fila. Después viene "Modo", que es "Una propiedad", el predeterminado, o "Varias propiedades". En el modo "Una propiedad" siguen "Propiedad" y "Tipo". "Propiedad" sugiere las propiedades de la bóveda con sus tipos, y al elegir una el tipo se ajusta a ella: casilla de verificación, número, fecha y fecha y hora conservan el suyo, las listas y las etiquetas pasan a enlaces, y cualquier otra cosa pasa a texto. "Tipo" puede ser casilla de verificación, texto, número, fecha, fecha y hora, "enlace, una nota" o "enlaces, varias notas", y permanece deshabilitado hasta que se elige una propiedad.

![La página de la propiedad de enlaces people, con su chip de prefijo compartido con otra fila, la propiedad people de tipo enlaces, y las notas ofrecidas de entre las que enlazan a Person](docs/images/settings-property.png)

Todas las propiedades tienen "Quitar cuando esté vacía", que está activado de forma predeterminada y quita la propiedad de la nota en cuanto borras su valor o quitas su último enlace. Si lo desactivas, la propiedad se queda en la nota con un valor vacío.

Una propiedad de texto o de número tiene además "Valores predefinidos", una lista de valores que su propio selector ofrece primero, como `todo`, `doing` y `done` para una propiedad `status`. El `+` de su cabecera añade una fila con un campo de texto para el valor y un interruptor, las filas se pueden arrastrar al orden en que las muestra el selector, y cada fila se puede eliminar. Una propiedad de número solo guarda los valores escritos como números. Los valores predefinidos son una ayuda, no un límite: después de ellos el selector sigue ofreciendo los demás valores que la propiedad ya tiene en la bóveda, primero los más usados, y cualquier cosa que escribas. El interruptor junto a un valor predefinido también lo muestra en el menú principal de Establecer propiedades, así que puedes tener muchos valores predefinidos y dejar solo los pocos que más usas a una sola elección. Todos los valores predefinidos se ofrecen siempre en el selector propio de la propiedad.

Una propiedad de enlace o de enlaces tiene dos secciones más:

- "Ofrecer notas de" elige las notas que ofrece el selector, con los mismos orígenes que una lista de un selector de navegación.
- "Carpetas excluidas" enumera las carpetas cuyas notas nunca se ofrecen. El `+` de su cabecera añade una carpeta, cada fila se puede eliminar y una fila vacía no excluye nada.

Una fila en modo "Varias propiedades" escribe varias propiedades a la vez, con valores fijados en su página, y el selector de Establecer propiedades la ofrece como una sola elección. Al volver a "Una propiedad" se recupera la configuración de una sola propiedad, y los valores fijos se quedan guardados para la próxima vez. "Nombre" es lo que el selector muestra para la fila; si está vacío, muestra un resumen de sus valores, que también sirve de marcador de posición del campo. "Valores que se escriben" tiene un bloque por propiedad: el `+` de su cabecera añade uno, y los bloques se pueden arrastrar, duplicar y eliminar. Cada bloque muestra su propiedad y su valor, como `status done`, `archived ✓` o `active borrada`, y al hacer clic en él se abre su editor:

- "Propiedad" es la propiedad que se escribe. Al ponerle el foco lista las propiedades de la bóveda, y al elegir una el tipo se ajusta a ella. También vale un nombre nuevo.
- "Tipo" puede ser casilla de verificación, texto, número, fecha, fecha y hora, "enlace, una nota", "enlaces, varias notas" o "Borrar (quitar la propiedad)".
- "Valor" es un interruptor para una casilla, un texto, un número, Hoy o una fecha fija, Ahora o una fecha y hora fijas, o una nota para enlace y enlaces. Borrar no tiene valor.

Un valor de enlace sustituye la nota que tiene la propiedad, y un valor de enlaces añade su nota a la lista. Un bloque sin propiedad o sin valor se omite.

Varias filas pueden escribir la misma propiedad, como las filas `related` predeterminadas con orígenes distintos. Comparten un mismo valor, y la primera fila activada en modo "Una propiedad" decide su tipo. Una fila te avisa cuando dos filas de una misma propiedad no coinciden en el tipo.

### Comportamiento de las casillas

"Comportamiento de las casillas", debajo de la lista de la página Propiedades, decide qué ocurre al elegir una propiedad de casilla de verificación en el menú principal de Establecer propiedades, para todas las propiedades de casilla: abrir su propio selector con true, false y Borrar, que es la opción predeterminada, alternar entre true y sin valor, o recorrer true, false y sin valor. Un modo elegido para una sola propiedad en las versiones 0.6.1 o 0.6.2 pasa a ser este ajuste.

### Restablecer todos los ajustes

"Restablecer todos los ajustes", al final de la página principal, devuelve cada lista, propiedad, formulario, campo personalizado y opción a los valores predeterminados, que no incluyen ningún formulario ni campo personalizado. Primero pide confirmación, y Cancelar o Escape lo deja todo como estaba. El restablecimiento no se puede deshacer.

El restablecimiento también elimina los comandos de tareas; los valores predeterminados no incluyen ninguno.

## Idiomas

Note Compass sigue el idioma que elijas para Obsidian. Está disponible en inglés, español, chino simplificado, chino tradicional, japonés y coreano, y cualquier otro idioma se muestra en inglés. Tus ajustes, los nombres de las propiedades y los valores que se escriben en tus notas se quedan tal como los escribiste, sea cual sea el idioma.

Las traducciones están en `src/i18n/`, y este manual también está disponible en cada uno de esos idiomas desde los enlaces de arriba. Ambos se redactaron por traducción automática, así que algunas expresiones pueden sonar raras, y el manual en inglés es la referencia. Las correcciones son bienvenidas como pull requests. Añadir un idioma requiere un archivo nuevo en esa carpeta y una línea en su registro, y cualquier texto que un idioma todavía no traduzca se muestra en inglés.

## Consejos

- Asigna a los comandos atajos que puedas pulsar sin mirar. El complemento está pensado para abrir un selector, escribir unas letras y pulsar Intro.
- Usa prefijos cortos, como un emoji y una abreviatura de tres o cuatro letras, por ejemplo `👤 peop` o `📅 due`. Todos los chips comparten el ancho del más ancho, así que un solo prefijo largo empuja todos los nombres hacia la derecha.
- Usa colores para agrupar listas relacionadas, como un color para todas tus listas de personas y empresas y otro para las de proyectos, y así distinguirlas de un vistazo.
- Escribe la abreviatura de un prefijo para reducir un selector a una lista, como `peop` para las filas de personas en "Establecer propiedades".
- Usa un origen "Enlaza a una nota" como una etiqueta ligera. Crea una nota como `Person` y apunta la propiedad de personas a "Enlaza a una nota: Person". Pon `[[Person]]` en el contenido del formulario que crea las notas de personas, así cada persona nueva aparece en la lista sin que tengas que etiquetarla a mano.
- Añade tu carpeta de plantillas a "Carpetas excluidas" en todas las propiedades de enlace, para que las notas de plantilla nunca se ofrezcan como valores.
- En "Establecer propiedades", Escape en un selector de valores solo vuelve al selector principal. Los cambios que ya hiciste se conservan hasta que eliges "Guardar y cerrar" o "Cancelar".
- En un comando de tareas, asigna tus acciones más habituales en "Teclas" y deja una tecla libre: esa tecla y ⚙ siguen abriendo todas las acciones. Con "Modo por lotes" activado, asignar Cmd+Intro a `🏁 Terminar` guarda sin bajar hasta la última fila.

## Comportamiento conocido

- Un formato de día que contiene `/`, como `YYYY/MM/DD`, nunca coincide, porque el nombre de una nota se compara sin sus carpetas.
- Con los formatos predeterminados, las notas con el nombre de un año en la carpeta de notas de fecha, como `on/2024`, cuentan como notas anuales. Desactiva el periodo de año en los formatos personalizados si guardas otras notas con ese tipo de nombre en esa carpeta.
- Si una propiedad cambia de tipo, una condición de filtro sobre ella conserva su operador anterior y no coincide con nada hasta que elijas uno nuevo. La condición, la fila de su lista y su página indican que la condición ya no se aplica.
- Las escrituras en varias notas no son atómicas: un fallo puede dejar algunas actualizadas y otras sin cambiar.
- La copia conserva el texto de la línea, incluidos sufijos existentes e identificadores de bloque; estos se duplican, no se regeneran.

## Desarrollo

```bash
npm ci
npm run dev
npm run build
npm test
npm run lint
```

`npm run dev` recompila con cada cambio, `npm run build` comprueba los tipos y genera el paquete de producción, `npm test` ejecuta las pruebas unitarias y `npm run lint` aplica las mismas reglas de lint de Obsidian que usa la revisión de la comunidad.

Para probar el complemento en una bóveda de prueba, crea un enlace simbólico del repositorio en su carpeta de complementos, de modo que la bóveda cargue siempre la compilación que `npm run dev` acaba de generar:

```bash
ln -s "$PWD" "<vault>/.obsidian/plugins/note-compass"
```

## Licencia

MIT, consulta [LICENSE](LICENSE). Los iconos de estado son [Heroicons](https://heroicons.com) de Tailwind Labs, con licencia MIT; su aviso está en `src/tasks/heroicons.ts`.
