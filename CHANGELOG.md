# Historial de cambios

Este archivo se armó con los títulos y el texto de los pull requests integrados. No se inventó ningún cambio. El repositorio no tiene etiquetas de versión; el número sale del archivo `VERSION` y de lo que dice cada PR.

Las versiones van de la más nueva a la más vieja. Algunos PR se unieron a una rama de trabajo y llegaron a `main` después, junto con otro PR: se anotan en la versión que les corresponde.

## 1.2.0 — 18 dic 2026

Versión de prueba. El PR dice: no instalar en negocios ni publicar en el repositorio de actualizaciones.

- **PR #47** — Aries 1.2.0 (versión de prueba). Fase 1: nombre visible.
- **PR #48** — Aries 1.2.0 (prueba): versión para Mac. App de Mac (ventana y programa completo). Sin firma de Apple.
- **PR #49** — Aries 1.2.0 (prueba): datos compartidos por Central. Apagado de fábrica. Cada computadora guarda sus datos y Central solo ve copias cifradas. La computadora quitada se entera por la conexión de avisos. Falta rehacer una computadora desde la hoja de recuperación contra Central real (no construido).
- **PR #50** — Turno justo al guardar entre computadoras. Cuando varias computadoras de un negocio guardan a la vez con el enlace encendido, la que pierde pide turno a Central y espera en una fila por orden de llegada. Con el enlace apagado nada cambia. `VERSION` siguió en 1.2.0.

## 1.0.2 — 17 dic 2026

- **PR #46** — Ariasmos 1.0.2: correcciones de la prueba de usuario.
  - Desinstalar pregunta «¿Conservar tus datos?»; borrar pide una segunda confirmación.
  - Importes y porcentajes con coma: una sola regla para todos los campos.
  - En el navegador, las cantidades o entran tal cual o no entran.
  - Un campo entero ya no acepta «1.000» como 1 ni deja pasar números demasiado largos.
  - Confirmar la contraseña en medio de un envío regresa a la pantalla de origen.
  - Un token nuevo del asistente sirve de inmediato y el anterior deja de servir.
  - El cuadro del cambio ya no presenta las piezas rechazadas como sugerencia.
  - Botón «Actualizar mi licencia ahora» en la pantalla Licencia.
  - Textos corregidos: factura, WhatsApp, transferencias, familia, vence, retiro y saludo.

## 1.0.1 — 6 dic 2026

- **PR #44** — Ariasmos 1.0.1: Central limita las computadoras por negocio. Tope por negocio en la licencia (de fábrica 3, máximo 4). El programa no deja aprobar una computadora más. Sin licencia vigente solo entra la primera computadora. Las ya aprobadas siguen entrando aunque superen el tope.
- **PR #45** — Central: atajo `central` y `central update` (faltó en el PR #43). El atajo no había llegado a `main` con el #43.

## 1.0.0 — 3 dic 2026

En `main`, `VERSION` pasó de 0.12.0 a 1.0.0. En las ramas de trabajo existieron 0.13.0, 0.14.0, 0.15.0, 0.16.0 y 0.17.0; no quedaron como versión de `main`.

- **PR #37** — Fase 18b: transferencias comprobadas, crédito y aviso de grupos. Recepción registra una transferencia con la clave de rastreo; el programa comprueba que el dinero llegó. Una transferencia, un solo registro. Paso «Crédito y adeudos». Aviso antes de borrar precios de un grupo.
- **PR #42** — Ariasmos 1.0.0: transferencias, WhatsApp, facturas, licencia y pulido (fases 18b a 22). Reúne lo de #37, #38, #39, #40 y #41. Los PR #38 a #41 se cerraron sin unirse por separado; su trabajo entró con este.
  - WhatsApp con copiar, pegar y enviar desde el WhatsApp del negocio.
  - Facturas para preparar y llevar al programa de facturación, con revisión de RFC y CURP.
  - Licencia primero en el configurador, términos de licencia en el instalador y autenticador recordado por equipo.
  - Pulido: billetes comprobados, botones que no duplican envíos, casillas dependientes. Tras restablecer el acceso ya no se entra con la contraseña vieja. Toda salida de efectivo comprueba que la caja tiene esos billetes.
- **PR #43** — Central: `last_id`, `peek`, `manage`, `update` y control de licencias. El código de activación se guarda cifrado. Comandos para consultar y cambiar un negocio. El atajo `central update` se describió en este PR y llegó a `main` después, en el #45.

## 0.12.0 — 26 nov 2026

- **PR #36** — Fase 17: configurador reorganizado, precios por grupo y cupo en la instalación (0.12.0). Instalador en cuatro bloques. Paso «Grupos» con importes por grupo. Si la lista de equipos en espera se llena, se descarta el más viejo.

## 0.11.1 — 25 nov 2026

- **PR #32** — El instalador ya no pierde el avance (0.11.1). El avance vive en la base. Reanudar con la misma plantilla no la vuelve a aplicar.
- **PR #33** — Fase 14a: enviar recibos por WhatsApp (Twilio, por Central). Botón en el recibo, consentimiento y baja, plantillas y comandos de Central. Más adelante, la 1.0.0 cambió el envío a copiar, pegar y enviar desde el WhatsApp del negocio.
- **PR #34** — Urgente: unir las dos migraciones 0018 (`main` no arranca pruebas ni migra). Migración de unión sin operaciones.
- **PR #35** — Fase 14b: avisos automáticos por WhatsApp. Recibo al registrar un pago, recordatorio antes de vencer y aviso de atraso. De fábrica venían apagados.

