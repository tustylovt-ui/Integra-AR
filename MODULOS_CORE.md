# Módulos core del ecosistema IntegraAR — referencia técnica

> **Relevado el 20/12/2026 leyendo el código de cada repo** (no solo los README). Sirve para armar una app nueva, o tocar una existente, **sin volver a leer el código de los paquetes**. Complementa a `ECOSISTEMA.md` §3 (que da el estado y las versiones); acá está el detalle de qué hace cada módulo, qué exporta, cómo se consulta y cómo se conecta.
> Si algo de acá no coincide con el código, **manda el código**: se corrige este archivo (norma de `ECOSISTEMA.md` §0). Al publicar una versión nueva de un paquete se actualiza su sección y la tabla de versiones (§1).
> Nunca se guardan valores de secretos acá: solo los nombres de las variables.

---

## 0. Cómo usar este documento

1. Para decidir **qué paquete usar** en una tarea: §2 (árbol de decisión) y §1 (mapa).
2. Para **conectar una app nueva**: §3 (receta común) y la sección del paquete.
3. Para **ver qué versión usa cada app**: §12.
4. Antes de **tocar un paquete**: §13 (reglas de trabajo y trampas conocidas).

Todos los paquetes son **privados** (`@tustylovt-ui/*` en GitHub Packages), **ESM** (`"type": "module"`), TypeScript, con `exports` por subpath y tests con Vitest. Se publican por GitHub Actions al subir un tag `vX.Y.Z` igual a `package.json`.

---

## 1. Mapa y versiones

| Paquete | Repo | Versión en el repo | Qué es, en una línea | Corre en |
|---|---|---|---|---|
| `arca-core` | `arca-core` | **0.12.1** (21/12/2026) | Reglas y utilidades de ARCA: tipos de comprobante, IVA, condición IVA, documentos CUIT/DNI, motor de clasificación, QR, asociados NC/ND, Monotributo, cifrado, CSR, conexión directa a ARCA (WSAA con caché, WSFE, Padrón) sin SDK | servidor; subpaths puros también navegador |
| `facturador-core` | `facturador-core` | **0.12.0** (23/12/2026) | Facturador completo sobre `arca-core`: modelo único de documento, tipo automático, emisión con CAE o X, relaciones, padrón por CUIT/DNI, hooks React | servidor; `/react` navegador |
| `arca-facturacion` | `arca-facturacion` | **0.1.2** | Fork propio del SDK de ARCA. **Ya nadie lo usa** (desde `arca-core` 0.12.0, del 20/12/2026, `arca-core` habla directo con ARCA y no depende de él). Repo archivado el 22/12/2026 | servidor |
| `bcra-core` | `bcra-core` | **0.3.0** (06/10/2026) | Datos públicos del BCRA: Central de Deudores, directorio de entidades, bancos y CBU, CUIT | servidor; `/cuit`, `/situacion`, `/bancos` navegador |
| `tienda-core` | `tienda-core` | **0.1.2** (09/11/2026) | Importador de productos (Tiendanube, Shopify, WooCommerce, Excel) con variantes, plan, deshacer y conversor de imágenes | navegador y servidor |
| `integraar-vinculos` | `integraar-vinculos` | **0.1.0** (22/10/2026) | Protocolo de vinculación contador ↔ cliente (firma de pedidos, códigos, registro de apps, perfil fiscal, emisión externa). **Ninguna app lo adoptó todavía** | servidor; algunos subpaths navegador |
| `normativa-core` | `normativa-core` | **0.4.0** (13/10/2026) | Normativa laboral/previsional/impositiva versionada por vigencia + vigilancia diaria + manifiesto firmado | servidor |
| `arca-common` | `arca-common` | fork del paquete base del SDK | Base del SDK de ARCA; no se usa (lo arrastra `arca-facturacion`) | servidor |

**Capas (de abajo hacia arriba):**

```
arca-core (reglas + conexión directa a ARCA: WSAA/WSFE/Padrón)   [sin SDK desde la 0.12.0]
                     │
                     ▼
            facturador-core (emisión, relaciones, padrón por CUIT/DNI)
                     │
                     ▼
        apps (FacturAR, Profesional, AgendAR, FinanciAR, LR, Tienda-AR,
              Facturador Local, FinanciAR Local)

Independientes entre sí:  bcra-core · tienda-core · integraar-vinculos · normativa-core
```

`facturador-core` declara `@tustylovt-ui/arca-core` como dependencia. **La conexión a ARCA se hace siempre por `arca-core`** (`crearWsfeClient`, `obtenerAuthConCache`); el SDK `arca-facturacion` ya no se usa desde las apps (decisión del dueño, 20/12/2026). Todavía figura en el `package.json` de varias apps por herencia (§12): es una dependencia sobrante que se puede sacar.

**Desvío conocido:** Facturador Local y FinanciAR Local **no usan `bcra-core`**: tienen su propio `bcra.js` (consulta a la Central de Deudores con `fetch` inyectable y tabla `bcra_consultas`). Es una copia funcional, no el paquete.

---

## 2. Árbol de decisión: ¿qué paquete uso?

| Necesito… | Uso |
|---|---|
| Emitir factura, NC, ND o recibo (con CAE o X) | `facturador-core` → `emitir` |
| Saber qué tipo de comprobante corresponde (A/B/C/E/ALEY/FCE) | `facturador-core` → `resolverTipo` (por dentro `arca-core` → `clasificarComprobante`) |
| Qué tipos puede emitir un emisor según su condición | `arca-core/documentos` → `clasesDeEmisor`, `tiposFiscalesDeEmisor` |
| Buscar un cliente por CUIT o DNI y deducir su condición de IVA | `facturador-core` → `buscarCliente` / `buscarClienteConCertificadoApp` |
| Validar CUIT/DNI, armar los CUIT posibles de un DNI | `arca-core/documentos` → `validarCuit`, `validarDni`, `cuitsPosiblesDesdeDni`, `identificarDocumento` |
| Calcular IVA de ítems o desglosar un total con IVA incluido | `arca-core` → `calcularIvaPorItems`, `desglosarIvaIncluido` (o `facturador-core` → `calcularImportes`) |
| Generar el QR obligatorio del comprobante | `arca-core` → `urlQrArca`, `generarQrDataUrl`, `generarQrBuffer` |
| Qué NC/ND/recibo se puede emitir sobre un comprobante; saldo de una factura | `arca-core/documentos` → `documentosSiguientes`; `facturador-core` → `saldoFactura`, `validarAsociacion` |
| Buscar el comprobante a asociar (por número, cliente, CUIT, importe o CAE) | `arca-core/asociados` → `filtrarCandidatos`, `buscarPorCae` (o el hook `useAsociados`) |
| Escala y topes del Monotributo, verificación mensual contra ARCA | `arca-core/monotributo` |
| Cifrar certificados o claves en la base | `arca-core` → `cifrarAES256GCM` / `descifrarAES256GCM` |
| Generar CSR para pedir un certificado a ARCA | `arca-core` → `generarCsr` |
| Fecha de hoy en Argentina (UTC-3) | `arca-core` → `hoyAR` y compañía |
| Situación en el BCRA de un CUIT (deuda, historial 24 meses, cheques rechazados) | `bcra-core` → `consultarCentralDeudores` |
| Selector de bancos, validar un CBU | `bcra-core/bancos` |
| Directorio de entidades financieras / billeteras / sucursales | `bcra-core` (índice) y `bcra-core/detalle` |
| Importar productos desde Tiendanube/Shopify/Woo/Excel | `tienda-core` |
| Convertir/optimizar imágenes de productos | `tienda-core/imagenes-navegador` o `/imagenes-node` |
| Vincular un contador con la cuenta de un cliente en otra app | `integraar-vinculos` (todavía no adoptado: hoy cada app lleva su copia) |
| Topes SIPA, SMVM, Ganancias, feriados, días hábiles | `normativa-core` |
| Hablar con ARCA (WSAA, WSFE, FEDummy, FECompConsultar) | `arca-core` (`crearWsfeClient`, `obtenerAuthConCache`) o, ya armado, `facturador-core` (`crearPuertoWsfe`). No se usa el SDK directo |

---

## 3. Receta común para conectar un paquete a una app

### 3.1 Instalación

1. `.npmrc` de la app (ya existe en todas):
   ```
   @tustylovt-ui:registry=https://npm.pkg.github.com
   //npm.pkg.github.com/:_authToken=${GH_PACKAGES_TOKEN}
   ```
