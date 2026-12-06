# Tareas pendientes · Web de la AFA Atalaya

Estado a 27 de octubre de 2026.

**Entorno actual:** repositorio en `C:\PERSONAL\AFA Atalaya\Website` (GitHub,
gestionado con SourceTree) y despliegue automático en Vercel.

> La carpeta `C:\PERSONAL\AFA Atalaya\WEB AFA` es de trabajo, no es el repo.
> Comprobado hoy: los 21 ficheros de código y contenido son **idénticos** en las
> dos carpetas, así que no hay nada desincronizado. Conviene decidir si se
> mantiene esa carpeta doble o se trabaja solo contra el repo — dos copias de lo
> mismo acaban divergiendo.

---

## 0. Lo que hay que hacer TÚ, fuera de la web (27 de agosto de 2026)

Estas cuatro cosas no se pueden resolver desde el código. Son las que quedan
para que lo publicado funcione de verdad.

### 0.1 Blindar el grupo de WhatsApp (antes de que se indexe el enlace)

La web publica ahora el enlace de invitación al grupo. Por defecto ese enlace
deja entrar a cualquiera y, al estar en una página pública, Google lo va a
encontrar. Con dos ajustes deja de ser un problema:

1. **Aprobación de nuevos participantes.** Abre el grupo → toca el nombre del
   grupo → *Configuración del grupo* (o *Permisos*) → activa
   **«Aprobar nuevos participantes»**. Desde ese momento, quien use el enlace
   entra en una cola y un administrador acepta o rechaza uno a uno. El enlace
   puede estar público sin riesgo: sin tu visto bueno nadie entra.
2. **Que solo los administradores puedan invitar.** En el mismo menú, deja
   *«Editar la información del grupo»* y el envío de invitaciones restringidos a
   administradores.

Además, conviene saber que **el enlace se puede regenerar** en cualquier momento
(*Invitar por enlace → Restablecer enlace*), lo que invalida el anterior. Si
algún día entra alguien de fuera del colegio, se restablece y **se pega el
enlace nuevo en `js/config.js`**, apartado 4. Si no se actualiza ahí, el botón
de la web deja de funcionar.

Los nombres exactos de los menús cambian un poco entre versiones de WhatsApp y
entre Android e iPhone, pero la opción se llama siempre algo parecido a
«Aprobar nuevos participantes».

### 0.2 Que los mensajes del formulario lleguen al correo de la AFA

Lo pediste y hay que aclararlo: **Web3Forms envía siempre al buzón de la cuenta
que creó la clave**, que es `colegioatalaya.afa.web@gmail.com`. Añadir un
segundo destinatario (el campo `ccemail`) es una función de pago, así que no se
puede hacer desde el código. Dos vías, las dos gratis:

- [ ] **Opción A, recomendada — reenvío automático.** En
      `colegioatalaya.afa.web@gmail.com`: *Configuración → Reenvío y correo
      POP/IMAP → Añadir una dirección de reenvío* →
      `colegioatalaya.afa@gmail.com`, y confirmar el correo de verificación que
      llega a la cuenta pública. No hay que tocar nada del código.
- [ ] **Opción B — clave nueva.** Crear una access key en web3forms.com
      directamente desde la cuenta pública y pegarla en `js/config.js`. Los
      mensajes llegan al buzón público sin reenvío intermedio, a cambio de
      perder la separación entre cuenta técnica y pública.
- [ ] **En cualquier caso: mandar un mensaje de prueba real** desde la web y
      comprobar dónde aterriza. Esto sigue sin hacerse y es lo único que
      demuestra que la cadena entera funciona.

### 0.3 El logotipo

La cabecera lleva ahora un **monograma tipográfico provisional** («AFA» sobre
verde). Se retiró el escudo del Colegio Atalaya porque la AFA es una entidad
independiente y el aviso legal lo dice expresamente.

- [ ] **Sacar el concurso de rediseño** que acordó la asamblea del 29 de mayo de
      2026. Hay que redactar las bases y llevarlas a asamblea.
- [ ] Mientras tanto, decidir si se quiere usar alguna de las dos marcas que ya
      circulan (la casita roja de la circular de la ludoteca o el dibujo del
      grupo de WhatsApp). Las dos están en baja resolución dentro de imágenes de
      WhatsApp; si se quiere usar una, hace falta el original o un SVG.
- [ ] Si se decide seguir usando la marca del colegio, **pedir permiso expreso
      al centro** y guardarlo por escrito.

### 0.5 Pedir al colegio su logotipo (para la franja del pie)

La web lleva ahora, encima del pie de las doce páginas, una **franja con el
enlace a la web del colegio** (`colegioatalaya.com`) y una frase que explica que
la AFA y el centro son entidades distintas. En el hueco del logotipo se ve por
ahora un icono neutro de edificio.

- [ ] **Pedir el logotipo a secretaría.** Idealmente un SVG; si no, un PNG con
      fondo transparente y al menos 200 px de alto. Hay un borrador de correo
      preparado (`docs/correo-logotipo-colegio.md`).
- [ ] Cuando llegue: guardarlo en `img/colegio-atalaya.svg` y escribir la ruta en
      `js/config.js` → apartado 5 → `colegio.logo: "/img/colegio-atalaya.svg"`.
      Con la barra inicial, porque la franja está en páginas a dos y a tres
      niveles de profundidad. No hay que tocar el HTML.

      A propósito **no se ha descargado el logotipo de su web**: es su marca, y
      pedirlo además les da la ocasión de decir que sí. Ojo con dónde se usa:
      dentro de la franja, que dice «el centro», es correcto; en la cabecera,
      donde va la marca de la AFA, no lo es — que es exactamente por lo que se
      retiró el escudo en agosto.

### 0.4 Autorizaciones de imagen

Publicadas cuatro fotos, una por actividad, después de que la junta confirmara
que se podían usar:

| Foto | Actividad | Qué se ve |
| --- | --- | --- |
| Magdalenas | Merienda de Carnaval | Solo comida, ninguna persona |
| Merienda literaria | Merienda literaria | Alumnado de infantil desde arriba: no se reconoce ninguna cara |
| Primeros auxilios | Taller de Cruz Roja | Familias adultas, identificables |
| Charla del eclipse | Charla del Observatorio | Familias adultas, identificables |

- [ ] **Confirmar que existe la autorización de imagen de los adultos** que
      aparecen en las dos fotos de los talleres. Los adultos también tienen
      derechos de imagen: no basta con que sean socios. Si alguno pide que se
      retire su foto, hay que hacerlo sin discutir, como dice la política de
      privacidad.
- [ ] **En la de la merienda literaria hay un detalle**: el niño de arriba a la
      izquierda mira hacia abajo y se le ve un perfil parcial (oreja, mejilla y
      el borde del ojo). No es una cara reconocible de frente, pero su familia
      probablemente lo identificaría. Se puede difuminar esa esquina en un
      minuto si preferís curaros en salud.
- [ ] El **mapa del eclipse no se publica**: es material de un tercero y haría
      falta permiso o atribución.
- [ ] La sexta imagen **no es una foto, es la circular de la ludoteca de junio y
      contiene el IBAN de la asociación**. No debe subirse a la web ni al
      repositorio bajo ninguna circunstancia.
