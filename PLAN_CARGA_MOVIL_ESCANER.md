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

## 3. El punto técnico crítico: HTTPS en la red local
Los navegadores del celular solo habilitan la cámara en contextos seguros (HTTPS o `localhost`). Una dirección `http://192.168.x.x:3000` **bloquea la cámara**. Opciones, de más a menos recomendada:
- **A. HTTPS local con certificado propio** de la PC (autofirmado, instalado una vez en el celular, o servido con un nombre fijo). Es lo más parecido a la experiencia pedida; la parte difícil es el alta del certificado en el celular y que no cambie con la IP.
- **B. Lector de código por «foto»:** el celular saca una foto con la app de cámara nativa (input `capture`) y el servidor decodifica el código. No necesita contexto seguro, pero es más lento (una foto por código).
- **C. Escáner de la app del celular que escribe en un campo** (muchas apps de escáner «teclado»): sin cambios técnicos, pero depende de software de terceros.
Recomendación: probar **A** primero en una PC real; si el certificado resulta engorroso para el cliente, **B** como alternativa.

## 4. Desarrollo propuesto
1. **Servidor:** ruta `/movil` (página estática) y, si se elige A, un segundo puerto HTTPS con certificado generado al instalar; la ruta de la página se limita con `esRedPrivada`.
2. **Acceso:** ingreso con usuario y contraseña propios, con rol Administrador o Vendedor con permiso de stock (usar la matriz de permisos actual, sin crear un camino aparte). Sesión corta; sin sesión no se ve nada. Mostrar en Configuración un **código QR** con la dirección para abrirla desde el celular.
3. **Pantalla:** escaneo continuo (`BarcodeDetector`, con alternativa de ingreso manual si el navegador no lo trae), ficha mínima del producto, botones «Sumar al stock» y «Cargar nuevo». Todo con las rutas ya existentes.
4. **Protecciones:** límite de intentos de login, registro en el historial de movimientos de stock de quién y desde qué dispositivo (usar `ajustar-stock`, que ya deja movimiento), y nada de borrar productos desde el celular.
5. **Pruebas:** tests del servidor (permisos, red privada, alta y ajuste por código); prueba manual en un celular real con Android y con iPhone (en iPhone `BarcodeDetector` no está disponible en todas las versiones: tener lista la alternativa).
6. **Cierre del cambio:** `DESARROLLO_TECNICO.md` y `ECOSISTEMA.md` (§2, §10, §7), ayuda del programa (`ayuda.txt`) y el instalador/firewall si se agrega un puerto.

## 5. Preguntas abiertas para el dueño
- ¿Solo alta de productos nuevos, solo ajuste de stock, o las dos cosas? (el plan asume las dos).
- ¿Qué rol debe poder usarla: solo Administrador, o también Vendedor?
- ¿Los clientes tienen Android, iPhone o ambos?
- ¿Se acepta instalar un certificado en el celular (opción A)?

## 6. Riesgos
- La cámara en red local es el punto que puede cambiar todo el diseño: probarlo antes de construir lo demás.
- Un nuevo puerto o ruta expuesta en la LAN amplía la superficie: mantener la validación de red privada y la autenticación en cada ruta.
