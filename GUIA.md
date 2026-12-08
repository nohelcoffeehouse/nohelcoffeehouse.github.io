# Club Nohel — Guía para ponerla online

La app tiene tres partes en un solo link:
- **Clientes:** entran con Google (Gmail), completan nombre, apellido, DNI y fecha de nacimiento (todo obligatorio, solo +18). Ven sus puntos, los premios y su historial.
- **Caja / mozos:** buscan por DNI, cargan el monto de la compra (los puntos se calculan solos) y canjean premios.
- **Administración:** premios (crear, editar, ocultar), regla de puntos (pesos por punto) y quién del personal tiene acceso.

## Quién puede hacer qué
- **Dueña (solo dsdesimone8@gmail.com):** entra con ese Gmail y ve *Administración*: premios (nombre, puntos, foto, visible u oculto), socios, personal, ajustes y mails. Nadie más puede ver ni cambiar eso, ni siquiera tocando la base de datos.
- **Personal:** los mails que la dueña carga en *Personal*. Entran con su Gmail y ven *Cargar puntos*, *Canjes* y *Actividad*. No pueden cargarse puntos ni canjear para sí mismos.
- **Clientes:** se registran con Gmail, nombre, apellido, DNI, WhatsApp y fecha de nacimiento (+18). **No se puede registrar un DNI ni un mail que ya exista.**

### Cómo se cargan los puntos
En caja se identifica al cliente **solo con su DNI**. El monto se puede:
- **Leer de la foto del ticket:** tocás "Sacar o elegir foto del ticket", la app intenta leer el TOTAL y lo completa. Siempre hay que revisarlo antes de confirmar. La foto queda guardada y se ve en *Actividad* ("Ver ticket").
- **Ingresar a mano.**
La app avisa si al mismo DNI se le cargó algo hace menos de 10 minutos (posible carga repetida) y si el monto es muy alto (más de $150.000).

### Cómo se canjean los premios
1. El cliente toca **Canjear** en la app y le aparece un **código de 4 números** (vence en 24 h; puede cancelarlo).
2. En *Canjes → Pedidos de canje* el personal ve el pedido, toca **Validar y entregar**, compara el código con el del teléfono del cliente y confirma. Recién ahí se descuentan los puntos.
3. Para quien no usa la app, sigue estando el **canje directo por DNI**, junto con los regalos (café del mes, cumple, 15% por volver).

### Funciones del Club
- **Momentos especiales:** de **8 a 10** y de **13 a 16** todos los días, y **del 20 al 25 de cada mes** todo el día. En esos momentos cada nivel suma su extra especial (ver abajo). Se aplica solo al cargar (horario de Argentina).
- **Niveles Grano / Tostado / Barista** (el nivel de cada mes sale de las visitas del **mes anterior**: en diciembre rige lo que hizo en noviembre):
  - Cuenta como visita una compra desde **$6.000**, máximo una por día.
  - 🌱 **Grano** (al sumarte): puntos normales, y **25% más** en momentos especiales. Café de cumple y 15% al volver.
  - 🔥 **Tostado** (6+ visitas en el mes): **10% más de puntos** en cada compra, **35% más** en momentos especiales, y **un upgrade de tamaño de café** por mes.
  - 🏆 **Barista** (10+ visitas en el mes): **15% más de puntos** en cada compra, **50% más** en momentos especiales, y **un café de regalo** por mes.
  - Condición de los regalos: válido para cafés de la carta de cafetería clásica. El regalo del mes no se acumula.
  - En los momentos especiales se aplica el extra especial en lugar del normal (no se suman). Todo se ajusta en *Ajustes → Puntos* y *Ajustes → Niveles*.