2. `npm install @tustylovt-ui/<paquete>` con `GH_PACKAGES_TOKEN` exportado (PAT con `read:packages`).
   - **Vercel:** `GH_PACKAGES_TOKEN` ya está cargado en todos los proyectos.
   - **GitHub Actions (CI de cada app):** secret `GH_PACKAGES_TOKEN` pasado a `npm ci` por `env:`. En los repos de los paquetes el secreto se llama `PACKAGES_READ_TOKEN` (token `arca-core-ci-lectura`, sin vencimiento) y se pasa como `GH_PACKAGES_TOKEN`.
   - **PC del dueño:** el dueño corre `npm install` en la rama y sube el `package-lock.json`. Claude no tiene el token ni toca archivos de claves. Sin el lock actualizado, `npm ci` falla en el CI aunque Vercel salga en verde.
3. **Trampa de versiones `0.x`:** `^0.9.0` equivale a `>=0.9.0 <0.10.0`. Una app con `facturador-core ^0.9.0` **no recibe** la 0.10.0 sola; hay que subir el rango a mano (ver §12).

### 3.2 Servidor vs. navegador

- **La raíz de `arca-core` tiene código de servidor (TLS, SOAP): en el navegador conviene no importarla.** Desde la 0.12.1 (21/12/2026) ya no importa `node:tls` de forma estática y el build de Next/Vite no se rompe, pero igual en el navegador importar **solo** los subpaths puros: `arca-core/asociados`, `arca-core/documentos`, `arca-core/monotributo`; de `facturador-core`, solo `facturador-core/react`; de `bcra-core`, `/cuit`, `/situacion`, `/bancos`.
- `bcra-core` (índice) y `/detalle` incluyen ~2 MB de JSON: solo servidor.
- `tienda-core/imagenes-node` necesita `sharp` instalado aparte en la app (no viene con el paquete); `tienda-core/archivo` necesita `xlsx` como peer (la app ya lo tiene).

### 3.3 Desde una app CommonJS (Facturador Local, FinanciAR Local)

Los paquetes son ESM: se cargan con `import()` dinámico y se cachean (patrón de `fiscal-nucleo.js`):

```js
let modulos = null
async function cargarModulos() {
  if (!modulos) {
    const [fc, ac] = await Promise.all([
      import('@tustylovt-ui/facturador-core'),
      import('@tustylovt-ui/arca-core'),
    ])
    modulos = { fc, ac }
  }
  return modulos
}
```

### 3.4 Qué pone la app y qué pone el paquete

Los paquetes **no conocen tablas, Supabase ni pantallas** y **no leen `process.env`** (salvo `facturador-core/certificadoApp`, que lee las variables `ARCA_*` a propósito). La app aporta:
- la **persistencia** (repositorio de comprobantes, caché de token, registro de importaciones),
- la **conexión** (certificado, ambiente),
- la **UI**.

Ese contrato se implementa con **puertos** (interfaces inyectables) en `facturador-core`, `tienda-core` y `arca-core` (`TokenCache`).

---

## 4. `arca-core` — reglas y utilidades de ARCA

**Repo** `tustylovt-ui/arca-core` · **v0.12.1** · rama `main`. Reglas puras, sin I/O, salvo `cliente.ts` (red) y `csr.ts`/`cifrado.ts` (criptografía de Node).
**Subpaths:** `.` (todo), `./asociados`, `./documentos`, `./monotributo` (los tres últimos **sin dependencias**, seguros para el navegador).

### 4.1 Módulos y funciones

| Archivo | Para qué | Exporta (lo importante) |
|---|---|---|
| `tipos.ts` | **Tabla única** de tipos de comprobante | `TIPO_COMP` (código corto → número WSFE: FA=1, NDA=2, NCA=3, RA=4, FB=6, NDB=7, NCB=8, RB=9, FC=11, NDC=12, NCC=13, RC=15, FE=19, NDE=20, NCE=21, `FALEY/NDALEY/NCALEY/RALEY`=51–54, FCE A/B/C 201–213); `TIPO_CBTE` (código → `{nombre, signo}`); `informaIva(tipo)`; `nombreTipoCbte`; `esNotaCredito`; `codigoDesdeCorto`; `ALICUOTA_ID` (0→3, 10.5→4, 21→5, 27→6); `TIPOS_SIN_IVA` |
| `condicionIva.ts` | Condición de IVA del receptor (RG 5616/2024) | `COND_IVA_RECEPTOR` (RI=1, Exento=4, CF=5, Mono=6, No categorizado=7, Prov. exterior=8, Cliente exterior=9, IVA liberado=10, Mono social=13, No alcanzado=15, Mono indep. promovido=16); `CLASES_PERMITIDAS_POR_CONDICION_IVA`; `resolverTipoComprobante(condEmisor, receptorEsRI)` → FA/FB/FC; `resolverReceptor(cond, cuit)` → `{docTipo, docNro, condIVAReceptorId}`; `detectarCondicionIvaEmisor(personaPadron)` |
| `documentos.ts` (**/documentos**) | Receptor por CUIT/DNI y "documento siguiente" | `TIPO_DOC` (CUIT 80, CUIL 86, DNI 96, sin identificar 99); `validarCuit` (módulo 11), `validarDni`; `cuitsPosiblesDesdeDni(dni, sexo?)` (M→20, F→27, dígito 10→prefijo 23 con 9/4); `dniDesdeCuit`; `identificarDocumento(texto)` → `CUIT\|DNI\|NINGUNO\|INVALIDO`; `resolverDocumentoReceptor({condIVAReceptorId, documento})` → DocTipo 80/96/99; `descomponerTipo('NCB')` → `{documento:'NOTA_CREDITO', clase:'B'}`; `codigoPara(documento, clase)`; `documentosSiguientes(tipoOrigen)` → `{notaCredito, notaDebito, recibo}`; `puedeAsociarse`; `clasesDeEmisor(cond)`; `tiposFiscalesDeEmisor(cond, {conNotaDebito})` |
| `clasificacion.ts` | **Motor de clasificación** (catálogo de reglas ARCA v1.1) | `clasificarComprobante(ctx)` → `{estado: OK\|PENDIENTE_HOMOLOGACION\|RECHAZADO, claseBase, clase, esFCE, modalidad, codigoComprobante, leyendas, validacion}`; por etapas: `determinarClaseBase`, `aplicaFCE`, `determinarModalidadFacturaA`, `resolverClaseFinal`, `resolverCodigoComprobante`, `leyendasAplicables`, `validarComprobante`, `validarPago`. Cubre RG 5762/2025 (clase M → ALEY), RG 5866/2026, RG 5700/2025, RG 5616/2024, RG 4540/2019, RG 5614/2024. **No cubre** clase T (WSCT), correlatividad (`VAL-DOC-CORRELATIVE`) ni tope del Monotributo (`VAL-MONO-LIMIT`) |
| `calculoIva.ts` | IVA | `calcularIvaPorItems(items, tipoComp)` → `{informarIVA, iva:[{Id, BaseImp, Importe}]}`; `desglosarIvaIncluido(total, alicuota=21)` → neto + IVA **por diferencia** (neto + IVA = total exacto; corrige el bug real de FinanciAR del 23/09/2026) |
| `qr.ts` | QR obligatorio RG 4291/2018 | `urlQrArca(comp, cuitEmisor)`, `generarQrDataUrl`, `generarQrBuffer`. Devuelve `null` si falta CAE o CUIT emisor |
| `formato.ts` | Qué campos debe tener el PDF | `camposObligatorios(tipoComp, opts)`, `validarCamposFaltantes(...)`. Es **dato, no layout**: cada app dibuja su PDF (jsPDF en 3 apps, pdfkit en FinanciAR) |
| `asociados.ts` (**/asociados**) | Comprobantes asociados de NC/ND (RG 4540) | `TIPOS_NC`, `TIPOS_ND`, `esNotaDeCredito/Debito`, `pideAsociados`, `candidatoDeApp/Arca`, `filtrarCandidatos({deApp, deArca, consulta, para:'nota'\|'recibo', limite, excluirIds})`, `buscarPorCae`, `armarCbteAsoc`/`aCbteAsoc`, `normalizarAsociados` (saneado del lado servidor), `referenciaComprobante` → `'FC 0007-00000035'` |
| `monotributo.ts` (**/monotributo**) | Escala del Monotributo | `ESCALA_INCLUIDA` (vigente desde 01/08/2026, A–K), `parsearEscalaArca(html)`, `validarEscala`, `verificarEscalaMonotributo({estado, obtenerHtml, hoy, forzar})` (**nunca lanza**: `sin_cambios \| actualizada \| rechazada \| error`; cada 30 días), `topesDeEscala`, `estadoInicialEscala`, `debeVerificarEscala`, `escalaMasReciente`, `escalasIguales` |
| `perfilEmisor.ts` | Perfil del emisor desde el padrón | `perfilEmisorDesdePadron`, `inicioActividadesDesdePadron` (el más antiguo; no inventa), `formatearInicioActividades`, `normalizarPeriodo`, `debeRevalidarPerfilEmisor` (nunca consultado, enero/julio, o >200 días) |
| `cifrado.ts` | AES-256-GCM | `decodificarSecreto(b64)` (exige 32 bytes), `cifrarAES256GCM(secreto, texto)` → `{cifrado, iv}` (base64; el auth tag va pegado al final del `cifrado`), `descifrarAES256GCM`. **Recibe el secreto por parámetro; nunca lee `process.env`** |
| `csr.ts` | Certificados | `generarCsr(alias, organizacion)` (RSA 2048 + SHA-256, país AR), `certificadoCoincideConClave`, `vencimientoCertificado`, `descifrarClavePrivadaLegacy` (**solo lectura** del esquema viejo cifrado con la Clave Fiscal) |
| `cliente.ts` | Conexión a ARCA | `WsaaClient`, `WsfeClient`, `PadronClient`, `crearWsfeClient(production)` (instala una vez por proceso el workaround TLS y el diagnóstico de SOAP Fault; **`crearClienteArca` y los tipos `ArcaConfig`, `LineItem`, `FacturarOpts`, `FacturaResult` se quitaron en la 0.12.0**), `obtenerAuthConCache({cert, key, production, servicio, cache})`, `TokenCache` (`leer()`/`guardar()`), `ticketVigente`, `extraerResultadoFactura(raw)`, re-export de `ArcaAuthError/ArcaWSFEError/ArcaSoapError` |
| `errores.ts` | Errores en español | `traducirErrorArca(err)` (punto de entrada), `traducirErrorAuth/WSFE/Soap` |
| `fecha.ts` | Hora de Argentina | `hoyAR()`, `fechaSoloAR('2026-09-25')` → `'25/9/2026'` (sin pasar por `Date`), `fechaHoraAR`, `sumarMesesAR` |
| `reference/` | Catálogo de reglas | `arca_rules_catalog_v1.1.json` y `CAMBIOS_catalogo_ARCA_v1.1.md`: fuente normativa de `clasificacion.ts` |