- [ ] Preparar el formulario de derechos de imagen para las próximas
      actividades. Ya existe uno de la ludoteca de junio
      (`forms.gle/siimRxjUxehYuV2r7`): puede servir de base.

**Retratos de la junta (31 de octubre y 2 de noviembre de 2026).** Son
ilustraciones, no fotografías, pero van con nombre y cargo al lado, así que
siguen siendo datos personales de una persona identificable. Ignacio confirmó
que las entregaron sabiendo que eran para la web. Si alguien cambia de opinión,
se retira su retrato y su hueco vuelve a la silueta: es cambiar una línea de
HTML en dos archivos.

**Foto de grupo de la ruta del Churrón (2 de noviembre de 2026).** Publicada
con autorización de todas las familias. Los menores salen con la cara tapada.
El detalle está en el punto 0.9.

---

### 0.6 Comprobar que la documentación interna ya no se sirve

Hasta el 9 de septiembre de 2026, **este mismo fichero era legible por
cualquiera** entrando en `afacolegioatalaya.es/PENDIENTES.md`, igual que
`README.md` y `GUIA-FORMULARIOS.md`. Vercel sirve todos los ficheros del
repositorio, no solo los `.html`.

Puestos dos candados: `.vercelignore` (para que no se suban) y una redirección
en `vercel.json` (para que, si aun así se suben, la URL lleve a la portada).

- [ ] **Tras el primer despliegue, comprobar** que
      `https://afacolegioatalaya.es/PENDIENTES.md` lleva a la portada y no
      devuelve el documento. Si devuelve el documento, han fallado los dos
      candados y hay que avisar.
- [ ] Lo único que estaba expuesto y merece prisa es el **apartado 0.1**: el
      texto explica que el enlace del grupo de WhatsApp es una invitación
      abierta y que falta activar la aprobación de participantes. Mientras eso
      siga sin hacer, es una indicación a quien quiera colarse. Lo demás
      —correos, la clave de Web3Forms, la nota del acta— ya era público por
      otras vías o no es un secreto.

### 0.7 ⚠ RUTINA DE CIERRE DE UNA CONVOCATORIA (esto ya ha fallado una vez)

El 9 de octubre de 2026 la web llevaba **cinco semanas** anunciando la ludoteca
de septiembre como «inscripción abierta», con el número de cuenta y un plazo
que venció el 4 de septiembre. Una familia que entrara podía hacer una
transferencia para un servicio ya prestado.

No es un fallo de código: es que no había una rutina de cierre. Esta es.

**El mismo día que vence un plazo, cuatro cosas:**

1. **Ficha de la actividad:** cambiar la etiqueta de estado a
   `<span class="tag tag-past">Actividad terminada</span>`, poner el aviso de
   actividad terminada al principio del cuerpo, **retirar el bloque con el
   número de cuenta** y pasar los textos a pretérito (incluido el resumen
   lateral, que es lo que más se olvida).
2. **Portada y Actualidad:** retirar la tarjeta. La regla editorial de
   Actualidad ya lo dice: ahí solo va lo que está en marcha.
3. **Actividades:** actualizar el aside de «lo último que se hizo».
4. **Hazte socio:** si el texto decía «ahora mismo tiene la inscripción
   abierta», pasarlo a pretérito.

**Comprobación rápida:** buscar en todo el proyecto `Inscripción abierta`,
`plazo hasta` y `ES30` fuera de la carpeta `docs/`. Si aparece algo, queda
trabajo.

Cuando la actividad termine del todo, su crónica pasa al histórico del curso
y la ficha suelta se puede retirar.

### 0.8 Analítica de la web (hecho el 21 de octubre de 2026)

Activada **Vercel Web Analytics**. Hasta ahora no se sabía si las familias
entraban en la web ni qué miraban, así que se publicaba a ciegas.

**Cómo está montado**

- `js/analitica.js` carga el script de Vercel desde **este mismo dominio**
  (`/_vercel/insights/script.js`), así que la web sigue sin cargar nada de
  terceros. Incluido en las **13 páginas públicas**.
- **No se incluye en `/carnet/` ni en `/validar/`**, a propósito: son páginas
  funcionales que abre gente socia identificada con su carnet. Medirlas no
  aporta nada.
- Hay **exclusión voluntaria de verdad**: el botón del apartado 5 de la
  política de privacidad guarda una marca en el navegador y, con esa marca, no
  se carga nada. Si el navegador no deja leer el almacenamiento (ventana
  privada), **no se mide**: ante la duda, gana la privacidad.

**Qué se tocó en los textos legales** (decían que no había analítica, y era
una promesa a las familias, no una nota técnica):

- `privacidad/`: el resumen del apartado 2, el apartado 5 entero (con un
  bloque nuevo de detalle y el botón), la fila «Visitas a esta web» en la tabla
  de tratamientos y la ficha de Vercel del apartado 6.
- `aviso-legal/`: el apartado 8.
- Fecha de última actualización de los dos: 21 de octubre de 2026.

**Límites del plan Hobby que conviene recordar**

- 50.000 eventos al mes gratis (sobran de largo).
- **Solo un mes de historial.** Para tener memoria hay que hacer una captura
  del panel a final de mes, o antes de cada asamblea.
- Sin eventos personalizados: solo páginas vistas. No se puede medir cuánta
  gente descarga la circular ni pulsa «Hazte socio» sin pasar a Pro.
- Tus propias visitas también cuentan: no hay forma de excluirse salvo usando
  el botón de la página de privacidad en tu navegador.

- [ ] **Comprobar en el panel de Vercel que llegan datos** un par de días
      después del push. Si el panel sigue diciendo «Get Started», es que el
      script no se está cargando.
- [ ] Que alguien con criterio jurídico revise el encaje (apartado 8). El
      razonamiento es: al no almacenar ni leer nada en el dispositivo, no entra
      en el art. 22.2 de la LSSI y por eso no hace falta aviso de cookies; el
      RGPD sí aplica y se cubre con interés legítimo, información y derecho de
      oposición. Las cuatro condiciones que la guía de cookies de la AEPD pide
      a la analítica propia se cumplen.

### 0.9 Curso 2026-2027: ludoteca de septiembre y ruta del Churrón (27 de octubre de 2026)

Creada `paginas/actividades/curso-2026-2027/`, con la ludoteca de septiembre
(26 niños) y la ruta al Churrón de Borleña (22 adultos y 20 niños, 25 de
octubre). La ficha «Curso 2026-2027 / En marcha» de Actividades ya enlaza ahí.

**Sobre las fotos de la ruta.** Se publican tres. Dos están tomadas de espaldas
y no hay ninguna cara reconocible.

- [x] ~~Si se quiere publicar la de grupo, confirmar antes que esos adultos lo
      autorizan.~~ — **hecho. La foto de grupo se publicó el 2 de noviembre de
      2026** (`img/actividades/ruta-churron-borlena-grupo.webp`), después de
      que Ignacio recabara la autorización de todas las familias que aparecen.

Tres cosas que conviene no perder de vista sobre esa foto:

