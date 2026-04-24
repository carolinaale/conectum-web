# Logo CONECTUM

## Concepto

El logo de **CONECTUM** es un **árbol de nodos interconectados sobre un eje vertical**, una geometría que evoca —sin literalidad— la idea del *árbol de la vida*: un sistema vivo donde cada nodo es una capacidad (dato, sistema, humano, IA) y cada trazo es una conexión que lo atraviesa.

Siete nodos. Tres niveles. Un eje central que todo lo une. La forma es estrictamente simétrica y geométrica, legible como red y como organismo — no como símbolo místico. El resultado es una marca que **se siente mayor que la suma de sus partes**: cada nodo es simple, pero juntos construyen algo arquitectónico.

## Significado

| Elemento | Significado |
|----------|-------------|
| **Nodo superior** | Visión, estrategia, entrada del sistema |
| **Nodos laterales superiores** | Capacidades gemelas (datos ↔ acciones) |
| **Nodo central (mayor)** | Núcleo de inteligencia: la plataforma Conectum |
| **Nodos laterales inferiores** | Ejecución distribuida |
| **Nodo inferior** | Resultado, materialización, output |
| **Eje central vertical** | Flujo ininterrumpido entre estrategia y ejecución |
| **Trazos diagonales** | Integraciones, automatizaciones, dependencias |
| **Gradiente indigo → cian → mint** | De lo estratégico (arriba) a lo vivo (abajo) |

## Isotipo (SVG)

```svg
<svg viewBox="0 0 120 140" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="conectumGrad" x1="50%" y1="0%" x2="50%" y2="100%">
      <stop offset="0%" stop-color="#5B7FFF"/>
      <stop offset="50%" stop-color="#00E5FF"/>
      <stop offset="100%" stop-color="#7BFFD4"/>
    </linearGradient>
    <filter id="glow" x="-50%" y="-50%" width="200%" height="200%">
      <feGaussianBlur stdDeviation="1.6" result="blur"/>
      <feMerge>
        <feMergeNode in="blur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
  </defs>

  <!-- Trazos de conexión -->
  <g stroke="url(#conectumGrad)" stroke-width="2" fill="none" stroke-linecap="round" opacity="0.9">
    <!-- nivel superior -->
    <line x1="60" y1="18" x2="34" y2="46"/>
    <line x1="60" y1="18" x2="86" y2="46"/>
    <line x1="34" y1="46" x2="60" y2="70"/>
    <line x1="86" y1="46" x2="60" y2="70"/>
    <!-- nivel inferior -->
    <line x1="60" y1="70" x2="34" y2="94"/>
    <line x1="60" y1="70" x2="86" y2="94"/>
    <line x1="34" y1="94" x2="60" y2="122"/>
    <line x1="86" y1="94" x2="60" y2="122"/>
    <!-- eje central -->
    <line x1="60" y1="18" x2="60" y2="70"/>
    <line x1="60" y1="70" x2="60" y2="122"/>
  </g>

  <!-- Nodos -->
  <g fill="url(#conectumGrad)" filter="url(#glow)">
    <circle cx="60" cy="18" r="5.5"/>
    <circle cx="34" cy="46" r="5"/>
    <circle cx="86" cy="46" r="5"/>
    <circle cx="60" cy="70" r="8.5"/>
    <circle cx="34" cy="94" r="5"/>
    <circle cx="86" cy="94" r="5"/>
    <circle cx="60" cy="122" r="5.5"/>
  </g>

  <!-- Núcleo interior del nodo central -->
  <circle cx="60" cy="70" r="3.5" fill="#05060F"/>
</svg>
```

## Wordmark

- **Tipografía:** Space Grotesk / 600 (semibold)
- **Escritura:** `CONECTUM` **siempre en mayúsculas**
- **Tracking:** +0.08em (aire entre letras, refuerza la lectura institucional)
- **Color:** blanco puro sobre fondo oscuro · `#05060F` sobre fondo claro

## Versiones

1. **Full color** — isotipo con gradiente + wordmark blanco (sobre fondo oscuro)
2. **Monocromo blanco** — isotipo y wordmark en blanco puro
3. **Monocromo negro** — isotipo y wordmark en `#05060F`
4. **Isotipo solo** — para favicon, avatar, stickers
5. **Horizontal** — isotipo a la izquierda, wordmark a la derecha
6. **Apilado** — isotipo arriba, wordmark abajo centrado

## Clear space

Mínimo: altura del nodo central (≈ el diámetro del círculo mayor) en los cuatro lados del logo.

## Tamaños mínimos

- Digital: 28 px de alto para isotipo, 120 px para horizontal con wordmark
- Impresión: 10 mm isotipo, 30 mm horizontal

## Qué NO hacer

- No distorsionar el isotipo (no estirar, no rotar el conjunto)
- No escribir el wordmark en minúsculas ni con capitalización mixta
- No cambiar la tipografía del wordmark
- No usar el gradiente sobre fondos de color saturado
- No agregar outline, sombra dura ni efectos 3D
- No separar los nodos del isotipo ni presentarlos aislados como si fueran el logo
- No reinterpretar la geometría agregando más nodos: la composición es exactamente siete
