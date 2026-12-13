# Memoria del Taller 4 · Integración y clínica de proyecto

SEyTR 2026-27 · Máster Universitario en Robótica y Automática

## Datos

- **Autores:** Heysser Aguilera · Álvaro Labrada
- **Configuración:** una sola placa ESP32-S3 (`controlador/` con la opción
  «Simular la pinza en esta placa» activada: control en núcleo 1, pinza simulada
  en núcleo 0).
- **Compilación:** sin la opción «Incluir los comandos de prueba», salvo que
  se indique lo contrario.

### Tabla de pines

| Fichero | Señal | GPIO |
| --- | --- | --- |
| controlador/main/pines.h | PIN_SDA | 8 |
| controlador/main/pines.h | PIN_SCL | 9 |
| controlador/main/pines.h | PIN_FUERZA (ADC1) | 7 |
| controlador/main/pines.h | PIN_PULSADOR | 4 |
| controlador/main/pines.h | PIN_ALARMA | 5 |
| controlador/main/pines.h | PIN_SIM_SDA | 10 |
| controlador/main/pines.h | PIN_SIM_SCL | 11 |
| controlador/main/pines.h | PIN_SIM_FUERZA (PWM) | 12 |

Conexiones en la misma placa: puentes SDA 8↔10 y SCL 9↔11. Filtro RC de la
línea de fuerza: 10 kΩ entre GPIO12 (`PIN_SIM_FUERZA`) y GPIO7 (`PIN_FUERZA`),
y 100 nF entre GPIO7 y masa. Pulsador entre GPIO4 y masa; LED con resistencia
entre GPIO5 y masa.

---

## P1 · Tiempo de cómputo y pila

### Comando de la pila

Se añade ctrl pila en componentes/pinza_control/comandos_control.c. Para
cada tarea del control y para la consola obtiene su manejador con
xTaskGetHandle() y la mínima libre desde el arranque con
uxTaskGetStackHighWaterMark(), en bytes en ESP-IDF. Escribe la pila asignada,
la mínima libre y la usada como mucho (asignada − mínima libre). La pila de la
consola se repite en el componente (PILA_CONSOLA_BYTES) porque está en
controlador/main/tareas.h, que el componente no puede incluir.

### Situaciones más desfavorables (escritas antes de medir)

| Tarea | Qué la hace trabajar más | Cómo se provoca |
| --- | --- | --- |
| vigilante | Detectar un fallo: encender la alarma y ordenar FALLO | pinza congelar on en el simulador, con la pinza cerrando; después pinza congelar off y ctrl reconocer |
| apriete | Los cambios de modo y el lazo de fuerza: contacto, apriete, cambios de objetivo y de objeto, sobrefuerza | Cerrar y abrir con el pulsador y con ctrl cerrar/ctrl abrir; ctrl fuerza con valores distintos mientras aprieta; pinza objeto 42 10 apretando sobre pinza objeto 40 10 (sobrefuerza); pinza sensor ruido |
| telemetria | Las activaciones en las que escribe una línea, sobre todo con la UART ocupada por la consola | ctrl telemetria on todo el rato, y teclear comandos a la vez |
| pulsador | Confirmar la pulsación y enviar la orden; los rebotes | Muchas pulsaciones, cerrando y abriendo |
| consola | Los comandos que más escriben y el eco | ctrl medidas, ctrl tiempos, ctrl estado, help con la telemetría activada |

Justificación breve: cada tarea tiene más trabajo cuando su rama más larga se
ejecuta (la telemetría al escribir, el lazo en las transiciones de la máquina
de estados, el vigilante al detectar un fallo). Las averías de P3 también se
provocan aquí, porque activan ramas del código que no se ejecutan en
funcionamiento normal.
### Medidas

Procedimiento: ctrl tiempos borrar, casi tres minutos con las situaciones de
la tabla (15 965 activaciones del lazo × 10 ms ≈ 2,7 min), ctrl tiempos y, sin
reiniciar la placa, ctrl pila. Evidencias:
[docs/evidencias/P1_tiempos.txt](docs/evidencias/P1_tiempos.txt) y
[docs/evidencias/P1_pila.txt](docs/evidencias/P1_pila.txt).