1. **Es la única imagen de la web con adultos mirando a cámara e
   identificables.** Si alguien pide que se retire, se retira sin discutir,
   como dice la política de privacidad: borrar el `<figure>` de la ficha del
   Churrón y el archivo. No hace falta consultarlo con nadie.
2. **Los menores van tapados con pegatinas en el original.** La versión que se
   subió es tal cual llegó, sin retocar. En la carpeta de la actividad
   (`WhatsApp Image 2026-10-25 at 20.27.43`) está la versión **sin tapar**:
   esa no se sube nunca, ni a la web ni al repositorio.
3. Se decidió **no usarla como portada de la tarjeta** de la ruta en Actualidad
   ni en la página de inicio. Allí sigue el fondo de color. La foto solo la ve
   quien entra a leer la crónica, que para cuarenta y dos personas
   identificables es la proporción que acordamos.

**⚠ LA CIFRA DE LA LUDOTECA DE JUNIO SIGUE SIN CERRAR, Y AHORA HAY TRES.**

| Fuente | Niños |
| --- | --- |
| Acta del 29 de mayo, publicada en `docs/` | 31 «alumnos inscritos» |
| Dato de la junta del 9 de septiembre, que es lo que dice la web | 35 (de 31 familias) |
| Dato de la junta del 27 de octubre | 30 |

Se decidió **no tocar la web** hasta que tesorería lo cierre, porque cambiar el
35 por el 30 dejaría tres cifras distintas circulando a la vez: la del acta
descargable, la que la web dijo durante mes y medio y la nueva.

- [ ] **Cerrar esto con tesorería de una vez**, junto con el descuadre de 120 €
      del apartado 6.0, que es el mismo problema. Mientras tanto la web
      mantiene 35 niños de 31 familias, con 24 socias y 7 no socias.

**Otras cosas de esta tanda**

- La regla editorial de Actualidad era demasiado estricta: decía que una
  actividad terminada salía de la página el mismo día. Se ha ampliado para que
  una crónica reciente pueda quedarse unas semanas. Está explicado en el propio
  HTML de `paginas/actualidad/`.
- [ ] **Retirar de Actualidad y de la portada la tarjeta de la ruta** cuando
      pasen unas semanas, siguiendo esa regla.
- Hay una lista de rutas fáciles con niños preparada por si se repite la
  actividad, en `03. Actividades AFA/06_Ruta Churrón de Borleña/Rutas con
  niños.txt`: doce rutas por Cantabria con distancia, desnivel y enlace a
  Wikiloc.

### 0.10 Crespón negro (del 30 de octubre al 23 de noviembre de 2026) — RETIRADO

En señal de duelo por el accidente de tren de Toledo se puso un lazo negro a la
izquierda del logotipo, en la cabecera de todas las páginas. Estuvo veinticinco
días y se retiró cuando Ignacio lo decidió, que era el acuerdo: no tenía fecha
de caducidad automática.

- [x] ~~Quitar el crespón cuando la Junta lo decida.~~ — **hecho el 23 de
      noviembre de 2026.** Se borró el bloque `CRESPÓN NEGRO · SEÑAL DE LUTO`
      del final de `css/styles.css` y ya no queda ninguna referencia al lazo en
      ningún `.css`, `.html` ni `.js`. La cabecera volvió exactamente a como
      estaba antes, comprobado a 1440, 1280, 768, 390 y 320 px.

La imagen `img/crespon-negro.webp` **sigue en el repositorio** aunque no la use
nadie. Son 1,8 KB y se dejó a propósito: si hubiera que volver a ponerlo, es
recuperar el bloque de CSS del historial de git y nada más. Si algún día se
quiere limpiar, se borra el archivo y listo, no hay que tocar nada más.

Cómo estaba hecho, por si hay que repetirlo (lo que ojalá no haga falta):

- El lazo se pintaba con `.site-header .brand::before`, desde el CSS. Por eso
  salía en las catorce páginas a la vez sin tocar ni una línea de HTML, y por
  eso se ha podido quitar borrando un solo bloque.
- Estaba acotado a `.site-header` a propósito: el pie de página usa la misma
  clase `.brand` y ahí no debía salir.
- **No llevaba texto de ningún tipo**, por decisión de Ignacio. El efecto
  secundario, que quedó anotado en su momento, es que una persona ciega con
  lector de pantalla no se enteraba de que estaba: un fondo CSS decorativo no
  se anuncia. Si se repite y se quiere que sí se perciba, hay que meter el lazo
  en el HTML como `<img>` con un `alt` corto («En señal de duelo»), y entonces
  sí son catorce archivos.
- El commit donde se puso es `afe75c0`, «Subida de crespón negro».

### 0.11 Retratos de la junta (puestos el 31 de octubre de 2026)

La sección «Conoce a la junta» ya casi no muestra siluetas: cinco de los seis
miembros tienen su retrato (el de Ignacio llegó el 2 de noviembre). Son las
ilustraciones que cada uno entregó, en
`01 Junta y gobierno\Fotos Junta`, recortadas en cuadrado sobre la cara y
guardadas en `img/junta/` a 360 px (tres veces los 88 px a los que se ven,
para que no se vean borrosas ni en los móviles de más densidad). Las cuatro
juntas pesan 60 KB y van con `loading="lazy"`: no se descargan hasta que
alguien baja hasta la sección.

Están en los dos sitios donde sale la junta: la portada y `paginas/la-afa/`.
En La AFA los avatares estaban a 64 px y ahora están a **112 px**
(`css/paginas.css`). Con ese tamaño cuatro de los seis nombres pasan a dos
líneas y no pasa nada: las tarjetas de una misma fila igualan su altura. Se
probó primero a 88 px y el cambio era tan pequeño que no se apreciaba.

**El retrato de Laura se recortó dos veces.** El primer recorte la dejaba
desplazada a la izquierda dentro del círculo: había calculado el centro de su
cara en x≈465 cuando está en x≈370, porque su pelo es muy asimétrico y me
despistó. El recorte bueno es `(0, 20, 760)` sobre el original.

#### La ampliación al pulsar (2 de noviembre de 2026)

Pulsar un retrato lo abre en grande (300 px) en una ventana modal, con el
nombre y el cargo debajo. Está en `js/retratos.js` y en el bloque
«RETRATOS DE LA JUNTA · AMPLIACIÓN AL PULSAR» de `css/styles.css`.

Esto se había descartado el 31 de octubre y se rehízo: la decisión de solo
agrandarlos no se notaba, y era lo que se había pedido desde el principio.

Cómo está hecho y por qué conviene no tocarlo a la ligera:

- **El HTML no sabe nada.** El botón que envuelve cada retrato lo crea el
  JavaScript. Si el script no se carga, o si el navegador no entiende
  `<dialog>`, no hay botón: se ve el retrato pequeño y ya. Así nadie se
  encuentra con un control muerto.
- **Se usa `<dialog>` nativo** con `showModal()`, que ya trae Escape, foco
  atrapado dentro, fondo inerte y la capa oscura. Hacerlo a mano habría sido
  mucho más código y más frágil.