- **Cumpleaños:** le regalamos un café. Vale desde 3 días antes hasta 3 días después del cumple; el cliente lo ve en la app junto con un botón para reservar el festejo por WhatsApp. En caja aparece para "Entregar" y no se puede dar dos veces.
- **Invitá a un amigo:** cada socio tiene un código y un link para compartir por WhatsApp. En la primera compra del invitado, los dos reciben los puntos (150 por defecto).
- **Catálogo de Nohel:** los 7 premios de la tienda de puntos anterior, con los mismos puntos (Medialuna 300, Cortado en jarrito 320, Latte 400, Cookie Nutella Lover 800, Desayuno Clásico 900, Cheesecake con frutos rojos 1.100, Desayuno proteico 1.250). Se cargan con un botón en *Premios*. Regla de puntos: $10.000 = 100 puntos.
- **Base de socios:** al registrarse se pide WhatsApp y fecha de nacimiento. En *Socios* filtrás por "Todos", "Cumplen esta semana" o "Sin venir 30+ días", y con "Enviar" se abre WhatsApp con el mensaje listo para cada uno. También podés copiar los números o la planilla completa.
- **Te extrañamos (30 días sin venir):** 15% de descuento en toda la carta en la visita en que vuelve. El cliente lo ve en la app; en caja aparece "Le corresponde: 15% de descuento" al buscar su DNI o al cargar puntos, y se marca como entregado para que valga una sola vez. El porcentaje se cambia en *Ajustes* (0 lo desactiva).
- **Avisos automáticos por mail** (al Gmail de cada socio): bienvenida, cumpleaños (3 días antes), "te extrañamos" (a los 30 días sin venir), premio alcanzado y subida de nivel. Cada uno se prende o apaga en *Ajustes*, donde también se puede **editar el texto** y ver cómo queda. Todos llevan un link para darse de baja con un clic.

> Por ahora WhatsApp queda manual (botón "Enviar" en *Socios*). Hacerlo automático requiere la API oficial de WhatsApp Business, que se cobra por mensaje.

Servicios que usa: **Firebase** (de Google) para la app y la base de datos, y **Brevo** para enviar los mails (gratis hasta 300 por día).

---

## 1. Crear el proyecto (10 min, desde la compu)

1. Entrá a https://console.firebase.google.com con el Gmail de Nohel → **Agregar proyecto** → nombre `club-nohel` → podés desactivar Google Analytics.
2. **Authentication** → Comenzar → pestaña *Método de acceso* → **Google** → Habilitar → elegí el correo de asistencia → Guardar.
3. **Firestore Database** → Crear base de datos → ubicación `southamerica-east1 (São Paulo)` → modo **producción**.
4. ⚙️ **Configuración del proyecto** → *Tus apps* → ícono web `</>` → nombre "Club Nohel" → registrar. Te muestra un bloque `firebaseConfig = { apiKey: ..., authDomain: ..., projectId: ..., appId: ... }`. Copialo.
5. Abrí `index.html`, buscá `const FIREBASE_CONFIG = null;` y reemplazalo por tu bloque, así:
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "club-nohel.firebaseapp.com",
     projectId: "club-nohel",
     appId: "1:123:web:abc"
   };
   ```
   (Estos datos no son secretos: es normal que estén en la página. La seguridad la dan las reglas del paso 6.)

## 2. Subir la app y las reglas de seguridad

Necesitás Node.js instalado (https://nodejs.org). En una terminal, dentro de la carpeta con los archivos:

```bash
npm install -g firebase-tools
firebase login
firebase use --add          # elegí club-nohel
firebase deploy --only hosting,firestore   # sube la app y las reglas
```

Te devuelve el link, tipo `https://club-nohel.web.app`. Ese es el link para clientes y personal.

## 3. Entrar como dueña

No hace falta configurar nada: el mail **dsdesimone8@gmail.com** ya tiene acceso total. Entrá a la app con ese Gmail y vas a ver *Administración*. Desde *Personal* das acceso al resto del equipo.

Después, desde *Administración*:
1. En *Premios* tocá **"Cargar el catálogo de Nohel"** (los 7 premios) y agregales foto si querés.
2. En *Personal* cargá los Gmail del equipo.
3. En *Ajustes* revisá la regla de puntos, los momentos especiales, los niveles, los puntos por invitar y **el WhatsApp del local**.

## 4. Activar los mails automáticos

Esto se puede hacer después de tener la app andando.

