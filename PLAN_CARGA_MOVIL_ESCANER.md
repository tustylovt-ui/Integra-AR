# Plan: cargar productos desde el celular (escáner con la cámara) en Facturador Local

> **Estado: PENDIENTE, no implementado.** Redactado el 02/12/2026 a pedido del dueño, después de revisar el código de Facturador Local (rama `master`, `03be02d`). Caso de uso: cargar o contar mercadería directamente en el depósito, con el celular como escáner, siempre desde la misma red del comercio.

## 1. Qué hay hoy (verificado)
- La ficha de producto ya tiene `codigoBarras` (`db.js`, índice `idx_productos_codigoBarras`) y el campo «Código de barras (opcional)» en Productos; se completa a mano o con un lector USB (que escribe como teclado).
- Ya existen las rutas que hacen falta: `GET /api/productos/codigo-barras/:codigo`, `POST /api/productos`, `PUT /api/productos/:id`, `POST /api/productos/:id/ajustar-stock` (las de escritura exigen Administrador o Desarrollador).
- El servidor ya se atiende desde otras PCs de la red (puerto 3000, regla de firewall en `instalar_firewall.ps1`) y tiene la defensa `esRedPrivada` (solo IPs privadas).
- No hay ninguna pantalla pensada para celular ni uso de la cámara. Referencia de escáner con cámara en el ecosistema: `VentaRapida.jsx` de FacturAR (`BarcodeDetector` + `getUserMedia`).

## 2. Qué se quiere
Una pantalla liviana para el celular, servida por la misma PC, que permita:
1. **Escanear** un código y, si el producto existe, mostrarlo y permitir **sumar/ajustar stock** (conteo en el depósito).
2. Si no existe, **dar de alta** con el código ya cargado: nombre, precio, stock inicial (y los campos extra del perfil de negocio si corresponde).
3. Opcional: foto del producto con la cámara.

## 3. Decisión del dueño (02/12/2026): sin certificado en el celular, con un «puesto temporal»
- **Se descarta instalar un certificado en el celular** (muy engorroso para el comercio).
- **Idea elegida:** desde Facturador Local, un botón «Cargar mercadería desde el celular» crea un **puesto temporal** (un enlace con un código de un solo uso y un QR, como si fuera otro puesto de la red). El celular abre ese enlace en su navegador, **sin usuario ni contraseña**, y carga mercadería hasta que el comercio **cierra el puesto** (o hasta que vence solo).
- **El límite técnico que sigue en pie:** el enlace es `http://` en la red local, y el navegador del celular **bloquea la cámara en vivo (`getUserMedia` / `BarcodeDetector`) fuera de HTTPS**. Entonces el escaneo continuo con video no es posible sin certificado. Lo que **sí** funciona por HTTP:
  1. **Foto del código** con la cámara nativa del celular (un `<input type="file" accept="image/*" capture="environment">` abre la cámara del sistema aunque la página sea HTTP). El código se lee de la imagen en el navegador con una librería en JavaScript (por ejemplo ZXing), sin usar la cámara en vivo. Es un toque por código en lugar de escaneo continuo.
  2. **Escribir el código o usar una app de escáner del celular** que lo copie en el campo.
- **Recomendación:** hacer la **opción 1** (foto + lectura en el navegador). Antes de construir, **probarla en un celular real**: que la cámara nativa abra desde la página HTTP, que la lectura de EAN/UPC con la librería sea confiable con luz de depósito, y cuánto tarda. Si la lectura no es confiable, queda la opción 2.
- **Descartado por ahora:** HTTPS con certificado propio por instalación (la PC genera su autoridad; el celular la instala una vez). Es lo más cómodo en el uso pero tiene el paso engorroso de la instalación. Si algún día se retoma: certificado generado en cada instalación, **nunca** uno único dentro del instalador (compartiría la clave privada entre todos los clientes), y IP o nombre fijo en la red.