### Tabla de tareas medida

Configuración: una sola placa (con la pinza simulada en el núcleo 0),
compilación sin los comandos de prueba.

| Tarea | Se activa | Plazo | Prioridad | Activaciones | C medio (µs) | C máximo medido (µs) | C máx / T | Pila asignada (B) | Pila usada como mucho (B) | Mínima libre = margen (B) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| vigilante | Periódica, 20 ms | 10 ms | 9 | 7983 | 38,0 | 67 | 0,34 % | 3072 | 644 (21,0 %) | 2428 |
| apriete | Periódica, 10 ms | 10 ms | 8 | 15 965 | 825,1 | 1248 | 12,48 % | 4096 | 1316 (32,1 %) | 2780 |
| telemetria | Periódica, 100 ms | 10 ms | 7 | 1597 | 1834,3 | 2093 | 2,09 % | 4096 | 1396 (34,1 %) | 2700 |
| pulsador | Evento, ≥ 29 ms | 40 ms − R_A | 6 | 43 | 97,6 | 147 | — | 3072 | 720 (23,4 %) | 2352 |
| consola | Evento | Sin plazo | 2 | — | — | — | — | 4096 | 1616 (39,5 %) | 2480 |

Suma de C máximo / periodo de las tres periódicas: **14,91 %** (la misma que da
ctrl tiempos).

### Análisis

El lazo de apriete es el que tiene la media y el máximo más distintos
(825 µs frente a 1248 µs). Casi siempre hace poco, pero cuando cambia de estado
(contacto, cambio de objeto o de fuerza, fallo) tarda bastante más. La
telemetría estuvo activada todo el rato, por eso su media y su máximo salen
parecidos. Si hubiera estado apagada parte del tiempo, la media no
representaría nada.

El máximo es el peor caso que hemos visto en este tiempo, no el peor caso real:
puede haber una combinación peor que no hemos provocado. Nos faltó probar a
desconectar SDA y prueba bloquear (esta necesita la compilación de prueba, así
que no se puede medir junto con lo demás). Además, con una sola placa el control
comparte el chip con la pinza simulada (buses, memoria e interrupciones en el
núcleo 0), por lo que los tiempos de CPU salen algo más altos que en dos placas.

De pila vamos sobrados: ninguna tarea pasa del 40 %. La que más usa es la
consola (1616 B de 4096), y entre las del control, la telemetría (1396 B), las
dos por los printf(). La pila se leyó al final, sin reiniciar la placa.

---

## P2 · RT4 desde el flanco

### Ficha de la prueba (escrita antes de medir)

- **Identificador:** P2-RT4
- **Requisito:** RT4 (suave) — La orden del pulsador se atiende antes de 50 ms desde el flanco con el que empieza la pulsación (`RT4_MAX_US = 50000` µs en `componentes/pinza_control/requisitos.h`).
- **Aspecto:** Tiempo de respuesta de extremo a extremo desde el flanco físico del pulsador hasta que la tarea `apriete` lee y atiende la orden de la cola.
- **Configuración:** Una sola placa ESP32-S3 (con la pinza simulada en el núcleo 0), compilación normal sin la opción «Incluir los comandos de prueba».
- **Condiciones:**
  - **Reposo:** Pinza en `ESPERA` o `APRETANDO`, telemetría desactivada (`ctrl telemetria off`) y sin escribir en la consola durante la serie (salvo `ctrl medidas` después de cada pulsación). Se esperan ~3 s entre pulsaciones para que la pinza termine de abrir o cerrar y cada pulsación encuentre a `pulsador` esperando.
  - **Desfavorable:** Telemetría activada (`ctrl telemetria on`, cada 100 ms) y consola escribiendo de forma continua (`ctrl estado` repetido mientras se pulsa el botón).
  - **Justificación de la condición desfavorable (U5-S3):** `pulsador` (prioridad 6) está por debajo de `vigilante` (9), `apriete` (8) y `telemetria` (7), por lo que al activar la telemetría esta le quita la CPU por apropiación. Además, la UART no tiene buffer de transmisión: si `consola` (prioridad 2) retiene el cerrojo de `stdout` en un `printf()` cuando `telemetria` intenta escribir, `consola` hereda la prioridad 7 y puede retrasar también a `pulsador`.