## 0.11.0 — 25 nov 2026

- **PR #30** — Corrige el ciclo del autenticador en el instalador (0.11.0). Enter hace la acción principal. El QR no cambia al ir y venir con la misma persona.
- **PR #31** — Fase 15: barra de un color configurable. La barra superior se pinta de un solo color. En Marca se elige el color de la barra.

## 0.10.0 — 19 nov 2026

- **PR #25** — Fase 11: interfaz interactiva y pantallas en vivo (0.10.0). Cobrar en una sola pantalla, transferencia en espera, buscar o ir a, pantallas que se ponen al día solas, inicio, ficha, banco y configuración.
- **PR #26** — Fase 12: motor de licencias (1.0.0, fase 1a). Central da de alta negocios, códigos y licencias. El programa verifica, renueva y pasa a solo consulta al vencer. Un programa sin llaves queda libre. `VERSION` en `main` siguió en 0.10.0.
- **PR #27** — Selladas 1.0.0 fase 1a v3. El PR no trae texto; el título indica pruebas selladas de esa fase.
- **PR #28** — Corrige el QR del autenticador y del recibo. El dibujo se recortaba y no se dejaba leer.
- **PR #29** — Fase 13: permiso para ver lo que entra. Sin el permiso, el inicio muestra quién pagó, sin importes (salvo los cobros propios).

## 0.9.2 — 19 nov 2026

- **PR #24** — Fase 10: efectivo siempre contado, formularios que se adaptan, clics repetidos y cobrar con lista (0.9.2).

## 0.9.1 — 18 nov 2026

- **PR #22** — Versión 0.9.1: splash, configurador y caja más cómodos, tarifas, límites de adeudo y rezagados. Reúne las fases 9a y 9b y la corrección del splash. Los PR #21 y #23 se cerraron sin unirse por separado; su trabajo entró con este.

## 0.9.0 — 18 nov 2026

- **PR #19** — Fase 8: programa de escritorio y nada fijo de un negocio (0.9.0). Ventana propia (`Ariasmos.exe`). Un instalador, dos formas: principal o adicional. Vocabulario, roles, banco, plantillas y cobros semanales y quincenales configurables. El PR #20 se cerró sin unirse por separado; su trabajo de «nada fijo de un negocio» entró con este.

## 0.8.0 — 17 nov 2026

En `main`, `VERSION` pasó de 0.6.0 a 0.8.0. La 0.7.0 existió en la rama de la fase 5b.

- **PR #15** — Fase 5b: interfaz nueva, marca del negocio y existencia baja. El PR dice versión 0.7.0. Interfaz según el diseño, marca del negocio, íconos y aviso de existencia baja.
- **PR #16** — Fase 7a: topes del banco y actualizaciones firmadas (0.8.0).
- **PR #17** — Fases 5b y 7a a `main` (versión 0.8.0). Incluye las llaves públicas del dueño para poder activar las actualizaciones.
- **PR #18** — Se unió el pull request #15 de la rama fase-5b. El texto del PR es el título de la fase 5b.

## 0.6.0 — 13 nov 2026

- **PR #12** — Fase 6a: carpeta del banco con señales de sospecha e inventario opcional. El PR dice versión 0.6.0.
- **PR #13** — Fase 5b. El PR no trae texto. En `main`, este merge dejó `VERSION` en 0.6.0.
- **PR #14** — Se unió el pull request #12 de la rama fase-6a. Llevó a `main` la fase 6a.

## 0.5.0 — 13 nov 2026

Primera vez que `VERSION` aparece en `main`.

- **PR #10** — Fase 5a: calendario de cortes, piezas, retiros de caja, recibos con QR y carpeta vigilada. El PR dice versión 0.5.0.
- **PR #11** — Fase 4b. El PR no trae texto. En `main`, este merge dejó `VERSION` en 0.5.0.

## 0.4.0 — 13 nov 2026

`VERSION` 0.4.0 aparece en el historial el 12 nov 2026. En `main` no quedó como versión propia: el primer `VERSION` de `main` es 0.5.0.

- **PR #8** — Fase 4b: instalador, HTTPS en la red local, compilación automática y guías. El instalador de esa compilación se llamó `Ariasmos-0.4.0-instalador.exe`.

## Antes de 0.4.0 — 12 y 13 nov 2026

Estos PR se integraron cuando todavía no había archivo `VERSION` en `main`.

- **PR #1** — Fase 1: base, matrícula, usuarios, titulares, aprobaciones y bitácora.
- **PR #2** — Fase 1b: datos de pago por campos, catálogo de bancos y plantillas propias. Se unió a la rama de la fase 1.
- **PR #5** — Fase 1b. El PR no trae texto. Llevó la fase 1b a `main`.
- **PR #3** — Fase 2: familias, libro de cobros, recargos, becas, cobro en efectivo y caja.
- **PR #4** — Fase 3: estado de cuenta en PDF, importación del padrón, banco y conciliación.
- **PR #9** — Fase 3. El PR no trae texto. Llevó la fase 3 a `main`.
- **PR #6** — Detalles de captura: límites al escribir, símbolos, moneda y autenticador con QR.
- **PR #7** — Fase 4a: cortes, entregas, cierre de mes, respaldo cifrado y secretos.
