# MH Gestión (repositorio mh-reportes)

App privada de gestión de negocios de Mario Herrera — MH Finance Costa Rica (correduría de bienes inmuebles).
Publicada en https://mhfinancecr.github.io/mh-reportes/ (GitHub Pages). El nombre del repositorio es histórico: la app se llama **MH Gestión**.

## Cómo está armada
- `index.html` (~1 MB, incluye imágenes en base64). No hay build ni dependencias.
- `cancion.mp3`: música por defecto de los videos (desde 2026.12.16-h ya no va incrustada). `rpSongDefault()` la baja solo al hacer el primer video y la guarda en IndexedDB (clave `replay_song_def`); después funciona sin internet. No borrar ni renombrar.
- El código principal vive en `<script type="text/x-mh-app" id="mhApp">` y se arranca después de leer IndexedDB (`mh_gestion` / `kv`), con respaldo en localStorage.
- Datos solo en el dispositivo (IndexedDB/localStorage): DATA (movimientos), SET (ajustes), PIPE (pipeline), LOST (perdidos), CITAS, COACH, MKT. **Nunca** poner datos personales, de clientes o bancarios en el repositorio: es público.
- Versión en `const APP_VER='AAAA.MM.DD-x'`. Subirla en cada cambio publicado.
- Secciones: Hoy, Finanzas (resumen, movimientos, reportes, forecast, histórico), Negocio (pipeline, citas, marketing), Alquileres, Más (cuentas, cumplimiento APNFD 15 bis, cierre anual, coaching, asistente, ajustes, manual).

## Conexión con MH Portadas (no romper)
Bloque al final del script principal, antes de `go('resumen')`:
- MH Gestión **solo lee** `sync.dat` del repositorio `mhfinancecr/mh-fichas` (API de GitHub con Accept raw; respaldo raw.githubusercontent.com). No escribe en mh-fichas; para cerrar deja encargos cifrados en mh-respaldos (ver «Cierre en ambas vías»).
- `sync.dat` = JSON `{v:1,app:'mh-sync',s,i,d}` cifrado con AES-GCM; clave derivada con PBKDF2 SHA-256, 200 000 iteraciones, desde la frase guardada en `SET.pt.key`. Debe coincidir exactamente con MH Portadas.
- Cada ítem: `{id, c (ciclo), e (disponible|cerrada|perdida), n, l, op (venta|alquiler), p, m (CRC|USD), t (miniatura), d, u}`.
- Estado de vínculos: `SET.pt.seen[idPortadas] = {c, e, p, pipe, ign}`; pendientes por vincular: `SET.pt.pend`.
- Campos en negocios del pipeline: `pt {id, c}`, `nueva`, `ptCerrar`; en perdidos: `ptAuto`.
- Reglas: nueva → negocio con monto 0 y «NUEVA»; si se parece a un negocio sin vincular (`ptCands`: mismo precio o palabra distintiva) → panel «Vincular con MH Portadas»; cerrada → `ptCerrar` hasta registrar el cierre; perdida → LOST con `ptAuto`; reactivación (ciclo nuevo) → negocio nuevo, o deshace el cierre si no se había registrado / perdido hace ≤ 7 días; cambio de precio → `precioHist`.
- `pipeRow`, `lostRow`, `savePipe`, `renderPipeline` y `renderAjustes` están envueltos (wrappers). `savePipe` conserva `pt` y `ptCerrar` al guardar.

## Respaldo automático en la nube (desde 2026.12.16-e)
- `MHB` (misma librería que MH Portadas) + `gbBackup`/`gbRestore` (cuándo se sube lo decide `syRun`, ver «Sincronizar»). Repositorio PRIVADO `mhfinancecr/mh-respaldos`, llave en localStorage `mh_bk_gh` (nunca en SET ni en el respaldo).
- Cifra con la frase `SET.pt.key` (la misma de la conexión con Portadas). Archivo `gestion/<aparato>/AAAA-MM-DD.dat` con el mismo contenido que exportJSON. Restaurar pasa por `importJSON` (compara, pide confirmación y guarda copia para deshacer).
- Commit sin padres con `force`; retención 7 días + primero de cada mes (6 meses) por aparato.

## Datos cifrados, Face ID y bloqueo automático (desde 2026.12.16-j, no romper)
- Bóveda: una llave maestra al azar (AES-GCM) cifra cada dato de texto en IndexedDB (`{__e:1,iv,ct}`); los Blob (canciones) y las claves `__…` quedan sin cifrar. La llave maestra va envuelta en `__vault` = `{v:1, pw:{s,it,iv,ct}, fid:{cred,ps,iv,ct,label}|null}`: con la contraseña (PBKDF2 SHA-256, 300 000 vueltas) y, opcional, con Face ID / huella (llave de acceso con extensión PRF + HKDF).
- `window.MHV` (librería) y `MHVLock` (candado del arranque) van en un `<script>` antes del arranque con IndexedDB. Si hay `__vault`, el arranque pide contraseña o Face ID, descifra todo y recién ahí corre `mhApp` (`window.MH_V={raw,K,vault}`).
- La primera vez que se entra con contraseña en un aparato sin bóveda, `tryUnlock` llama a `vaultCreate` (cifra todo y borra las copias viejas de localStorage). Luego ofrece Face ID (`vaultOffer`/`vaultFidOn`).
- `idbFlush` escribe en fila (`IDBW`) y cifra si `MH_V`. `cambiarClave` vuelve a envolver la llave. `logout` y el bloqueo automático (`mh_lock_min`, 5 min por defecto) recargan la página (`vaultRelock`).
- Sección «Seguridad de este aparato» en Ajustes (wrapper de `renderAjustes`, después de «Clave de ingreso»).
- localStorage: `lsKeys` del arranque solo toca los datos propios (`DKEYS`). **Nunca** borrar todo lo que empiece con `mh_`: MH Portadas y el respaldo guardan ahí sus llaves (misma dirección).

## Sin internet (desde 2026.12.17-a)
- `sw.js` (service worker, se registra al final de index.html). La página: primero internet con `cache:'no-cache'` (siempre la versión nueva); si no hay señal o tarda más de 4 s, la copia guardada. Otros archivos de la app: copia guardada y se actualiza por detrás. Letras de Google Fonts: se guardan la primera vez.
- Cachés con prefijo propio `mh-gestion-` (misma dirección que la otra app: no borrar cachés ajenos). Nada de GitHub (API, fichas, respaldos, sync) pasa por la caché.
- Si se agrega un archivo nuevo a la app, no hace falta tocar sw.js; si se cambia la lógica de sw.js, subir `C` (mh-gestion-v1 → v2).

