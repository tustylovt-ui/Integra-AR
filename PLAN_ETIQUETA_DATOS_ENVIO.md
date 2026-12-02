# Plan: etiqueta de envío con `datos_envio` en las apps con tienda

> **Estado: PENDIENTE, no implementado.** Redactado el 01/12/2026 después de revisar el código y las bases. Nada de lo de abajo se aplicó.

## 1. Estado verificado (01/12/2026)

| App | Etiqueta | Lee `datos_envio` | Columna `datos_envio` en la base |
|---|---|---|---|
| Facturador Local | sí (nueva, `feat/etiqueta-envio`, mergeada) | **sí** | sí (base puente `afbuaxrccittcfhbcwoi`) |
| FacturAR común | sí (`src/TiendaVirtual.jsx`, `imprimirEtiqueta`) | no: usa `direccion_entrega` y `cliente_telefono` | sí (`tehgzhnpcicuucwdefjm`, migración `20261201095646`) |
| FinanciAR | sí (`src/app/dashboard/tienda/page.tsx`, `imprimirEtiqueta`) | no: usa `direccion_entrega` | sí (`izprfefxvwsjtnmpempi`, migración `20261201100602`) |
| FacturAR Profesional | el código existe (`src/TiendaVirtual.jsx`, copia del núcleo) pero **no tiene tienda en la base** | no | **no hay tablas `tienda_*`** (`pvukzwxwbzkmspdgjoqw`) |

- Tienda-AR escribe `datos_envio` solo en sus 3 orígenes (`facturar`, `financiar`, `facturador-local`). **No tiene origen para Profesional.** El comentario de `src/lib/datosEnvio.ts` dice «las cuatro bases»: es incorrecto, son tres.
- Profesional declara `tiene_tienda` por plan, pero su base no tiene `tienda_config` ni `tienda_pedidos`: si un plan activara esa pantalla, fallaría. **Decisión del dueño (02/12/2026): la tienda se quita de Profesional** (ver 2.4).
- Como `direccion_entrega` se sigue armando con los campos nuevos (`direccionEnTexto`), las etiquetas actuales **no están rotas**: imprimen la dirección completa en texto. Lo que no tienen es el teléfono de contacto de envío, el receptor ni las referencias.

## 2. Desarrollo propuesto (una app a la vez, rama + PR + CI + OK)

### 2.1 FacturAR común (`src/TiendaVirtual.jsx`)
1. Pedir `datos_envio` en la consulta de pedidos.
2. En `imprimirEtiqueta`: si hay `datos_envio`, imprimir destinatario = receptor si `recibe_otra_persona` (si no, el comprador), calle y número, piso/depto, localidad, provincia, CP, **teléfono de contacto de envío** y referencias. Si no hay (pedido viejo o de retiro), mantener el camino actual con `direccion_entrega`.
3. Sin el contenido del pedido en la etiqueta (decisión de privacidad ya tomada en esa app).
4. Tests: un pedido con `datos_envio`, uno con receptor distinto, uno viejo sin `datos_envio`.
5. No cambia la base: sin migración ni cambios en backup.

### 2.2 FinanciAR (`src/app/dashboard/tienda/page.tsx`)
Igual que 2.1, más: tipar `datos_envio` en `type Pedido`. **Decidir** si la etiqueta sigue mostrando los ítems (hoy los imprime en `items-str`, a diferencia de FacturAR y Local, que no los muestran): recomendado alinear con la regla de privacidad y sacarlos.

### 2.3 Módulo compartido (opcional)
La lógica de «quién recibe» y de armar el domicilio ya está en `tienda-ar/src/lib/datosEnvio.ts` (`destinatarioDe`, `direccionEnTexto`). Para no copiarla en cada app, evaluar moverla a `tienda-core` (paquete privado, con test) y consumirla desde las apps. Si se copia, dejar un test con los mismos casos en cada una.

### 2.4 FacturAR Profesional: quitar la tienda (decisión del dueño, 02/12/2026)
Profesional se armó copiando el código de FacturAR común y heredó la Tienda Virtual, que nunca tuvo tablas en su base. **La tienda se quita**; no se construye ni se le agrega origen en Tienda-AR. Alcance revisado en el código (`facturar-profesional`):
1. `src/Dashboard.jsx`: sacar el `lazy` de `TiendaVirtual`, la ruta `vista === 'tienda'`, `'tienda'` de `REQUIEREN_RED` y la lectura de `planes.tiene_tienda`.
2. `src/Sidebar.jsx`: sacar los dos ítems «Tienda Virtual» (líneas 15 y 75).
3. `src/Planes.jsx`: sacar la línea «Tienda Virtual propia» de la lista de cada plan.
4. `src/PanelAdmin.jsx`: sacar `tiene_tienda` del guardado del plan y la casilla «tienda 🛍️» (líneas ~232, 595, 639–647).
5. `src/lib/modulos.test.js`: actualizar el test de `vistaPermitida('tienda')` (hoy lo espera según el tipo de usuario).
6. Borrar `src/TiendaVirtual.jsx` (código muerto, copia del núcleo).
7. Base: **decidir con el dueño** si se deja la columna `planes.tiene_tienda` (inofensiva) o se elimina con migración versionada. Si se elimina, aplica la regla del repo en el mismo PR: `scripts/backup-supabase.mjs`, `scripts/restaurar-backup.mjs`, migración con la versión registrada y `BACKUPS.md`. Recomendado: **dejarla** y no tocar la base.
8. Verificar antes de borrar que ningún plan tenga `tiene_tienda = true` con clientes mirándolo, y que no quede otra pantalla que importe `TiendaVirtual`.
9. Cierre: actualizar `PENDIENTES.md` de Profesional y `ECOSISTEMA.md` (fila de Profesional en §2 y §10).

### 2.5 Tienda-AR
Corregir el comentario de `datosEnvio.ts` («las cuatro bases» → tres). No se crea origen para Profesional.

## 3. Orden sugerido
1. FacturAR común (2.1) → probar con un pedido real con envío.
2. FinanciAR (2.2).
3. Quitar la tienda de Profesional (2.4) y, en paralelo, el comentario de Tienda-AR (2.5).

## 4. Fuera de alcance / riesgos
- Pedidos anteriores al 01/12/2026 no tienen `datos_envio`: tienen que seguir imprimiendo bien con `direccion_entrega`.
- No hay cambios de base en 2.1 y 2.2. Cualquier cambio de base obliga a actualizar `scripts/backup-supabase.mjs`, `scripts/restaurar-backup.mjs` y la migración versionada en el mismo PR.