- **El botón «atrás» del móvil cierra el retrato**, no la web. Se mete una
  entrada en el historial al abrir y se escucha `popstate`. Sin esto, quien
  abriera un retrato y pulsara «atrás» se saldría de la página entera: era mi
  principal objeción al visor y por eso está resuelto.
- Los retratos grandes (`img/junta/*-grande.webp`, 126 KB entre los cinco) se
  descargan **solo al pulsar** y de uno en uno. Quien no pulse nunca no se
  descarga ninguno.
- El de Ignacio es de 480 px y el resto de 640, porque su ilustración venía
  más alejada y no hay más recorte que aprovechar. Al ser dibujo plano se
  amplía sin que se note.

Para retirar la ampliación: quitar el `<script src=".../retratos.js">` de la
portada y de `paginas/la-afa/`, borrar `js/retratos.js`, el bloque de CSS y
los cinco `-grande.webp`. El resto de la sección sigue funcionando igual.

- [ ] Cuando llegue el retrato de Anuar, generar **las dos versiones**: la de
      360 px y la `-grande.webp`. Si falta la segunda, su botón abriría una
      imagen rota. El script deduce el nombre añadiendo `-grande` al archivo
      pequeño, no hay nada más que configurar.

- [ ] **Falta un retrato: Anuar Khan (Tesorero).** Mientras tanto su hueco
      conserva la silueta verde, que ocupa exactamente lo mismo, así que la
      cuadrícula no se descoloca.

Cuando lleguen, el proceso es: recortar en cuadrado centrado en la cara,
guardar como `img/junta/nombre.webp` a 264×264, y en los dos archivos cambiar
el `<span class="avatar avatar-b">` de esa persona por el `<img class="avatar">`
que ya está escrito como ejemplo en el comentario de encima de cada lista.

Dos detalles de cómo está montado, por si hay que tocarlo:

- Las reglas de la silueta en `css/styles.css` ahora son `span.avatar::before`
  y `span.avatar::after`, no `.avatar::before`. Tenían que separarse: un
  `<img>` es un elemento reemplazado y no pinta pseudoelementos, así que la
  silueta y el retrato no pueden compartir selector.
- Los retratos llevan `alt=""` a propósito. El nombre ya está escrito al lado
  en el `<strong>`; si el `alt` lo repitiera, un lector de pantalla diría cada
  nombre dos veces seguidas.
- `img.avatar` lleva un aro de 1 px (`box-shadow`, no `border`: un borde en un
  elemento reemplazado recorta la imagen). Hace falta porque algunos retratos
  tienen el fondo casi blanco y sobre las tarjetas blancas de La AFA el círculo
  desaparecía y la cara quedaba flotando.

### 0.12 ⚠ RUTINA DE LOS COMERCIOS ADHERIDOS (puesto el 6 de diciembre de 2026)

La web publica los nueve comercios que hacen descuento a las familias socias,
con sus condiciones, en `paginas/ventajas/`. **Esa lista caduca.** Los acuerdos
no son eternos: si un comercio se va, cambia su porcentaje o deja de aplicarlo
y aquí sigue anunciado, una familia se lleva el chasco delante del dependiente.
Es el mismo riesgo que la convocatoria que se quedó abierta cinco semanas
(punto 0.7), pero repartido entre nueve sitios.

- [ ] **Decidir quién revisa la lista y cada cuánto.** Mi sugerencia: una vez
      por trimestre, y siempre en septiembre antes de la compra de material
      escolar, que es cuando más se va a usar el descuento de Gil.

**Dónde está cada cosa**, porque son cuatro sitios y hay que tocarlos todos a
la vez:

| Qué | Dónde |
| --- | --- |
| La lista que se ve en la web | `paginas/ventajas/index.html` |
| La fecha de «Actualizado el…» | al final de esa misma página, en `.legal-updated` |
| El PDF descargable | `docs/ventajas-descuentos-afa-atalaya.pdf` |
| El HTML del que sale ese PDF | fuera del repositorio — ver abajo |

**Cómo se regenera el PDF.** Está hecho con el mismo método que el resto de
documentos de la AFA: un HTML que se imprime a PDF con Chromium. El archivo
fuente es `ventajas.html` y conviene guardarlo junto al PDF en
`05 Carnet de socio\Documentación`. Si se pierde, hay que rehacer el diseño
entero: es exactamente lo que pasó con la Explicación y el Manual de gestión,
que no tienen fuente y por eso no se pueden actualizar sin rehacerlos.

**Cuando entre un comercio nuevo:** se copia una `<article class="ventaja">`
entera y se cambian el icono, el nombre, el sector, el distintivo y la lista.
Después se actualiza la fecha, se regenera el PDF y se pone una tarjeta en
Actualidad.

⚠ **El distintivo de la cabecera** (el óvalo verde oscuro de la derecha) es el
mejor descuento del comercio, y lleva «hasta» cuando tiene varios. **Nunca
debe anunciar una cifra que no esté en la lista de abajo.** Al montarlo puse
«hasta 30 %» en Jump Park leyendo «30 minutos adicionales»: esos 30 son
minutos, no por ciento, y habría prometido un descuento inexistente. Está
corregido a «hasta 20 %», pero es el error fácil de repetir. Y si se quiere, se mencionan sus cifras en el apartado de la
página «Hazte socio», que ahora cita a Gil y a Saltium como gancho.

---

### 0.13 Documentos del carnet (6 de diciembre de 2026)

Se publicaron dos PDFs en `docs/`, enlazados desde la página del carnet, la de
ventajas y la de Formularios:

- `carnet-socio-guia-familias.pdf` — **guía nueva, escrita para las familias.**
  Dos páginas: cómo pedirlo, cómo guardarlo en la pantalla de inicio del móvil
  (con los pasos de iPhone y de Android), cómo enseñarlo en la tienda, el aviso
  del código de Krack, qué datos lleva y qué no, y las dudas frecuentes.
- `ventajas-descuentos-afa-atalaya.pdf` — la lista de comercios, en un folio.

**Lo que NO se publicó, y por qué.** El PDF «Carnet de socio · Explicación
2026-11-23» se queda como documento interno. No es un manual: su subtítulo es
«Explicación para la Junta y la Asamblea» y contiene el presupuesto, la
custodia de la firma digital, el menú del Apps Script y los acuerdos de la
Junta. Nada de eso le sirve a una familia, y lo que sí le sirve ya está en la
página del carnet.

- [ ] **Ese documento interno está desfasado** desde el 23 de noviembre. El
      cowork del carnet detalló las correcciones: ya hay nueve comercios
      (decía que ninguno), el menú ahora dice «las filas seleccionadas» en
      plural, existe un menú «Socios» nuevo, y la tabla de costes da por hecho
      que el envío sale de la cuenta de Google de la AFA cuando hasta ahora ha
      salido de una cuenta personal. Ignacio ha dicho que esto último se
      corrige montando el automatismo o usando la cuenta de la AFA; cuando se
      decida, se actualiza el documento con el texto que ya propuso el cowork.

---

## 1. Corregir ya (afecta a lo que está publicado)

- [x] ~~Contenido viejo publicado en `paginas/el-afa/`~~ — **neutralizado.**
      Ese `index.html` ya no tiene la página antigua: es una redirección a
      `la-afa/` con `noindex`. Además `vercel.json` redirige la ruta de forma
      permanente (301), así que cualquier enlace antiguo sigue funcionando.