## Llaves, alertas y aparatos al día (desde 2026.12.17-b)
- La llave de respaldo vive en la bóveda (IDB `tok_bk`, cifrada) a través de `MHTOK`; `MHB.cfg/save` la usan. Se mudó sola desde localStorage `mh_bk_gh`, que se borra cuando las dos apps ya la mudaron (`mh_tokmig_g` y `mh_tokmig_p`).
- Vencimiento anotado por Mario: localStorage `mh_tok_vence` {respaldos, fichas} (compartido con Portadas). Un 401 de GitHub marca `mh_tok_bad`. Avisos arriba de Hoy (`ccAlerts`, wrapper de `renderHoy`): llave por vencer/dañada, respaldo fallido o con más de 3 días.
- `gbBackup` comprueba el archivo subido (lo baja, compara y descifra) y sube también `gestion/<aparato>/ultimo.dat` {dev,at,edit:SET.lastEdit,h:SET.dataSig,path}.
- `MHB.commit` vuelve a armar el commit si la referencia cambió mientras tanto (para no borrar el respaldo de la otra app).

## Solicitudes de la página web (desde 2026.12.23-a)
- Botón «Pegar solicitud de la web» en Pipeline y Citas (`webOpen` → `webParse` → `webFind` → `webCard` → `webSave`). Lee el mensaje de «Solicitar visita»; el formato está en el CLAUDE.md de mh-portadas y no se cambia en un solo lado.
- El texto viene de internet: todo pasa por `webClean` (quita `< > " \` y comillas invertidas) antes de guardarse, porque varias pantallas pintan propiedad y cliente sin escapar. No saltárselo.
- La propiedad se reconoce por los últimos 4 números del slug = últimos 4 del id de Portadas (`pt.id`). Si el negocio ya existe no se duplica: solo se crea la cita con `lid`. Si no existe, `ptNewItem` + `SET.pt.seen`, con `fuente:'web'` y el perfil en `detalle`.
- Cita nueva: estado `porconfirmar` (vivo, amarillo), `origen:'web'`, `perfil` (notas del cliente; **no** sale en reportes al propietario) y `web:{slug}`. `saveCita` conserva `perfil` y `web`.
- Marketing: recuadro «Página web» (`webStats`) aparte; el embudo sigue contando solo Redes.

## Atajo «MH → Calendario» (desde 2026.12.23-a)
- `addCitaToCalendar` y `addRentToCalendar` están envueltos: con `SET.calModo==='atajo'` abren `shortcuts://run-shortcut` con texto JSON `{v:1,eventos:[{titulo,inicio,fin,lugar,notas}]}` (fechas `AAAA-MM-DD HH:MM`, hora del aparato; con el formato ISO con «T» y zona, Atajos pierde la hora y pone las 12:00). Con `'ics'` usan el archivo de siempre; sin definir, preguntan una vez.
- `atajo/MH-Calendario.shortcut` es el atajo **sin firmar** (plist). Apple solo deja instalarlo firmado: en la Mac, `shortcuts sign --mode anyone -i entrada -o "MH → Calendario.shortcut"` y abrir el resultado. iCloud lo pasa a los demás aparatos.
- El atajo recorre `eventos` y crea cada uno con aviso 1 hora antes. No cambiar los nombres del JSON ni `CAL_ATAJO` sin cambiar el atajo. `CAL_URL` = enlace para instalarlo (vacío = se oculta el botón).
- Envío de todos los contratos (desde 2026.12.23-c): `calTodos` en Alquileres. `calItems` = vencimientos y aumentos (`rentIncrease().futuros`, 12 meses) sin enviar; `calViejos` = enviados que ya no corresponden. Lo enviado se marca en el contrato: `m.cal={v:{fecha},a:{fecha}}` (`'ya'` = lo tenía de antes); `saveMov` lo conserva. Va en partes de `CAL_MAX` eventos y se marca solo cuando Mario confirma (`SET.calLote`).

## Cobros del mes y WhatsApp (desde 2026.12.23-e)
- `waNum`/`waOpen`/`waNombre`/`WA_FIRMA`: abren `wa.me` con el texto listo (8 dígitos = +506; sin teléfono, WhatsApp deja elegir el contacto). La app nunca envía sola. Mensajes de «usted», en primera persona.
- Alquileres → «Cobros del mes» (`cobHTML`, wrapper de `renderAlquileres`): contratos vigentes o en aviso, de su portafolio y que administra (`propAdmin`). Marcas en el contrato: `m.cob={'AAAA-MM':{msg,pag}, off}`; `saveMov` lo conserva. No crea ingresos.
- `cobCuota` aplica los aumentos de `rentIncrease` según el día de pago. El «Recordatorio de día de pago» del Asistente usa el mismo mensaje (`cobMsg`).

## Contactos que se enfrían (desde 2026.12.23-f)
- Hoy → «Se están enfriando» (`frioHTML`, wrapper de `renderHoy`): negocios activos con `FRIO_DIAS` (5) o más sin movimiento. `p.mov='AAAA-MM-DD'` en el negocio lo ponen los wrappers de `savePipe`, `saveCita`, `restoreLost`, `undoToPipe` y el botón «Ya le di seguimiento». Si se agrega otra acción que mueva un negocio, llamar `pipeMov(p)`.
- `frioContacto`: cliente vivo más reciente → colega (si `coloc==='colega'`) → propietario. `frioMsg` arma el texto.

## Reporte al propietario en PDF y por WhatsApp (desde 2026.12.23-g)
- «📲 Enviar al propietario» (`repEnviar`): `repHTML` corre `reporteGestion`/`reporteDesempeno` y captura el HTML en vez de imprimirlo (wrapper de `printDoc`); `repPDF` lo dibuja con jsPDF. Un solo contenido para imprimir y para enviar: si un reporte usa un bloque nuevo (otra clase), agregarlo en `repPDF`.
- Archivos propios de la app: `jspdf.umd.min.js` (jsPDF 4.2.1, MIT, sin cambios) y `pdf-letras.js` (Plus Jakarta Sans y Newsreader recortadas a español + ₡). Se cargan solo al usarlos; `sw.js` los guarda. Los caracteres fuera de esas letras (emojis) se quitan en `repTxt`.
- WhatsApp no deja adjuntar desde una página: en Mac se guarda el PDF y se abre el chat; en iPhone/iPad son dos botones (mensaje y compartir el PDF).
- `repDueno` busca al propietario en el negocio (`own`), el contrato (`ownName/ownTel`) o la venta (`partes.vend`), y guarda ahí lo que se corrija.

## Fichas sin consultas (desde 2026.12.23-h)
- `sincLee` lee una vez al día `propiedades.json` (público, de mh-fichas; solo lectura) y guarda la primera fecha de publicación en `SET.fichas={at,m:{slug:fecha}}`. `sincNeg` une ficha y negocio por los últimos 4 números (slug = `pt.id`).
- `sincLista` + wrapper de `pendItems`: aviso a los `SINC_DIAS` (30) sin citas desde la publicación o desde la última cita.

## Solicitudes de propietarios (desde 2026.12.23-i)
- «Pegar solicitud de la web» también lee el formulario de propietarios del inicio (`webParseProp`, se prueba antes que `webParse`): formato de WhatsApp y del correo, descrito en el CLAUDE.md de mh-fichas; no cambiarlo en un solo lado. Tarjeta `propCard` → `propSave`.
- Crea un negocio con monto 0, `own`, `fuente:'web'` y `propWeb={op,tipo,disp,f}` (`savePipe` lo conserva). `propEval(p)` = por evaluar: sin comisión y sin `pt`. No crea cita.

## Visitas de la página web en los reportes (desde 2026.12.23-j)
- `vwLee` lee `visitas.json` del repositorio PRIVADO `mhfinancecr/mh-resumen` (lo escribe cada día su `visitas.py`; formato en el CLAUDE.md de allá) y guarda los números en `SET.vw`. Llave de GitHub de solo lectura en la bóveda (IDB `tok_vw`), nunca en SET. Vencimiento: `mh_tok_vence.visitas`.
- `vwHTML(prop,alquiler)` va dentro de `reporteGestion` y `reporteDesempeno`; `vwDatos` une por los últimos 4 del id de Portadas (`pt.id`; al cerrar queda en `origenPipe.ptId`). Sin datos o con duda, no muestra nada.

## Cierre en ambas vías (desde 2026.12.23-k, no romper)
- `confirmClose` y `markLost` (wrappers) llaman `ordPide(idPortadas, 'cerrada'|'perdida')`. `ordEnvia` sube `ordenes/<aparato>.dat` a mh-respaldos (cifrado con `MHB.enc` y `SET.pt.key`): `{v:1,at,o:{id:{c,e,at}}}`. MH Portadas lo aplica al abrirse y lo confirma por `sync.dat`; `ordLimpia` borra lo cumplido. Pendientes en `SET.pt.ord`; último envío en localStorage `mh_ord_sent`.
- Los encargos nacen solo de una acción de Mario. Las diferencias viejas salen en Pendientes (`ordElige`). No cambiar el formato sin actualizar MH Portadas (`ordLee`).
- `propCopia` copia `MHPROP{v:1,op,n,tipo,l,p,m}` para «Pegar de MH Gestión» en Portadas (sin datos del dueño).

## Colocadas: cierres anteriores en la página (desde 2026.12.23-l)
- Más → Colocadas (`renderColocadas`, `coAbre`, `coEnvia`): sube a mh-respaldos `colocar/<clave>.dat` (cifrado con `MHB.enc` y `SET.pt.key`): `{v:1,k,op,tipo,zona,fecha,foto(b64 jpg)}` o `{v:1,k,quitar:true}`. MH Portadas lo publica (`coloPide`) y borra el encargo. No cambiar el formato en un solo lado.
- En el cierre: `m.colo={k,tipo,zona,foto,ok,env,quit}` (`saveMov` lo conserva). `coLee` lee `colocadas.json` (público) para saber cuáles ya salieron. Nunca mandar nombre de la propiedad, clientes ni montos.

## Revisar portafolio: día de pago (desde 2026.12.23-m)
- `rentAudit` (punto 6) revisa `alquiler.pago` de los contratos vigentes o en aviso, propios y administrados (los mismos de Cobros del mes): sin día (`pago`), distinto del día de `inicio` (`pago`) o día 1 (`pagochk`, para confirmar). «Está bien» (`pagoOk`) guarda `SET.pagoOk[id]=día`; si el día cambia, se vuelve a revisar.

## De quién es la propiedad (desde 2026.12.23-o)
- `crrLee` (dentro de `ptSync`) lee de mh-respaldos `corredores/portadas-<aparato>.dat` = `{v:1,o:{idPortadas:{co,cr,u}}}` (cifrado con `MHB.enc`) y pone `coloc` y `corredor` en el negocio vinculado, una vez por cambio (`p.coU`, que `savePipe` conserva). `crrNombre` usa la forma en que el corredor ya está escrito aquí. `crrSube` deja `corredores/gestion-<aparato>.dat` = `{v:1,n,p}`. No cambiar el formato sin actualizar MH Portadas.

- `nomArregla` (desde 2026.12.23-r): al abrir corrige «Condomino» → «Condominio» en lo guardado; MH Portadas hace lo mismo desde la 2.11.

## Cómo trabajar
- Partir siempre del `index.html` que está en GitHub (main). No usar copias guardadas en otros chats.
- Probar en navegador antes de publicar (ninguna consola con errores; la app tiene pantalla de contraseña).
- Cada función nueva o cambiada se documenta en el Manual de uso dentro de la app (`renderManual`); la conexión con MH Portadas está en la sección 6.1 el respaldo automático en la nube en la 12.1 y la seguridad del aparato (cifrado, Face ID, bloqueo) en la 12.2.
- Publicar directo en `main` con un mensaje de commit claro en español; GitHub Pages actualiza en 1–2 minutos.
- El usuario escribe en español de Costa Rica (voseo) y no es programador: explicar en palabras simples.
- `webParse` devuelve null con «Busco algo parecido» y «Búsqueda de propiedad» (desde 2026.12.24-c los lee `webParseBusca`).
- Desde 2026.12.24-b `webParse` lee el mensaje de visita nuevo (con negritas, también de compra: `op`, `compra`, `prima`) y el anterior. Formato en el CLAUDE.md de mh-portadas, «Solicitud de visita con portada».

## Clientes que buscan, Modo viaje y Estudios (desde 2026.12.24-c)
- `SET.busca`, `SET.viaje` y `SET.estudios` (cifrados en el aparato y en el respaldo; `persist` los incluye en `dataSig`). Nunca poner datos de ejemplo reales en el código.
- Negocio → Buscan: `webParseBusca` (formato en el CLAUDE.md de mh-portadas) → `bqForm` → `bqGuarda`. `bqCalza(b,p)` compara con `propiedades.json` (`bqLee`, cada 10 min); aviso en `pendItems` (clave `bq:`).
- Más → Viaje: `vjItems` (entregas, citas, vencimientos hasta 30 días después, aumentos, cobros, comisiones), `vjAntes` (llaves), `vjTexto` (resumen para quien lo cubre; teléfonos solo si se pide).
- Negocio → Estudios: `esCalc` (cuartiles 25–75 del precio por m²), `esHTML` → `repPDF` (la tabla usa `data-w` para los anchos). Texto impersonal; nunca avalúo bancario (decisión de Mario).

## Sincronizar: un solo botón (desde 2026.12.26-a, no romper)
- `syRun(manual)` reemplaza a `gbAuto` y `ccCheck`. Botón `#syBtn` en el encabezado y «Mis aparatos» en Ajustes. Corre solo al entrar, al volver a la app, al recuperar internet y tras los cambios (20 s sin cambios, mínimo 2 min entre envíos).
- `SET.sy={n,s,h,at}`: `s` = huella completa (`sySig`: todos los datos y ajustes, menos `SY_FUERA`), `h` = huellas anteriores, `n` = versión. `syGana(a,b)`: `a` va adelante si su historia contiene la huella de `b`. No usar fechas para decidir. `dataSig`/`lastEdit` siguen solo para copias de versiones viejas.
- `ultimo.dat` agrega `{id,s,hs,n,c}`; sin `s` es una copia vieja (`leg`). Si nadie contiene a todos → `syElige` (pregunta). Al elegir, `syUne` hereda la historia de todos.
- Si un ajuste nuevo cambia solo (sin acción de Mario) o es gusto de cada aparato, agregarlo a `SY_FUERA`; si no, provoca preguntas falsas.
- `applyBackup(o,modo)`: con `modo==='sy'` viene de sincronizar; sin modo (restaurar o deshacer a mano) esos datos pasan a ser lo último. `SY_PROPIO` no se pisa.
- `ptSync` automático espera a `syReady`: primero se pone al día el aparato y después se lee MH Portadas. Formatos y llaves de Portadas, sin cambios.
- Ajustes (desde 2026.12.26-b): «Mis aparatos» tiene solo dos botones, Sincronizar y Guardar una copia (`exportJSON`). Todo lo demás va cerrado en `#syAdv` («Solo para emergencias»). Decisión de Mario: no agregar más botones de guardar, respaldar o sincronizar.
- Indicador (desde 2026.12.30-h): `persist` solo marca `_syP` («Hay cambios sin enviar») si `sySig()` es distinta de `SET.sy.s`; guardar fechas internas o lo leído de Portadas/la página no pone el punto anaranjado. El reloj de 15 s lo apaga apenas vuelven a coincidir. La lógica de qué se sube o se baja no cambió.
- Las dos llaves se ponen en una sola hoja (`syFaltaHoja` → `syConecta`). Si la clave no abre ninguna copia de los otros aparatos, `syLee` da error y no se sube nada.

## Registrar visita y seguimiento (desde 2026.12.26-d)
- Botón «◷ Registrar visita» (`rvOpen`) en Hoy (wrapper de `renderHoy`, debajo de `.hmoney`), en Citas y en Pendientes (los `cit:` abren `rvOpen(id)`; también citas de hoy cuya hora ya pasó). Hoja única: `rvPinta` → `rvGuarda`. Visita nueva con `rvBusca` (pipeline + `citaPropList`) y fechas pasadas.
- Resultados = estados de siempre (`RV_EST`): cerro→`cerro` (ofrece `openClose`; no crea ingresos), interesa→`espera`, nocerro→`nocontinua` (motivos `RV_MOT` en `c.motivo`), nollego→`noshow`. La nota va a `c.resumen` (sale en el reporte de gestión, decisión de Mario). En la cita: `c.vis={r,mot,f}` y `c.sg={b,n,pos,fin,wa}`; `saveCita` los conserva.
- Avisos a los `SG_DIAS` (2, 7, 30) desde `sg.b`. `sgNuevo`: los que ya pasaron se saltan; si pasaron todos, uno hoy. `sgHoy`: un aviso por cliente (la visita más reciente). Cliente = últimos 8 números del teléfono (`sgTel`). `sgCerro` se calcula al leer (no se guarda, para no crear cambios solos al sincronizar).
- Hoy → «Seguimiento» (`sgHTML`, `#sgSec`) reemplaza «Seguimientos pendientes» y absorbe «Se están enfriando» (`frioHTML` se sigue usando adentro). Pendientes: una línea `sg:AAAA-MM-DD`; los `bq:` de un cliente con aviso hoy, o de Buscan creado desde una visita sin zona ni presupuesto, no salen.
- Mensajes: `sgMsg` con `SET.sgTxt` (Ajustes → «Mensajes de seguimiento», `#sgAj`) o `SG_TXT`; marcadores [nombre] [propiedad] [zona] [precio] [enlace]; siempre con `WA_FIRMA`. Propiedad que calza (`sgCalza`): Buscan del mismo teléfono con zona o presupuesto, `bqVe` sin las enviadas (`b.vis`) ni las visitadas. Posponer = `SG_POS` (3 días).
- `rvBuscan`: mismo teléfono → actualiza; sin teléfono y mismo nombre → `confirm`; si no, crea con `fuente:'visita'` y abre `bqForm`.

## Reporte de gestión: sin citas, alcance por canal, comentario y «Reportes de la semana» (desde 2026.12.26-e)
- `reporteGestion` funciona sin citas si la propiedad está en PIPE/LOST o tiene cierre (`_alq` sale del negocio). `repTipos` da 'gestion' también para negocios propios del pipeline.
- `repMkt(prop)`: MKT de esa propiedad desde `mktCycleStart`; `mkt` y `cons` = último dato (son acumulados, no sumar meses); `fan` = último mes con alcance (global, se aclara en el PDF). `repCanalHTML` no muestra nada sin datos. `reporteDesempeno` también usa `repMkt`.
- `repComAuto` propone el comentario; `SET.repCom[propKey]={t,at}` guarda el editado 7 días (`repComGet`). Va en `repComHTML` como `.gstate` (repPDF ya lo dibuja). Editar en la hoja (`#repCom`) rehace el PDF (`repRearma`).
- `repSemana` (botón en Citas): `repActivas` = PIPE propios sin `ptCerrar`. Enviado = `SET.repEnv[propKey]` al abrir WhatsApp (wrapper de `repWa`). Wrappers de `repEnviar` (comentario y «Volver») y `repBtns` («Ver el reporte»).

## Confirmar citas (desde 2026.12.26-f)
- Reglas de Mario en `cfDesde`: de mediodía en adelante, 3 horas antes; en la mañana, 7:00 p. m. de la noche anterior (o hora y media antes si ya pasó). `cfLista` → wrapper de `pendItems` (clave `cfm:`, de primero entre los urgentes). `cfWa` abre WhatsApp y marca `c.cfm='fecha hora'`; `saveCita` lo conserva. Solo citas `agendada` con hora.
- `cfEvento` agrega el evento «Confirmar cita» a `addCitaToCalendar` (atajo). El atajo avisa 1 hora antes, por eso el evento empieza 1 hora después del aviso. En citas de la mañana reemplaza al evento «Mañana …».
- La app no puede avisar cerrada (no hay servidor): el aviso con la app cerrada es el del Calendario.

## Colocadas desde 2020 (2026.12.30-g)
- `CO_DESDE='2020-01-01'` (antes 2025): Mario va a rastrear cierres viejos para la página.

## Revisar portafolio: faltan datos y aumentos; Colocadas sin repetidas; expediente claro (desde 2026.12.30-a)
- `rentAudit` punto 7 (`datos`): contratos vigentes/en aviso, propios y administrados, sin cuota, inicio o vencimiento. Punto 8 (`aum`): aumentos en colones de `calItems`/`calViejos` sin enviar o viejos, aumento pasado sin IPC; `aumchk`: 45 días antes de `rentIncrease().pend`, «Está bien» guarda `SET.aumOk[id]=fecha`.
- Colocadas: pestañas «Por publicar» (Ventas, Alquileres) y «Publicadas» (`coEnPag`: en la página, enviada o por quitar). `coRevisa` compara `colocadas.json` con las claves de aquí: mismo día y operación que un cierre → repetida (si ese cierre ya tiene otra en la página) o se adopta su clave. `coArregla`/`coArreglaOk` y `coQuitaK(claves)` (encargo `{v:1,k,quitar:true}`, pendientes en `SET.coQK`). `coGuarda` reusa la clave de una sin marcar del mismo día. `coZN` compara zonas sin letras repetidas.
- Expediente PDF (`ddOpRows`): «Comisión percibida por MH Finance» (`m.monto`, `m.moneda`); alquiler: canon mensual (`d.monto/12`) y renta anual (`d.monto`); venta: monto de la transacción (`d.monto`).

## SICVECA (rehecho 2026.12.30-b, no romper)
- Reglas de la norma: umbral por cédula y mes calendario, ingreso y salida por separado, única/múltiple, 20 días naturales, tipo de cambio de venta BCCR del último día hábil. Códigos oficiales en `SIC_ING`/`SIC_SAL` (clase 49, archivo 4901). Solo compraventas.
- `sicVentas` une varios cobros de la misma venta; `sicVenta` arma las transacciones con `dd.pagos`, `dd.finMonto`, `dd.fEsc`; `sicTx(mes)` agrupa; `sicMes`/`sicEstado` dan el estado. `sicFicha` = campos en el orden del formulario.
- `dd.sicRep` = a quién se representó (`ambos|cli|con|no`). `SET.sic.insc` = mes de inscripción: no ocultar períodos vencidos. Falta un dato → «Pendiente de validar», nunca «Omisión».
- `SET.sic.crit` y `exFin` son interpretación de la norma y la pantalla debe decirlo.

## Pipeline por asesor (desde 2026.12.31-a)
- `pipeGrupos(act,ven)` dentro de `renderPipeline`: grupos `<details class="pgrp">` por `pipeAsesor(p)` (propia y comp → «Mis propiedades»; colega → por `p.corredor`). Misma tarjeta `pipeRow`; los vencidos van al final de cada grupo. Perdidos en un grupo cerrado, ordenados por asesor. Abiertos/cerrados en `PGRP_OPEN` (solo en memoria: no tocar SET, para no crear cambios al sincronizar).

## Verificación de identidad con IDC (desde 2026.12.30-i)
- En el expediente (`renderCumplimiento`), debajo de `docs.id`: `d.idMed` (`DD_IDV`: fis, idc, pas, dimex, otro) y `d.idF` (`ddIdvSet` marca `docs.id` y pone la fecha de hoy si falta). `ddIdvTxt` lo escribe en el PDF como constancia. Con IDC no se guarda copia ni captura (Decreto TSE 16-2025; circular SGF-OFC-1520-2026 aplica la misma idea al CIC/CICOC). No es obligatorio: no entra en `ddFaltan`.
- Propietario (desde 2026.12.31-b): lo mismo en `d.con.idMed` y `d.con.idF` (`ddIdvConSet`), debajo de `docs.registral`; sale en el PDF como «Verificación de identidad del propietario». No marca ninguna casilla.

## Saldo e IVA declarado (desde 2027.01.01-a)
- `sum()` da `n = i − g − adj`; `adj` = `ivaAdjTx` (IVA declarado en `SET.ivaPag` menos IVA registrado). La tarjeta Saldo del Resumen y el KPI Saldo del reporte financiero explican la diferencia con `ivaAdjNota(adj)`. La lógica no cambió: solo se muestra.

## Aumentos en colones: los decide Mario (desde 2026.12.30-c)
- `rentIncrease` ya no aplica solo: cada aniversario lleva `nuevo` (cuota con IPC), `dec` y `to` (= `nuevo` solo si `m.aum[fecha]==='si'`; si no, igual a `from`). `current` y `cobCuota` usan solo los aplicados. Usar `nuevo` para mostrar la propuesta y `to` para la cuota que rige.
- Decisión en el contrato: `m.aum={'AAAA-MM-DD':'si'|'no'}` (`aumDec`; `saveMov` lo conserva). Botones en la tarjeta del contrato (`aumHTML`, último año y próximos 60 días) y en Revisar portafolio (`aumchk`, 45 días antes y los pasados sin decidir).
- Calendario (desde 2026.12.30-j): `calItems` no ofrece los aumentos con `dec==='no'`; `calViejos` usa `calAumOk` y pide borrar los ya enviados que quedaron en «No aplica». El aumento de hoy sale en `steps`, no en `futuros`: `calAumOk` mira los dos para no pedir borrarlo ese mismo día.

## Logo (desde 30 dic 2026, aprobado por Mario y su diseñador)
- Trazos nuevos en `LOGO_PATH` y `MHP` (`M` = la M con FINANCE, `H`, `WHITE` = M + espacio + H), con `viewBox="0 0 677 727"` y `translate(0,727) scale(0.1,-0.1)`. No redibujarlos, no quitarle las patas a la M ni redondear las puntas de la H.
- Colores exactos: M y FINANCE `#21234C`, H `#6E1C1E`; en blanco, todo `#FFFFFF`. Nada dorado en el logo ni en los íconos.
- En MH Gestión todo pasa por `logoSVG(fill,h)`: `'#FFFFFF'` en fondos oscuros (encabezado, entrada, videos, tarjetas) y `'color'` en fondo blanco (reportes PDF con `repLogo`, `bizHead`), que separa M y H en `' M2075 6225'` para pintar cada una con su color. La palabra «Finance» del encabezado va en blanco (antes dorada).
- Vencimiento de la llave «MH respaldos» (desde 2026.12.30-e): campo «Vence el» en la hoja de llaves (`syFaltaHoja`/`syConecta`; llave nueva sin fecha borra la vieja) (opcional; Mario no sabe la fecha, decisión del 30 dic: **no** pedirla en Hoy). Sin fecha, el aviso rojo de llave dañada (401) sigue funcionando.
- Logos horizontales (desde 2026.12.30-g) en `LOGO_H` {color, cr, blanco} (PNG en base64, recortados de los aprobados; proporción en `LOGO_HR`) y `logoHImg(k,h)`. `bizHead` pone el horizontal arriba y el título debajo: `cr` (con «Costa Rica») para documentos formales (`BZ_FORMAL`: expediente APNFD, informe anual, ficha de contrato, recibo); `color` para el resto (reportes al propietario, cartera, histórico, financiero, estudios). `repPDF` lee `data-logo`. Tarjetas y video de colegas: horizontal blanco (`rpLoadH`); la entrada del video sigue con el monograma grande. Los adornos dorados de los documentos pasaron a vino `#6E1C1E` (el ámbar de estado «medio» se queda).
- El monograma va **siempre con FINANCE**. Única excepción: `favicon.svg` (pestaña del navegador).
- Las fichas para corredores (`-c`) no llevan marca.

## Reportes con el estilo de la página web (desde 2026.12.31-c; diseño aprobado por Mario)
- Todos pasan por `printDoc`, que les agrega `MR_CSS`, cambia los colores viejos (`mrColor`) y la letra (Plus Jakarta Sans). El resumen animado del año (`.rp`) no se toca. Encabezado: `bizHead` (franja azul con diagonal roja; sobrio para recibo, ficha de contrato y expediente: `BZ_FORMAL`).
- Bloques con gráfico: `mrB({t:'barras'|'cols'|'kpis'|'lista'|'pasos'|'linea'|'puntos'|'sello',…})` da el HTML y guarda los datos en `data-mh`; `repPDF` (PDF de WhatsApp) los dibuja con `bloque`. **Si se agrega o cambia un tipo, hacerlo en los dos lados.** `mrCard` y los SVG sueltos solo salen al imprimir.
- Nada de «No indicado» ni datos inventados: si falta el dato, el bloque no sale. Visitantes como «Laura M.» (`mrNom`). Holograma (`reporte-arte.js`, `MH_ARTE`) solo como sello: recomendación, despedida, recibo y portada del informe anual. La ficha de contrato mantiene todos sus campos (NISE, NIS, IBAN…).
- **Nada de degradados CSS (`linear-gradient`) en los reportes** (desde 2026.12.31-d): el visor de iPhone y Mac pintaba rosada la parte roja de la franja. Las diagonales son figuras de color sólido (`::before`/`::after` con `skewX`).
- Hojas sin huecos (rehecho 2027.01.01-c): `@page` carta 10/12 mm, pero Safari de iPhone/iPad no respeta `@page` (usa sus márgenes, con encabezado y pie), así que **no calcular con un alto fijo de hoja ni usar zoom**. `printDoc` mete `MR_FIT` (`mrFitFn`): agrupa el final de cada tramo (antes de cada salto forzado y al final del documento) en `.mr-junto` (`break-inside:avoid`, ≥ `T`=250 px, ≤ `MX`=620 px) y parte la última tabla por filas (`cortaTabla`, mismos anchos de columna) si hace falta. Portada del informe anual (`.mr-tapa`) de 212 mm: cabe en cualquier hoja. No aplica al resumen animado (`.rp`). Prueba: `test/tpag2.py` (16 documentos × 4 tamaños de hoja) + `test/fill.py` (cuánto se llena cada hoja).
- `pdf-letras.js`: J5, J7 y J8 (500, 700, 800). Newsreader ya no se usa en reportes.

## Nombre del reporte de cierre (desde 2026.12.31-g)
- En pantalla, botones, mensaje de WhatsApp y nombre del PDF se llama **Reporte de cierre** (antes «Desempeño»). Por dentro sigue siendo `reporteDesempeno` y el tipo `'desempeno'`: no renombrar funciones ni el tipo.

## Pegar estudio de Claude (desde 2026.12.31-c)
- Negocio → Estudios → `esClaudeAbre` → `esClaudeLee` (limpia todo con `webClean`) → `esClaudeUsa`. Texto `MHESTUDIO{…}`; con imágenes, un archivo `.json` con ese mismo texto. Cuando Mario pida un estudio en el chat, entregárselo así:
```
MHESTUDIO{"v":1,"tit":"","op":"venta|alquiler","mon":"CRC|USD","tipo":"","zona":"","cons":0,"lote":0,"hab":0,"ban":0,"par":0,"notas":"","base":"cons|lote","ref":0,"lista":0,"obj":0,"objh":0,"piso":0,"de":0,"ha":0,"obs":"","marca":1,
"comp":[{"tit":"","zona":"","precio":0,"mon":"","cons":0,"lote":0,"hab":0,"ban":0,"url":"","fuente":"Encuentra24","f":"AAAA-MM-DD","aj":0,"hom":0}],
"sec":[{"t":"Ubicación y entorno","a":1,"x":["párrafo"],"c":["encabezado"],"f":[["celda"]]}],
"fot":[{"k":"foto|doc|mapa","t":"leyenda","s":"data:image/jpeg;base64,…"}]}
```
- `ref` = valor de mercado (de ahí salen los porcentajes de la estrategia); `lista` = publicación; `obj`–`objh` = objetivo de cierre; `piso` = precio mínimo; `aj` = ajuste en %; `hom` = precio homologado por m²; `sec[].a:1` = antes de los comparables. `marca:0` = sin logo ni nombre.
- Reglas de Mario: solo Encuentra24 vigentes y comparables de verdad, redacción impersonal, montos como sugerencia, **nunca avalúo bancario**. Máximo 12 imágenes (se achican a 1100 px; documentos, 1400): viajan en `SET.estudios` y en cada respaldo.

## Pipeline vigente, Forecast, Colegas y Prospectos en PDF (desde 2026.12.31-e; aprobado por Mario)
- `printPipeline`, `printForecast`, `printColegas(y)`, `printProspectos(y)`: antes de `printReport`. Solo leen (mismas cuentas que las pantallas) y no guardan nada. Tarjetas en Finanzas → Reportes; botón extra en Pipeline y en Forecast. `NV_ANO` = año escogido (solo en memoria); `nvAno` usa el anterior mientras el actual no tenga datos.
- Uso interno: no van por `repPDF` ni al propietario. La cartera de alquileres (`buildRentReport`) es el portafolio de alquileres: no duplicarla.
- Variaciones (desde 2026.12.31-h): `pctSpan` y `vv` (pantalla de Reportes) dicen «subió 12%» / «bajó 12%», sin flechas; el color marca si es bueno o malo (en gastos, subir es rojo). Pedido de Mario: no volver a la flecha.

## Cierre de mes, Comisiones por cobrar y Ganados y perdidos (desde 2026.12.31-h; pedidos por Mario)
- `printCierreMes(mk)`, `printPorCobrar()`, `printGanados(y)`: después de los cuatro anteriores, antes de `printReport`. Solo leen. `NW_MES` = mes escogido (solo en memoria); `nwMesDef` usa el mes anterior los primeros 7 días. `printGanados` usa `nvAno`/`NV_ANO` y cuenta solo cierres con `origenPipe`.
- Uso interno. Mario no pidió el «Resumen para el contador»: no agregarlo sin que lo pida.

## Liquidez · prueba ácida (desde 2027.01.01-c; pedido por Mario)
- Finanzas → Resumen, debajo de la meta (`liqSectionHTML`, abierta por defecto con `RSEC_ABIERTA`; el resultado sale en el título aunque esté cerrada). Se calcula al pintar: **no guarda nada** (no crea cambios al sincronizar). Único dato propio: `SET.liqDeu` (otras deudas que escribe Mario).
- `liqCalc(fecha)`: dinero disponible = `ctaSaldo` de las cuentas del negocio (`liqNeg()` = `DIST_ACC` sin `pr_mario`; USD × `SET.tc`; solo cuentas con `ctaIni` a esa fecha) + ingresos `cobro==='pend'`. Deudas 12 meses = CCSS (`fcCfg().ccss` × cuotas que faltan hasta ago-2027, como `fcFijoMes`) + IVA del mes (`SET.ivaPag` o `ivaCalcMonth`; hoy hasta el día 15 también el del mes anterior) + renta (`fc.renta` × mes/12, más la del año anterior hasta el 15 de marzo) + `liqDeu`. Colchón = disponible ÷ (`fcFijoMes` + salario).
- `liqPeriodos`: cierre de cada mes desde el primer `ctaIni` (el mes actual = hoy) y trimestres (T1…T4). Semáforo: ≥1,5 Sana, 1–1,5 Justa, <1 En riesgo. Aviso si los saldos tienen más de 35 días sin movimientos.
- Nota (desde 2027.01.01-d): `liqNota(a,P)` = «Cómo leerla» + «Conclusiones de hoy», armadas con los números (nivel, cambio vs el mes anterior, colchón, % en dólares de `a.usd`, % en efectivo, dependencia de lo por cobrar). Sin datos inventados.

## Efectivo en Cuentas (desde 2027.01.01-d; pedido por Mario)
- Dos cuentas más en `DIST_ACC`: `ef_crc` (Efectivo ₡) y `ef_usd` (Efectivo $, en `ACC_USD`). `EF_ACC` las marca: **no** tienen IBAN (`distAccRows`) ni meta de reparto (`guiaMetas` no las nombra; la guía las muestra con la etiqueta «Efectivo»). Saldo con «Poner/Actualizar saldo» (`ctaAjustar`, texto «Contá los billetes»).
- Cuentan como dinero disponible: `liqCalc` las suma aparte (`ef`) y el total sale en la guía («Total del negocio», sin `pr_mario`). No tocan el reparto, el fondo de emergencia, Hacienda ni el ahorro sugerido (esas cuentas son fijas por nombre). Saldo/ingresos/gastos del Resumen no cambian: salen de los movimientos, no de los saldos.

## Cuentas simplificada (desde 2027.01.01-e; pedido por Mario: «muy amplia y engorrosa»)
- Orden de `renderCuentas`: 1) `guiaCuentasHTML` = «Tus cuentas»: total del negocio (`.gctot`), «Qué hacer ahora» y filas compactas (toda la fila abre `ctaAjustar`; sin descripción larga). 2) «Repartir comisiones»: solo comisiones cobradas de los registros (`distIngresosMes`), abre en la primera sin repartir; las notas largas de cada paso van ocultas por CSS (`#distOut .dstep small`, `#distOut>p.dhint`). 3) `<details class="cudet">` cerrado con Mantener en dólares, `fijosCardHTML`, Ajustes del reparto, IBAN y Paso a paso.
- **Sin «Otro monto»**: Mario no escribe montos; lo cobrado y lo pagado a colegas/referidos sale de la ficha del cierre. El formulario a mano queda en el código detrás de `DIST.manual` (nunca activo). No volver a mostrarlo sin que lo pida. Los cálculos del reparto no cambiaron.

