# Mujer Divina — Guía del Proyecto

> **Para Claude:** Este archivo contiene todo el contexto para continuar el trabajo en este proyecto desde cualquier dispositivo. Léelo completo antes de hacer cambios.

Mujer Divina es una plataforma devocional cristiana para mujeres (20–40 años), con
una **tienda** de productos físicos y una sección de crecimiento espiritual
("El Mapa de Ella"). Todo en español, tono íntimo y pastoral.

---

## 1. Qué es y dónde vive

- **Sitio en producción:** https://mujerdivina.app y https://devocional.mujerdivina.app
  (ambos dominios sirven la MISMA app desde el mismo proyecto de Vercel).
- **Hosting:** Vercel (proyecto `mujer-divina`). Cada `git push` a `main` despliega
  automáticamente en ~1 minuto.
- **Dominio:** `mujerdivina.app` comprado en GoDaddy, apuntando a Vercel.
- **Repositorio:** `git@github.com:linagaitanpe29-gif/mujer-divina.git`

### Cómo se despliega (push con la llave SSH del proyecto)
```bash
cd /Users/lina/Documents/mujer-divina
git add .
git commit -m "descripción del cambio"
GIT_SSH_COMMAND="ssh -i /Users/lina/.ssh/mujer_divina_key -o StrictHostKeyChecking=no" git push origin main
```
> La llave `mujer_divina_key` está en `~/.ssh/` del computador de Lina. Sin ella el push falla.

---

## 2. Arquitectura (sencilla a propósito)

- **SPA en HTML/CSS/JS puro** — sin frameworks. Ruteo por hash (`#/...`).
- Archivos clave:
  - `index.html` — todas las páginas (secciones `<section class="page">`).
  - `app.js` — lógica: router, auth, tienda/checkout, roadmap, devocionales.
  - `styles.css` — todos los estilos.
  - `build.js` — genera `manifest.json` a partir de los `.md` de `devocionales/`.
  - `devocionales/*.md` — devocionales (frontmatter + markdown). Ver skill `devocional`.

### Rutas (hash routing)
| Ruta | Página | Requiere login |
|------|--------|----------------|
| `#/` y `#/tienda` | Tienda (inicio) | No |
| `#/devocional` | Devocional del día | No |
| `#/archivo` | Archivo de devocionales | No |
| `#/devocional/<slug>` | Devocional específico | No |
| `#/producto/<slug>` | Página propia de un producto (link compartible) | No |
| `#/gracias` | Página post-pago | No |
| `#/roadmap` | El Mapa de Ella (Sistema CREA) | **Sí** |
| `#/ingresar`, `#/registrarse` | Login / registro | No |

Solo `#/roadmap` es privada. La lista está en `PUBLIC_ROUTES` (arriba de `app.js`).

**Páginas propias por producto:** cada producto tiene su link compartible
`#/producto/<slug>` (slugs: `caja-de-promesas`, `la-santa-biblia`,
`cuaderno-devocional`, `indices-biblicos`, `kit-mujer-divina`). No se duplica
contenido: `App.renderProducto` **clona** la tarjeta del producto de la tienda
(identificada con `data-slug`) y la muestra sola. `App.decorarTienda` inyecta en
cada producto el enlace "Ver página del producto →" y hace clicable la foto y el
título para abrir su página. Para agregar/quitar un producto: basta con ponerle
`data-slug` a su tarjeta en `index.html`.

### Diseño / marca
- Fuentes: Marcellus (`--f-title`), Italiana (`--f-script`), Jost (`--f-sans`).
- Paleta (variables CSS en `styles.css`):
  `--rose #D7AAB5` · `--gold #CDA349` · `--gold-faint #FDF7E8` · `--cream #FDFDF8`
  `--text #6B3A48` · `--text-mid #9C6D7A` · `--dark #3A1C25`

---

## 3. Supabase (Auth + tabla `pedidos`)

### Auth
- Solo `#/roadmap` requiere login. Todo lo demás es abierto.
- **Lista blanca de correos** en `app.js` (`APPROVED_EMAILS`): solo esos correos pueden
  registrarse. Para dar acceso a alguien nueva, se agrega su correo a ese array.
- Config en Supabase: proveedor **Email activado**, **Confirm email desactivado**
  (las usuarias entran de una con correo + contraseña + cómo quieren ser llamadas).