- **Procedimiento:**
  1. Fijar la condición (reposo o desfavorable) y ejecutar `ctrl medidas borrar`.
  2. Realizar 10 pulsaciones espaciadas (~3 s entre ellas, sin pulsar dos veces seguidas).
  3. En reposo, consultar `ctrl medidas` tras cada pulsación para anotar `ultima`, y al final anotar `peor` y el número de medidas. En condición desfavorable, consultar `ctrl medidas` solo al terminar las 10 pulsaciones (para no alterar la condición durante la serie) y anotar el `peor`.
  4. Guardar la salida del monitor tal cual en `docs/evidencias/` y repetir hasta completar 3 series por condición.
- **Qué se mide y cómo:** El tiempo RT4 que mide el controlador con `esp_timer_get_time()` y muestra `ctrl medidas`: la ISR del pulsador guarda el instante del flanco y lo pasa por notificación a `pulsador`, que lo adjunta a la orden en la cola; `apriete` resta al extraerla y atenderla.
- **Criterio de aceptación:** Todas las medidas de RT4 ≤ **50,0 ms** (`RT4_MAX_US` en `requisitos.h`; `ctrl medidas` indica `cumple`).
- **Lo esperado (antes de medir):**
  - **Reposo:** Intervalo de **30 ms a 42 ms** (antirrebote de 29–30 ms por la resolución del tick de 1 ms + espera en cola de 0–10 ms hasta el siguiente ciclo de `apriete` + ~1–2 ms mientras `apriete` lee ADC e I2C antes de mirar la cola).
  - **Desfavorable:** Valor típico similar al de reposo (~34–36 ms), pero con un peor caso observado mayor (acercándose a 42–50 ms, o incluso por encima si una pulsación coincide con un bloqueo de `consola` heredando prioridad 7 en `stdout`/UART).
- **Repeticiones:** 3 series de 10 pulsaciones en reposo (30 medidas) y 3 series de 10 pulsaciones en condición desfavorable (30 medidas).
- **Evidencia:**
  - Reposo: [P2_RT4_reposo_serie1.txt](docs/evidencias/P2_RT4_reposo_serie1.txt), [P2_RT4_reposo_serie2.txt](docs/evidencias/P2_RT4_reposo_serie2.txt), [P2_RT4_reposo_serie3.txt](docs/evidencias/P2_RT4_reposo_serie3.txt).
  - Desfavorable: [P2_RT4_desfavorable_serie1.txt](docs/evidencias/P2_RT4_desfavorable_serie1.txt), [P2_RT4_desfavorable_serie2.txt](docs/evidencias/P2_RT4_desfavorable_serie2.txt), [P2_RT4_desfavorable_serie3.txt](docs/evidencias/P2_RT4_desfavorable_serie3.txt).
- **Resultado:** **CUMPLE** en las dos condiciones (60 medidas en total, todas ≤ 50,0 ms).
  - **Reposo (30 medidas):** mínimo **30,3 ms**, media **35,1 ms**, peor caso observado **40,1 ms**.
  - **Desfavorable (30 medidas, 3 series):** peores por serie **42,0 ms**, **38,7 ms** y **39,8 ms** (últimas registradas: 37,1 ms, 37,7 ms y 32,1 ms → media 36,0 ms); peor caso observado **42,0 ms**.
- **Comparación con el análisis:** Pendiente (se completa en P4).

### Resultados por serie y análisis