También exporta los enums propios: `CbteTipo`, `Concepto`, `DocTipo`, `IvaTipo`, `IVA_RATES`, `Moneda`, `TributoTipo`, `CondicionIva`. Los tipos `ArcaConfig`, `LineItem`, `FacturarOpts` y `FacturaResult` se quitaron en la 0.12.0 junto con `crearClienteArca`.

### 4.2 Qué hace `cliente.ts` por detrás (importante)

- **Workaround TLS:** los servidores de ARCA negocian un grupo Diffie-Hellman chico que OpenSSL 3 rechaza (`ERR_SSL_DH_KEY_TOO_SMALL`). Se baja `DEFAULT_CIPHERS` a `DEFAULT@SECLEVEL=1`. **Efecto global al proceso**; no debilita la validación del certificado.
- **Diagnóstico de SOAP Fault:** envuelve `fetch` global para loguear (`[arca-core] DIAGNÓSTICO — HTTP …`) el cuerpo real del Fault de ARCA cuando la respuesta no es OK, solo para hosts `afip.gov.ar`/`arca.gob.ar`.
- **Caché de token WSAA inyectable:** ARCA no permite un segundo login con el mismo certificado y servicio mientras el ticket anterior siga vigente (~12 h; error `coe.alreadyAuthenticated`). `obtenerAuthConCache` lee la caché; si no hay ticket vigente hace el login y lo guarda; si choca con `alreadyAuthenticated` vuelve a leer la caché (otra invocación ya guardó uno). **Cada app implementa `TokenCache` contra su propia tabla o archivo.**

### 4.3 Cómo se consulta / conecta

```ts
import { obtenerAuthConCache, crearWsfeClient, ticketVigente, type TokenCache } from '@tustylovt-ui/arca-core'

const cache: TokenCache = {
  async leer() {
    const { data } = await supabase.from('arca_config').select('wsaa_token, wsaa_sign, wsaa_token_expira').eq('usuario_id', id).maybeSingle()
    return data && ticketVigente(data.wsaa_token_expira) ? { Token: data.wsaa_token, Sign: data.wsaa_sign } : null
  },
  async guardar(t) { /* update con t.Token, t.Sign, t.expirationTime.toISOString() */ },
}
const auth = await obtenerAuthConCache({ cert, key, production, servicio: 'wsfe', cache })
```

En Facturador Local la caché es un **archivo** `data/arca-ta-<prod|homo>-wsfe-<cuit>-<huella12>.json`: la huella del certificado va en el nombre porque un ticket pertenece a UN certificado (cambiarlo da `[600] No aparecio CUIT en lista de relaciones`).

Clasificar un comprobante (sin I/O; el que llama resuelve de antemano si el receptor está en el registro FCE, el certificado MiPyME, etc.):

```ts
const r = clasificarComprobante({
  emisor: { condicionIva: 1, cuit },
  receptor: { condicionIva: 5, documentType: 96 },
  operacion: 'DOMESTIC', documentKind: 'INVOICE', total: 150000, date: '2026-12-20',
})
// r.estado === 'OK' → r.codigoComprobante (6 = Factura B), r.leyendas, r.validacion.errores/advertencias
```

### 4.4 Reglas y trampas

- **Nunca agregar un código numérico sin confirmarlo** contra la tabla oficial de ARCA o datos reales: arma parte del payload de producción.
- La **clase M no existe más**: RG 5762/2025 reconvirtió los códigos 51–54 a "A con leyenda Operación sujeta a retención" (`ALEY`). `FM/NDM/NCM/RM` quedan como alias deprecados con el mismo número.
- `resolverReceptor` (viejo) **no cambia** por compatibilidad: solo CUIT o 99. Para DNI usar `resolverDocumentoReceptor`.
- `cuitsPosiblesDesdeDni` **no cubre el prefijo 24** (asignado a mano por ANSES): si ningún candidato aparece en el padrón, se pide el CUIT.
- El docstring de `tipos.ts` y del README citan `@ramiidv/arca-facturacion`; el paquete real es el fork `@tustylovt-ui/arca-facturacion`.
- Ninguna app usa todavía el motor `clasificarComprobante` directamente; lo usa `facturador-core` (`resolverTipo`).

---

## 5. `facturador-core` — facturador compartido

**Repo** `tustylovt-ui/facturador-core` · **v0.10.0** · rama `main`. Depende de `arca-core`. **Subpaths:** `.` (servidor) y `./react` (navegador, sin estilos).

### 5.1 Modelo de documento único (`modelo.ts`)

```ts
DocumentoNuevo = {
  documento: 'FACTURA' | 'NOTA_CREDITO' | 'NOTA_DEBITO' | 'RECIBO'
  fiscal: boolean                 // true = con CAE; false = comprobante X (FX/RX)
  fecha: 'AAAA-MM-DD'
  concepto: 1 | 2 | 3             // productos / servicios / ambos (2 y 3 piden fechas de servicio)
  servicioDesde?, servicioHasta?, vencimientoPago?
  receptor: { razonSocial?, documento? /* "CUIT o DNI" como lo escribió el usuario */,
              condicionIvaReceptorId?, domicilio?, enRegistroFce? }
  items: [{ descripcion, cantidad, precioUnitario /* NETO */, alicuotaIva, codigo? }]
  ivaIncluido?: boolean           // true: precioUnitario es el precio FINAL; el total es exactamente la suma
  asociados?: ComprobanteRef[]    // NC/ND/recibo: el primero define la clase
  exportacion?: boolean           // NO soportado todavía (se rechaza con error claro)
  tipoForzado?: string, observaciones?: string
}
Emisor = { cuit, condicionIva: 1|4|6|13|16, puntoVenta, razonSocial?, mipyme? }
```

### 5.2 Módulos