- **Credenciales en el código** (`app.js`): solo la `anon key` (pública, segura para el
  frontend). ⚠️ **NUNCA** poner la `service_role key` en el código del frontend.

### Tabla `pedidos` (persistencia de pedidos para el webhook de Wompi)
Guarda cada pedido ANTES de ir a pagar, para que el webhook de Wompi (servidor a
servidor) pueda encontrarlo y mandar los correos sin depender del navegador de la
clienta. Ver §4 "Confirmación de pago" para el flujo completo.

```sql
create table if not exists pedidos (
  referencia text primary key,
  estado text not null default 'pendiente',   -- 'pendiente' | 'pagado'
  monto_centavos integer,
  email_cliente text,
  datos jsonb not null,                        -- el objeto `pedido` completo
  created_at timestamptz not null default now(),
  pagado_at timestamptz
);

alter table pedidos enable row level security;

create policy "insert publico" on pedidos
  for insert to anon
  with check (true);
```
- El **frontend** (`App.guardarPedido` en `app.js`) inserta con la `anon key` — la
  política de RLS de arriba permite **solo insertar**, nunca leer ni modificar. Así
  una clienta no puede ver los datos de otra aunque tuviera la anon key.
- El **backend** (`lib/pedidos.js`) lee y actualiza con la `service_role key`
  (variable de entorno `SUPABASE_SERVICE_KEY` en Vercel — bypasea RLS). ⚠️ Esa llave
  **nunca** va en el frontend ni en el repositorio.

---

## 4. Tienda y flujo de compra (IMPORTANTE)

### Productos y precios
> ⚠️ **1 ago 2026:** terminó la promoción de "precios de lanzamiento" (corría hasta el
> 31 jul). Se quitó el precio tachado, el badge "Precio de lanzamiento" y el banner
> superior del sitio. Kit y Biblia subieron a precio nuevo; los otros tres quedaron
> fijos en su antiguo precio de lanzamiento (ya no es un descuento, es el precio normal).
> Los "Link de pago Wompi" de la tabla son solo de referencia — el cobro real **nunca**
> pasa por esos links fijos, siempre por Wompi Web Checkout dinámico (ver más abajo).

| Producto | Precio | Link de pago Wompi (referencia) |
|----------|--------|--------------------|
| Caja de Promesas | $85.000 | `checkout.wompi.co/l/Ner44D` |
| La Santa Biblia | $139.000 | `checkout.wompi.co/l/dCxbkY` |
| Cuaderno Devocional | $59.000 | `checkout.wompi.co/l/sdzyIS` |
| Índices Bíblicos | $29.000 | `checkout.wompi.co/l/OQFMxx` |
| Lapicero Dorado | $12.000 | — (solo upsell en checkout) |
| Kit Mujer Divina | $279.000 | `checkout.wompi.co/l/dRw8pT` |

