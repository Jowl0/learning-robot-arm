# Learning Robot Arm

**Un brazo que aprende a tomar un objeto y dejarlo en su lugar.** Ve con una red convolucional propia, decide con una red entrenada por imitación y corrige milímetros con lo que aprendió de sus propios intentos.

*A robotic arm that learns to pick up an object and put it in place. It sees with its own convolutional network, decides with a network trained by imitation, and corrects by millimeters using what it learned from its own attempts. In simulation it places 300 of 300 cubes, 83% on the first try (66% with hand-written rules).*

**En progreso:** v1 entregada (7 de diciembre de 2026) · v2 en desarrollo

[Simulación en vivo](https://brazo-robot.jowlab.com/) · [Presentación (PDF)](presentacion/presentacion_brazo.pdf) · [Cómo correrlo](#cómo-correrlo)

<table>
<tr>
<td width="50%"><img src="imagenes/simulacion.gif" alt="En simulación, la red lleva el cubo a la meta"></td>
<td width="50%"><img src="imagenes/brazo_real.gif" alt="En el brazo real, visto desde arriba, la red toma el cubo y lo lleva a la meta"></td>
</tr>
<tr>
<td align="center">Simulación</td>
<td align="center">Brazo real, desde su cámara</td>
</tr>
</table>

## Resultados

Los mismos 300 casos, no usados al entrenar, para un algoritmo de reglas escrito a mano y para las redes. **Todo en simulación.** «En su lugar» es a menos de 8.5 mm del centro de la meta.

| | Algoritmo | Redes |
|---|---:|---:|
| Cubos en su lugar | 299 de 300 | **300 de 300** |
| Al primer intento | 66 % | **83 %** |
| Tiempo promedio | 10.9 s | **8.0 s** |
| Error al dejarlo | 3.1 mm | **1.7 mm** |
| En su lugar, con engranes muy flojos (4°) | 275 de 300 | **300 de 300** |

Las cuatro primeras filas son con 1.5° de juego en los engranes. Tabla completa en [`comparacion.txt`](https://github.com/Jowl0/learning-robot-arm/blob/v1/ia/decision/comparacion.txt).

### Qué parte de la IA hace la diferencia

<picture>
<source media="(prefers-color-scheme: dark)" srcset="imagenes/mejora_oscuro.svg">
<img src="imagenes/mejora_claro.svg" width="560" alt="Al primer intento: reglas 66 %, imitación 70 %, imitación con DAgger 69 %, DAgger con correcciones 83 %">
</picture>

Imitar al maestro iguala al maestro, pero no lo supera. DAgger no cambió el resultado en esta prueba. El salto viene de las **correcciones aprendidas** de los propios intentos (`toma` y `deja`).

### Probado en simulación y en el brazo real

| | Simulación | Brazo real |
|---|---|---|
| Tomar y dejar el cubo con las redes | 300 de 300 | Lo logró en varias pruebas sueltas; sin tasa de éxito medida |
| Ver el cubo con códigos ArUco | sí | sí, con la cámara del celular |
| Ver objetos sin códigos (`Ojo`) | encuentra 98 %, error de 1.3 mm | la v1 falla: confunde los cables con el objeto |
| Girar y tomar un triángulo | 91 % al primer intento | sin probar |

En el brazo real, la falla principal es la puntería: la base tiene holgura al girar.

## Cómo funciona

<picture>
<source media="(prefers-color-scheme: dark)" srcset="imagenes/redes_oscuro.svg">
<img src="imagenes/redes_claro.svg" width="560" alt="La foto entra a Ojo; su salida pasa a decide, luego a toma y deja, y de ahí a la orden que mueve los servos">
</picture>

- **Ver.** `Ojo` separa el objeto del fondo, sin códigos. Con códigos ArUco, la posición sale directo de ellos.
- **Decidir.** `decide` elige qué hacer a partir de 23 datos: lo que vio, el botón de la pinza y lo que reporta el brazo.
- **Corregir.** `toma` y `deja` dicen cuántos milímetros mover la pinza para compensar engranes flojos y retrasos.
- **Triángulos.** En ciertos giros resbalan. Un algoritmo evolutivo (entropía cruzada) encontró una maniobra de 5 números que los acomoda antes de tomarlos: del 52 % al 91 % al primer intento.

Las redes se entrenan en PyTorch. La inferencia está escrita desde cero en Rust ([`red.rs`](simulador/src/red.rs), [`ojo.rs`](simulador/src/ojo.rs)).

## Datos y entrenamiento

Todos los datos se generan en un simulador propio (Rust + MuJoCo), sin etiquetar a mano: un maestro de reglas anota la respuesta correcta.

- **1 034 996 decisiones** etiquetadas, de 10 500 ensayos.
- **29 664 intentos** de tomar y dejar: situación, corrección usada y resultado.
- **Fotos simuladas** de objetos variados, con su silueta.

La simulación incluye juego en los engranes, paquetes de WiFi perdidos o tarde, y ruido y retraso de la cámara.

## Cómo correrlo

Linux o macOS; en Windows, WSL. Hace falta [Rust](https://rustup.rs), un compilador de C y Python 3.10 o más nuevo.

```bash
git clone https://github.com/Jowl0/learning-robot-arm.git
cd learning-robot-arm

# MuJoCo 4.0.1 (Linux x86_64; para otros sistemas, ver sus descargas)
curl -LO https://github.com/google-deepmind/mujoco/releases/download/4.0.1/mujoco-4.0.1-linux-x86_64.tar.gz
tar xzf mujoco-4.0.1-linux-x86_64.tar.gz
export MUJOCO_DIR=$PWD/mujoco-4.0.1

# Compilar y comparar las redes contra el algoritmo (unos 6 minutos en un Ryzen 5 5600H)
(cd simulador && cargo build --release)
simulador/target/release/red compara ia/decision/red.bin
```

Las redes ya entrenadas vienen en el repositorio. Para volver a entrenarlas:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python ia/decision/entrena.py   # decide, toma y deja
python ia/vision/vision.py      # Ojo
```

## La plataforma

Diseño propio impreso en 3D: 5 servos, una ESP32 que los mueve por WiFi y un celular arriba como cámara.

| Carpeta | Qué hay |
|---|---|
| [`ia/`](ia) | Entrenamiento de las redes y visión (Python) |
| [`simulador/`](simulador) | Física, maestro, algoritmo, evolución e inferencia (Rust) |
| [`firmware_esp32/`](firmware_esp32) | Control de los servos (C++). Instrucciones en [`LEEME.md`](firmware_esp32/brazo/LEEME.md) |
| [`piezas_3d/`](piezas_3d) | Piezas del brazo y la arena (OpenSCAD) |
| [`presentacion/`](presentacion) | Presentación del proyecto (LaTeX) |

## En progreso (v2)

Los números de arriba son de la etiqueta [`v1`](https://github.com/Jowl0/learning-robot-arm/tree/v1). La simulación en vivo ya usa redes más nuevas.

- [ ] Armar la base nueva, ya impresa, y medir cuánto baja la holgura.
- [ ] Publicar las redes entrenadas con el efecto de los cables.
- [ ] Reentrenar `Ojo` con lo visto en video real y examinarla con una grabación nueva.
- [ ] Medir la tasa de éxito en el brazo real.
- [ ] Panel local para manejar el brazo real.

## Autoría

Desarrollo: Joel Reyes García. Proyecto final de Fundamentos de Inteligencia Artificial, ESFM (IPN), 2026, entregado en equipo con Rodrigo Sosa Mendoza.

Licencia [MIT](LICENSE).
