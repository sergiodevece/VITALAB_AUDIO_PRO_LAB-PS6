# BOREAL · LAB-PS6 — cierre visual R03 C01

**VITLABCOD Audio Pro** (denominación adoptada al cierre de diciembre de 2026; se conserva el nombre histórico del repositorio).

**Fecha:** 31 de diciembre de 2026 · **Estado:** diseño visual aprobado 8/8. No es una liberación de software ni una certificación de audio.

![BOREAL R03 C01, previo HOT (maqueta silenciosa)](imagenes/Boreal-UI08-HOT.png)

## Propósito y decisiones

BOREAL surgió como una interpretación propia del sintetizador polifónico, con identidad visual analógica (nogal, aluminio, grafito, ámbar y fósforo), módulos accesibles, cinco secciones y 17 vistas. Los ensayos comparativos previos de tres prototipos web se documentan aparte: [EXP-AI-001](https://github.com/sergiodevece/LAB_EXPERIMENTO_POLYSIX_SONNET-5.6_FREE_VS_ASTRA-6.3_PRO_VS_CLAUDE_CODE_OPUS-5.6_PRO). No constituyen una validación de este instrumento.

El Atlas R02 tenía 17 vistas, 525 zonas de inspección, 269 identificadores y 12 decisiones conceptuales aprobadas; incluía 17 casos previstos sin ejecutar. El 30/12 Dirección pidió despiece exacto de controles y materiales, evitando que el implementador tenga que decidir aspectos de producto. R03 separó ocho entregas para su aprobación individual. El diseño no presupone que una representación gráfica equivalga a comportamiento DSP o a una emulación de hardware medida.

Se incorpora la identidad VITLABCOD Audio Pro en UI-08; la maqueta permite recuperar el frontal VITALAB original desde ajustes. El principio de ingeniería del [README histórico](https://github.com/sergiodevece/VITALAB_AUDIO_PRO_LAB-PS6/blob/e7db86b00ee61060ab7ff65fe9dddbae9b9a8687/README.md) permanece: pensar, construir, demostrar.

## Hitos y evidencia comunicada

Las horas de aprobación se expresan en UTC (Madrid: +1 h). Todas son decisiones de diseño de Dirección del 31/12/2026, no aprobaciones de código. Las cifras de pruebas e inventarios se han contrastado con las entregas de Compañero, no reproducido por una auditoría de software durante este cierre documental.

| Entrega | Aprobación | Contenido | Verificación interna reportada |
|---|---:|---|---|
| UI-01 Chasis y materiales (entregado 30/12) | 14:02 | 1672 × 941 px, 19 capas fijas, 17 paneles, 67 marcos, 11 familias de materiales, 24 degradados; geometría, madera, logotipos y tornillería. | 17 originales, anclajes, dimensiones de 111 PNG, 0 píxeles de cambio fuera del panel central, integridad de paquete de 171 archivos; visor simulado. |
| UI-02 Potenciómetros y selectores | 14:36 | 116 potenciómetros, 9 deslizadores y 7 selectores, 35 parámetros compartidos, 8 capas de CUTOFF, pivotes/estados, GATE SCALE 25–200 % con centro 100 %. | 132 controles, 0 solapamientos, 1.749.249 combinaciones GATE × SCALE, 97.097 conversiones, 825/825 huellas; lógica simulada. |
| UI-03 Pulsadores y pilotos | 16:24 | 297 instancias, 276 zonas, 120 geometrías y 1.274 capas; iluminación ámbar, VOICE ROTATION, 4 estados de pasos, PANIC permanente. | 17/17 vistas, 0 solapamientos, Chromium con ratón, teclado y tacto emulado. |
| UI-04 Pantallas y tipografía | 18:10 | Matriz 108 caracteres, 8 capas, 742 elementos, 475 inscripciones, 46 pantallas auxiliares, edición visible 900 ms, asterisco reservado. | 12 bloques de modelo y 351 archivos SHA-256; sin solapamientos indebidos. Lecturas de latencia/calidad ilustrativas. |
| UI-05 Instrumentación | 18:52 | 7 VU, 2 correladores, 6 indicadores de afinación, 3 medidores DSP, 2 pantallas de fósforo; 216 capas, 80 tornillos propios. | 7 vistas, 18.018 posiciones de aguja, 571 archivos SHA-256; simulación visual. |
| UI-06 Mecanismos analógicos | 18:56 | Representación de dos transformadores, dos 12AX7, cinta, tres cabezales, muelles y placa; 10 despieces, 104 capas, 115 posiciones de fijación. | 312 huellas y 0 solapamientos indebidos; escritorio y móvil emulado. |
| UI-07 Teclado, ruedas y MIDI | 20:06 | 61 teclas (36 blancas / 25 negras), 8 capas por tecla, dos ruedas (9 capas cada una), pitch ±2 semitonos iniciales/retorno 90 ms, MOD CC1, MIDI Learn suave, perfil M32 opcional. | 20.000 eventos MIDI simulados, 0 notas residuales tras limpieza, 580 huellas. Banco silencioso; dispositivos físicos no comprobados. |
| UI-08 Integración completa | 22:26 | 5 secciones, 17 vistas, nueva identidad, 553 zonas de interacción, modo AUTO de ajuste. | 7.550/7.550 archivos cotejados, 27/27 reservas, 102/102 combinaciones ventana/vista AUTO, 47/47 interacciones, 0 cruces geométricos y 0 errores JS observados. Móvil emulado. |

### Inventario integrado (UI-08)

| Elemento | Número |
|---|---:|
| Potenciómetros | 116 |
| Deslizadores y selectores | 16 |
| Piezas de pulsación e indicación | 297 |
| Instrumentos de medida | 20 |
| Mecanismos físicos representados | 7 |
| Teclas | 61 |
| Ruedas | 2 |

La navegación agrupa SYNTH, ENGINE, ARP, FX y LIBRARY; detalles incluyen PREAMP, VOICES, PAN, ANALOG DNA, QUALITY, TAPE ECHO, HEADS, MODULATION, REVERB y gestor de biblioteca. AUTO, GATE SCALE, VOICE ROTATION, cinco formas de onda y banco Heritage forman parte del planteamiento; los modelos de efectos y los medidores de calidad todavía carecen de certificación DSP. No se convierte el conteo de elementos o pruebas en una medida de calidad sonora.

## Evidencias visuales originales

![Atlas de montaje de las 17 vistas R03](imagenes/Boreal-UI08-Atlas.png)

![Despiece visual de vúmetro en UI-05](imagenes/Boreal-UI05-Vumetro.png)

Las tres ilustraciones originales de diseño aportadas por las entregas han sido recuperadas, inspeccionadas y comprobadas por SHA-256 al cierre. No son fotografías de hardware ni capturas de un AU/VST3 ejecutándose.

| Archivo | SHA-256 |
|---|---|
| Boreal-UI08-HOT.png | `52abe4af2fe08971362d73ccae79b7e2c5e1db3129ea972088796194cce16a93` |
| Boreal-UI08-Atlas.png | `c6f43cb44e9bb560b325694f9f1b9f9f80e67577ba065d5569605839a8ddda59` |
| Boreal-UI05-Vumetro.png | `02d8353080dd2180bf17569f18747a629e67766be8e85ca5b26db8f437035e1c` |

Los expedientes ZIP R03, HTML interactivos, actas originales, fuentes de trabajo y masivas matrices de recursos quedan en su custodia privada. Se conservan las denominaciones `Boreal-UI01-R03.zip` a `Boreal-UI08-R03.zip`; no se publican los expedientes, ni se abre una descarga del instrumento. Los archivos públicos aquí incluidos son una selección, no la totalidad del Atlas/despieces privados.

## Condiciones para el siguiente bloque

- Arquitectura técnica pendiente de aprobación independiente; separar estado de UI, contratos de parámetros y motor de audio.
- Identificar las características aprobadas como diseño, frente a los valores provisionales que requieren calibración: por ejemplo VU 99 % del recorrido en 300 ms, 1,21 % de sobreimpulso y 0 VU propuesto a −18 dBFS de pico de seno; no son mediciones del motor.
- Acreditar cambios de vista sin notas cortadas, sin discontinuidad de audio ni pérdida de reloj; MIDI físico, simultaneidad de fuentes, automatización, persistencia, presets, recuperación y controles reales de calidad/latencia.
- Construcción y auditoría independiente bajo VEF, compilaciones identificables, pruebas de host, validación física/escucha por Dirección. Sin aceptación final ni publicación por este cierre.
- El presente registro no abre puertas VEF, no modifica código, dependencias, licencia, ni protocolos y no supone gastos adicionales.

**Primero pensar. Después construir. Finalmente demostrar.**