## Reintentos de la sincronización (desde 2027.01.01-f; reporte de Mario: la Mac quedaba en rojo hasta sincronizar los otros)
- `MHB.api` marca los errores de red (`e.net`); `MHB.errText` da el motivo real (sin conexión, `ocupado`, 429, 5xx, detalle HTTP) en vez del «Revisá internet» genérico.
- `syTr(e)`: todo es pasajero salvo 401/403/404, clave distinta y repositorio vacío. `syRun` reintenta solo a los 6, 25 y 90 s (`_syRe`, `_syReT`, estado «Reintentando…»); rojo solo tras 4 intentos. `sySube` pasa `x.tr` desde el error original de `gbBackup` (`_gbErrE`).
- Aviso rojo de Hoy (desde 2027.01.01-p): solo sale si `_syErr` está puesto (falló de verdad, tras los reintentos); `ccPone()` lo quita al terminar cada sincronización y `gbState().err` se borra si quedó al día.
- Al volver a la app espera 2,5 s y al recuperar internet 3 s; con error en pantalla, el reloj reintenta cada 2 min. Formatos, cifrado y la decisión de qué se sube/baja: sin cambios. MH Portadas (misma dirección y misma nube en la Mac) usa `mh_bk_state_pt`, no choca con `mh_bk_state`.

