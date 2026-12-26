# Organizador de Robots Caseros · ARA 4601

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4601/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4601/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Robots Caseros logo">

**Organizador de robots caseros con fichas, colecciones, registros y reparto de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Organizador de robots caseros con fichas, colecciones, registros y reparto de responsabilidades. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Todo en su caja: etiqueta cajas de piezas y cables una vez y la preparación deja de comerse la primera media hora de banco.
- Empieza con un robot que haga una cosa bien en el banco: batería de bajo voltaje, interruptor de apagado al alcance y ruedas fuera del suelo en la primera prueba.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, y la revisión de seguridad va antes que la prisa en el banco.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus proyectos o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:46010> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Elementos por organizar (montajes de robot)** = `16.0`
- **Ya organizados** = `4.0`
- **Organizados por semana** = `2.0`
- **Semanas disponibles** = `6.0`

Salidas:

- **Falta organizar**: `12.0`
- **Necesario por semana**: `2.0`
- **Proyección de organizados**: `16.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4601 demo
Home Robots Organizer
{"agent": "ara4601", "name": "Home Robots Organizer", "inputs": [16.0, 4.0, 2.0, 6.0], "result": [12.0, 2.0, 16.0, 25.0]}
$ ./bin/ara4601 calculate 16.0 4.0 2.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4601","port":46010}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos maker nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: electrónica solo de bajo voltaje (batería y USB), sin cuentas y sin rastreo. Nunca trabajes en la red eléctrica del hogar: eso es trabajo de un profesional habilitado, y volar drones sigue las reglas locales. Empieza con un robot que haga una cosa bien en el banco: batería de bajo voltaje, interruptor de apagado al alcance y ruedas fuera del suelo en la primera prueba.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (46xx · Robótica, Electrónica y Cultura Maker).