| Archivo | Para qué |
|---|---|
| `tipo.ts` | `resolverTipo(emisor, doc, total)`: facturas y recibos sueltos por `clasificarComprobante`; NC/ND/recibo asociados toman **la clase del comprobante de origen** (con advertencia si el receptor "correspondería" a otra clase); X → `FX`/`RX`. `cortoDesdeCodigo(codigo)` |
| `importes.ts` | `calcularImportes(items, codigoArca, {ivaIncluido})` (C/E/X no discriminan IVA: total = suma de netos), `validarItems` (alícuotas 0/10.5/21/27), `itemDesdePrecioFinal` |
| `armado.ts` | `armarDetalleWsfe(...)` → `FECAEDetRequest` (DocTipo, CondicionIVAReceptorId, `Iva`, `CbtesAsoc`, fechas de servicio por defecto = fecha del comprobante), `armarCbtesAsoc`, `aFechaArca` |
| `emitir.ts` | **`emitir({emisor, documento, arca?, repositorio})`** → `EMITIDO \| INVALIDO \| RECHAZADO \| ARCA_NO_DISPONIBLE` |
| `puertos.ts` | `PuertoArca` y `RepositorioComprobantes` (§5.3) |
| `adaptadores/wsfe.ts` | `crearPuertoWsfe(cliente, auth)`: puerto sobre el `WsfeClient` de `arca-core` (tipado estructural) |
| `estado.ts` | `verificarEstadoArca(consultar, {timeoutMs=8000})` sobre FEDummy; **nunca lanza** |
| `relaciones.ts` | `saldoFactura(factura, aplicaciones)` (total + ND − NC − recibos; solo cuenta lo de la misma clase) → `{total, notasCredito, notasDebito, cobrado, saldo, estado: PENDIENTE\|PARCIAL\|CANCELADA\|A_FAVOR}`; `validarAsociacion` (misma clase, mismo receptor —CUIT y DNI de la misma persona se comparan por el DNI—, NC ≤ saldo) |
| `padron.ts` | `buscarCliente`, `crearPuertoPadron`, `condicionDesdePadron`, `categoriaMonotributoDesdePadron`, `esNoAutorizado` (§5.5) |
| `certificadoApp.ts` | Padrón con el **certificado de la app** (§5.5) |
| `convertir.ts` | `convertirXaFiscal({emisor, idX, comprobanteX, receptor?, fecha?, concepto?, ivaIncluido?, arca, repositorio})`: FX→factura, RX→recibo con CAE; marca el X por `repositorio.marcarConvertido`. Los asociados X no pasan al fiscal |
| `react/` | Hooks sin estilos (§5.6) |

### 5.3 Flujo de `emitir` y puertos

Orden exacto de `emitir`:

1. Valida ítems, fecha y punto de venta → `INVALIDO` (no toca ARCA ni la base).
2. Calcula un total provisorio y **resuelve el tipo**; después los importes reales.
3. Resuelve el documento del receptor (`resolverDocumentoReceptor`).
4. **NC/ND/recibo con `asociados[0].id`:** si el repositorio ofrece `bloquearOrigen`, toma el bloqueo (si hay otra nota en curso → `INVALIDO`); si ofrece `aplicacionesDe`, **revalida el saldo con datos frescos** dentro del bloqueo (NC o recibo > saldo → `INVALIDO`). El bloqueo se libera siempre.
5. **X:** numera por `repositorio.siguienteNumeroX` y guarda. **No habla con ARCA.**
6. **Fiscal:** si hay `arca.estadoServidores`, chequea FEDummy (caída → `ARCA_NO_DISPONIBLE`, sin consumir número) → `ultimoAutorizado + 1` → si la fecha pedida es anterior a la del último autorizado, **usa la del último** y avisa (ARCA exige fechas no decrecientes) → `solicitarCae`. Si `solicitarCae` **lanza** por red y existe `consultarAutorizado`, consulta ese número: si está autorizado y coincide (importe, fecha, DocTipo, DocNro) **recupera el CAE**, guarda y avisa "no lo emitas de nuevo". Si ARCA rechaza → `RECHAZADO` con `mensajes` y el `detalle` enviado; **no se guarda nada**.
7. Guarda por `repositorio.guardar` y devuelve `{estado:'EMITIDO', id, comprobante, advertencias}`.

Los errores de red/SDK se propagan como excepción (la app decide reintentar).

```ts
interface PuertoArca {                     // lo conecta la app (o crearPuertoWsfe)
  ultimoAutorizado(pv, codigoArca): Promise<number>
  fechaDe(pv, codigoArca, numero): Promise<string | null>
  solicitarCae(pv, codigoArca, detalle): Promise<RespuestaCae>
  estadoServidores?(): Promise<{app, db, auth}>             // 0.8.0 — FEDummy
  consultarAutorizado?(pv, codigoArca, numero): Promise<ComprobanteAutorizado | null>  // 0.9.0 — FECompConsultar
}
interface RepositorioComprobantes {       // lo implementa la app contra sus tablas
  siguienteNumeroX(tipo: 'FX'|'RX', pv): Promise<number>
  guardar(c: ComprobanteEmitido): Promise<{ id: string }>
  marcarConvertido?(idX, idFiscal): Promise<void>
  bloquearOrigen?(origenId): Promise<(() => Promise<void>) | null>   // 0.7.0 — debe vencer solo
  aplicacionesDe?(origenId): Promise<Aplicacion[]>                   // 0.7.0
}
```

Todos los puertos nuevos son **opcionales y aditivos**: sin ellos todo funciona como antes. Al subir a 0.8.0, las apps con un `switch` exhaustivo sobre `ResultadoEmision` deben sumar el caso `ARCA_NO_DISPONIBLE`.

### 5.4 Cómo se conecta (ejemplo de punta a punta)

```ts
import { emitir, crearPuertoWsfe } from '@tustylovt-ui/facturador-core'
import { crearWsfeClient, obtenerAuthConCache } from '@tustylovt-ui/arca-core'

const auth = await obtenerAuthConCache({ cert, key, production, servicio: 'wsfe', cache })
const cliente = crearWsfeClient(production)
cliente.estadoServidores = () => consultarEstadoArca(production)   // opcional: FEDummy
const arca = crearPuertoWsfe(cliente, { ...auth, Cuit: Number(cuit) })

const r = await emitir({
  emisor: { cuit, condicionIva: 6, puntoVenta: 3 },
  documento: { documento: 'FACTURA', fiscal: true, fecha: '2026-12-20', concepto: 2,
               receptor: { razonSocial: 'Juan Pérez', documento: '12.345.678' },     // DNI → DocTipo 96
               items: [{ descripcion: 'Envío', cantidad: 1, precioUnitario: 15000, alicuotaIva: 21 }] },
  arca,
  repositorio: { siguienteNumeroX, guardar },
})
if (r.estado === 'EMITIDO') { /* r.comprobante.cae, r.id, r.advertencias */ }
```

### 5.5 Padrón: búsqueda de cliente por CUIT o DNI

- `buscarCliente(texto, padron, {sexo?})`: identifica el campo "CUIT o DNI". Con un **CUIT** consulta ese CUIT. Con un **DNI** prueba los CUIT posibles (`cuitsPosiblesDesdeDni`) **en orden y devuelve el PRIMERO que aparezca** (sin avisar que el otro género también existe). Con `sexo` consulta solo uno. Si no aparece, devuelve `encontrado:false` y el cliente queda **Consumidor Final con su DNI** (DocTipo 96).
- Resultado encontrado: `{cuit, razonSocial, condicionIvaReceptorId, condicionDescripcion, domicilio ("dirección, localidad, CP"), categoriaMonotributo? (A–K, solo si el A5 la informa), inicioActividades? ('AAAA-MM' o 'AAAA-MM-DD', desde 0.12.0), buscadoPor}`.
- **Inicio de actividades (0.12.0, 23/12/2026, pedido del dueño):** `personaParaPerfilEmisor(persona)` (pura, apta navegador) arma impuestos y actividades con su `periodo` AAAAMM desde el A5 crudo (`datosRegimenGeneral.impuesto/actividad`, `datosMonotributo.impuesto/actividadMonotributista`); `buscarCliente(texto, padron, { inicioActividades })` recibe la regla **inyectada** y, si devuelve un valor, `ClienteEncontrado.inicioActividades` lo trae. `buscarClienteConCertificadoApp` (servidor) ya la inyecta con `inicioActividadesDesdePadron` de `arca-core`: **el período de alta más antiguo** entre impuestos y actividades, la misma regla que usa FacturAR. ARCA informa **solo el mes**, así que se imprime como MM/AAAA; el A13 no trae períodos (queda sin dato, nunca se inventa). La raíz de `arca-core` se inyecta del lado servidor para no romper los hooks de React. **Una app nueva lo hereda sola:** si consulta con `buscarClienteConCertificadoApp` recibe el campo; si es de escritorio, lo recibe del servicio de Tienda-AR (`/api/padron/consultar` devuelve `inicioActividades` desde el 23/12/2026) y lo guarda **solo si todavía no hay uno cargado a mano** (ejemplo: `facturacion.aplicarDeteccion` de FinanciAR Local).
- `condicionDesdePadron`: por el **texto** de los impuestos activos (estado "AC" o "ACTIVO"; sin estado = activo): monotributo → 6; IVA exento → 4; IVA → 1; ninguno → 5 (un empleado o jubilado tiene CUIL pero no está inscripto).
- `crearPuertoPadron({a5, a13, noAutorizados, onIntento})`: prueba **A5** (trae impuestos y categoría) y, si falla por otra cosa que "no existe", **A13**. Recuerda 1 hora los servicios con `coe.notAuthorized` para no reintentar el login.
- **`buscarClienteConCertificadoApp(texto, opciones)`** (solo servidor): usa el **certificado de la app** leyendo `ARCA_CERT`, `ARCA_PRIVATE_KEY`, `ARCA_CUIT`, `ARCA_AMBIENTE` (default `produccion`). Devuelve el cliente más `avisoCertificado` (desde 15 días antes del vencimiento) y un `diagnostico` de tiempos (loguea si >5 s). Sin variables lanza `CertificadoAppFaltante`.
- **Regla del dueño (23/10/2026):** el padrón se consulta **siempre con el certificado de la aplicación** (uno para todo el ecosistema, con todas las relaciones de padrón), **nunca con el certificado de un cliente** (ese solo tiene `wsfe`). Las variables se cargan **una vez** como variables compartidas del equipo en Vercel, vinculadas a todos los proyectos.
- Apps de escritorio (Facturador Local, FinanciAR Local) **no pueden llevar ese certificado**: consultan el servicio de Tienda-AR (§11.2).