## Navegación simple (desde 2027.01.01-g; pedido por Mario: «demasiadas cejillas, es un laberinto»)
- Bloque «Navegación simple» al final del script (antes de `go('resumen')`): reescribe `NAVGROUPS`/`SCREENGROUP`. Finanzas = resumen · movimientos · cuentas · forecast (Mario pidió el Forecast a mano); Negocio = pipeline · citas · buscan; Alquileres igual; Más = pantalla `mas` (`renderMas`), una lista tipo Ajustes del iPhone en grupos `MAS_LISTA` (Reportes: reportes, historico, embudo, anual · Trámites: cumplimiento · Herramientas: estudios, colocadas, viaje, asistente, coaching · La app: ajustes, manual).
- Pantallas de `MAS_SET`: `subTabsHTML` devuelve el botón «‹ Más» (`.masback`) en vez de cejillas. `goGroup('mas')` siempre abre la lista. Nombres decididos por Mario: «Finanzas», «Negocio», «Pipeline», «Citas».
- Hoy: `qbarHTML` (Registrar visita `rvOpen`, Nueva cita `openCita`, Pegar solicitud `webOpen`, Cobros del mes `qCobros`) reemplaza el botón suelto `.rvbig`. Las pantallas en sí no cambiaron. Una pantalla nueva: agregarla a un grupo o a `MAS_LISTA`, nunca como cejilla número 5.

