# Memoria del Taller 4 · Integración y clínica de proyecto

SEyTR 2026-27 · Máster Universitario en Robótica y Automática

## Datos

- **Autores:** Heysser Aguilera · Álvaro Labrada
- **Configuración:** dos placas ESP32-S3 (hardware en el lazo). Placa 1:
  controlador/. Placa 2: simulador/.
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
| simulador/main/pines.h | PIN_SDA | 8 |
| simulador/main/pines.h | PIN_SCL | 9 |
| simulador/main/pines.h | PIN_FUERZA (PWM) | 6 |

Conexiones entre placas: GND común, SDA 8↔8, SCL 9↔9. Filtro RC de la línea de
fuerza: 10 kΩ entre GPIO6 del simulador y GPIO7 del controlador, y 100 nF
entre GPIO7 del controlador y masa. Los 3V3 de las placas no se unen.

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

Procedimiento: ctrl tiempos borrar, unos tres minutos con las situaciones de
la tabla (18 060 activaciones del lazo × 10 ms ≈ 3 min), ctrl tiempos y, sin
reiniciar la placa, ctrl pila. Evidencias:
[docs/evidencias/P1_tiempos.txt](docs/evidencias/P1_tiempos.txt) y
[docs/evidencias/P1_pila.txt](docs/evidencias/P1_pila.txt).

### Tabla de tareas medida

Configuración: dos placas, compilación sin los comandos de prueba.

| Tarea | Se activa | Plazo | Prioridad | Activaciones | C medio (µs) | C máximo medido (µs) | C máx / T | Pila asignada (B) | Pila usada como mucho (B) | Mínima libre = margen (B) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| vigilante | Periódica, 20 ms | 10 ms | 9 | 9030 | 31,3 | 59 | 0,29 % | 3072 | 644 (21,0 %) | 2428 |
| apriete | Periódica, 10 ms | 10 ms | 8 | 18 060 | 594,9 | 1052 | 10,52 % | 4096 | 1252 (30,6 %) | 2844 |
| telemetria | Periódica, 100 ms | 10 ms | 7 | 1806 | 1709,5 | 1885 | 1,89 % | 4096 | 1408 (34,4 %) | 2688 |
| pulsador | Evento, ≥ 29 ms | 40 ms − R_A | 6 | 59 | 91,2 | 109 | — | 3072 | 708 (23,0 %) | 2364 |
| consola | Evento | Sin plazo | 2 | — | — | — | — | 4096 | 1616 (39,5 %) | 2480 |

Suma de C máximo / periodo de las tres periódicas: **12,70 %** (la misma que da
ctrl tiempos).

### Análisis

El lazo de apriete es el que tiene la media y el máximo más distintos
(595 µs frente a 1052 µs). Casi siempre hace poco, pero cuando cambia de estado
(contacto, cambio de objeto o de fuerza, fallo) tarda bastante más. La
telemetría estuvo activada todo el rato, por eso su media y su máximo salen
parecidos. Si hubiera estado apagada parte del tiempo, la media no
representaría nada.

El máximo es el peor caso que hemos visto en estos tres minutos, no el peor
caso real: puede haber una combinación peor que no hemos provocado. Nos faltó
probar a desconectar SDA y prueba bloquear (esta necesita la compilación de
prueba, así que no se puede medir junto con lo demás).

De pila vamos sobrados: ninguna tarea pasa del 40 %. La que más usa es la
consola (1616 B de 4096), y entre las del control, la telemetría (1408 B), las
dos por los printf(). La pila se leyó al final, sin reiniciar la placa.

### Para el proyecto

Pendiente.

---

## P2 · RT4 desde el flanco

Pendiente: ficha (antes de medir), series y resultado.

---

## P3 · Prueba de robustez

Pendiente: ficha (antes de ejecutar), repeticiones y resultado.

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