> ⚠️ **8 dic 2026:** Biblia y Kit subieron +$10.000 (Biblia $129.000→$139.000, Kit
> $269.000→$279.000).
>
> ⚠️ **17 dic 2026 → revertido el 26 dic 2026:** se probó un 10% de descuento en todos
> los productos (precio tachado + nuevo + badge "-10%") junto con el regalo de
> Masterclass/Workbook de la entrada de abajo. Lina pidió quitar ambos y dejar la página
> como estaba — los precios de la tabla de arriba son otra vez los reales (de lista) en
> `index.html` y en `App.UPSELLS` (`app.js`).
>
> ⚠️ **14 dic 2026:** se quitó la "lista de espera" de Biblia y Kit (ya volvió el
> inventario) — ambos se compran normal, con el aviso estándar de envío de 3 a 5 días
> hábiles del checkout. También se quitó la promoción de **Índices Bíblicos de regalo
> por la compra del Kit** (banner "Por la compra de tu Kit..." + badge "🎁 Índices de
> regalo" + upsell gratis en el checkout) — ya no se regalan, el Kit ahora ofrece los
> Índices como upsell pagado ($29.000), igual que la Biblia. El mecanismo
> `.prod-soldout`/`.kit-soldout` + `.prod-waitlist`/`.kit-waitlist` sigue en `styles.css`
> por si algún producto vuelve a quedar en lista de espera más adelante.
>
> ⚠️ **30 dic 2026:** Caja de Promesas y Kit Mujer Divina entran en **lista de espera**
> (sí se pueden comprar, pero avisando que vuelven a estar disponibles en
> **aproximadamente 5 a 12 días hábiles** — más amplio que el "~7 días" que se usó antes
> para Biblia/Kit) — badge `.prod-soldout`/`.kit-soldout`, nota
> `.prod-waitlist`/`.kit-waitlist`, nombre del pedido con sufijo "(lista de espera)" y
> botón "Reservar... (lista de espera) →". La Santa Biblia, Cuaderno Devocional, Índices
> Bíblicos y Lapicero Dorado siguen disponibles normal. Revisar si este estado sigue
> vigente al leer esto.

### Envío (se cobra en línea, sumado al pago — según ciudad × contenido del carrito)
La clienta elige su ciudad; el envío se calcula según **categoría del destino × tamaño
del paquete** (`App.calcularEnvio` en `app.js`) y **se suma al total** que se cobra por
Wompi junto con el/los producto(s) — ya NO es contra entrega.

- **Tamaño real del pedido** (`App.pesoEnvio` en `app.js`, categorías confirmadas por Lina
  con sus envíos reales de Interrapidísimo):
  - Biblia/Cuaderno ("pesado") solos van en `1kg`. Súmales Índices o Lapicero y sigue en
    `1kg` (no agregan peso). Súmales cualquier otro producto que sí pese (otra unidad de
    sí mismos, el otro, o una Caja de Promesas) y sube a `2kg`.
  - Caja de Promesas ("apilable") es más compacta: 2 unidades siguen en `1kg`, desde la 3ª
    sube a `2kg`.
  - Índices Bíblicos y Lapicero Dorado ("liviano") no agregan peso al paquete.
  - Kit: caso aparte — pesa **2kg** cada uno (⚠️ corregido el 7 dic 2026: se estaba
    cobrando como si 1 Kit fuera 1kg y estaba mal); 2 Kits pesan `4kg` (confirmado) — es
    lineal, 2kg por cada Kit del pedido.
  - Kit + algún producto que sí pese (Biblia/Cuaderno/Promesas): caja mixta sin tarifa
    exacta — el envío queda a cobro de la transportadora (`ENVIO_NOTA_KIT_MIXTO`).
- **Categorías** (campo `z` de cada municipio en `ciudades.js`) y tarifa
  (`TARIFA_INTERRAPIDISIMO` + `ENVIO_TARIFAS` en `app.js`), 1kg / 2kg:
  | Categoría (`z`) | Cubre | 1kg | 2kg |
  |-----------|-------|------|------|
  | `metro` | Área Metro Medellín — domiciliario propio (plana) | $15.000 | $15.000 |
  | `regional` | Antioquia (resto) + Eje Cafetero (Quindío, Risaralda, Caldas) | $13.500 | $17.900 |
  | `metropolitano` | Capitales / ciudades principales (Bogotá, Cali, Barranquilla…) | $19.500 | $24.400 |
  | `fronteriza` | Capitales de frontera con 2kg más caro (Arauca, Pasto, Cúcuta) | $19.500 | $27.500 |
  | `municipal` | Resto de municipios (no capital) | $21.900 | $26.800 |
  | `remoto` | Amazonas (Leticia, Puerto Nariño) — sin acceso terrestre, envío aéreo (plana) | $54.000 | $54.000 |
  > En `remoto`, el Kit Mujer Divina es la excepción: por su tamaño cuesta **$60.000** en vez
  > de $54.000 (confirmado por Lina), sin importar que pese igual 1kg que el resto.
- Tarifas actualizadas el 7 dic 2026 con un listado real de Lina (ciudades de Antioquia,
  Cundinamarca/Bogotá y capitales de otros departamentos), +$1.000 sobre la tabla anterior
  de jul 2026. Al revisarlo salieron 2 correcciones de clasificación, no solo de precio:
  Chía/Cajicá/Facatativá/Funza estaban en `municipal` pero cobran igual que Bogotá
  (`metropolitano`), y Arauca/Pasto/Cúcuta necesitaban su propia categoría (`fronteriza`)
  por su 2kg más caro. Si llegan más ciudades con precio real que no calce con su categoría
  actual, es señal de que falta reclasificarlas o crear otra categoría — no asumir que el
  cobro ya está bien solo porque la ciudad tiene una zona asignada.
- El checkout muestra "Envío" y "Total a pagar" (`co-envio-info` / `co-total-row` en
  `index.html`, actualizados por `App.updateEnvio` / `App.actualizarTotalPagar`) apenas
  se elige la ciudad, y se recalculan si la clienta agrega el complemento (cross-sell).
- En `App.submitCheckout`, el envío se suma a `payCents` (después del producto y el
  complemento) y su detalle queda en `pedido.envio` / dentro de `pedido.precio`.
- El área metro "lejano" (barrios muy alejados de Envigado, ~$22.000) **no** se detecta
  solo con la ciudad — por ahora toda el área metro cobra $15.000 plano; ajustar a mano
  si aplica.

> ⚠️ **Historial:** el 27 jul 2026 se implementó esto mismo y se revirtió el mismo día
> (commit `a8cab47`) sin razón documentada. Se reimplementó el 29 jul 2026 sobre la
> arquitectura de pago/webhook vigente en ese momento, esta vez con las **categorías
> reales** de Interrapidísimo (antes eran 4 zonas aproximadas sin base real). Si se
> vuelve a revertir, dejar registrado el motivo en el commit para no repetir el ciclo.

> **Buscador de ciudad:** el checkout tiene un campo con autocompletado sobre los
> **1.104 municipios de Colombia** (archivo `ciudades.js`, fuente DANE). Cada municipio
> trae su categoría (`z`) y se muestra como "Municipio, Departamento" para desambiguar
> nombres repetidos (ej. Armenia/Antioquia vs Armenia/Quindío). Es obligatorio elegir de
> la lista.

> **Dirección estructurada:** la clienta arma la dirección con campos separados
> (tipo de vía · número · # · placa · barrio) y `submitCheckout` los une en un solo texto
> ("Carrera 20B # 15-43, Barrio La Ford"). Así no falta nomenclatura. El apto/torre va en
> "Indicaciones adicionales" (`notas`).

### El flujo de checkout paso a paso (`App.submitCheckout` en `app.js`)
1. La clienta llena el formulario (nombre, correo, celular, **ciudad**, dirección, notas)
   y da "Continuar al pago".
2. **TODA compra** (un solo producto, carrito, con complemento, o el Programa) se cobra
   por **Wompi Web Checkout** (`App.pagarCarritoWompi`) — nunca por los links fijos de
   cada producto.
3. **Antes de redirigir a Wompi**, `App.guardarPedido` inserta el pedido completo en la
   tabla `pedidos` de Supabase (referencia + estado `pendiente` + todos los datos). El
   pedido también queda en `localStorage` (`md_pedido_pendiente`) como respaldo local.
4. **NO se manda ningún correo todavía** (ya no existe el aviso de "🛒 CARRITO").
5. Cuando el pago queda **APPROVED**, hay DOS vías que confirman la venta — ambas pasan
   por `api/confirmar-venta.js` o su lógica gemela en el webhook, que son **idempotentes**
   (si una ya mandó los correos, la otra no los duplica):

   - **🔒 Vía principal — Webhook de Wompi (`api/wompi-webhook.js`):** Wompi llama
     **directamente a nuestro servidor** apenas el pago se aprueba, **sin pasar por el
     navegador de la clienta para nada**. Verifica la firma del evento con
     `WOMPI_EVENTS_SECRET`, busca el pedido en Supabase por `referencia` y manda los
     correos. Esta es la vía que garantiza la confirmación **aunque la clienta cierre
     la pestaña, pierda señal o pague desde un navegador raro** (webview de Instagram,
     etc.) justo después de pagar.
   - **Vía de respaldo — retorno del navegador:** si el navegador SÍ vuelve (redirect
     automático de Wompi Web Checkout con `?id=...`, verificado por
     `App.verificarPagoWompi`) o la clienta toca **"✅ Ya realicé mi pago"**
     (`App.confirmarPagoManual`), también se llama a `api/confirmar-venta.js`. Gracias
     a la marca atómica `pendiente → pagado` en Supabase, si el webhook ya procesó la
     venta, esta vía no vuelve a mandar los correos (y viceversa).

**Regla para Lina:** solo llegan correos de **ventas efectivamente pagadas**, y llegan
**solos**, sin depender de que la clienta haga nada después de pagar.
**Wompi → Transacciones** sigue siendo la **fuente de verdad** de los pagos reales.

> ⚠️ **Historial:** hasta el 31 jul 2026, comprar un solo producto (sin carrito ni
> complemento) usaba el link fijo de Wompi, que no tiene redirect configurado — si la
> clienta cerraba esa pestaña sin volver a tocar el botón manual, la venta no dejaba
> ningún rastro (causó al menos una venta perdida). Primero se corrigió que TODO
> pasara por el Web Checkout dinámico (confirma sola al volver el navegador); luego,
> como eso seguía dependiendo del navegador, se agregó el **webhook** (servidor a
> servidor) como vía principal — ya no depende de que la clienta haga nada.

### ⚙️ Configuración pendiente del webhook (hazlo tú, una sola vez)
1. **Supabase:** crea la tabla `pedidos` corriendo el SQL de la sección 3 en el
   **SQL Editor** de tu proyecto (dashboard.supabase.com → tu proyecto → SQL Editor).
2. **Vercel → Environment Variables**, agrega dos variables nuevas:
   - `SUPABASE_SERVICE_KEY` = la **service_role key** de Supabase (Project Settings →
     API → "service_role" — NO la anon key, esa ya está en el código).
   - `WOMPI_EVENTS_SECRET` = el **secreto de eventos** de Wompi (dashboard de Wompi →
     Desarrolladores/Secretos → "Eventos" — distinto del secreto de integridad).
3. **Wompi → Desarrolladores → Eventos (webhooks)**: pon la URL
   `https://mujerdivina.app/api/wompi-webhook` y guarda. Wompi suele ofrecer un botón
   para **mandar un evento de prueba** — úsalo para confirmar que todo quedó bien
   (revisando los logs de la función en Vercel → Deployments → el último → Logs).

### Carrito de compras + cobro del total por Wompi (Web Checkout)
- **Carrito propio** (estilo Shopify, sin perder el diseño): ícono en el nav con contador,
  botón "Agregar al carrito" por producto, drawer lateral con cantidades y subtotal.
  Estado en `localStorage` (`md_cart`); la info de cada producto se lee de su tarjeta
  (`App.productoInfo`). Todo en `App.cart` (`app.js`).
- **"Finalizar compra"** abre el checkout en **modo carrito** (`App._carritoMode`): mismo
  formulario (ciudad, dirección, cartica del Kit) pero para todo el pedido junto.
- **Cobro del TOTAL:** al enviar, `App.pagarCarritoWompi` pide la firma a la función
  serverless `api/wompi-firma.js` y redirige a **Wompi Web Checkout**
  (`checkout.wompi.co/p/`). Firma = `SHA256(referencia + montoCentavos + COP + secreto)`.
- **Confirmación automática:** al volver de Wompi (`?id=...` en la URL), `App.checkWompiReturn`
  + `App.verificarPagoWompi` consultan `production.wompi.co/v1/transactions/{id}`; si está
  **APPROVED** se envían solos los correos de VENTA y se vacía el carrito (sin botón manual).
- **Llaves:** la **pública** (`WOMPI_PUBLIC_KEY` en `app.js`) es segura en el frontend.
  El **secreto de integridad** va en Vercel como variable de entorno
  **`WOMPI_INTEGRITY_SECRET`** (Project Settings → Environment Variables) — nunca en el código.
- **Tanto el carrito como "Comprar ahora"** cobran el TOTAL (producto + envío) por
  Wompi Web Checkout (`App.pagarCarritoWompi`) y confirman solos al volver (`?id=`).
  Los links fijos de Wompi de cada producto ya no se usan para el pago.

---

## 5. Correos automáticos (Resend — propio, ya NO EmailJS)

Los correos se envían desde **nuestra propia función serverless** `api/enviar-correo.js`
(Vercel), usando **Resend**. Ya NO se usa EmailJS (se quitó porque el plan gratis de 200
correos/mes se agotaba). Los correos salen desde el dominio propio → menos spam.

- **Remitente:** `Mujer Divina <hola@mujerdivina.app>` (constante `FROM` en la función).
- **Aviso a Camila:** `camilagutierrezmentora@gmail.com` (constante `CAMILA_EMAIL`).
- **Llave secreta:** `RESEND_API_KEY` como variable de entorno en Vercel (nunca en el código).
- **Dominio verificado en Resend:** `mujerdivina.app` (registros DNS agregados en Vercel).

### Cómo se llama (frontend → backend)
`App.enviarCorreo(tipo, pedido, estado)` en `app.js` hace `POST /api/enviar-correo` con:
- `tipo: 'camila'` → aviso interno con todos los datos + `estado` ("🛒 CARRITO", "✅ VENTA
  PAGADA", "🎓 INSCRIPCIÓN CURSO"). El `estado` es también el asunto del correo.
- `tipo: 'clienta'` → confirmación de compra al correo de la clienta (`pedido.email_cliente`).

Las plantillas HTML (marca rosa/dorado) viven en `lib/correos.js` (`plantillaCamila` y
`plantillaClienta`), compartidas por `api/enviar-correo.js`, `api/confirmar-venta.js` y
`api/wompi-webhook.js`. Para cambiar textos/diseño, se editan ahí.

### 🎁 Regalo de Masterclass + Workbook (14 dic 2026, automático quitado el 26 dic 2026)
Existe la plantilla `plantillaRegalo` (en `lib/correos.js`) con el regalo de la
**Masterclass para crear su Prayer Board + su workbook descargable** (asunto "🎀 ¡Tu
Prayer Board 2027 está aquí!"). Los links (Google Drive, compartidos por Lina) están en
las constantes `MASTERCLASS_LINK` y `WORKBOOK_LINK` al inicio de `lib/correos.js`.

Del 14 al 26 dic 2026 este correo se mandaba **automático** con cada compra pagada, como
tercer correo dentro de `enviarVenta`. Lina pidió quitar la promo y el regalo de la página
— `enviarVenta` volvió a mandar solo los dos correos de siempre (aviso a Camila +
confirmación a la clienta). `plantillaRegalo` y el `tipo: 'regalo'` de
`api/enviar-correo.js` se dejaron intactos para poder seguir mandándolo **a mano** a
alguien puntual (así se usó varias veces mientras estuvo activo):
```bash
curl -X POST https://www.mujerdivina.app/api/enviar-correo \
  -H "Content-Type: application/json" \
  -d '{"tipo":"regalo","pedido":{"email_cliente":"correo-de-quien-sea@ejemplo.com"}}'
```

### Plan Resend
Gratis: **3.000 correos/mes** (100/día). Suficiente para el volumen actual. Si algún mes se
acerca al tope, subir al plan de pago de Resend.

---

## 6. Devocionales

Hay un **skill `devocional`** que genera y publica devocionales con el formato correcto.
- Carpeta: `devocionales/`
- Categorías: Fe · Identidad · Propósito · Familia · Relaciones · Finanzas
- Tras crear un `.md`: `node build.js` (regenera `manifest.json`), luego commit + push.

---

## 7. Estado actual y próximos pasos

**Hecho:**
- Dominio `mujerdivina.app` apuntando a Vercel.
- Auth con lista blanca; solo `/roadmap` privada.
- Precios de lanzamiento con precio normal tachado.
- Envío calculado por categoría de ciudad × tamaño del pedido, sumado al pago en línea.
- Correos automáticos con Resend (Camila + clienta).
- Separación carrito (lead) vs. venta pagada (botón "Ya realicé mi pago").

**Pendiente / por verificar:**
- [ ] Ajustar en EmailJS el asunto y cuerpo de `template_6fwpfzf` con `{{estado}}` (ver §5).
- [ ] Prueba real de punta a punta: comprar y verificar que lleguen los 2 correos correctos.
- [ ] (Opcional) Logo de Mujer Divina en los correos de EmailJS.

---

## 8. Reglas para trabajar en este repo

- Después de cualquier cambio de código: commit + push con la llave SSH (ver §1).
- No exponer secretos en el frontend (service_role de Supabase, secretos de integridad
  de Wompi). Las llaves públicas (Supabase anon, EmailJS public) sí van en el frontend.
- Mantener el tono de marca: íntimo, pastoral, femenino; respetar la paleta y fuentes.
- Los cambios se ven en https://mujerdivina.app ~1 minuto después del push.