## Hoy más limpio (desde 2027.01.01-h; pedido por Mario: «está muy saturada»)
- Bloque «Hoy más limpio» después de «Navegación simple»: wrapper de `renderHoy` que transforma lo que arma la original (no reescribirla). Quita la barra de la meta (`hoyMetaHTML`), las filas `.hsec/.hrow` salvo `.warn` (ventana de aviso) y `.empty`; agrega a `.hmoney` dos tarjetas (`hoyKpis`: meta en anillo y prueba ácida con `liqPeriodos`), «Tu agenda de hoy» (`hoyAgenda`, debajo de `.qbar`), limita Seguimiento a 3 (`_sgAll`, solo en memoria), cierra «Tus 3 prioridades» (`.hprio-d`) y pasa el Scorecard a Resumen (`.scd`, wrapper de `renderResumen`).
- Pendientes se recoge (`SET.pendOpen=false`, está en `SY_FUERA`) cada vez que se entra a Hoy desde otra pantalla (wrapper de `go`). Nada se guarda distinto.

## Etapa automática según las citas (desde 2027.01.01-i; pedido por Mario)
- Último bloque del script, antes de `go('resumen')`. `etNivel(p)`: cita agendada o efectuada (incluye `cerro`) → `visitas`; `porconfirmar`/`poragendar` no cuentan. `etAuto()` corre en `persist` (wrapper) y una vez al quedar sincronizado (`etPuede`). Cambia `etapa` y `prob`, así que mueve el Forecast.
- Solo sube; baja solo si la etapa la puso la app (`p.etA`) y las citas ya no la sostienen. `p.etN` = nivel ya aplicado: mientras no cambie, no se toca lo que Mario escogió a mano. `savePipe` conserva los dos. Sin fechas ni `pipeMov`, para no crear diferencias entre aparatos. Oferta, Negociando y Firmado: solo a mano (no hay dato que los indique).
- Nueva cita (desde 2027.01.01-p): `#citaPropSel` lista el pipeline por grupos (`citaPropPinta`/`citaPropElige`) y pone `citaLid`; «Otra» muestra `#citaProp` para escribirla.
- Citas sin `lid` se unen por nombre (`frioCitas`) y solo cuentan desde `pipeCreado(p)`.
- «Cerró negocio» = ya formalizado (regla de Mario, 2027.01.01-j): no mueve la etapa; al marcarlo desde la cita o desde Registrar visita, `cierrePregunta` siempre pregunta y abre `openClose`. `citasCierre(p)` = citas que salen en la ficha (vivas + la ya marcada, de primera; también las escritas a mano sin `lid`, por nombre, tipo y fecha).
- Estado de cita `ofertarech` «Oferta rechazada por los propietarios» (2027.01.01-k): rojo, cuenta como visita efectuada, en el reporte al propietario sale «Oferta no aceptada». Al marcarlo, `ofRech` pregunta si la tarjeta vuelve de Oferta/Negociando/Firmado a Con visitas.