1. **Plan Blaze:** en la consola de Firebase, abajo a la izquierda → *Actualizar* → **Blaze**. Pide una tarjeta, pero con el uso de una cafetería queda dentro de la parte gratuita. Te recomiendo poner una **alerta de presupuesto** (ej. USD 5) en el mismo paso.
2. **Brevo:** creá una cuenta gratis en https://www.brevo.com con el mail del local. Verificá el remitente (el mail desde el que van a salir los avisos). Después, en *SMTP y API* → pestaña **SMTP**, generá una clave SMTP. Anotá el **login** y la **clave**.
3. **Extensión de mails:** en la consola de Firebase → *Extensions* → buscá **Trigger Email from Firestore** → *Instalar*. Completá:
   - *SMTP connection URI:* `smtps://TU_LOGIN@smtp-relay.brevo.com:465`
   - *SMTP password:* la clave SMTP de Brevo
   - *Email documents collection:* `mail`
   - *Default FROM address:* `Club Nohel <el-mail-verificado-en-brevo>`
   - *Default REPLY-TO address:* el mail del local (así, si alguien responde el saludo de cumple para reservar, te llega a vos)
   - Ubicación: `southamerica-east1`
4. **Subir las funciones** que deciden cuándo mandar cada aviso:
   ```bash
   cd functions && npm install && cd ..
   firebase deploy --only functions,hosting
   ```
   La primera vez puede pedirte habilitar algunas APIs de Google Cloud: aceptá.
5. Entrá a *Ajustes* en la app y tocá **Guardar ajustes** una vez (así se guarda el link de la app que va en los mails). Ahí mismo prendés o apagás cada aviso y ves cómo queda.

**Cómo funcionan:**
- *Bienvenida:* apenas se registra.
- *Cumpleaños:* todos los días a las 10 se revisa quién cumple en los próximos 3 días. Llega una vez por año.
- *Te extrañamos:* a las 10, a quien lleva los días configurados sin venir (30). Llega una vez por cada racha sin venir.
- *Premio alcanzado:* cuando una carga de puntos le alcanza para un premio nuevo.
- *Resumen del mes:* el día 1, a **todos los socios**: su nivel del mes, beneficios, regalo del mes (y el café si cumple ese mes), sus puntos, el mejor premio que ya le alcanza, cuánto le falta para el siguiente y cuántas visitas necesita para el nivel del mes que viene.
- Si alguien se da de baja, no recibe más mails; sus puntos siguen igual.
- Brevo gratis manda hasta **300 mails por día**: sobra para estos avisos. Para una agenda semanal a muchos socios, armala como campaña en Brevo (copiá la planilla desde *Socios*).

## 5. Dominio propio (opcional)

Firebase Hosting → *Agregar dominio personalizado* (ej. `club.nohelcoffeehouse.com.ar`). Después agregá ese dominio en Authentication → Configuración → *Dominios autorizados*.

---

## Plantillas de los mails

Las palabras entre llaves se reemplazan solas: {nombre}, {codigo} (código para invitar), {regla} ($10.000 = 100 puntos), {franjas} (momentos con puntos extra), {puntosReferido}, {descuento}, {premio}, {puntos}, {nivel}, {beneficios}. Se editan desde *Ajustes → Avisos automáticos por mail → Editar texto*.

**1. Bienvenida** — apenas se registra
- Asunto: ¡Bienvenido/a al Club Nohel, {nombre}! ☕
- Texto: ¡Qué bueno tenerte en el Club! Así funciona: en cada compra decí tu DNI en caja o al mozo y sumás puntos ({regla}). {franjas} Con tus puntos canjeás medialunas, cafés, cookies, desayunos y más. Mirá todos los premios en la app. Y si invitás a un amigo con tu código {codigo}, en su primera compra ganan {puntosReferido} puntos cada uno. ¡Te esperamos!

**2. Cumpleaños** — 3 días antes, una vez por año
- Asunto: 🎂 ¡Feliz cumple, {nombre}! Te regalamos un café
- Texto: Se viene tu cumple y lo queremos festejar con vos. Te regalamos un café para que lo disfrutes en Nohel durante la semana de tu cumpleaños (desde 3 días antes hasta 3 días después). Solo decí tu DNI en caja. ¿Querés festejar en Nohel con amigos o familia? Respondé este mail y te ayudamos a armar la reserva. ¡Feliz cumple!