### 5.6 Hooks de React (`/react`)

| Hook | Qué hace |
|---|---|
| `useBuscadorCliente({consultar, demoraMs=400, inicial})` | Campo único "CUIT o DNI": busca solo con demora, descarta respuestas viejas. Devuelve `{texto, setTexto, documento, estado, resultado, error, buscar, limpiar}`. `consultar` llama a un endpoint de la app que use `buscarCliente` en el servidor |
| `useAsociados({deApp, deArca, para, limite, inicial})` | Selector de comprobantes a asociar (buscador + alta por CAE) |
| `useDocumentosSiguientes(tipo)` | Qué NC/ND/recibo ofrecer sobre un comprobante |
| `useSaldoFactura(factura, aplicaciones)` | Saldo con lo ya aplicado |

### 5.7 Reglas y trampas

- **Exportación (Factura E, WSFEX) todavía no está.** Solo la usa FacturAR común; se suma al migrarla.
- **Un X no tiene NC ni ND**: se anula o se convierte a fiscal.
- Un **RI** suma IVA (se calcula como B); el resto no lo discrimina (como C), aunque la alícuota del ítem sea 21.
- Fecha: `emitir` **puede cambiar la fecha** del comprobante (la del último autorizado); siempre mostrar las `advertencias`.
- No cubre: el caso en que ni siquiera se llegó a pedir el CAE, ni un proceso que muere entre la autorización y el guardado sin lanzar excepción (eso lo ve la conciliación contra ARCA).
- Cambios en el armado del pedido a ARCA **llevan test**; las emisiones reales (CAE) **solo con OK explícito del dueño**.

---

## 6. `arca-facturacion` (y `arca-common`) — SDK de ARCA: ya no se usa desde las apps

**Decisión del dueño (20/12/2026):** las apps **no usan** el SDK; se conecta directo a ARCA por `arca-core` (`cliente.ts`: WSAA con caché de token, `WsfeClient`, workaround TLS, diagnóstico de SOAP Fault). No se agrega código nuevo contra `arca-facturacion`.