| Condición | Serie | Medidas | Valores / resumen (ms) | Peor de serie (ms) | Cumple (≤ 50 ms) | Evidencia |
| --- | --- | --- | --- | --- | --- | --- |
| Reposo | 1 | 10 | 38,3 · 30,8 · 35,3 · 31,0 · 38,7 · 35,1 · 35,0 · 38,2 · 36,3 · 31,1 (media 35,0) | 38,7 | Sí | [P2_RT4_reposo_serie1.txt](docs/evidencias/P2_RT4_reposo_serie1.txt) |
| Reposo | 2 | 10 | 32,3 · 33,9 · 34,3 · 39,0 · 39,3 · 30,5 · 39,2 · 39,0 · 34,3 · 38,4 (media 36,0) | 39,3 | Sí | [P2_RT4_reposo_serie2.txt](docs/evidencias/P2_RT4_reposo_serie2.txt) |
| Reposo | 3 | 10 | 33,3 · 35,7 · 34,5 · 30,6 · 30,3 · 37,5 · 33,9 · 34,9 · 40,1 · 33,0 (media 34,4) | 40,1 | Sí | [P2_RT4_reposo_serie3.txt](docs/evidencias/P2_RT4_reposo_serie3.txt) |
| Desfavorable | 1 | 10 | última 37,1 (RT5 peor 0,6 ms) | 42,0 | Sí | [P2_RT4_desfavorable_serie1.txt](docs/evidencias/P2_RT4_desfavorable_serie1.txt) |
| Desfavorable | 2 | 10 | última 37,7 (RT5 peor 11,8 ms, NO CUMPLE) | 38,7 | Sí | [P2_RT4_desfavorable_serie2.txt](docs/evidencias/P2_RT4_desfavorable_serie2.txt) |
| Desfavorable | 3 | 10 | última 32,1 (RT5 peor 0,3 ms) | 39,8 | Sí | [P2_RT4_desfavorable_serie3.txt](docs/evidencias/P2_RT4_desfavorable_serie3.txt) |

**Comparación con lo esperado y explicación:**
- En **reposo**, las 30 medidas quedan entre **30,3 ms y 40,1 ms**, completamente dentro del intervalo esperado (**30–42 ms**). La dispersión de ~10 ms entre el mínimo y el máximo corresponde a la fase aleatoria de la pulsación respecto al periodo de 10 ms de `apriete` (la espera en la cola de 0 a 10 ms) más la resolución de 1 ms del antirrebote (`29–30 ms`). No apareció ningún valor fuera del intervalo.
- En **condición desfavorable**, el peor caso observado sube de **40,1 ms a 42,0 ms** (+1,9 ms), una diferencia del mismo orden que el tiempo de CPU máximo de `telemetria` medido en P1 (2,09 ms) cuando esta (prioridad 7) apropia a `pulsador` (prioridad 6). En la serie 2 se llegó a producir saturación de la UART (`RT5 = 11,8 ms > 10 ms`), pero ninguna pulsación coincidió exactamente con un bloqueo largo de `consola` heredando prioridad 7 en `stdout`, por lo que RT4 siguió cumpliendo con 8,0 ms de margen.
- **Por qué no demuestra que RT4 se cumpla siempre:** 60 pulsaciones solo observan un conjunto limitado de combinaciones de fase. Un peor caso observado por debajo de 50 ms no descarta que una coincidencia simultánea de `vigilante`, `apriete`, `telemetria` y un bloqueo largo de `consola` en `stdout`/UART produzca un tiempo mayor; para garantizarlo hace falta el análisis de tiempo de respuesta de P4.

---

## P3 · Prueba de robustez

### Ficha de la prueba (escrita antes de ejecutar)

- **Identificador:** P3-ROB-CONGELAR
- **Requisitos que comprueba:**
  - **RF4 (funcional):** Si el actuador no responde, la pinza pasa a modo `FALLO`, enciende el LED de alarma y solo sale de `FALLO` con la orden `ctrl reconocer`.
  - **RT3 (temporal firme):** Desde la primera de las 3 lecturas fallidas seguidas que dan el actuador por averiado, la alarma se enciende antes de **50 ms** (`RT3_MAX_US = 50000` µs en `componentes/pinza_control/requisitos.h`).
