# Tarot y Tablero Espiritual (Ouija)

Módulo para **Foundry VTT (V14)** que reúne dos herramientas interactivas pensadas para sesiones de misterio, terror e investigación: un **tablero Ouija** con deslizamiento sincronizado y sonido procedural de madera, y un **sistema de tiradas de Tarot** con múltiples disposiciones y gestión automática de mazo y descarte.

## Características

### Tablero Espiritual (Ouija)

- **Movimiento sincronizado para toda la mesa:** interpola posición (`x`, `y`) y rotación con curva `easeInOutCosine` enviando actualizaciones periódicas del documento del `Tile` (`STEP_MS = 35`), alineado con el sistema de coordenadas centrado de Foundry V14.
- **Control exclusivo para el Director de Juego:** diálogo `DialogV2` accesible solo para el GM (`game.user.isGM`) con accesos rápidos para **Sí / Yes**, **No**, **Adiós / Goodbye** y deletreo libre.
- **Deletreo con `Intro`:** al escribir una palabra o frase en el campo de texto y pulsar `Intro`, normaliza acentos, recorre cada letra y número del tablero, vuelve a la posición de reposo y publica el mensaje en el chat bajo el alias **Espíritu**.
- **Cierre de sesión espiritual:** la acción **Adiós / Goodbye** desplaza la tablilla a su casilla final, muestra el `Tile` de despedida y oculta las luces ambientales (`AmbientLight`) de la escena.
- **Audio de arrastre integrado:** sintetiza en memoria un archivo WAV (22050 Hz, 16 bits PCM) con resonancias de madera y fricción orgánica emitida a todos los jugadores mediante `foundry.audio.AudioHelper.play`, con opción de sustituirlo por un archivo `.ogg` o `.mp3` propio.

### Sistema de Tarot

- **Tiradas preconfiguradas** manteniendo la proporción de carta `246 × 397`:
  - **1 Carta** — Presagio (`246 × 397`)
  - **3 Cartas** — Triángulo: Pasado / Presente / Futuro (`246 × 397`)
  - **5 Cartas** — Cruz elemental (`189 × 306`)
  - **7 Cartas** — Arco de herradura (`175 × 282`)
  - **10 Cartas** — Cruz celta (`155 × 250`)
- **Recogida y barajado automático:** si ya hay cartas sobre la mesa, ejecutar el controlador reproduce el sonido de barajado, devuelve las cartas al mazo (`Tarot`), baraja y retira los `Tiles` de la escena.
- **Resolución inteligente del reverso:** prioriza el reverso configurado en la baraja (`back.img` / `img`), descartando iconos genéricos de Foundry y valores antiguos en cartas sueltas.
- **Interacción en mesa:** integración con **Monk's Active Tiles** para voltear cartas al hacer clic y soporte opcional de sombras mediante **Token Magic FX**.

## Instalación

1. Abre Foundry VTT y ve a **Add-on Modules** → **Install Module**.
2. Pega la siguiente URL en el campo **Manifest URL**:

```text
[https://github.com/pedrobaringo/tarot-and-spirit-board/releases/latest/download/module.json](https://github.com/pedrobaringo/tarot-and-spirit-board/releases/latest/download/module.json)
```

3. Pulsa **Install** y activa el módulo dentro de tu mundo en **Game Settings** → **Manage Modules**.

## Requisitos y módulos recomendados

- **Foundry VTT:** V14.
- **Monk's Active Tiles** *(recomendado)*: necesario para que los jugadores puedan hacer clic directamente sobre las cartas repartidas y disparar el macro de volteo.
- **Token Magic FX** *(opcional)*: añade automáticamente el filtro de sombra proyectada bajo cada carta repartida.

## Configuración rápida

### Tablero Ouija

Ajusta las constantes al inicio del macro según los IDs y dimensiones de tu escena:

- `PLANCHETTE_TILE_ID`: ID del `Tile` de la tablilla (calibrado por defecto para un recurso de `299 × 450` px con rotación inicial `345°` respecto a una referencia cuadrada de `450 × 450` px).
- `GOODBYE_TILE_ID`: ID del `Tile` que se revela al usar **Adiós / Goodbye**.
- `SPIRIT_ACTOR_ID`: ID opcional de un actor para mostrar su retrato en los mensajes de chat del espíritu (si no existe, publica igualmente con el alias `Espíritu`).
- `WOOD_SCRAPE_AUDIO_SRC` y `WOOD_SCRAPE_VOLUME`: ruta opcional a un audio propio y volumen del arrastre (por defecto `0.22`).
- `STEP_MS`: intervalo en milisegundos entre actualizaciones de movimiento (`35` por defecto; puede subirse a `65–75` en conexiones con mayor latencia).

### Tarot

- Crea una baraja llamada `Tarot` y una pila de descarte llamada `Descarte Tarot` en la pestaña **Cards** (o cambia `SRC_DECK_NAME` y `DST_CARD_PILE_NAME` en el macro).
- Configura la imagen de reverso deseada en la propia baraja `Tarot`.
- Asegúrate de tener creado el macro referenciado en `FLIP_MACRO_NAME` (`Flip Tarot Card`).