## 4. Desarrollo propuesto
1. **Servidor:** ruta `/movil/<código>` (página estática) y las rutas mínimas del puesto temporal, todas limitadas con `esRedPrivada` y validando el código en cada pedido; sin puerto nuevo ni HTTPS.
2. **Acceso (puesto temporal):** solo un Administrador o el Desarrollador, con sesión iniciada en la PC, puede abrirlo. El enlace lleva un **código aleatorio largo**, vence a las **4 horas**, se puede **cerrar a mano** y solo permite lo mínimo (consultar por código, ajustar stock y dar de alta; **nunca** borrar ni ver precios de costo, caja ni clientes). Un solo puesto temporal abierto a la vez, con límite de pedidos por minuto. El QR y el botón «Cerrar puesto» van en Configuración. Como el enlace funciona sin contraseña, **quien lo tenga puede cargar mercadería mientras esté abierto**: se muestra el aviso y el cierre es visible.
3. **Pantalla:** botón «Sacar foto del código» (cámara nativa, lectura en el navegador; ver §3) con ingreso manual como alternativa, ficha mínima del producto, botones «Sumar al stock» y «Cargar nuevo». Todo con las rutas ya existentes.
4. **Protecciones:** límite de intentos de login, registro en el historial de movimientos de stock de quién y desde qué dispositivo (usar `ajustar-stock`, que ya deja movimiento), y nada de borrar productos desde el celular.
5. **Pruebas:** tests del servidor (permisos, red privada, alta y ajuste por código); prueba manual en un celular real con Android y con iPhone (en iPhone `BarcodeDetector` no está disponible en todas las versiones: tener lista la alternativa).
6. **Cierre del cambio:** `DESARROLLO_TECNICO.md` y `ECOSISTEMA.md` (§2, §10, §7), ayuda del programa (`ayuda.txt`) y el instalador/firewall si se agrega un puerto.

## 5. Preguntas abiertas para el dueño
- ¿Solo alta de productos nuevos, solo ajuste de stock, o las dos cosas? (el plan asume las dos).
- ¿Qué rol debe poder usarla: solo Administrador, o también Vendedor?
- ¿Los clientes tienen Android, iPhone o ambos?
- ~~¿Se acepta instalar un certificado en el celular?~~ Respondido: no (02/12/2026).
- ~~¿Cuánto debe durar el puesto temporal si nadie lo cierra?~~ Respondido: **4 horas** (02/12/2026).

## 6. Riesgos
- La lectura del código desde una foto es el punto que puede cambiar el diseño: probarla en un celular real antes de construir lo demás.
- El enlace sin contraseña es cómodo pero débil: si alguien de la red lo ve, puede cargar mercadería hasta que se cierre. Por eso vence solo, se cierra a mano y tiene permisos mínimos.
- Un nuevo puerto o ruta expuesta en la LAN amplía la superficie: mantener la validación de red privada y la autenticación en cada ruta.

## 7. A tener en cuenta en el celular: campos de moneda y teclado virtual (hallazgo del 02/12/2026)
- La máscara de moneda de Facturador Local (`aplicarMascaraMoneda`, `public/app.js`) construía el valor **solo con las teclas** (`keydown`). Los teclados virtuales de los celulares (Android) mandan `key: "Unidentified"` y sin código de tecla, y el autocompletado mete el texto sin teclas: en esos casos el monto se veía bien pero el valor interno quedaba en 0.
- **Corregido el 02/12/2026** (Facturador Local, PR #5): si el texto entra sin pasar por las teclas conocidas, se interpreta lo escrito en formato argentino (coma = decimal, punto = miles) y se reconstruye el valor. Los precios se muestran siempre con 2 decimales al salir del campo.
- **Probar en un celular real** (Android e iPhone) antes de dar por buena la carga móvil: precio con coma y con punto, y con teclado numérico y de texto. En esta prueba solo se simuló desde una computadora.
- Mismas reglas para lo que se cargue desde el celular: productos por **unidad o pack** solo con cantidades enteras; por kg, g, litro o metro admiten decimales; el stock inicial y el mínimo suben de a 1 con unidad o pack.