- **Aspecto:** Detección de actuador bloqueado/sin avance por parte del lazo y el vigilante, paso seguro a `FALLO`, tiempo de encendido de alarma (RT3) y recuperación controlada tras desaparecer la avería.
- **Configuración:** Una sola placa ESP32-S3 (pinza simulada en núcleo 0), compilación normal sin comandos de prueba.
- **Condiciones:** Pinza inicialmente en funcionamiento normal (`ESPERA` o `CERRANDO`/`APRETANDO`), sin otras averías activas (`pinza sensor normal`), telemetría desactivada (`ctrl telemetria off`) y medidas borradas antes de cada repetición.
- **Procedimiento:**
  1. Ejecutar `ctrl medidas borrar` y comprobar estado normal con `ctrl estado` (o `ctrl cerrar` para verla en movimiento).
  2. Provocar la avería con `pinza congelar on`.
  3. Comprobar el estado con `ctrl estado` (modo y alarma), verificar visualmente el LED de alarma y leer RT3 con `ctrl medidas`.
  4. Comprobar qué ocurre si se intenta salir mientras sigue la avería (`ctrl reconocer` y `ctrl estado`).
  5. Quitar la avería (`pinza congelar off`), enviar `ctrl reconocer` y comprobar con `ctrl estado` que vuelve a `ESPERA` y se apaga el LED.
  6. Repetir el ciclo completo 3 veces y guardar la salida sin retocar en `docs/evidencias/`.
- **Qué se mide y cómo:** El modo y el estado de la alarma con `ctrl estado` (y el LED físico en `GPIO5`), y el tiempo RT3 con `ctrl medidas` (el vigilante mide desde `t_primer_fallo` guardado en la 1.ª lectura sin avance hasta que enciende el LED).
- **Criterio de aceptación:** En las 3 repeticiones: la pinza entra en `FALLO`, se enciende la alarma con **RT3 ≤ 50,0 ms** (`cumple`), no sale de `FALLO` mientras la avería persiste, y al quitar la avería y ejecutar `ctrl reconocer` vuelve a `ESPERA` quieta en su posición y apaga la alarma.
- **Lo esperado (antes de ejecutar, deducido del diseño):**
  - Al ejecutar `pinza congelar on`, el contador interno del actuador deja de avanzar.
  - En cada ciclo de 10 ms, `apriete` lee el actuador por I2C, detecta que el contador no ha cambiado respecto al ciclo anterior y notifica una lectura fallida a `vigilante`. En la 1.ª lectura fallida se guarda el instante inicial; a la 3.ª seguida (20 ms después) se alcanza `CONFIG_PINZA_ERRORES_PARA_FALLO = 3`.
  - En su siguiente activación periódica (cada 20 ms), `vigilante` (prioridad 9) ve los 3 fallos seguidos, enciende el LED de alarma, anota **RT3** (esperado entre **20 ms y ~42 ms**, siempre **≤ 50 ms**) y envía `ORDEN_FALLO` en cabeza de `cola_ordenes`.
  - `apriete` pasa a `FALLO` manteniendo la consigna igual a la posición medida (pinza quieta).
  - Si se envía `ctrl reconocer` con la avería todavía activa, `vigilante` vuelve a ordenar `FALLO` y mantiene la alarma encendida.
  - Al ejecutar `pinza congelar off`, el contador vuelve a avanzar (se resetean los fallos seguidos); al enviar después `ctrl reconocer`, `apriete` pasa a `ESPERA` (quieta donde estaba) y `vigilante` apaga el LED de alarma.
- **Repeticiones:** 3 repeticiones completas.
- **Evidencia:** [P3_robustez_congelar_serie1.txt](docs/evidencias/P3_robustez_congelar_serie1.txt), [P3_robustez_congelar_serie2.txt](docs/evidencias/P3_robustez_congelar_serie2.txt), [P3_robustez_congelar_serie3.txt](docs/evidencias/P3_robustez_congelar_serie3.txt).
- **Resultado:** **CUMPLE** en las 3 repeticiones (RF4 y RT3 ≤ 50,0 ms). Peor RT3 observado: **39,2 ms** (margen de 10,8 ms frente al límite de 50 ms).

### Resultados por repetición y comparación con lo esperado