**Estado (22/12/2026): hecho.** `arca-core` **0.12.0** (20/12) reescribió la conexión sin el SDK y **0.12.1** (21/12) arregló el import de `node:tls`. Todas las apps migraron: FacturAR común y Profesional, AgendAR, Logística y Reparto y Facturador Local están en producción; FinanciAR (#138), Tienda-AR (#36) y FinanciAR Local (#6) se mergearon el 22/12 con el lock regenerado. Hallazgo: `facturador-core` pedía `arca-core` ^0.8.0 y arrastraba el SDK a todas las apps; desde la 0.11.0 pide ^0.12.1. Una instalación vieja puede conservar `node_modules/@tustylovt-ui/facturador-core/node_modules/@tustylovt-ui/arca-core` (0.8.0, sin `PadronClient`): los instaladores de Facturador Local (#56) y FinanciAR Local (#7) ya lo limpian en `postinstalar.bat`. Los repos `arca-facturacion` y `arca-common` quedaron archivados el 22/12/2026.

- Es el fork propio del SDK `@ramiidv/arca-sdk` (la cuenta `ramiidv` no es propia), v0.1.2. Cubre WSAA, WSFEv1, WSFEX, CAEA y padrón; **0.1.2** arregló el parser de `ws_sr_constancia_inscripcion` (sin él, el padrón respondía sin razón social).
- **Sobrantes en las apps:** Facturador Local, FinanciAR Local, AgendAR y Logística y Reparto aún lo declaran en su `package.json` (y algunos `.js` de Facturador Local/FinanciAR Local, como `fiscal.js`, `estado-arca.js` y `fiscal-nucleo.js`, lo nombran). Revisar y sacar en un PR aparte cuando se confirme que ningún camino lo usa (`fiscal.js` de Facturador Local es el camino anterior, activo si `config.arca.motor !== 'nucleo'`).
- **Qué NO cubre hoy el camino por `arca-core`:** exportación (WSFEX, Factura E) y CAEA. Si se necesitan, hay que sumarlos a `arca-core`/`facturador-core`, no volver al SDK.

---

## 7. `bcra-core` — datos del BCRA

**Repo** `tustylovt-ui/bcra-core` · **v0.3.0** · rama `master`. Todo sale de listados **públicos** del BCRA. Los montos del BCRA vienen en **miles de pesos**.
**Subpaths:** `.` (servidor, ~2 MB de JSON), `./detalle` (servidor), `./cuit`, `./situacion`, `./bancos` (livianos, navegador).

| Módulo | Qué hace |
|---|---|
| `centralDeudores` | `consultarCentralDeudores(cuit, {fetch?, timeoutMs=12000, directorio?})`: pide **3 endpoints en paralelo** (deuda actual, `Historicas`, `ChequesRechazados`; un **404 = sin datos**, no error; otro error se propaga) y devuelve `ResumenCentralDeudores`: `{encontrado, denominacion, periodoActual, entidades[], peorSituacionActual, peorSituacion24m, deudaTotalMiles, cheques:{cantidad, montoTotal, impagos, sinPagarMulta, montoImpago, detalle[], porCausal[]}}`. Cada entidad/banco se completa con el directorio (`info`, `bancoInfo`). `resumirCentralDeudores(deudas, historicas, cheques)` es la parte pura, testeable |
| `situacion` (`/situacion`) | `SITUACION_LABEL` 0–6 (Sin deuda, Normal, Riesgo bajo, Riesgo medio, Riesgo alto, Irrecuperable, Irrecuperable por disposición técnica) |
| `cuit` (`/cuit`) | `calcularCUIT(dni, 'M'\|'F'\|'X')` (módulo 11, prueba prefijos 20/27/23), `formatCuit`, `cuitValido`, `tipoDocumento` (`dni \| cuit \| invalido`) |
| `bancos` (`/bancos`, ~12 KB) | `listarBancos({incluirSoloCheques?})` (60 bancos para un selector), `bancoPorCodigo('017')`, `cbuValido(cbu)` (largo + dos dígitos verificadores), `bancoPorCbu(cbu)`. Cada banco: `{codigo, nombre (razón social), nombreFiscal, marca, cuit, tipo, sitioWeb}` |
| `directorio` | 987 entidades (73 financieras, 312 proveedores de servicios de pago, 89 billeteras interoperables, 113 emisoras de tarjeta, 578 proveedores no financieros) + 271 en liquidación: `buscarPorNombre`, `buscarPorCuit`, `buscarPorCodigoBcra`, `buscarPorCodigoCbu`, `listarEntidades({rol, tipo})`, `estaEnLiquidacion`, `tipoPorNombre` |
| `detalle` (`/detalle`) | Solo entidades financieras: estructura, responsables, accionistas, directivos, auditores, **4.727 sucursales con dirección**, cajeros: `obtenerDetalle(codigoBcra)`, `buscarSucursales(codigo, {provincia, localidad})` |

```ts
import { consultarCentralDeudores, buscarPorCodigoCbu } from '@tustylovt-ui/bcra-core'
const r = await consultarCentralDeudores('20258523173')
r.peorSituacionActual            // 1 = Normal
r.cheques.impagos
// navegador:
import { listarBancos, cbuValido, bancoPorCbu } from '@tustylovt-ui/bcra-core/bancos'
import { SITUACION_LABEL } from '@tustylovt-ui/bcra-core/situacion'
```

**Reglas y trampas**
- **Los datos del directorio se versionan** en `src/data/*.json` (el sitio del BCRA tiene WAF y puede bloquear IP de servidores): no se consultan en cada request. **Refrescar cada mes:** `npm run datos` (o `datos:fresh`), revisar el diff, `npm test`, `npm version minor`, `git push --follow-tags`, y subir la versión en cada app. La Central de Deudores **sí** se consulta en vivo (API oficial sin credenciales).
- `nombre` es la **razón social** (úsalo para mostrar y guardar); `marca` a veces es un producto ("CUENTA DNI", "Billetera Macro"): no usarla como nombre del banco. Las entidades `soloCheques:true` **no tienen CUIT**.
- Limitaciones de origen: el BCRA no publica el número de sucursal de 4 dígitos del CBU ni el formato interno de la cuenta; 1.113 de 4.727 sucursales tienen coordenadas erróneas (quedan `null`). Pendientes en `PENDIENTES.md` del repo (CUIT de 10 entidades `soloCheques`, Galicia S.A. vs S.A.U.).
- **Ojo con el índice en el navegador:** importar solo `/cuit`, `/situacion`, `/bancos`.
- Consumidores: Profesional (`^0.3.0`) y FinanciAR (`^0.1.1`, solo deudores y CUIT; no tiene `/bancos`).

---

## 8. `tienda-core` — importador de productos

**Repo** `tustylovt-ui/tienda-core` · **v0.1.2**. No conoce tablas, Supabase ni pantallas. **Subpaths:** `.`, `./archivo` (necesita `xlsx` como peer opcional), `./imagenes-navegador`, `./imagenes-node` (necesita `sharp` aparte).

### 8.1 Flujo y funciones

1. **Leer:** `leerArchivo(nombre, bytes)` (Excel/CSV/TXT; `MAX_BYTES` 10 MB, `MAX_FILAS` 20 000) → `Tabla {columnas, filas}`. `COLUMNAS_PLANTILLA`, `plantillaCSV()`.
2. **Origen y columnas:** `detectarOrigen(columnas)` → `tiendanube | shopify | woocommerce | plantilla | otro`; `autoMapear(columnas, origen?)` → `{mapeo, confianza (exacta|parecida|manual), origen}`; `camposFaltantes(mapeo)` (obligatorios: **nombre** y **precio**); `CAMPOS`, `ORIGENES`, `huellaColumnas`.
3. **Construir:** `construirProductos(filas, mapeo)` agrupa filas en `ProductoTienda {clave, nombre, categoria, marca, visible, imagenes[], variantes[], errores, avisos}`; cada variante lleva `{sku, codigoBarra, opciones[] (hasta 3: talle, color…), precio, precioPromo, costo, stock (null = sin control), pesoKg, imagen, fila}`. `validar(productos)`.
4. **Aplanar** (apps cuya tabla no tiene variantes): `aplanar(productos)` → `ItemPlano[]`, un artículo por variante (`Remera básica – Talle M / Color Rojo`); `detalleOpciones`.
5. **Planificar:** `planificar(items, existentes, modo)` con `modo = omitir | completar | sobrescribir`; busca el existente por **SKU > código de barras > nombre**; acciones `crear | actualizar | omitir | error`; repetidos dentro del archivo se omiten; `resumirPlan`.
6. **Ejecutar:** `ejecutarImportacion({pasos, modo, datos, repo, registro, control, tamanoLote=50, onProgreso})`: **registra antes de tocar nada**, por lotes, cancelable (`control.cancelado`), guarda los valores anteriores para **deshacer**. Devuelve `{importacionId, estado: terminada|cancelada|fallida, totales, fallos}`.
7. **Imágenes:** `convertirArchivoImagen(file)` (`/imagenes-navegador`, para el botón de subida de cada app; WebP/JPEG, máx. 1600 px, orientación corregida, umbral 150 KB); `prepararImagenes(urls, puertos)` + `aplicarImagenes` para la importación masiva (una imagen rota **nunca** frena la carga: se conserva la URL original con aviso); `puertosNavegador(subida)` / `puertosNode(subida)`.
8. Utilidades de texto: `normalizar`, `parsearNumero`, `parsearSiNo`, `htmlATexto`, `slugificar`, `parsearCSV`.

### 8.2 Puertos que implementa la app

```ts
RepositorioProductos { listarExistentes(); crear(items, importacionId): Promise<string[]>;
                       calcularCambio(existente, item, modo): CambioRegistrado | null;
                       aplicarCambio(cambio) }
RegistroImportaciones { iniciar(datos): Promise<string>; guardarCambios(id, cambios);
                        cerrar(id, estado, totales);
                        deshacer(id): Promise<{borrados, archivados, revertidos, noRevertidos}> }
SubidaImagen { subir(bytes, tipo, nombreSugerido): Promise<string /* URL pública */> }
```

### 8.3 Cómo sumarlo a una app nueva

Seguir **`GUIA_INTEGRACION.md`** del repo (referencias: FacturAR #59 y Profesional #64): instalar el paquete (el dueño sube el lock), **migración** (columna `importacion_id` en la tabla de productos + función `importacion_deshacer` + tablas `importaciones` e `importacion_cambios` si no existen; probar antes en una transacción que se revierte; versionar con el mismo nombre y versión que `schema_migrations`), **backup** (agregar la FK en `restaurar-backup.mjs`), adaptador y pantalla de 3 pasos, y pasar la subida de imagen de la app por `convertirArchivoImagen`. La migración en producción necesita autorización explícita y literal del dueño. Por defecto: **publicar en tienda desactivado**, optimizar imágenes activado.

### 8.4 Límites conocidos
Desde el navegador, bajar imágenes de la tienda de origen suele fallar por CORS (se conserva la URL); HEIC puede no leerse; las exportaciones de Tiendanube no traen imágenes en el Excel. **Sin probar con archivos reales** de Tiendanube/Shopify/Woo (`PRUEBAS_PENDIENTES.md` E21). Consumidores: FacturAR común y Profesional.

---

## 9. `integraar-vinculos` — protocolo contador ↔ cliente

**Repo** `tustylovt-ui/integraar-vinculos` · **v0.1.0**. **Contrato (fuente de verdad):** `docs/PROTOCOLO_V2.md` del repo; si una app y el contrato difieren, **gana el contrato**. **Ninguna app lo usa todavía**: el protocolo vigente vive duplicado en Profesional (emisor) y en cada app hija (ver `PROTOCOLO_VINCULO_CONTADOR.md`). Etapas A2–A6 (migrar apps, puentes, apagar el secreto compartido) pendientes. Node `>=20`.

### 9.1 Subpaths

| Subpath | Qué hay | Dónde |
|---|---|---|
| `/protocolo` | `PROTOCOLO_VERSION=2`, estados (`ESTADOS_VINCULO`: PENDIENTE/ACTIVO/REVOCADO/EXPIRADO; `ESTADOS_APP`: + ERROR/NO_DISPONIBLE), `transicionPermitida`, `puedeActivarse`, `VIGENCIA_INVITACION_MS` (7 días), `TIPOS_POR_CONDICION`, `tipoPermitido`, `tiposPermitidosParaCondicion`, `ALICUOTAS_IVA_VALIDAS`, `alicuotaEfectiva`, `ERRORES` + `errorProtocolo(codigo)`, `ENCABEZADOS`, `RUTAS_RECEPTOR`, tipos de los mensajes | servidor y navegador |
| `/codigos` | `generarCodigo()` (8 caracteres, CSPRNG con muestreo por rechazo, alfabeto `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` sin 0/O/1/I), `validarFormatoCodigo`, `normalizarCodigo`, `esCodigoV2` | ambos |
| `/firma` | `firmarPedido()` / `verificarPedido()`: HMAC-SHA256 **por par** emisor↔receptor sobre `método \n ruta \n timestamp \n nonce \n sha256(cuerpo)`, ventana de 5 min, anti-repetición (`NonceStore`, `crearNonceStoreEnMemoria`), modo compatible con `X-IntegraAR-Secret` | **solo servidor** (Web Crypto) |
| `/registro` | `REGISTRO_BASE` (apps y capacidades), `crearRegistro()` (valida ids únicos, URLs https sin barra final), `registroDesdeEntornoV1()` (migra `INTEGRAAR_APPS_ECOSISTEMA`) | ambos |
| `/perfil-fiscal` | `perfilFiscalDesdeArca`, `condicionDesdePadron`, `resolverPerfilFiscal` (**ARCA manda** sobre la app, y esta sobre el valor por defecto), `mensajeDiferencia`, `letraCategoria`, `llevaLibroIva` (un monotributista no lleva Libro IVA) | ambos |
| `/emision` | `normalizarPedido`, `validarTipoParaCondicion`, `condicionParaGuarda`, `observacionesImpresas`, leyenda "[Emitido por FacturAR Profesional]", `MAX_ITEMS=100`; el CAE y el guardado quedan en la app | ambos |

### 9.2 Resumen del contrato (para no releerlo entero)

- **Actores:** emisor = FacturAR Profesional; receptores = FacturAR común, AgendAR, FinanciAR, LR y las futuras. Una cuenta por app. **Un solo contador activo por cuenta de cliente en cada app.** Toda vinculación es de acceso total.
- **Estados:** `PENDIENTE → ACTIVO → REVOCADO` (`PENDIENTE → EXPIRADO` por `expira_at`). Activar uno revoca los otros del mismo usuario en esa app. La baja es **total** en los dos sentidos (un aviso de una app hija corta las demás y el vínculo maestro), con guarda de cuenta compartida.
- **Endpoints del receptor** (`/api/ecosistema/…`): `vinculo-externo` (POST crear/revocar, firmado; GET verificar, público con límite 20/min/IP), `activar` y `desvincularme` (JWT del cliente), `estado-cliente`, `comprobantes-externos` (`listar`/`pdf`/`detalle`), `emitir-externo`, `subir-pdf`, `sincronizar-comprobantes` (6/min/IP, presupuesto 52 s), `clave-fiscal` (excepción controlada: solo el contador titular, registro **antes** de entregar —falla cerrado—, máx. 5/hora por vínculo, nunca va a un log).
- **Emisión externa:** tipos `FA FB FC NCA NCB NCC FX`; por condición: Monotributista → `FC NCC FX`; RI → `FA FB NCA NCB FX`. Tipos C y X fuerzan IVA 0. Si ARCA rechaza → 422 y no se guarda; si ARCA autorizó pero falló el guardado → 500 `EMITIDO_SIN_GUARDAR` con `cae` y `numero`.
- **Códigos de error estables:** `CODIGO_INVALIDO`, `VINCULO_NO_ACTIVO`, `VINCULO_USADO_O_REVOCADO`, `INVITACION_EXPIRADA`, `NO_AUTORIZADO`, `FIRMA_INVALIDA`, `FIRMA_VENCIDA`, `LIMITE_DE_TASA`, `PEDIDO_INVALIDO`, `TIPO_NO_PERMITIDO_PARA_CONDICION`, `ARCA_RECHAZO`, `ARCA_NO_ACTIVA`, `PDF_NO_GENERADO`, `PDF_YA_EXISTE`, `COMPROBANTE_NO_ENCONTRADO`, `EMITIDO_SIN_GUARDAR`, `ERROR_INTERNO`.
- **Capacidades por app (04/10/2026, `REGISTRO_BASE`):** FacturAR común: todas; AgendAR: vínculo, comprobantes, emisión; LR: vínculo, comprobantes, emisión; FinanciAR: solo vínculo.
- Una **app nueva** = una entrada en el registro + una versión del paquete + correr el kit de conformidad (**`/conformidad`, `/receptor` y `/emisor` todavía no existen**).

---

## 10. `normativa-core` — normativa laboral, previsional e impositiva

**Repo** `tustylovt-ui/normativa-core` · **v0.4.0** · rama `main`. Datos **versionados con vigencia, fuente y certeza** + funciones puras. No guarda datos de clientes ni hace I/O. **Consumidor:** Sueldos y Jornales Local (copia vendorizada: `npm pack` → `.tgz` en `app/vendor` → `npm install ./vendor/<archivo>`). **Subpaths:** `.` y `./pipeline` (colectores, comparadores, Boletín Oficial, vigilancia).
> Verificar en GitHub Packages qué versión quedó publicada: el `PENDIENTES.md` del repo (13/10/2026) indica `v0.2.0` publicada; `ECOSISTEMA.md` §3 lista 0.4.0. El `files` del paquete tiene que incluir `datos` (hay prueba).

**Principios (no negociables):** nunca un número sin su norma, vigencia y certeza (`oficial | secundaria | derivada | estimada`); **nunca se interpola ni se usa "el último conocido"** (sin dato para esa fecha → `null` y la app decide); borradores y estimados quedan afuera por defecto; **nunca se pisa un valor**: un cambio agrega una fila con su vigencia; jurisdicción como dato de primera clase.

| Consulta | Función |
|---|---|
| Genérico | `dataset(nombre)`, `vigenteA(d, clave, fecha)`, `vigentesA`, `valorA`, `delPeriodo`, `ultimoPeriodo` |
| Calendario | `esFeriado`, `esHabil(d, fecha, {jurisdicciones, incluirBorradores})`, `sumarDiasHabiles(d, desde, dias)`, `feriadosDelDia`, `feriadosDelAnio` |
| SIPA | `topeSipa(d, 'AAAA-MM')` → `{periodo, min, max}`; `derivarTopes(haberMinimo)`; `cotejarTope`, `controlarSerie`. Relaciones verificadas: **base mínima = 0,3368 × haber mínimo** y **base máxima = 32,4995 × base mínima** |
| SMVM | `smvmA(d, fecha)` → `{mensual, porHora, desde, norma}` |
| Ganancias | `escalaGanancias(d, fecha, mesPago)`, `deduccionesGanancias`, `impuestoSegunEscala(escala, gananciaNeta)`, `controlarEscala` |
| Integridad | `validarDataset`, `problemasDeFila`; manifiesto firmado Ed25519: `firmarManifiesto`, `verificarManifiesto`, `verificarArchivo`, `generarParDeClaves` |

**Datasets (`datos/`)**: calendario de feriados 2026 (+2027 en borrador), topes SIPA, parámetros previsionales, asignaciones familiares, SMVM, convenios (Comercio 130/75, UOCRA 76/75), casas particulares, escala y deducciones de Ganancias, haber mínimo. **Ningún dato fue validado todavía por un contador** (`revision.contador` es `null`): informa la norma y la certeza, no es asesoramiento.

**Vigilancia diaria:** proyecto de Vercel `normativa-vigilancia`, cron `0 11 * * *` UTC (08:00 de Argentina) → `/api/vigilar` (protegido por `CRON_SECRET`). Cruza datos.gob.ar (SMVM y haber mínimo), argentinadatos (feriados), alertas de expectativa ("falta el tope del mes") y el **Boletín Oficial** (primera sección del día; detecta decretos, leyes y homologaciones relevantes; habría detectado el Decreto 1103/2026). Si hay cambios de clase A abre un **PR** y manda correo. Variables: `CRON_SECRET`, `GITHUB_TOKEN`, `RESEND_API_KEY`, `ALERTA_A`, `ALERTA_DE`, `NORMATIVA_CLAVE_PRIVADA` (firma del manifiesto; la pública va en `clave-publica.pem`; **guardar copia de respaldo de la privada fuera de la PC**).
**Manifiesto firmado** publicado en `…/normativa/manifiesto.json`: el actualizador de Sueldos lo baja, verifica la firma y la huella de cada dataset, y aplica con vista previa o modo automático (anti-retroceso por `secuencia`).

```ts
import { dataset, topeSipa, smvmA, sumarDiasHabiles, esHabil } from '@tustylovt-ui/normativa-core'
topeSipa(dataset('previsional-topes-sipa'), '2026-10')            // {periodo, min, max} o null
sumarDiasHabiles(dataset('calendario-feriados'), '2026-11-06', 4) // salta el feriado del 09/11
```
Pendientes de datos en `PENDIENTES.md` del repo (aportes patronales de obra social, FAL, asignaciones familiares, convenios restantes, parsers de PDF de ARCA/ANSES).

---

## 11. Cómo se conectan entre sí los módulos en la práctica

### 11.1 Emisión de un comprobante (cualquier app)

```
pantalla (UI propia)
   └─► endpoint/servidor de la app
         ├─ buscarCliente / buscarClienteConCertificadoApp   (facturador-core ← arca-core/documentos)
         ├─ obtenerAuthConCache (TokenCache de la app)        (arca-core, WSAA)
         ├─ crearPuertoWsfe(crearWsfeClient(prod), auth)      (facturador-core + arca-core)
         └─ emitir({emisor, documento, arca, repositorio})    (facturador-core)
               ├─ resolverTipo → clasificarComprobante         (arca-core)
               ├─ calcularImportes / armarDetalleWsfe
               └─ repositorio.guardar → tablas de la app
   QR del PDF: urlQrArca / generarQrDataUrl                    (arca-core)
```

### 11.2 Servicio de padrón para las apps de escritorio (Tienda-AR)

Facturador Local y FinanciAR Local corren en la PC del comercio y **no pueden llevar el certificado de la app**. Consultan `POST https://tienda-ar.vercel.app/api/padron/consultar` (Tienda-AR, que usa `buscarClienteConCertificadoApp`):

- **Auth:** `Authorization: Bearer <access_token>` de la sesión **anónima** de la instalación en el proyecto Supabase *puente* (`afbuaxrccittcfhbcwoi`); se valida con Supabase Auth.
- **Cuerpo:** `{documento}` de 7, 8 u 11 dígitos. **Respuesta:** `{ok, encontrado, cuit, razonSocial, domicilio, condicionIvaReceptorId, condicionIva, categoriaMonotributo, inicioActividades (desde el 23/12/2026; 'AAAA-MM' o 'AAAA-MM-DD', ausente si el A5 no trae períodos), avisoCertificado}` (o `{ok, encontrado:false, motivo}`).
- **Límites diarios:** 150 por instalación, 400 por IP, 4 000 globales (tabla `padron_uso` del puente); 429 con `limite: 'global'|…`.
- **Limitación a tener presente:** con un DNI el servicio devuelve **el primer CUIT candidato que aparece** y no informa que el otro género también existe ni acepta `sexo`. FinanciAR Local resuelve eso consultando **cada CUIT candidato por separado** (cada búsqueda por DNI gasta 2 consultas del cupo).

### 11.3 Consultas de BCRA + padrón de un cliente nuevo (ejemplo: FinanciAR Local)

DNI → candidatos de CUIT (`cuitsPosiblesDesdeDni`) → padrón A5 de cada uno (servicio de Tienda-AR) → si existe en ambos géneros se pregunta Hombre/Mujer → con el CUIT elegido, padrón A5 + Central de Deudores del BCRA (solo administrador). La lógica local está en `cliente-consulta.js` y `bcra.js` de FinanciAR Local; **en las apps web** (FinanciAR "Consulta Cliente") se calcula el CUIT con `calcularCUIT` de `bcra-core/cuit` y se consulta A5 y BCRA en paralelo.

### 11.4 Importación de productos (FacturAR común y Profesional)

`leerArchivo → detectarOrigen/autoMapear → construirProductos → validar → aplanar → planificar (contra listarExistentes) → ejecutarImportacion (registra, aplica por lotes) → deshacer si hace falta`; imágenes por `prepararImagenes` con la subida propia de la app.

---

## 12. Versiones que usa cada app (según el `package.json` de cada repo, 20/12/2026)

| App | `arca-core` | `facturador-core` | `bcra-core` | `tienda-core` |
|---|---|---|---|---|
| FacturAR común | ^0.11.0 | ^0.9.0 | — | ^0.1.2 |
| FacturAR Profesional | ^0.11.0 | ^0.9.0 | ^0.3.0 | ^0.1.2 |
| AgendAR | ^0.10.0 | ^0.9.0 | — | — |
| FinanciAR | ^0.10.0 | ^0.9.0 | ^0.1.1 | — |
| Logística y Reparto (`dashboard-web`) | ^0.10.0 | ^0.9.0 | — | — |
| Tienda-AR | ^0.10.0 | **^0.10.0** | — | — |
| Facturador Local | ^0.10.0 | ^0.9.0 | (propio `bcra.js`) | — |
| FinanciAR Local | ^0.10.0 | ^0.9.0 | (propio `bcra.js`) | — |

Se quitó la columna de `arca-facturacion`: las apps no deben usarlo (en `package.json` figura sobrante en Facturador Local, FinanciAR Local, AgendAR y LR; AgendAR `^0.1.2`, el resto `^0.1.0`).

Lecturas útiles:
- Última versión de cada paquete: `arca-core` **0.11.1**, `facturador-core` **0.10.0**. Por la regla de rangos `0.x` (§3.1), casi todas las apps están **un escalón atrás** en `facturador-core` (la 0.10.0 solo agrega `categoriaMonotributoDesdePadron`; lo usa Tienda-AR para devolverla a Facturador Local) y varias en `arca-core` 0.10.x (sin `/monotributo` ni la corrección 0.11.1 del parser de la escala).
- `normativa-core` lo usa solo Sueldos y Jornales Local; `integraar-vinculos` no lo usa nadie.
- Sueldos y Jornales Local no está en GitHub (git local).

---

## 13. Reglas de trabajo y trampas conocidas (resumen)

1. **Una app a la vez:** rama + PR + CI en verde + OK explícito del dueño antes de mergear. En un paquete, **publicar = tag `vX.Y.Z` igual a `package.json`**; después se sube el rango en cada app (el dueño corre `npm install` y sube el lock).
2. **Cambios aditivos:** los puertos y campos nuevos son opcionales; no romper `resolverReceptor`, `resolverTipoComprobante` ni las firmas existentes. Un cambio de contrato sube la **major**.
3. **Emisiones reales (CAE) solo con OK explícito del dueño.** Cada emisión de prueba es real y comparte numeración (la cuenta de prueba de FinanciAR tiene la misma identidad fiscal que la del dueño en FacturAR común). Confirmar cantidad, tipo, receptor, cobro y **ambiente** antes.
4. **Cambios de base** de las apps con Supabase ⇒ en el mismo PR actualizar `scripts/backup-supabase.mjs` y `scripts/restaurar-backup.mjs`, la migración versionada con el mismo nombre y versión de `schema_migrations`, y `BACKUPS.md` (`ECOSISTEMA.md` §8).
5. **Padrón:** siempre con el certificado de la app, nunca con el de un cliente; el certificado vive solo en variables de Vercel (`ARCA_*`).
6. **El navegador nunca importa la raíz de `arca-core`** (arrastra TLS/SOAP y `node:events`).
7. **Nunca se cifra con el esquema legacy** (`descifrarClavePrivadaLegacy` es solo lectura); se cifra con AES-256-GCM y un secreto propio de cada app, independiente de la Clave Fiscal.
8. **Zona horaria:** `new Date().toISOString().slice(0,10)` da el día siguiente a partir de las 21:00 en Argentina; usar `hoyAR()`.
9. **Vercel Hobby:** máximo 12 funciones serverless por proyecto (un servicio nuevo se agrega a `arca-herramientas.js` o a una ruta existente), 100 despliegues por día en ventana móvil de 24 h.
10. **Nunca valores de secretos** en repos ni documentos: solo sus nombres y dónde viven (`SEGURIDAD_TOKENS.md`).
11. **Cualquier paquete nuevo** sigue el molde de `arca-core`: ESM, `exports` por subpath desde el primer día, funciones puras con puertos inyectables, `publicar.yml` con `GITHUB_TOKEN` integrado (sin tokens personales), `ci.yml` (lint, tests, build) y un `CLAUDE.md` con la norma "primero `ECOSISTEMA.md`".

---

## 14. Pendientes de los módulos (consolidado del relevamiento)

| Módulo | Pendiente |
|---|---|
| `arca-core` | ~~Quitar la dependencia del SDK `arca-facturacion`~~ ✅ hecho (0.12.0, 20/12/2026); ninguna app usa `clasificarComprobante` directo; clase T (WSCT) y correlatividad fuera de alcance |
| `facturador-core` | Exportación (WSFEX, Factura E); sumar el caso `ARCA_NO_DISPONIBLE` en las apps que no lo manejen; subir apps a 0.10.0 cuando haga falta; probar el padrón por DNI contra ARCA real (`PRUEBAS_PENDIENTES.md` E22) |
| `bcra-core` | Refresco mensual de datos; CUIT de las 10 entidades `soloCheques`; Galicia S.A./S.A.U.; migrar Facturador Local y FinanciAR Local a este paquete (hoy tienen `bcra.js` propio); sumar AgendAR, LR y FacturAR |
| `tienda-core` | Probar imágenes y exportaciones reales de Tiendanube/Shopify/Woo (E21); asistente visual compartido (hoy cada app lo arma); AgendAR/FinanciAR si venden productos |
| `integraar-vinculos` | Etapas A1 restante (`/receptor`, `/emisor`, `/conformidad`) y A2–A6 (migrar apps y apagar el secreto compartido) |
| `normativa-core` | Parsers de PDF (F4), convenios (F6), validación de un contador, datos pendientes (ver §10); confirmar versión publicada |
| Servicio de padrón (Tienda-AR) | Aceptar `sexo` y avisar cuando un DNI existe en ambos géneros (hoy lo resuelve FinanciAR Local consultando cada CUIT) |