**3. Te extrañamos** — a los 30 días sin venir
- Asunto: {nombre}, te extrañamos ☕ Volvé con {descuento}% off
- Texto: Hace un tiempo que no pasás por Nohel y queremos verte de nuevo. En tu próxima visita tenés {descuento}% de descuento en toda la carta. Decí tu DNI en caja antes de pagar para usarlo. Válido para una visita. ¡Te esperamos!

**4. Premio alcanzado** — cuando sus puntos llegan a un premio
- Asunto: ¡Ya podés canjear: {premio}! 🎁
- Texto: Sumaste {puntos} puntos y ya te alcanza para {premio}. Pedilo en caja o al mozo con tu DNI cuando quieras. Si preferís seguir juntando, mirá los demás premios en la app.

**5. Resumen del mes** — el día 1, a todos los socios
- Asunto: {nombre}, tu resumen de {mes} en Nohel ☕
- Introducción (editable): ¡Arrancó {mes}! Te contamos cómo venís en el Club Nohel y todo lo que tenés para disfrutar este mes.
- Después vienen secciones armadas solas para cada socio: **Tu nivel del mes** (y con cuántas visitas lo ganó), **Tus puntos** (premio que ya puede canjear, próximo premio con barra de avance y cuánto le falta), **Tus regalos del mes** (upgrade o café según nivel, y café de cumple si cumple ese mes, con la condición de cafetería clásica), **Tus beneficios** y **Cómo llegar al siguiente nivel**. Cierra con el botón "Ver mis puntos y premios".

Todos los mails llevan el encabezado violeta con el logo en marrón, el botón para ver los puntos y, al pie, el link para darse de baja.

---

## Cómo se usa en el día a día

- **Cargar puntos:** pestaña *Cargar puntos* → DNI + monto → muestra el nombre del cliente para confirmar → Confirmar.
  La pantalla de confirmación muestra el desglose: puntos base, extra por nivel (y si es momento especial), y bono de invitación si es su primera compra.
- **Canjes y regalos:** DNI → arriba aparecen los regalos sin costo que le corresponden (regalo del mes de Tostado o Barista, café de cumple, 15% off por volver) con botón "Entregar"; abajo, los premios por puntos (solo se habilitan los que le alcanzan).
- **Actividad:** las últimas 40 cargas, canjes, bonos y regalos, con DNI y quién del personal lo hizo.
- **Socios (solo administradores):** agenda semanal, saludos de cumple y mensajes de vuelta por WhatsApp.

## Seguridad incluida
- El DNI es único: no se pueden crear dos cuentas con el mismo DNI.
- La edad mínima de 18 se controla en la app **y** en el servidor.
- Un cliente nunca puede sumarse puntos: solo el personal autorizado, y queda registrado quién lo hizo.
- Cada cliente ve solo sus datos.

## Importante para difundirla
- **Instagram y otras apps abren links en su navegador interno, y Google bloquea el login ahí.** En el link de la bio o historias, aclarales: "tocá ··· → Abrir en el navegador". Mejor aún: un QR en el mostrador, que abre directo en Chrome/Safari.
- Desde el celular pueden "Agregar a pantalla de inicio" y queda como una app.
- Pasar a los clientes de la tienda de puntos actual: ellos se registran en la nueva y, si querés respetarles el saldo, se los cargás desde *Cargar puntos* (podés hacer un ajuste con el monto equivalente).

## Colores
Paleta: violeta #5a3e50 (principal y fondo), marrón #b69e86 (logo, botones, tarjeta de puntos) y crema #e6d9c4 (letras y recuadros). Títulos en Josefin Sans.

## Archivos
- `logo-nohel.png` — el logo de Nohel en marrón (#b69e86) con fondo transparente; se usa en la app y en los mails.
- `index.html` — la app completa (si `FIREBASE_CONFIG` es `null` corre en modo demo).
- `firestore.rules` — reglas de seguridad de la base de datos.
- `firebase.json` — configuración para publicar.
- `functions/` — los avisos automáticos por mail (se suben en el paso 4).