| Repetición | Modo tras `pinza congelar on` | Posición / consigna en `FALLO` | Alarma | RT3 (ms) | Cumple (≤ 50 ms) | `ctrl reconocer` con avería activa | Salida tras `pinza congelar off` + `ctrl reconocer` | Evidencia |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `FALLO` | 37,44 / 37,44 mm | ENCENDIDA | 39,2 | Sí | Sigue en `FALLO`, alarma ENCENDIDA | `ESPERA` (consigna 37,44 mm), alarma apagada | [serie1](docs/evidencias/P3_robustez_congelar_serie1.txt) |
| 2 | `FALLO` | 37,49 / 37,49 mm | ENCENDIDA | 29,1 | Sí | Sigue en `FALLO`, alarma ENCENDIDA | `ESPERA` (consigna 37,49 mm), alarma apagada | [serie2](docs/evidencias/P3_robustez_congelar_serie2.txt) |
| 3 | `FALLO` | 37,33 / 37,33 mm | ENCENDIDA | 29,0 | Sí | Sigue en `FALLO`, alarma ENCENDIDA | `ESPERA` (consigna 37,33 mm), alarma apagada | [serie3](docs/evidencias/P3_robustez_congelar_serie3.txt) |

**Lo observado frente a lo esperado (punto por punto):**
1. **Detección y paso a `FALLO`:** Coincide. En las 3 repeticiones, al congelar el actuador la pinza entra en `FALLO`, enciende la alarma (`Alarma ENCENDIDA` y LED físico en `GPIO5`) y fija la consigna igual a la posición medida (37,44, 37,49 y 37,33 mm).
2. **Tiempo de reacción (RT3):** Coincide. Los valores medidos (**39,2 ms**, **29,1 ms** y **29,0 ms**) caen dentro del intervalo esperado (**20–42 ms**) y cumplen `RT3 ≤ 50,0 ms`. El salto de ~10 ms entre ~29 ms y ~39 ms se explica por la fase relativa entre `apriete` (10 ms) y `vigilante` (20 ms): la 3.ª lectura fallida ocurre 20 ms después de la 1.ª, y la siguiente comprobación de `vigilante` cae ~9 ms o ~19 ms después.
3. **Reconocimiento con la avería activa:** Coincide. Al ejecutar `ctrl reconocer` sin descongelar el actuador, la pinza vuelve inmediatamente a `FALLO` y la alarma sigue encendida.
4. **Recuperación:** Coincide. Tras `pinza congelar off` y `ctrl reconocer`, la pinza pasa a `ESPERA` manteniendo quieta su consigna y apaga la alarma.

**Qué parte del diseño actúa y qué no puede detectar:**
- **Qué actúa:** En cada ciclo de 10 ms, `apriete` lee el registro I2C del actuador y comprueba que su contador interno haya cambiado respecto al ciclo anterior; si no cambia, informa a `vigilante` mediante variables atómicas (`vigilante_actuador(false)`). Al acumular 3 fallos seguidos (`CONFIG_PINZA_ERRORES_PARA_FALLO = 3`), `vigilante` (prioridad 9, periodo 20 ms) enciende el LED, registra RT3 desde `t_primer_fallo` y envía `ORDEN_FALLO` en cabeza de `cola_ordenes`.
- **Qué no puede detectar:** Un fallo mecánico en el que las mordazas queden atascadas pero la electrónica del actuador siga respondiendo por I2C e incrementando su contador interno (o una lectura I2C corrupta en la que el byte de contador cambie respecto al anterior). Tampoco tolera un actuador real sano cuyo contador avance más despacio que el periodo de 10 ms del lazo, que provocaría falsas alarmas.

---

## P4 · Contraste con el análisis

Pendiente.

---

## Lo que no llegó a funcionar en el taller

Pendiente.

## Fuentes y herramientas de asistencia

- Código y documentación de la pinza (README) y plantillas de U5-S4.
- Claude Code (Anthropic): ayuda para elegir pines, escribir el comando
  ctrl pila y preparar el esqueleto de esta memoria. Todo lo entregado se ha
  revisado y se sabe explicar.