- [x] ~~Borrar la carpeta `paginas/el-afa/`~~ — **hecha el 9 de octubre de
      2026**, junto con el `_prueba.txt` que llevaba dentro. La redirección 301
      de `vercel.json` se queda: es la que mantiene vivos los enlaces antiguos
      que alguien tenga guardados o circulando por WhatsApp. Esa redirección se
      evalúa antes de buscar el fichero, así que la carpeta no pintaba nada.

- [x] ~~Quitar `img/Cabecera.png` (2 MB) del repositorio~~ — **hecho el 9 de
      octubre de 2026.**

      ⚠ **ERA EL ORIGINAL, Y ES LA ÚNICA COPIA QUE HABÍA.** Son 1717×916 px, y
      de ahí salieron `cabecera.webp` (108 KB) y `cabecera-movil.webp` (47 KB),
      que son las que carga la web. Antes de retirarla del repositorio se
      copió a **`C:\PERSONAL\AFA Atalaya\WEB AFA\originales\Cabecera.png`**,
      con la suma de verificación comprobada. Si algún día hay que regenerar la
      cabecera a otro tamaño o calidad, el maestro está ahí.

      Dos cosas que conviene no confundir: esto **no aligera el repositorio**
      (el fichero sigue en el historial de Git para siempre) y **no mejoraba el
      rendimiento** (ninguna página lo enlazaba, así que nadie se lo
      descargaba). Era desorden, nada más. Purgar el historial para recuperar
      esos 2 MB reescribiría todos los commits y no compensa.

- [ ] **Actualizar las instrucciones de despliegue.** El `README.md` y
      `docs/README.md` explican cómo publicar con **GitHub Pages** y citan sus
      límites. Ya no aplica: estáis en Vercel. Hay que reescribir esa parte.
- [x] ~~Añadir `vercel.json`~~ — **hecho.** Incluye la redirección de `el-afa`,
      cabeceras de seguridad (`X-Content-Type-Options`, `X-Frame-Options`,
      `Referrer-Policy`, `Permissions-Policy`) y caché de un mes para `/img/`.

- [ ] **Consecuencia buena del cambio a Vercel:** con Pages el repositorio tenía
      que ser público para publicar gratis. En Vercel **no**: podéis tener el
      repo privado y la web pública. Merece la pena decidirlo, porque cambia el
      criterio de qué se puede subir.

---

## 2. Dejar el formulario funcionando de verdad

La clave de Web3Forms ya está puesta en `js/config.js`. Falta lo último:

- [ ] **Activar el reenvío del Gmail técnico al público.** Sin esto los mensajes
      del formulario se quedan en `colegioatalaya.afa.web@gmail.com`, que nadie
      consulta a diario, en lugar de llegar a `colegioatalaya.afa@gmail.com`.
      *Ajustes → Reenvío y correo POP/IMAP → Añadir dirección de reenvío* (hay
      que confirmar desde el correo de destino).

- [ ] **Enviar un mensaje de prueba desde la web publicada** y comprobar tres
      cosas: que llega, que no cae en spam, y que al responder la respuesta va a
      la familia y no a vosotros mismos.

- [ ] **Marcar los correos de Web3Forms como «no es spam»** la primera vez.
      Esto no es un detalle menor: en la memoria del taller de atragantamientos
      ya consta que *«algunos emails de AFA han llegado al buzón de spam»* y
      familias inscritas no vieron el recordatorio. Es un problema real que ya
      os ha pasado.

---

## 3. Formularios de Google por crear

Cada uno se activa pegando su URL en `js/config.js` → `enlaces`.

- [x] ~~`altaSocio` — alta de socio.~~ — **hecho el 26 de noviembre de 2026.**
      Está puesto `https://forms.gle/7ACdE1JKLRutbYJf9` y con esa sola línea se
      activaron los 20 botones. Comprobado que todos abren el formulario, en
      pestaña nueva y con `rel="noopener noreferrer"`.

      **Pendiente de que alguien lo revise de verdad:** no pude abrir el
      formulario para comprobar qué pide, así que esto va por la palabra de
      Ignacio. Antes de darlo por bueno conviene mirar tres cosas:

      - [ ] Que **no pida el IBAN ni ningún dato bancario**. Es la advertencia
            que lleva años escrita en `js/config.js` y la web dice en varios
            sitios que «la AFA no te pide datos bancarios». Si el formulario lo
            pidiera, la web estaría mintiendo.
      - [ ] Que **esté abierto a respuestas** y no exija iniciar sesión con una
            cuenta de Google, o habrá familias que no puedan rellenarlo.
      - [ ] Que no duplique el Google Form de *cesión y protección de datos* que
            ya está en circulación (ver el aviso de más abajo).
- [ ] `inscripcionActividad` — un único formulario reutilizable para todo el
      curso, con desplegable de actividad. Activa el botón del Taller familiar.
- [ ] `comisiones` — para apuntarse a una comisión de trabajo.
- [ ] `autorizacionImagen` — solo si queréis gestionarlo aparte del alta.
- [ ] `propuestas` — **no hace falta.** El formulario de contacto ya tiene
      «Propuesta o sugerencia» en el desplegable de motivo.

> **Ojo:** ya tenéis en circulación un Google Form de *cesión y protección de
> datos* (aparece en la circular del curso de primeros auxilios). Conviene
> decidir si ese formulario se integra en el alta de socio o se mantiene aparte,
> para no pedir dos veces lo mismo a las familias.

---

## 4. Contenido real que sustituye a los ejemplos

**Esto es lo más valioso que hay pendiente.** Ahora mismo la sección de
Actualidad y el calendario llevan contenido inventado de relleno. En
`03. Actividades AFA` hay **cinco actividades reales del curso 2025–2026** con
sus memorias, y son mucho mejores que cualquier ejemplo:

| # | Actividad | Fecha | Datos que ya tenemos |
|---|---|---|---|
| 01 | 1.er Concurso de Postales Navideñas | 5–19 dic 2025 | **58 alumnos** de todas las etapas · 9 vales de 10 € donados por **Librería Gil** · las postales se donaron a la **Residencia Isasti** (Lanestosa) |
| 02 | Merienda del Carnaval del Atalaya | 13 feb 2026 | **52 personas** en la organización · coste 837,06 € · repostería casera de las familias · disfraces en grupo en infantil |
| 03 | Charla sobre alimentación y atragantamientos (0–5 años) | 15 abr 2026 | Ponente **Lara del Valle**, matrona y consultora IBCLC · **17 familias** · gratuita |
| 04 | Taller de Primeros Auxilios (RCP) con **Cruz Roja** | 29 abr 2026 | 15:00–16:30 · aforo 35 · gratuito para familias asociadas |
| 05 | Merienda literaria | 2026 | Solo hay hoja de respuestas, **sin memoria** |

Tareas que salen de aquí:

- [x] ~~Reescribir las noticias de Actualidad~~ — **hecho.** Seis entradas
      reales en orden cronológico, con los filtros ajustados al contenido real
      (Actividades · Formación · Concursos · La AFA).