## Citas en propiedades de colega (desde 2027.01.01-l; pedido por Mario)
- Las visitas a propiedades de colega se registran igual que las propias (botón «Agendar cita», Registrar visita, solicitud web) y cuentan en todo: Mario gana el 50%. No volver a limitar las citas a `coloc!=='colega'`.
- Desde 2027.01.01-m (pedido por Mario) llevan **todo** lo de una propia: reporte de gestión, «Reportes de la semana» (solo con citas), Marketing, solicitudes de la web y avisos. `propColega(prop)` solo cambia el destinatario: `repDueno` da el colega (`col:true`), con teléfono en `SET.colTel[colKey]`, y el reporte es sencillo: cifras, bitácora y «Lo que sigue», sin recomendación, precio ni alcance (pedido de Mario); sin reporte de cierre. Siguen sin aplicar a las de colega: cobros, aumentos, vencimientos, ficha de contrato y expediente del propietario (los lleva el colega).
- Al perder un negocio (`loseLinkedCitas`): `espera` → `nocontinua` (visita hecha, cuenta); las que no se hicieron → `nodisp` «No se hizo · propiedad ya no disponible» (no cuenta como efectuada).

## «Ya pagó» ↔ expediente APNFD (desde 2027.01.01-n; pedido por Mario: digitar una sola vez)
- `cobPago` abre la hoja del pago (mismos campos de «Monitoreo de pagos», sin cambiar el expediente: fecha, monto, moneda, pagador, banco de origen, país, tercero; **sin número de cuenta**). `cobPagoOk` escribe `m.dd.pagos[]` con `per:'AAAA-MM'` (mes que paga) y `m.cob[mes].pag` = fecha del pago. `cobExp(m,mk)` los une (los viejos sin `per`, por la fecha).
- «¿Quién pagó?» (desde 2027.01.01-o): El inquilino (`cobInq`, nombre solo, sin escribirlo) o Un tercero (pide el nombre y si tiene vínculo justificado = `terc`).
- Va en los dos sentidos: registrar o quitar un canon en el expediente marca o desmarca el mes en Cobros. «Solo marcar» deja `pag` sin pago en el expediente → botón «Completar expediente».
- `ddEstado`: un expediente que solo tiene `pagos` sigue «sin» iniciar.
