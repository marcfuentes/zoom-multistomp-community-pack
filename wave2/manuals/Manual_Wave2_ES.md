# Zoom MultiStomp — Community Effect Pack: Wave 2 (8 Efectos Custom)
### Manual Oficial de Usuario y Referencia de Parámetros
**Modelos soportados:** Zoom MS-70CDR / MS-50G (Firmware v2.10)  
**Categoría en el pedal:** Todos los efectos aparecen bajo la categoría **DELAY**  
**Lanzamiento comunitario:** Dedicado a Reddit `r/zoommultistomp` y Grupos de Facebook  

---

## Índice
1. [Guía de Instalación y Primeros Pasos](#1-guía-de-instalación-y-primeros-pasos)
2. [Matriz Rápida / Cheat Sheet de Controles](#2-matriz-rápida--cheat-sheet-de-controles)
3. [Manuales Detallados por Efecto](#3-manuales-detallados-por-efecto)
   - [1. LostFnd — Multiefecto Ambiental de Doble Canal](#1-lostfnd--multiefecto-ambiental-de-doble-canal)
   - [2. Tunnel — Drone Cíclico y Loop Ambiental Reactivo](#2-tunnel--drone-cíclico-y-loop-ambiental-reactivo)
   - [3. SoftFoc — Reverb Shoegaze de los 90 y Coro Sinfónico](#3-softfoc--reverb-shoegaze-de-los-90-y-coro-sinfónico)
   - [4. Infinity — Reverb Shoegaze de Reloj Variable y Hold Eterno](#4-infinity--reverb-shoegaze-de-reloj-variable-y-hold-eterno)
   - [5. Murmur — Microlooper de Captura Continua y Retorno Espacial](#5-murmur--microlooper-de-captura-continua-y-retorno-espacial)
   - [6. TriFuzz — Fuzz Clásico Estéreo Estilo Triangle](#6-trifuzz--fuzz-clásico-estéreo-estilo-triangle)
   - [7. Sieve — Delay Digital Vintage Dual-Tap con Modulación VCO](#7-sieve--delay-digital-vintage-dual-tap-con-modulación-vco)
   - [8. Lush — Delay Lo-Fi Vintage, Shimmer y Chorus Multivoz](#8-lush--delay-lo-fi-vintage-shimmer-y-chorus-multivoz)
4. [Recetas de Cadenas Recomendadas](#4-recetas-de-cadenas-recomendadas)

---

## 1. Guía de Instalación y Primeros Pasos

### ⚠️ Regla de Oro antes de flashear:
**Haz siempre un respaldo completo de tus presets y efectos actuales** antes de instalar cualquier archivo `.ZDL` usando *Zoom Effect Manager (ZEM)* o *Zoom Firmware Editor*. Nunca desconectes el cable USB durante la transferencia.

### ¿Por qué aparecen todos bajo la categoría DELAY?
En la arquitectura del firmware Zoom MultiStomp, la categoría **Delay** (Group ID 8) ofrece el mayor espacio de memoria dedicado y compatibilidad total para manejar de 4 a 9 potenciómetros en pantalla. Sin importar si el efecto es un fuzz (`TriFuzz`), un microlooper (`Murmur`) o una reverb (`SoftFoc`, `Infinity`), **siempre los encontrarás dentro del grupo DELAY en el pedal**.

### Archivos `.ZDL` incluidos (Wave 2):
1. `LostFnd.ZDL` (`fxid: 523 / 0x020B`) &mdash; Multiefecto de doble canal simultáneo con 5 modos y ruteo flexible.
2. `Tunnel.ZDL` (`fxid: 517 / 0x0205`) &mdash; Generador de drones cíclicos ambientales con 4 modos de movimiento y Hold.
3. `SoftFoc.ZDL` (`fxid: 521 / 0x0209`) &mdash; Reverb shoegaze clásica de los 90 con eco previo y ensemble sinfónico.
4. `Infinity.ZDL` (`fxid: 520 / 0x0208`) &mdash; Reverb shoegaze de reloj variable con flanger, saturación y capa Eternal.
5. `Murmur.ZDL` (`fxid: 509 / 0x01FD`) &mdash; Microlooper continuo (Tape/Stretch) con canal espacial Reverb/Delay.
6. `TriFuzz.ZDL` (`fxid: 512 / 0x0200`) &mdash; Fuzz clásico estéreo estilo Triangle con gran sustain.
7. `Sieve.ZDL` (`fxid: 500 / 0x01F4`) &mdash; Delay digital vintage de doble tap con reloj VCO y Repeat Hold.
8. `Lush.ZDL` (`fxid: 498 / 0x01F2`) &mdash; Delay lo-fi vintage con shimmer, chorus Haze, paneo estéreo y Hold.

---

## 2. Matriz Rápida / Cheat Sheet de Controles

| Efecto | Inspiración Sonora | Rol en la Cadena | Knobs en Pantalla | Carácter / Nota |
|---|---|---|---|---|
| **LostFnd** | Chase Bliss Lost + Found | Multiefecto Doble Canal | `ModeA`, `TimeA`, `ModA`, `ModeB`, `TimeB`, `ModB`, `Route`, `Blend`, `Mix` | 5 modos x 2 canales |
| **Tunnel** | Hologram Microcosm (Tunnel) | Drone Ambiental Cíclico | `Mode`, `Time`, `Act`, `Repts`, `Shape`, `Tone`, `Hold`, `Dir`, `Mix` | 4 modos + Hold |
| **SoftFoc** | Yamaha FX500 (Soft Focus) | Muro Shoegaze de los 90 | `Mix`, `Decay`, `Level`, `Echo`, `Regen`, `Tone`, `Symph`, `Rate`, `Depth` | Reverb + Eco + Ensemble |
| **Infinity** | Pedal Partners Mesmeriser | Reverb Shoegaze Infinita | `Mode`, `Immerse`, `Blend`, `Nostalg`, `Essence`, `Saturat`, `Eternal`, `Width`, `Level` | Reloj variable + Eternal |
| **Murmur** | Tape / Granular Microlooper | Looper Reactivo + Espacio | `Clock`, `Loop`, `LMode`, `Length`, `LMod`, `WMode`, `Time`, `WMod`, `Mix` | Listen -> Play -> Dub |
| **TriFuzz** | Classic Triangle Muff | Fuzz Estéreo con Sustain | `Sustn`, `Tone`, `Level` | 3 perillas clásicas |
| **Sieve** | Lexicon Prime Time 93 | Delay Dual-Tap Vintage | `TimeA`, `TimeB`, `Multiply`, `Regen`, `Rolloff`, `Depth`, `Rate`, `Mix`, `Width` | Doble tap + reloj VCO |
| **Lush** | Boss PS-2 / Blush | Delay Lo-Fi + Shimmer | `Drift`, `Cascade`, `Blend`, `Shimmer`, `Pitch`, `Haze`, `Hold`, `PanDepth` | Reloj compartido + Hold |

---

## 3. Manuales Detallados por Efecto

---

### 1. LostFnd — Multiefecto Ambiental de Doble Canal

#### Concepto y Carácter Sonoro
Inspirado en el **Chase Bliss Lost + Found**, LostFnd reúne dos canales independientes funcionando al mismo tiempo (**Canal A** y **Canal B**) dentro de un único slot del MultiStomp, permitiendo combinaciones en paralelo, serie y *spill* imposibles en una cadena normal. Cada canal dispone de 5 motores distintos:
- **Reson:** Resonador simpático armónico (4 resonadores estéreo afinados).
- **Ping:** Phaser resonante con desplazamiento espectral.
- **Grain:** Buffer granular rítmico con movimiento de tono.
- **Swell:** Swell orquestal y repetidor con pitch.
- **Space:** Reverb lenta con flutter de cinta y calidez de casete.

#### Controles (3 Páginas)
- **ModeA / ModeB (0–100):** Elige uno de los 5 modos para Canal A y Canal B (`0–19` Reson, `20–39` Ping, `40–59` Grain, `60–79` Swell, `80–100` Space).
- **TimeA / TimeB (0–100):** Tiempo, afinación o velocidad principal de cada canal.
- **ModA / ModB (0–100):** Textura, resonancia o feedback secundario de cada canal.
- **Route (0–100):** Topología interna (`A -> B`, `A + B` paralelo, `B -> A`, `Spill A`, `Spill B`) con compresión Glue opcional en la mitad superior (`50–100`).
- **Blend (0–100):** Balance entre Canal A y Canal B.
- **Mix (0–100):** Mezcla global seco/efecto (0 = bypass limpio exacto).

#### Presets Recomendados
| Preset | ModeA | TimeA | ModA | ModeB | TimeB | ModB | Route | Blend | Mix |
|---|---|---|---|---|---|---|---|---|---|
| **Lost Tape Space (Default)** | 10 (Reson) | 45 | 55 | 90 (Space) | 55 | 50 | 65 | 50 | 50 |
| **Parallel Grain + Swell** | 50 (Grain) | 60 | 50 | 70 (Swell) | 40 | 65 | 30 | 50 | 60 |
| **Ambient Ping Cathedral** | 30 (Ping) | 50 | 60 | 90 (Space) | 75 | 70 | 10 | 45 | 55 |

---

### 2. Tunnel — Drone Cíclico y Loop Ambiental Reactivo

#### Concepto y Carácter Sonoro
Inspirado en el modo Tunnel del **Hologram Microcosm**, Tunnel escucha continuamente tus últimas notas y las transforma en un drone ambiental cíclico que evoluciona suavemente. Tu señal seca conserva todo el estéreo mientras el drone florece por debajo.

#### Controles
- **Mode (0–100):** 4 comportamientos: **A** (`0–24`, deriva suave de longitud), **B** (`25–49`, lectura a media velocidad con filtro móvil), **C** (`50–74`, drone pasabanda), **D** (`75–100`, reactivo a los ataques de púa).
- **Time (0–100):** Velocidad de movimiento/modulación (0.25 a 8 segundos).
- **Act (0–100):** Profundidad del movimiento del modo.
- **Repts (0–100):** Duración / decaimiento del drone (0.25 a 20 segundos).
- **Shape (0–100):** Balance de subida y bajada del contorno.
- **Tone (0–100):** Filtro pasabajos aplicado únicamente al retorno del drone.
- **Hold (0–100):** Valores &ge; 50 congelan indefinidamente el drone actual.
- **Dir (0–100):** Dirección normal (`<50`) o reversa (`>=50`).
- **Mix (0–100):** Mezcla lineal seco/efecto.

#### Presets Recomendados
| Preset | Mode | Time | Act | Repts | Shape | Tone | Hold | Dir | Mix |
|---|---|---|---|---|---|---|---|---|---|
| **Half-Speed Fog (Default)** | 37 (B) | 55 | 55 | 65 | 50 | 65 | 0 | 0 | 40 |
| **Reverse Bandpass Pad** | 60 (C) | 40 | 65 | 80 | 50 | 55 | 0 | 75 | 50 |
| **Attack-Reactive Swell** | 85 (D) | 30 | 70 | 70 | 60 | 75 | 0 | 0 | 45 |

---

### 3. SoftFoc — Reverb Shoegaze de los 90 y Coro Sinfónico

#### Concepto y Carácter Sonoro
Inspirado en el mítico preset **"Soft Focus" (Preset 40) del Yamaha FX500**, el sonido emblemático del dream-pop y shoegaze de los años 90. SoftFoc combina compresión, ecualización, ecos rítmicos previos, una reverb densa y un lujoso ensemble sinfónico posterior.

#### Controles
- **Mix (0–100):** Mezcla seco/efecto (`100` para el muro clásico completo, `40` para conservar ataque de púa).
- **Decay (0–100):** Duración de la cola de reverb.
- **Level (0–100):** Volumen de salida (`50` = unidad).
- **Echo (0–100):** Balance de pre-delay / eco previo a la reverb.
- **Regen (0–95):** Feedback de las repeticiones.
- **Tone (0–100):** Brillo general de la reverb.
- **Symph (0–100):** Cantidad de ensemble sinfónico posterior (`0` = sin modulación).
- **Rate (0–100):** Velocidad del ensemble.
- **Depth (0–100):** Profundidad de modulación del ensemble.

#### Presets Recomendados
| Preset | Mix | Decay | Level | Echo | Regen | Tone | Symph | Rate | Depth |
|---|---|---|---|---|---|---|---|---|---|
| **SF Reference (Full Wash)** | 100 | 50 | 50 | 70 | 72 | 50 | 55 | 50 | 75 |
| **SF Play (Con ataque seco)** | 40 | 50 | 50 | 70 | 72 | 50 | 55 | 50 | 75 |
| **Slow Cathedral Ensemble** | 65 | 80 | 50 | 55 | 60 | 45 | 70 | 35 | 80 |

---

### 4. Infinity — Reverb Shoegaze de Reloj Variable y Hold Eterno

#### Concepto y Carácter Sonoro
Inspirado en la reverb shoegaze **Mesmeriser**, Infinity te permite estirar y oscurecer un espacio ambiental gigante reduciendo su reloj virtual—creando colas graves, lo-fi y cambiantes de tono—sumando un flanger previo, saturación cálida y una capa **Eternal** (*Hold*) para sostener un colchón infinito mientras sigues tocando encima con reverb.

#### Controles
- **Mode (0–100):** **Shoegaze** (`0–32`, nube finita), **Blossom** (`33–66`, floración difusa), **Infinite** (`67–100`, cola sostenida masiva).
- **Immerse (0–100):** Tamaño y decay de la reverb.
- **Blend (0–100):** Mezcla seco/húmedo (`0` = seco estéreo, `100` = solo efecto).
- **Nostalg (0–100):** Flanger previo a la reverb (`0` = apagado; sobre `50` añade resonancia).
- **Essence (0–100):** Reloj virtual—al bajarlo alarga el espacio, lo oscurece y baja su pitch.
- **Saturat (0–100):** Saturación cálida aplicada únicamente a la cola de reverb.
- **Eternal (0–100):** Al pasar de **Live** (`0–49`) a **Hold** (`50–100`) captura y sostiene un pad continuo mientras sigues tocando encima.
- **Width (0–100):** Amplitud estéreo del efecto (`0` = mono).
- **Level (0–100):** Nivel de salida (`50` = unidad).

#### Presets Recomendados
| Preset | Mode | Immerse | Blend | Nostalg | Essence | Saturat | Eternal | Width | Level |
|---|---|---|---|---|---|---|---|---|---|
| **Gaze Wall** | 0 | 60 | 100 | 15 | 75 | 45 | 0 | 75 | 50 |
| **Soft Bloom** | 50 | 55 | 70 | 30 | 80 | 10 | 0 | 80 | 50 |
| **Slow Bloom** | 50 | 75 | 85 | 40 | 35 | 20 | 0 | 75 | 50 |
| **Long Sky** | 100 | 85 | 55 | 20 | 70 | 5 | 0 | 85 | 50 |

---

### 5. Murmur — Microlooper de Captura Continua y Retorno Espacial

#### Concepto y Carácter Sonoro
Murmur es un microlooper de captura continua unido a un canal espacial estéreo. Deja `Loop` en **Listen**, toca una frase y pásalo a **Play** para congelar ese instante y transformarlo con modos de cinta (**Tape**) o granos (**Stretch**), pasando por un retorno de **Reverb** o **Delay** estéreo.

> **Consejo de uso:** El audio del loop es temporal y no se guarda en presets. Empieza siempre en **Listen** (`0–32`), toca una frase y cambia a **Play** (`33–65`) o **Dub** (`66–100`).

#### Controles
- **Clock (0–100):** Reloj maestro (`1/4x`, `1/2x`, `1x`). Al bajarlo alarga y degrada juntos el loop y la cola espacial.
- **Loop (0–100):** **Listen** (`0–32`, captura entrada), **Play** (`33–65`, reproduce el fragmento), **Dub** (`66–100`, sobregraba entrada limpia).
- **LMode (0–100):** **Tape** (`0–49`, velocidad/dirección) o **Stretch** (`50–100`, recorrido granular).
- **Length (0–100):** Largo de ventana (Tape) o tamaño de grano (Stretch).
- **LMod (0–100):** Velocidad/dirección en Tape (reversa, parada, media/doble velocidad) o recorrido en Stretch.
- **WMode (0–100):** Motor espacial: **Reverb** (`0–49`) o **Delay** (`50–100`).
- **Time (0–100):** Tamaño de Reverb o tiempo de Delay.
- **WMod (0–100):** Densidad de Reverb o feedback de Delay.
- **Mix (0–100):** Cantidad de retorno espacial (en Listen también decide cuánto efecto se graba en la captura).

#### Presets Recomendados
| Preset | Clock | Loop | LMode | Length | LMod | WMode | Time | WMod | Mix |
|---|---|---|---|---|---|---|---|---|---|
| **Half-Speed Tape Ambient** | 50 | 0 (Listen) | 0 (Tape) | 80 | 60 | 0 (Rev) | 70 | 65 | 45 |
| **Reverse Granular Cloud** | 100 | 0 (Listen) | 75 (Strch) | 60 | 25 | 0 (Rev) | 60 | 55 | 50 |
| **Dub Delay Microloop** | 100 | 0 (Listen) | 0 (Tape) | 50 | 75 | 75 (Dly) | 55 | 60 | 40 |

---

### 6. TriFuzz — Fuzz Clásico Estéreo Estilo Triangle

#### Concepto y Carácter Sonoro
Inspirado en el mítico **Triangle Big Muff** de principios de los 70, TriFuzz ofrece un sustain cantante, graves profundos y compresión armónica suave—procesado en **estéreo real** para convivir sin problemas detrás de modulaciones o reverbs estéreo.

#### Controles
- **Sustn (0–100):** Ganancia y cantidad de saturación fuzz.
- **Tone (0–100):** Control de tono clásico (`0` = oscuro y grueso, `50` = equilibrado, `100` = brillante y cortante).
- **Level (0–100):** Volumen maestro de salida.

#### Presets Recomendados
| Preset | Sustn | Tone | Level | Carácter |
|---|---|---|---|---|
| **Classic 70s Lead** | 55 | 50 | 35 | Sustain equilibrado y cantante (default). |
| **Shoegaze Wall** | 85 | 60 | 30 | Saturación densa ideal después de SoftFoc o Shields. |
| **Bass / Sludge Wool** | 75 | 25 | 40 | Fuzz grueso y oscuro para riffs graves. |

---

### 7. Sieve — Delay Digital Vintage Dual-Tap con Modulación VCO

#### Concepto y Carácter Sonoro
Inspirado en el legendario **Lexicon Prime Time Model 93**, Sieve recrea el carácter de un delay digital vintage de reloj variable con dos taps independientes, multiplicador de rango `Multiply`, modulación de reloj por VCO y **Repeat Hold**.

#### Controles
- **TimeA / TimeB (0–100):** Tiempos de retardo independientes para Tap A y Tap B.
- **Multiply (0–100):** Divisor de reloj (`1x`, `2x`, `4x`, `8x`)—al subirlo extiende el tiempo de delay mientras suaviza y oscurece el ancho de banda.
- **Regen (0–100):** Feedback. Sobre `90` activa **Repeat Hold**, loopeando el buffer de forma indefinida.
- **Rolloff (0–100):** Atenuación de agudos dentro del lazo de feedback.
- **Depth (0–100):** Profundidad de modulación del reloj VCO (chorus, vibrato y deriva tipo cinta).
- **Rate (0–100):** Velocidad del LFO de modulación.
- **Mix (0–100):** Mezcla seco/húmedo.
- **Width (0–100):** Separación estéreo (`0` = suma mono, `100` = Tap A a la izquierda / Tap B a la derecha).

#### Presets Recomendados
| Preset | TimeA | TimeB | Multiply | Regen | Rolloff | Depth | Rate | Mix | Width |
|---|---|---|---|---|---|---|---|---|---|
| **Prime Dual Chorus/Delay** | 31 | 59 | 0 (1x) | 50 | 60 | 35 | 25 | 40 | 100 |
| **Lo-Fi 4x Ambient Echo** | 45 | 80 | 60 (4x) | 65 | 45 | 20 | 15 | 45 | 80 |
| **Repeat Hold Texture** | 35 | 70 | 30 (2x) | 95 | 55 | 15 | 20 | 50 | 100 |

---

### 8. Lush — Delay Lo-Fi Vintage, Shimmer y Chorus Multivoz

#### Concepto y Carácter Sonoro
Inspirado en los clásicos **Boss PS-2** y **Blush** para shoegaze, Lush une el tiempo de delay y la frecuencia de muestreo en un solo knob (`Drift`). Tiempos cortos suenan limpios y definidos; tiempos largos bajan la resolución hacia un terreno cálido y lo-fi—completado con **Shimmer** octavado en el feedback, chorus de 3 voces (**Haze**), **Hold** y paneo estéreo automático.

#### Controles
- **Drift (0–100):** Tiempo de delay y sample rate juntos (`70–100` = corto y limpio; `0–30` = largo y lo-fi).
- **Cascade (0–100):** Feedback (`92+` sostiene y oscila con compresión vintage).
- **Blend (0–100):** Mezcla seco/efecto.
- **Shimmer (0–100):** Cantidad de señal con pitch enviada al lazo de feedback.
- **Pitch (0–100):** Altura del shimmer (`0` = -1 octava, `50` = unísono, `100` = +1 octava).
- **Haze (0–100):** Mezcla 3 copias moduladas tipo chorus dentro del delay.
- **Hold (0–100):** Valores &ge; 50 congelan el buffer en un loop infinito mientras Haze y Shimmer siguen vivos.
- **PanDepth (0–100):** Profundidad de paneo estéreo ping-pong (`0` = seguro para mono, `100` = paneo estéreo total).

#### Presets Recomendados
| Preset | Drift | Cascade | Blend | Shimmer | Pitch | Haze | Hold | PanDepth |
|---|---|---|---|---|---|---|---|---|
| **Shoegaze Haze Delay** | 55 | 55 | 40 | 0 | 100 | 65 | 0 | 80 |
| **Ascending Shimmer Cloud** | 40 | 75 | 45 | 50 | 100 | 40 | 0 | 100 |
| **Lo-Fi Cassette Hold** | 20 | 60 | 50 | 20 | 0 | 50 | 60 | 50 |

---

## 4. Recetas de Cadenas Recomendadas

Combina los efectos de la Ola 2 (y la Ola 1) en los 6 slots del Zoom MultiStomp:

### Receta 1: Catedral Shoegaze de los 90
```
[Guitarra] ──► TriFuzz ──► SoftFoc ──► Infinity ──► [Salida Estéreo]
```
*TriFuzz entrega una pared densa de sustain, SoftFoc la envuelve con el clásico chorus sinfónico FX500 e Infinity añade un colchón Eternal debajo.*

### Receta 2: Glitch Experimental y Ambiente Perdido
```
[Guitarra / Sinte] ──► Murmur (Microloop) ──► LostFnd (Reson + Space) ──► Tunnel ──► [Salida Estéreo]
```
*Captura una frase corta en Murmur, divídela por los dos canales de LostFnd y deja que Tunnel transforme la cola en un drone evolutivo.*

### Receta 3: Rack Vintage y Shimmer Lo-Fi
```
[Guitarra] ──► Sieve (Dual-Tap) ──► Lush (Shimmer + Haze) ──► [Salida Estéreo]
```
*Ritmos de estudio en doble tap alimentando el shimmer ascendente y paneo estéreo de Lush.*

---
*Creado con cariño para **Reddit (`r/zoommultistomp`)** y **Grupos de Facebook**.*  
*Demos en Instagram: [@no_identifier_music](https://www.instagram.com/no_identifier_music/) &bull; Apoya el proyecto en [Ko-fi](https://ko-fi.com/marcfuentes)*