- [x] ~~Crear la página del curso pasado~~ — **hecho:**
      `paginas/actividades/curso-2025-2026/`. Las cinco actividades con sus
      cifras de participación, las entidades colaboradoras y un apartado de
      «qué aprendimos» sacado de las propias memorias. Enlazada desde la
      portada, desde Actividades y desde cada noticia.
      **Sin datos personales, sin importes y sin desgloses de gastos**, como
      pediste. Repásala y dime qué ajustar.
- [ ] **Revisar el calendario 2026–2027.** Las fechas que hay ahora (12 y 25 de
      septiembre, 10 de octubre) las puse como marcador de posición. Con el
      histórico se pueden proponer fechas reales: el concurso de postales cae en
      diciembre, la merienda de Carnaval en febrero.
- [ ] **Repetir la charla de atragantamientos.** Su propia memoria lo recomienda:
      *«estaría muy bien repetir en años posteriores»*.
- [ ] **Escribir la memoria de la Merienda literaria**, que es la única de las
      cinco que no la tiene.

---

## 5. Documentos por publicar en `docs/`

La sección de documentación tiene cuatro entradas marcadas como «Pendiente de
publicar». Los originales existen ya:

- [ ] **Estatutos** → hay un `.docx` y ocho fotos JPEG. Hay que **exportar el
      .docx a PDF** (las fotos no valen: pesan más y no se pueden buscar).
      Nombre esperado: `estatutos-afa-atalaya.pdf`
- [ ] **Acta de constitución de la junta** → existe `Acta Asamblea 20260320.pdf`
      firmada. **Antes de publicarla hay que comprobar si contiene NIF**: el acta
      que vi incluye los NIF de los seis miembros de la junta, y eso no puede
      subirse a la web. Habría que publicar una versión sin esos datos.
      Nombre esperado: `acta-constitucion-junta-2026-03-20.pdf`
- [ ] **Memoria del curso** → se puede montar una memoria 2025–2026 juntando las
      cinco actividades. Ojo: las memorias actuales incluyen desgloses de gastos
      con nombres de personas (aparece quién adelantó dinero en efectivo) — eso
      hay que quitarlo de la versión pública.
      Nombre esperado: `memoria-curso-2025-2026.pdf`
- [ ] **Bases de los concursos** → están dentro de la memoria del concurso de
      postales; se pueden extraer.

> Recordatorio: al subir cada PDF hay que quitarle la clase `is-pending` a su
> enlace en `paginas/formularios/index.html` para que deje de estar apagado.

---

## 6. Datos que siguen faltando

### 6.0 ⚠ DESCUADRE DE 120 € EN LA LUDOTECA DE JUNIO (pendiente de tesorería)

Los datos de asistencia que facilitó la junta el 9 de septiembre de 2026 **no
cuadran con las cifras económicas del acta del 29 de mayo**, que está publicada
en `docs/` y la puede descargar cualquiera.

| | Acta del 29 de mayo | Recuento de asistencia |
|---|---|---|
| Usuarios | 31 «alumnos inscritos» | 35 (27 socios + 8 no socios) |
| Familias | no consta | 31 (24 socias + 7 no socias) |
| Recaudado | 1.265 € | 1.385 € si se aplican 35 €/55 € |
| Aporta la AFA | 360 € | 240 € |

Las tres cifras del acta cuadran entre sí (1.265 + 360 = 1.625), pero con los
precios de junio solo son compatibles con **31 usuarios en un reparto 22/9**, o
con **35 usuarios en un reparto 33/2**. Con 27 socios y 8 no socios no salen.

Hipótesis probable: el acta es del **29 de mayo** y la ludoteca fue del **1 al 19
de junio**, así que sus cifras eran una foto de las inscripciones a esa fecha y
después se apuntaron cuatro niños más. Pero es una hipótesis, no un dato.

- [ ] **Preguntar a tesorería** cuánto se ingresó de verdad por la ludoteca de
      junio y cuánto puso la asociación. Con eso se cierra el descuadre.
- [ ] Mientras no esté aclarado, **la web no suma las dos cosas**: publica el
      recuento de asistencia como recuento y atribuye las cifras de dinero al
      acta, con su fecha. No cambiar los 1.265 €/360 € por los 1.385 €/240 €
      calculados: contradiría el PDF del acta que está colgado en la web. Hay
      un comentario explicándolo en
      `paginas/actividades/curso-2025-2026/index.html`, actividad 08.
- [ ] Cuando se confirme, hay un argumento de captación bueno esperando: las
      7 familias no socias pagaron **440 €**; siendo socias habrían pagado
      **406 €** (8 × 35 € + 7 cuotas de 18 €) y además habrían tenido la cuota
      cubierta para el resto del curso. No está publicado porque depende de
      cifras que todavía no cuadran.
- [ ] Ojo con el ratio 24/187: solo el **13 % de las familias socias** usó la
      ludoteca. Es un dato real y no hay que esconderlo, pero tampoco conviene
      destacarlo como argumento de captación, porque juega en contra.

- [x] ~~Publicar el importe de la cuota.~~ Hecho: **18 € por familia**, con
      página propia (`paginas/hazte-socio/`) que lo traduce en beneficios reales.
      Queda **confirmar que sigue siendo 18 € este curso** antes de dar el dato
      por bueno de cara a las familias.
- [ ] **Lista real de cursos del colegio**, para el desplegable del formulario
      de alta.
- [ ] **Aforo del Taller familiar** (ahora dice solo «aforo limitado»).
- [ ] **Temática concreta del Taller familiar** del 25 de septiembre.
- [ ] **Revisar las descripciones de las nueve comisiones**: la lista es la que
      pasó la junta, pero las descripciones de una línea las redacté yo por
      inferencia. Convivencia y Movilidad e Infraestructuras son las que más
      conviene confirmar.
- [ ] **Origen y licencia de la foto de cabecera** (parece generada con IA o de
      banco de imágenes; si fueran niños del colegio haría falta consentimiento).
- [ ] **Número de inscripción en el Registro de Asociaciones de Cantabria.**
      Está en blanco en el certificado de modificación de la junta. Hace falta
      para el aviso legal (apartado 1, marcado con un `TODO` en el HTML) y,
      según el propio acta del 20 de marzo, también para poder optar a
      subvenciones: la asociación solo aparece como activa en 2017.
- [ ] **Ubicación exacta del buzón** de la AFA en el colegio, para la página de
      Contacto.

---

## 7. Mejoras que salen de vuestras propias memorias

Las memorias documentan las dificultades de cada actividad, y varias las resuelve
la web. Merece la pena atacarlas explícitamente:

- [ ] **«Los alumnos de secundaria no se enteraron»** (concurso de postales). El
      cartel estaba en la corchera de la entrada, por donde no pasan. La web es
      justo el canal que no depende de dónde esté el cartel — conviene decirlo en
      la reunión de bienvenida y en los grupos de WhatsApp.
- [ ] **«Falta de lectura de las bases; es necesario contenido más visual»**.
      Cuando se publiquen las bases de un concurso, mejor una página con los
      puntos claros que un PDF denso.
- [ ] **«Algunas personas tuvieron dificultad en localizar el buzón»**. La
      página de Contacto menciona el buzón pero no dice dónde está exactamente.
      Añadir la ubicación concreta.
- [ ] **«Dudas sobre el nivel de protección de datos necesario»**. La política de
      privacidad de la web ya cubre buena parte de esto; conviene que la junta la
      lea y la valide, que es una tarea que sigue abierta.

---

## 8. Revisión legal

Los dos textos se reescribieron por completo el 21 de agosto de 2026 con los
datos reales de los estatutos y de las actas. Ya no son borradores genéricos:
llevan el CIF, el domicilio social, la ley de constitución, la tabla de
tratamientos, los encargados reales (Vercel, Web3Forms y Google) y la AEPD.

- [ ] **Que la junta los lea y los apruebe formalmente**, y que quede en acta.
      No son textos de relleno: comprometen a la asociación.
- [ ] **Revisión por alguien con criterio jurídico**, si hay alguna familia del
      colegio que pueda echarles un ojo. Están redactados con cuidado, pero
      quien los escribió no es abogado y conviene decirlo.
- [ ] **Completar el número de registro** en el aviso legal (ver apartado 6).
- [ ] **Actualizar la fecha de «última actualización»** de los dos textos si se
      cambia algo antes de publicar. Ahora dicen 21 de agosto de 2026.
- [x] ~~Decidir sobre Google Fonts.~~ Hecho: la tipografía Nunito se sirve
      ahora desde `/fonts` (ver `css/fuentes.css`). La web **no hace ninguna
      petición a terceros**, comprobado con el navegador. Eso simplifica mucho
      la política de privacidad.
- [x] ~~Redes sociales.~~ Decidido en agosto de 2026: la AFA no tiene ni prevé
      tener. Se retiraron los iconos del pie, el bloque `redes` de `config.js` y
      el módulo `initSocialLinks`. Si algún día se abren, hay que volver a
      añadirlos y declarar a Meta en la política de privacidad.
- [ ] **Autorización de imagen.** La política dice que solo se publican fotos de
      menores con autorización escrita de la familia. Hay que tener realmente
      ese documento firmado antes de publicar la primera foto en la web.
- [ ] **Revisar las fotos de las memorias** antes de subirlas a la web con el
      mismo criterio.

---

## 8 bis. Cómo se mantiene Actualidad (regla editorial)

Desde agosto de 2026 Actualidad **solo contiene lo que está en marcha**. No es
un archivo. La rutina es esta:

1. Se convoca una actividad → se añade una tarjeta en `paginas/actualidad/` y
   **la misma tarjeta** en el bloque «Lo próximo» de `index.html`. Son dos
   sitios: si se cambia uno hay que cambiar el otro.
2. La actividad termina → se **retira** la tarjeta de los dos sitios.
3. Al cerrar el curso se escribe su página en
   `paginas/actividades/curso-XXXX-XXXX/` y se añade una tarjeta al histórico
   de `paginas/actividades/#historico`.

Consecuencia asumida: habrá meses en que Actualidad esté casi vacía. Para eso
está el párrafo `.news-empty`, que solo hay que desmarcar quitándole `hidden`.

- [ ] Retirar la tarjeta de la **Reunión de bienvenida** después del 12 de
      septiembre de 2026.
- [ ] Retirar la tarjeta del **Taller familiar** después del 25 de septiembre
      de 2026, y escribir su crónica.
- [ ] Al cerrar el curso, crear `curso-2026-2027/` y convertir la tarjeta
      «Curso 2026–2027 · en marcha» del histórico en una tarjeta normal.

---

## 9. Mejoras técnicas (no urgentes)

- [ ] **Dominio propio.** El plan Pro incluye **un dominio gratis el primer
      año**. Da mucha más credibilidad que una URL `*.vercel.app` en una
      circular del colegio.
- [ ] **Página 404 propia**, coherente con el diseño.
- [ ] **`sitemap.xml` y `robots.txt`**, para que Google indexe bien.
- [ ] **Panel de administración.** Ver el apartado siguiente.

### 9.2 Cómo se borra en el equipo de Ignacio

Convención acordada el 6 de diciembre de 2026, y conviene respetarla:

**Nada se borra directamente. Lo que sobre se mueve a una carpeta `borrar/`**
dentro de la misma carpeta donde estaba. Así siempre es reversible: si se ha
movido algo por error, se saca y ya. Vaciar esas carpetas lo hace Ignacio
cuando quiera.

Esto encaja además con cómo funcionan las herramientas: por defecto no pueden
borrar en las carpetas conectadas (`rm` falla con «Operation not permitted»), y
cuando se concede el permiso el borrado es **definitivo, sin papelera**.

Carpetas `borrar/` creadas hasta ahora:

- `05 Carnet de socio\Documentación\borrar\` — lleva una copia duplicada de
  «Carnet de socio - Guia para las familias.pdf». El bueno, el que se descarga
  de la web, es `Website/docs/carnet-socio-guia-familias.pdf`.

### 9.1 ⚠ Finales de línea: por qué a veces un diff sale gigante

Descubierto el 26 de noviembre de 2026, al cambiar cuatro líneas de comentario
y ver un diff de 1.900 líneas.

**Qué pasa.** Los archivos del repositorio están guardados en git con finales
de línea LF (estilo Unix), pero en el disco de Windows están en CRLF. SourceTree
hace la conversión sola en las dos direcciones y por eso tú nunca lo notas. Lo
que no la hace es git cuando se ejecuta desde otro sitio, como las herramientas
de Claude: ahí cada archivo que se toca aparece como si hubiera cambiado entero.

**Cómo distinguir un diff real de uno falso:**

```
git diff --stat                      # lo que parece que ha cambiado
git diff --ignore-cr-at-eol --stat   # lo que ha cambiado de verdad
```

Si el segundo número es mucho más pequeño, lo demás son finales de línea.

**Ya ha colado una vez.** El commit `4d88d56` («Efecto imagenes grandes») lleva
2.163 líneas de ruido en `css/paginas.css`: el cambio real eran 11 líneas. No
rompe nada —el archivo funciona igual— pero ensucia el historial y hace casi
imposible revisar ese commit.

- [ ] **Arreglarlo de raíz con un `.gitattributes`** en la raíz del repositorio:

      ```
      * text=auto
      *.webp binary
      *.woff2 binary
      ```

      Luego, una vez: `git add --renormalize .` y un commit titulado
      «Normalizar finales de línea». Ese commit sí tocará casi todos los
      archivos, y es lo normal: es el precio de hacerlo bien una sola vez.
      A partir de ahí, da igual desde dónde se edite.

      Conviene hacerlo cuando no haya ramas a medias sin fusionar, porque
      complica los merges de lo que estuviera abierto en ese momento.

---

## 10. Sobre Vercel Pro y el panel de administración

Consultado en su documentación:

**Las funciones de servidor NO son lo que se paga.** Están incluidas también en
el plan gratuito (1 000 000 de invocaciones al mes). Pasar a Pro no os
«desbloquea» el servidor: ya lo tenéis.

Lo que Pro aporta de verdad en vuestro caso:

| | Gratis (Hobby) | Pro |
|---|---|---|
| Funciones de servidor | Sí | Sí, con más límites |
| **Uso** | **Solo personal, no comercial** | Sin esa restricción |
| Equipo con roles | No | Sí (puestos de solo lectura **gratis**) |
| Dominio | De pago | **Uno gratis el primer año** |
| Almacenamiento de ficheros (Blob) | Sí | Sí |

**El argumento de peso para pagar no es técnico, es de legitimidad y de
gobierno:** el plan gratuito está limitado a uso personal y no comercial, y una
asociación no es una persona. Y sobre todo, Pro permite que **varias personas de
la junta tengan acceso con roles distintos** en lugar de compartir una cuenta —
que es justo el problema que venimos evitando en todo el proyecto.

### Y sobre el panel de administración

Un panel necesita tres cosas, no una:

1. **Servidor** → lo tenéis en los dos planes.
2. **Almacenamiento** → Vercel Blob para ficheros; una base de datos se contrata
   aparte y tiene coste propio.
3. **Autenticación** → hay que construirla o contratarla. **Esto es el 80 % del
   trabajo real**, y es lo que ningún plan te da hecho.

Mi recomendación sigue siendo la misma que antes, y ahora con más razón: para
esto no hace falta construir nada. Un **CMS basado en Git** (Pages CMS, Decap,
Sveltia) da un panel con login, editor visual y subida de archivos, guarda cada
cambio como un commit y **no necesita servidor, ni base de datos, ni
autenticación propia**. Es menos código, menos que mantener y sin coste.

Construir un panel propio sobre Vercel tiene sentido si algún día necesitáis
algo que un CMS no cubra: control de aforos en tiempo real, un área privada para
socios o pagos en línea. Mientras el objetivo sea «editar textos y subir PDF sin
tocar HTML», el CMS gana por mucho.

---

## Orden que propongo

1. ~~Borrar `paginas/el-afa/`~~ — hecho el 9 de octubre de 2026.
2. Activar el reenvío del Gmail y probar el formulario. **Es lo más antiguo
   que sigue pendiente y lo que de verdad hace falta**: sin ese reenvío, los
   mensajes del formulario de contacto caen en un buzón que nadie mira.
3. Reescribir Actualidad con las cuatro actividades reales.
4. Crear el Google Form de alta y pegar su URL.
5. Publicar estatutos y memoria (con los datos personales quitados).
6. El resto, según vaya haciendo falta.

---

## 11. Hecho el 27 de agosto de 2026

- [x] **Redes sociales.** Corregido el error de la sesión anterior: la web decía
      que la AFA no tenía redes. Sí las tiene. Instagram (@afacolegioatalaya) y
      el grupo de WhatsApp están en `js/config.js`, con iconos en el pie de las
      trece páginas, y **Meta queda declarada en la política de privacidad**,
      incluida la advertencia de que entrar en el grupo expone tu teléfono al
      resto del grupo.
- [x] **Marca propia** en la cabecera, sin el escudo del colegio.
- [x] **Cuatro fotos publicadas**, una por actividad, con pie y texto
      alternativo. La de la charla estaba mal atribuida en la primera versión:
      es la del **eclipse solar**, no una charla genérica, y ya está corregida.
- [x] **Página de la cuota** con el argumento de la ludoteca (35 € socios frente
      a 55 €: veinte euros de ahorro con una cuota de dieciocho).
- [x] **Preguntas frecuentes** como sección del menú, con trece preguntas
      agrupadas por tema en lugar de las cinco escondidas en Formularios.
- [x] ~~Borrar `img/actividades/charla-familias.webp`~~ — **hecho el 9 de
      octubre de 2026.** Era el recorte de 1200×495 de la foto del eclipse,
      sustituido por `eclipse-charla.webp` (1200×698) al confirmarse que las
      caras se podían publicar. Como el original de esa foto sigue en el
      repositorio, el recorte no hacía falta guardarlo.
- [x] **Próximas actividades ocultas.** Se retiraron el calendario del curso, la
      rejilla de la portada y las fichas de la reunión de bienvenida y el taller
      familiar, que tenían fechas inventadas. Las dos carpetas quedan como
      redirección: **bórralas en SourceTree**
      (`paginas/actividades/reunion-bienvenida/` y `taller-familiar/`); el 301
      ya está en `vercel.json`.
- [x] **Ludoteca de septiembre: inscripción abierta** (31 de agosto de 2026). La
      ficha ha pasado de «recogida de interés» a convocatoria de verdad, con las
      fechas (8–30 de septiembre, 17 días lectivos), el precio (45 € socios /
      65 € no socios), el plazo del 4 de septiembre, los datos de la
      transferencia y los datos que hay que enviar. La circular está en
      `docs/circular-ludoteca-septiembre-2026.pdf`, enlazada desde la ficha y
      desde Formularios → Documentación.

      Tres cosas que conviene revisar cuando pase la actividad:

      1. **Retirar la circular de Formularios.** Es una convocatoria con fecha
         de caducidad, no documentación de la asociación. El comentario en el
         HTML lo recuerda.
      2. **Retirar el aviso del cambio de banco** cuando ya no queden circulares
         antiguas circulando (bloque comentado en la ficha).
      3. **Pasar la crónica al histórico del curso 2026–2027** y quitar la
         entrada de Actualidad y de la portada.

- [ ] **La merienda de la ludoteca sigue sin definir.** No aparece ni en la
      circular ni en la web porque no sabíamos si la hay. Si al final se ofrece,
      hay que añadirla a la ficha y a la circular con su precio.
- [x] **El curso 2025–2026 pasa de cinco a ocho actividades.** El acta del 29 de
      mayo documenta tres que faltaban (jornadas culturales, eclipse solar y
      ludoteca de junio) y completa merienda literaria y primeros auxilios. Las
      cifras de cabecera estaban mal: eran 8 actividades, 5 entidades y 3
      talleres, no 5, 3 y 2.
- [x] **Estatutos y las dos actas publicados** en `docs/`, enlazados desde
      Formularios.
- [x] **Acta del 20 de marzo redactada de verdad.** El párrafo que identificaba
      a un asociado concreto se ha sustituido por un resumen neutro, y la página
      se ha convertido en imagen para que **el texto original no se pueda
      extraer del PDF** (comprobado). También se han tapado las dos rúbricas
      manuscritas de la presidenta y la secretaria, dejando los rótulos: una
      firma escaneada en una web pública es una invitación a copiarla. Si
      preferís publicarlas, se revierte.
- [x] **Revisión móvil.** Auditoría automática de las trece páginas a 320, 360,
      390, 430 y 768 px. Tres fallos reales corregidos: desplazamiento
      horizontal de 24 px en La AFA a 320 px (la rejilla de comisiones),
      enlaces de 20-22 px de alto por debajo del mínimo de 24 px de la WCAG
      2.5.8, y la casilla del consentimiento del formulario a 20×20 px. Ahora la
      auditoría sale limpia.
- [x] **Registro de asociaciones.** El acta de mayo confirma que la asociación
      ya está actualizada en el Registro de Consejería, así que el aviso legal
      lo dice. Sigue faltando el número.
