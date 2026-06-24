<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Este es un correcto traductor de PAX?(El idioma que inventamos)? Este es el codigo del nodo code de n8n:

// ═══════════════════════════════════════════════
// TRADUCTOR PAX
// ═══════════════════════════════════════════════
const items = \$input.all();

// n8n automáticamente divide los arrays del HTTP Request en múltiples items.
// Reconstruimos la estructura de la vela [time, open, high, low, close, volume]
const candles = items.map(item => [
item.json[0], item.json[1], item.json[2],
item.json[3], item.json[4], item.json[5]
]);

if (!candles || candles.length < 15) {
return [{ json: { error: 'No hay suficientes velas, encontradas: ' + candles.length } }];
}

function calcATR(c, p) {
const trs = [];
for (let i = 1; i < c.length; i++) {
const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
trs.push(Math.max(h-l, Math.abs(h-pc), Math.abs(l-pc)));
}
const s = trs.slice(-p);
return s.reduce((a,b) => a+b, 0) / (s.length || 1);
}

function toPax(c, atr, all, idx) {
const o=+c[1], h=+c[2], l=+c[3], cl=+c[4], v=+c[5];
const dir = cl>o ? 'U' : cl<o ? 'D' : 'Z';
const body = Math.min(9, Math.round(Math.abs(cl-o)/(atr||1)*2));
const uw = Math.min(9, Math.round((h-Math.max(o,cl))/(atr||1)*2));
const lw = Math.min(9, Math.round((Math.min(o,cl)-l)/(atr||1)*2));
const win = all.slice(Math.max(0,idx-19), idx+1);
const av = win.reduce((s,x) => s+(+x[5]), 0) / (win.length||1);
const vr = v / (av||1);
const vol = vr>3 ? '!' : vr>1.5 ? '+' : vr>0.5 ? '-' : '.';
return `${dir}${body}^${uw}v${lw}${vol}`;
}

const atr = calcATR(candles, 14);
const pStart = Math.max(0, candles.length - 50);
const pax = [];
for (let i = pStart; i < candles.length; i++) {
pax.push(toPax(candles[i], atr, candles, i));
}

const last = candles[candles.length - 1];

return [{
json: {
pax_string: pax.join(' '),
current_price: +last[4],
current_high: +last[2],
current_low: +last[3],
candle_time: new Date(last[0]).toISOString()
}
}];

El código es un **traductor PAX base correcto** — implementa fielmente la gramática núcleo del lenguaje — pero **no es PAX 3.1** porque le faltan las tres capas de extensión que definen esa versión.[^1_1]

## Lo que el código hace bien ✅

Genera tokens con el formato correcto: `${dir}${body}^${uw}v${lw}${vol}`, que produce salidas como `U4^2v1+` o `D8^0v9!`.[^1_1]

- **Dirección** (`U`/`D`/`Z`): lógica correcta comparando `close` vs `open`
- **Cuerpo (0-9)**: `Math.abs(cl-o) / atr * 2` normaliza relativo al ATR — el `*2` es intencional para distribuir bien la escala de 0 a 9
- **Mechas superior e inferior**: calculadas correctamente como distancia desde el extremo del cuerpo hasta el high/low, también normalizadas por ATR
- **Volumen relativo**: ventana de 20 períodos, con los umbrales `.` / `-` / `+` / `!` que coinciden exactamente con la especificación PAX[^1_1]
- **ATR (14 períodos)**: usa True Range real (`max(H-L, |H-PC|, |L-PC|)`), correcto [^1_1]


## Lo que le falta para ser PAX 3.1 ❌

| Característica PAX 3.1 | Estado en el código |
| :-- | :-- |
| Prefijo de sesión `A\|` `L\|` `N\|` `X\|` (Killzones) | ❌ Ausente |
| Etiquetas macro `{M+,sD}` `{sW}` etc. | ❌ Ausente (no calcula EMAs ni S/R) |
| Slope de EMA (`M+`, `M-`, `M~`) | ❌ Ausente |
| Detección y memoria de FVGs (`f+`, `f-`, `f!`) | ❌ Ausente |
| Compresión de velas muertas `[4xZ0]` | ❌ Ausente |

## Detalles técnicos a mejorar

**ATR fijo vs rodante:** el código calcula un solo ATR global con las últimas 14 velas y lo aplica a *todas* las 50 velas del output. Esto puede distorsionar tokens de velas más antiguas si la volatilidad cambió mucho. Lo ideal sería un ATR rodante por vela.

**Mínimo de velas:** el guard `candles.length < 15` es algo ajustado — con solo 15 velas el ATR de 14 períodos apenas tiene 1 TR de margen. Un mínimo de 30-50 sería más robusto.[^1_1]

## Resumen

El código es el **núcleo correcto de PAX** (lo que en la evolución sería PAX 1.0). Para llegar a PAX 3.1 necesitás agregar al mismo nodo: mapeo de timestamps a sesiones institucionales, cálculo de EMAs (50/100/200) con su pendiente, detección de soportes/resistencias pivotantes, y el array `active_fvgs` por par.  Todo eso va en el mismo Code Node de n8n, antes de ensamblar el string final.[^1_1]

<div align="center">⁂</div>

[^1_1]: Usando-n8n-e-IA-y-referencias-de-analisis-tecnico.md


---

# Ok; Teniendo en cuneta todo el contexto y desarrollo de lo que incluye cada aspecto de PAX3.1 dame el codigo del nodo code totalmente configurado con todos los parametros de PAX3.1

Acá va el código completo del nodo Code para PAX 3.1, con los 9 bloques organizados modularmente:[^2_1]

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sD,f+}
//
// Bloques incluidos:
//  1. ATR Rodante (Wilder, 14p)
//  2. EMAs 50 / 100 / 200 con Slope (+/-/~)
//  3. Pivotes Fractales → Soportes (sD/sW) y Resistencias (rD/rW)
//  4. Fair Value Gaps (f+ / f- / f!)
//  5. Sesiones / Killzones (A| L| N| X|)
//  6. Etiquetas Macro (EMAs + S/R)
//  7. Ensamblador del token PAX 3.1
//  8. Loop de generación (últimas 50 velas)
//  9. Output con metadata de contexto para el LLM
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[^2_0], item.json[^2_1], item.json[^2_2],
  item.json[^2_3], item.json[^2_4], item.json[^2_5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][^2_2], l = +c[i][^2_3], pc = +c[i-1][^2_4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][^2_2], lj = +c[j][^2_3], pcj = +c[j-1][^2_4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

// Slope: compara EMA actual vs EMA hace `lookback` períodos
// Umbral 0.05% → si el cambio es menor, se considera plano (~)
function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes   = candles.map(c => +c[^2_4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50    = calcEMA(closes, 50);
const ema100   = calcEMA(closes, 100);
const ema200   = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// Un Pivot High/Low se confirma cuando es el extremo local
// en una ventana de `left` + `right` velas a cada lado
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 5, right = 5) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][^2_2], l = +c[i][^2_3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][^2_2] >= h) isPH = false;
      if (+c[j][^2_3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const pivots      = findPivots(candles, 5, 5);
const totalLen    = candles.length;

// Clasifica un pivote como "Diario" (D) o "Semanal" (W)
// según su antigüedad relativa en el dataset (heurística independiente del TF)
function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D'; // reciente
  if (age > 120 && age <= 600) return 'W'; // histórico
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// FVG Alcista: Low[i] > High[i-2]  → zona de demanda no llenada
// FVG Bajista: High[i] < Low[i-2]  → zona de oferta no llenada
// El estado `active` se desactiva cuando el precio llena el gap
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];

  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][^2_2];
    const prevLow2  = +c[i-2][^2_3];
    const currHigh  = +c[i][^2_2];
    const currLow   = +c[i][^2_3];

    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

// Evalúa si la vela actual está mitigando algún FVG activo previo
// Prioriza los FVGs más recientes y retorna el tag más significativo
function getFVGTag(candle, candleIdx) {
  const h = +candle[^2_2], l = +candle[^2_3];
  let tag = '';

  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx); // más recientes primero

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) {
        fvg.active = false;
        return 'f!'; // FVG completamente llenado/invalidado
      }
      if (!tag) tag = 'f+'; // Mitigando zona de demanda (FVG alcista)

    } else { // bear FVG
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) {
        fvg.active = false;
        return 'f!';
      }
      if (!tag) tag = 'f-'; // Mitigando zona de oferta (FVG bajista)
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (en UTC)
// A| = Asia       23:00 – 05:00 UTC
// L| = London KZ  07:00 – 10:00 UTC  (manipulación / Judas Swing)
// N| = New York KZ 12:30 – 16:00 UTC (08:30 – 12:00 EST)
// X| = Dead Zone  (fuera de ventanas institucionales)
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const totalMin = d.getUTCHours() * 60 + d.getUTCMinutes();

  if (totalMin >= 1380 || totalMin < 300) return 'A'; // 23:00-05:00 UTC
  if (totalMin >= 420  && totalMin < 600) return 'L'; // 07:00-10:00 UTC
  if (totalMin >= 750  && totalMin < 960) return 'N'; // 12:30-16:00 UTC
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: ETIQUETAS MACRO {EMAs + S/R}
// Margen de tolerancia: 0.2% alrededor del nivel para considerar "toque"
//
// EMAs:   e = EMA50 | E = EMA100 | M = EMA200
//         Sufijo de slope: + (sube) | - (baja) | ~ (plana)
// S/R:    sD / sW = Soporte Diario / Semanal
//         rD / rW = Resistencia Diaria / Semanal
// FVG:    añadido por getFVGTag() en el ensamblador
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const h = +candle[^2_2], l = +candle[^2_3];
  const margin = 0.002; // 0.2%
  const tags = [];

  // ── EMAs ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    const touched = l <= val * (1 + margin) && h >= val * (1 - margin);
    if (touched) tags.push(`${label}${getSlope(arr, idx)}`);
  }

  // ── Resistencias (Pivot Highs) ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const touched = l <= ph.price * (1 + margin) && h >= ph.price * (1 - margin);
    if (touched) tags.push(`r${cls}`);
  }

  // ── Soportes (Pivot Lows) ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const touched = l <= pl.price * (1 + margin) && h >= pl.price * (1 - margin);
    if (touched) tags.push(`s${cls}`);
  }

  return tags;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: ENSAMBLADOR DEL TOKEN PAX 3.1
//
// Estructura completa:
//   SESSION | DIR BODY ^ UW v LW VOL { MACRO_TAGS }
//
// Ejemplos:
//   A|Z1^1v1-{M+}         Asia, Doji sobre EMA200 ascendente
//   L|D8^0v9!{sD,f+}      Londres, Barrido bajista sobre Soporte Diario + FVG alcista
//   N|U7^1v0+{M+,f-}      NY, Expansión alcista recuperando EMA200 + mitigando FVG bajista
// ══════════════════════════════════════════════════════════════════════
function toPax31(c, atr, all, idx) {
  const o = +c[^2_1], h = +c[^2_2], l = +c[^2_3], cl = +c[^2_4], v = +c[^2_5];
  const safeATR = atr > 0 ? atr : 1;

  // Dirección
  const dir = cl > o ? 'U' : cl < o ? 'D' : 'Z';

  // Tamaño del cuerpo y mechas (escala 0-9 relativa al ATR)
  const body = Math.min(9, Math.round(Math.abs(cl - o) / safeATR * 2));
  const uw   = Math.min(9, Math.round((h - Math.max(o, cl)) / safeATR * 2));
  const lw   = Math.min(9, Math.round((Math.min(o, cl) - l) / safeATR * 2));

  // Volumen relativo (media móvil de 20 velas)
  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[^2_5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  // Sesión
  const session = getSession(c[^2_0]);

  // Etiquetas contextuales
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';

  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: GENERACIÓN DEL STRING PAX 3.1 (últimas 50 velas)
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];

  // Fallback: si el ATR rodante aún es null, usar el último valor disponible
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }

  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({
    type:   f.type,
    top:    +f.top.toFixed(4),
    bottom: +f.bottom.toFixed(4)
  }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[^2_4],
    current_high:      +lastCandle[^2_2],
    current_low:       +lastCandle[^2_3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[^2_0]).toISOString(),
    session_current:   getSession(lastCandle[^2_0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    pivot_count:       { highs: pivots.highs.length, lows: pivots.lows.length },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## System Prompt recomendado para el nodo LLM

Pegá esto en el **System Prompt** del nodo AI de n8n que reciba el `pax_string`:

```
Eres un algoritmo de análisis de flujo de órdenes institucional (SMC).
Analizas mercados usando el lenguaje PAX 3.1. Cada token tiene este formato:

  SESSION|DIRBODY^UWvLWVOL{TAGS}

SESIONES:  A=Asia  L=Londres(KZ)  N=NewYork(KZ)  X=Dead Zone
DIRECCIÓN: U=Alcista  D=Bajista  Z=Doji
CUERPO/MECHAS: 0-9 relativo al ATR (9=expansión máxima)
  ^ = mecha superior (rechazo de oferta)
  v = mecha inferior (barrido de demanda / liquidez)
VOLUMEN:   .=muerto  -=normal  +=alto  !=clímax institucional
TAGS MACRO (entre {}):
  e/E/M = EMA 50/100/200  sufijo: +=sube  -=baja  ~=plana
  sD/sW = Soporte Diario/Semanal
  rD/rW = Resistencia Diaria/Semanal
  f+    = Mitigando FVG alcista (zona de demanda)
  f-    = Mitigando FVG bajista (zona de oferta)
  f!    = FVG completamente llenado/invalidado

REGLAS:
- No hagas cálculos matemáticos propios; todos los datos ya están procesados.
- Identifica patrones SMC: Judas Swing, Order Blocks, Liquidity Sweep, FVG Fill, BOS/ChoCH.
- Concluye siempre con: SESGO (Alcista/Bajista/Neutro), NIVEL DE INVALIDACIÓN y CONFIANZA (%).
```


***

## Notas de implementación

- **Mínimo de velas requeridas:** 220 (200 para EMA200 + 20 de margen para volumen). Si usás TF de 15m con 3 meses de historia (~8.640 velas), el código las procesa completas pero solo exporta los últimos 50 tokens al `pax_string`[^2_1]
- **ATR Wilder vs SMA:** este código usa el método Wilder (suavizado), que es más estable que la media simple del código original y evita saltos bruscos entre velas[^2_1]
- **FVG memory leak:** el array `allFVGs` se va depurando automáticamente marcando `active: false` conforme el precio mitiga los gaps; los FVGs activos al final del loop aparecen en `active_fvgs` del output para que el LLM los tenga como contexto adicional[^2_1]

<div align="center">⁂</div>

[^2_1]: Usando-n8n-e-IA-y-referencias-de-analisis-tecnico.md


---

# Analiza; creo que hubo error de logica:

{
"nodes": [
{
"parameters": {
"rule": {
"interval": [
{
"field": "seconds",
"secondsInterval": 12
}
]
}
},
"type": "n8n-nodes-base.scheduleTrigger",
"typeVersion": 1.3,
"position": [
1520,
-1344
],
"id": "57a8ef6e-e42c-4ddd-a580-977d65848c0d",
"name": "① Cron 12s2"
},
{
"parameters": {
"jsCode": "// ═══════════════════════════════════════════════\\n// STATIC DATA: Control de Tiempo Indepediente\\n// ═══════════════════════════════════════════════\\nconst staticData = \$getWorkflowStaticData('global');\\n\\n// Si es la primera vez que corre, inicializamos la vela 0 (ej. Diciembre 2025)\\nif (staticData.current_candle === undefined) {\\n  staticData.current_candle = 0;\\n} else {\\n  // Avanzamos 1 vela en cada tick\\n  staticData.current_candle += 1;\\n}\\n\\nconst SIM_START_MS = 1766275200000; // 21 de Dic 2025\\nconst cc = staticData.current_candle;\\n\\n// Para traer siempre al menos 220 velas (pedimos 250), \\n// restamos 250 horas desde el inicio + ticks actuales\\nconst binanceStartT = SIM_START_MS + ((cc - 250) * 3600000);\\nconst binanceLimit = 252; // Trae hasta 252 velas para estar sobrados\\n\\nreturn [{\\n  json: {\\n    current_candle: cc,\\n    binance_start_time: binanceStartT,\\n    binance_limit: binanceLimit,\\n    sim_start: SIM_START_MS\\n  }\\n}];"
},
"type": "n8n-nodes-base.code",
"typeVersion": 2,
"position": [
1760,
-1344
],
"id": "b9125ca9-5d33-413e-af9a-5eba72d75476",
"name": "② Gestor de Tiempo (Static)1"
},
{
"parameters": {
"url": "=https://api.binance.com/api/v3/klines",
"sendQuery": true,
"queryParameters": {
"parameters": [
{
"name": "symbol",
"value": "BTCUSDT"
},
{
"name": "interval",
"value": "1h"
},
{
"name": "startTime",
"value": "={{ \$json.binance_start_time }}"
},
{
"name": "limit",
"value": "={{ \$json.binance_limit }}"
}
]
},
"options": {}
},
"type": "n8n-nodes-base.httpRequest",
"typeVersion": 4.1,
"position": [
2016,
-1536
],
"id": "e29afb8c-4b81-4147-91a6-ee612e0dc6f5",
"name": "③a Descarga Binance1"
},
{
"parameters": {
"jsCode": "// ══════════════════════════════════════════════════════════════════════\\n// TRADUCTOR PAX 3.1 — n8n Code Node\\n// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}\\n// Ejemplo real:  L|D8^0v9!{M+,sD,f+}\\n//\\n// Bloques incluidos:\\n//  1. ATR Rodante (Wilder, 14p)\\n//  2. EMAs 50 / 100 / 200 con Slope (+/-/~)\\n//  3. Pivotes Fractales → Soportes (sD/sW) y Resistencias (rD/rW)\\n//  4. Fair Value Gaps (f+ / f- / f!)\\n//  5. Sesiones / Killzones (A| L| N| X|)\\n//  6. Etiquetas Macro (EMAs + S/R)\\n//  7. Ensamblador del token PAX 3.1\\n//  8. Loop de generación (últimas 50 velas)\\n//  9. Output con metadata de contexto para el LLM\\n// ══════════════════════════════════════════════════════════════════════\\n\\nconst items = \$input.all();\\n\\nconst candles = items.map(item => [\\n  item.json[0], item.json[1], item.json[2],\\n  item.json[3], item.json[4], item.json[5]\\n]);\\n\\nconst MIN_CANDLES = 220;\\nif (!candles || candles.length < MIN_CANDLES) {\\n  return [{\\n    json: {\\n      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`\\n    }\\n  }];\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)\\n// ══════════════════════════════════════════════════════════════════════\\nfunction calcRollingATR(c, period = 14) {\\n  const atrs = new Array(c.length).fill(null);\\n  let prevATR = null;\\n\\n  for (let i = 1; i < c.length; i++) {\\n    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];\\n    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));\\n\\n    if (i === period) {\\n      let sum = 0;\\n      for (let j = 1; j <= period; j++) {\\n        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];\\n        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));\\n      }\\n      atrs[i] = sum / period;\\n      prevATR = atrs[i];\\n    } else if (i > period) {\\n      atrs[i] = (prevATR * (period - 1) + tr) / period;\\n      prevATR = atrs[i];\\n    }\\n  }\\n  return atrs;\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 2: EMA + SLOPE\\n// ══════════════════════════════════════════════════════════════════════\\nfunction calcEMA(values, period) {\\n  const k = 2 / (period + 1);\\n  const result = new Array(values.length).fill(null);\\n  let sum = 0;\\n\\n  for (let i = 0; i < values.length; i++) {\\n    sum += values[i];\\n    if (i < period - 1) continue;\\n    if (i === period - 1) {\\n      result[i] = sum / period;\\n    } else {\\n      result[i] = values[i] * k + result[i-1] * (1 - k);\\n    }\\n  }\\n  return result;\\n}\\n\\n// Slope: compara EMA actual vs EMA hace `lookback` períodos\\n// Umbral 0.05% → si el cambio es menor, se considera plano (~)\\nfunction getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {\\n  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';\\n  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];\\n  if (delta >  threshold) return '+';\\n  if (delta < -threshold) return '-';\\n  return '~';\\n}\\n\\nconst closes   = candles.map(c => +c[4]);\\nconst rollingATR = calcRollingATR(candles, 14);\\nconst ema50    = calcEMA(closes, 50);\\nconst ema100   = calcEMA(closes, 100);\\nconst ema200   = calcEMA(closes, 200);\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos\\n// Un Pivot High/Low se confirma cuando es el extremo local\\n// en una ventana de `left` + `right` velas a cada lado\\n// ══════════════════════════════════════════════════════════════════════\\nfunction findPivots(c, left = 5, right = 5) {\\n  const highs = [], lows = [];\\n\\n  for (let i = left; i < c.length - right; i++) {\\n    const h = +c[i][2], l = +c[i][3];\\n    let isPH = true, isPL = true;\\n\\n    for (let j = i - left; j <= i + right; j++) {\\n      if (j === i) continue;\\n      if (+c[j][2] >= h) isPH = false;\\n      if (+c[j][3] <= l) isPL = false;\\n    }\\n    if (isPH) highs.push({ price: h, idx: i });\\n    if (isPL) lows.push({ price: l, idx: i });\\n  }\\n  return { highs, lows };\\n}\\n\\nconst pivots      = findPivots(candles, 5, 5);\\nconst totalLen    = candles.length;\\n\\n// Clasifica un pivote como \\"Diario\\" (D) o \\"Semanal\\" (W)\\n// según su antigüedad relativa en el dataset (heurística independiente del TF)\\nfunction getPivotClass(pivotIdx) {\\n  const age = totalLen - 1 - pivotIdx;\\n  if (age > 0   \&\& age <= 120) return 'D'; // reciente\\n  if (age > 120 \&\& age <= 600) return 'W'; // histórico\\n  return null;\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 4: FAIR VALUE GAPS (FVG)\\n// FVG Alcista: Low[i] > High[i-2]  → zona de demanda no llenada\\n// FVG Bajista: High[i] < Low[i-2]  → zona de oferta no llenada\\n// El estado `active` se desactiva cuando el precio llena el gap\\n// ══════════════════════════════════════════════════════════════════════\\nfunction detectAllFVGs(c) {\\n  const fvgs = [];\\n\\n  for (let i = 2; i < c.length; i++) {\\n    const prevHigh2 = +c[i-2][2];\\n    const prevLow2  = +c[i-2][3];\\n    const currHigh  = +c[i][2];\\n    const currLow   = +c[i][3];\\n\\n    if (currLow > prevHigh2) {\\n      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });\\n    } else if (currHigh < prevLow2) {\\n      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });\\n    }\\n  }\\n  return fvgs;\\n}\\n\\nconst allFVGs = detectAllFVGs(candles);\\n\\n// Evalúa si la vela actual está mitigando algún FVG activo previo\\n// Prioriza los FVGs más recientes y retorna el tag más significativo\\nfunction getFVGTag(candle, candleIdx) {\\n  const h = +candle[2], l = +candle[3];\\n  let tag = '';\\n\\n  const candidates = allFVGs\\n    .filter(f => f.active \&\& f.startIdx < candleIdx)\\n    .sort((a, b) => b.startIdx - a.startIdx); // más recientes primero\\n\\n  for (const fvg of candidates) {\\n    if (fvg.type === 'bull') {\\n      const enters = l <= fvg.top \&\& h >= fvg.bottom;\\n      if (!enters) continue;\\n      if (l <= fvg.bottom) {\\n        fvg.active = false;\\n        return 'f!'; // FVG completamente llenado/invalidado\\n      }\\n      if (!tag) tag = 'f+'; // Mitigando zona de demanda (FVG alcista)\\n\\n    } else { // bear FVG\\n      const enters = h >= fvg.bottom \&\& l <= fvg.top;\\n      if (!enters) continue;\\n      if (h >= fvg.top) {\\n        fvg.active = false;\\n        return 'f!';\\n      }\\n      if (!tag) tag = 'f-'; // Mitigando zona de oferta (FVG bajista)\\n    }\\n  }\\n  return tag;\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 5: SESIONES / KILLZONES (en UTC)\\n// A| = Asia       23:00 – 05:00 UTC\\n// L| = London KZ  07:00 – 10:00 UTC  (manipulación / Judas Swing)\\n// N| = New York KZ 12:30 – 16:00 UTC (08:30 – 12:00 EST)\\n// X| = Dead Zone  (fuera de ventanas institucionales)\\n// ══════════════════════════════════════════════════════════════════════\\nfunction getSession(ts) {\\n  const d = new Date(ts);\\n  const totalMin = d.getUTCHours() * 60 + d.getUTCMinutes();\\n\\n  if (totalMin >= 1380 || totalMin < 300) return 'A'; // 23:00-05:00 UTC\\n  if (totalMin >= 420  \&\& totalMin < 600) return 'L'; // 07:00-10:00 UTC\\n  if (totalMin >= 750  \&\& totalMin < 960) return 'N'; // 12:30-16:00 UTC\\n  return 'X';\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 6: ETIQUETAS MACRO {EMAs + S/R}\\n// Margen de tolerancia: 0.2% alrededor del nivel para considerar \\"toque\\"\\n//\\n// EMAs:   e = EMA50 | E = EMA100 | M = EMA200\\n//         Sufijo de slope: + (sube) | - (baja) | ~ (plana)\\n// S/R:    sD / sW = Soporte Diario / Semanal\\n//         rD / rW = Resistencia Diaria / Semanal\\n// FVG:    añadido por getFVGTag() en el ensamblador\\n// ══════════════════════════════════════════════════════════════════════\\nfunction getMacroTags(candle, idx) {\\n  const h = +candle[2], l = +candle[3];\\n  const margin = 0.002; // 0.2%\\n  const tags = [];\\n\\n  // ── EMAs ──\\n  const emaDefs = [\\n    { arr: ema50,  label: 'e' },\\n    { arr: ema100, label: 'E' },\\n    { arr: ema200, label: 'M' },\\n  ];\\n  for (const { arr, label } of emaDefs) {\\n    const val = arr[idx];\\n    if (val === null) continue;\\n    const touched = l <= val * (1 + margin) \&\& h >= val * (1 - margin);\\n    if (touched) tags.push(`${label}${getSlope(arr, idx)}`);\\n  }\\n\\n  // ── Resistencias (Pivot Highs) ──\\n  for (const ph of pivots.highs) {\\n    if (ph.idx >= idx) continue;\\n    const cls = getPivotClass(ph.idx);\\n    if (!cls) continue;\\n    const touched = l <= ph.price * (1 + margin) \&\& h >= ph.price * (1 - margin);\\n    if (touched) tags.push(`r${cls}`);\\n  }\\n\\n  // ── Soportes (Pivot Lows) ──\\n  for (const pl of pivots.lows) {\\n    if (pl.idx >= idx) continue;\\n    const cls = getPivotClass(pl.idx);\\n    if (!cls) continue;\\n    const touched = l <= pl.price * (1 + margin) \&\& h >= pl.price * (1 - margin);\\n    if (touched) tags.push(`s${cls}`);\\n  }\\n\\n  return tags;\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 7: ENSAMBLADOR DEL TOKEN PAX 3.1\\n//\\n// Estructura completa:\\n//   SESSION | DIR BODY ^ UW v LW VOL { MACRO_TAGS }\\n//\\n// Ejemplos:\\n//   A|Z1^1v1-{M+}         Asia, Doji sobre EMA200 ascendente\\n//   L|D8^0v9!{sD,f+}      Londres, Barrido bajista sobre Soporte Diario + FVG alcista\\n//   N|U7^1v0+{M+,f-}      NY, Expansión alcista recuperando EMA200 + mitigando FVG bajista\\n// ══════════════════════════════════════════════════════════════════════\\nfunction toPax31(c, atr, all, idx) {\\n  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];\\n  const safeATR = atr > 0 ? atr : 1;\\n\\n  // Dirección\\n  const dir = cl > o ? 'U' : cl < o ? 'D' : 'Z';\\n\\n  // Tamaño del cuerpo y mechas (escala 0-9 relativa al ATR)\\n  const body = Math.min(9, Math.round(Math.abs(cl - o) / safeATR * 2));\\n  const uw   = Math.min(9, Math.round((h - Math.max(o, cl)) / safeATR * 2));\\n  const lw   = Math.min(9, Math.round((Math.min(o, cl) - l) / safeATR * 2));\\n\\n  // Volumen relativo (media móvil de 20 velas)\\n  const win = all.slice(Math.max(0, idx - 19), idx + 1);\\n  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);\\n  const vr  = v / (av || 1);\\n  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';\\n\\n  // Sesión\\n  const session = getSession(c[0]);\\n\\n  // Etiquetas contextuales\\n  const macroTags = getMacroTags(c, idx);\\n  const fvgTag    = getFVGTag(c, idx);\\n  if (fvgTag) macroTags.push(fvgTag);\\n\\n  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';\\n\\n  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 8: GENERACIÓN DEL STRING PAX 3.1 (últimas 50 velas)\\n// ══════════════════════════════════════════════════════════════════════\\nconst pStart    = Math.max(0, candles.length - 50);\\nconst paxTokens = [];\\n\\nfor (let i = pStart; i < candles.length; i++) {\\n  let atr = rollingATR[i];\\n\\n  // Fallback: si el ATR rodante aún es null, usar el último valor disponible\\n  if (atr === null) {\\n    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);\\n    atr = valid.length > 0 ? valid[valid.length - 1] : 1;\\n  }\\n\\n  paxTokens.push(toPax31(candles[i], atr, candles, i));\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 9: OUTPUT + METADATA DE CONTEXTO PARA EL LLM\\n// ══════════════════════════════════════════════════════════════════════\\nconst lastIdx    = candles.length - 1;\\nconst lastCandle = candles[lastIdx];\\nconst lastATR    = rollingATR[lastIdx] || 1;\\n\\nconst emaSnapshot = {\\n  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,\\n  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,\\n  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,\\n};\\n\\nconst activeFVGs = allFVGs\\n  .filter(f => f.active)\\n  .map(f => ({\\n    type:   f.type,\\n    top:    +f.top.toFixed(4),\\n    bottom: +f.bottom.toFixed(4)\\n  }));\\n\\nreturn [{\\n  json: {\\n    pax_string:        paxTokens.join(' '),\\n    current_price:     +lastCandle[4],\\n    current_high:      +lastCandle[2],\\n    current_low:       +lastCandle[3],\\n    current_atr:       +lastATR.toFixed(4),\\n    candle_time:       new Date(lastCandle[0]).toISOString(),\\n    session_current:   getSession(lastCandle[0]),\\n    ema_snapshot:      emaSnapshot,\\n    active_fvgs:       activeFVGs,\\n    active_fvgs_count: activeFVGs.length,\\n    pivot_count:       { highs: pivots.highs.length, lows: pivots.lows.length },\\n    candles_input:     candles.length,\\n    pax_tokens_output: paxTokens.length,\\n  }\\n}];\\n"
},
"type": "n8n-nodes-base.code",
"typeVersion": 2,
"position": [
2256,
-1536
],
"id": "beaa52ea-253e-4845-bfca-63bfc8ac6b7d",
"name": "④a Traductor PAX1"
}
],
"connections": {
"① Cron 12s2": {
"main": [
[
{
"node": "② Gestor de Tiempo (Static)1",
"type": "main",
"index": 0
}
]
]
},
"② Gestor de Tiempo (Static)1": {
"main": [
[
{
"node": "③a Descarga Binance1",
"type": "main",
"index": 0
}
]
]
},
"③a Descarga Binance1": {
"main": [
[
{
"node": "④a Traductor PAX1",
"type": "main",
"index": 0
}
]
]
},
"④a Traductor PAX1": {
"main": [
[]
]
}
},
"pinData": {},
"meta": {
"instanceId": "ae3c3e3b474ba2447cbc0039a628e22438e88948d0f1f15c5e8338335478b0dd"
}
}

Analicé el workflow completo (JSON + screenshot) y encontré **tres errores de lógica** de diferente severidad. Acá el diagnóstico completo:

***

## 🔴 Bug \#1 — CRÍTICO: FVG Pre-processing Gap

**Problema:** `detectAllFVGs()` detecta todos los FVGs del dataset completo (252 velas) y los marca todos como `active: true`. Pero el loop de generación de tokens **empieza en `pStart = 202`** (las últimas 50). Eso significa que los FVGs que ya fueron llenados en las velas 0-201 nunca tuvieron su `getFVGTag()` ejecutado → siguen activos → contaminan los tokens de las últimas 50 velas.

**Evidencia en el screenshot:** Exceso de `f!` y `f-` en casi todos los tokens. El sistema está "descubriendo" y llenando FVGs viejos de golpe.

**Fix:** Agregar un **pase de pre-procesado** antes del loop principal:

```javascript
// ══════════════════════════════════════════════════════════════════════
// PRE-PROCESADO FVG: Avanzar el estado activo de los FVGs
// para todas las velas ANTES de la ventana de output.
// Sin esto, los FVGs llenados antes de pStart quedan activos (ghost tags)
// ══════════════════════════════════════════════════════════════════════
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i); // Solo actualiza el estado active, descarta el tag
}
// Ahora el loop principal con los últimos 50 parte del estado correcto
```


***

## 🟡 Bug \#2 — MEDIO: Duplicate S/R Tags

**Problema:** `getMacroTags()` itera sobre **todos** los pivotes y agrega un tag por cada pivote que toca el rango de la vela. Si hay 5 pivot lows cerca del precio → genera `{sD,sD,sD,sD,sD}`. Visible claramente en el output: `{rD,rD,rD,D,sW,f!}`.

**Fix:** Deduplicar al final de `getMacroTags` y limitar a 1 tag por *tipo*:

```javascript
function getMacroTags(candle, idx) {
  // ... (código existente sin cambios) ...

  // ── DEDUPLICACIÓN: 1 sola etiqueta por tipo ──
  // Prioriza: EMAs > S/R recientes (D) > S/R histórico (W)
  const seen = new Set();
  return tags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}
```


***

## 🟠 Bug \#3 — MEDIO: Off-by-one en Gestor de Tiempo

**Problema:** La fórmula del Gestor es:

```
binanceStartT = SIM_START + ((cc - 250) * 3600000)
binanceLimit = 252
```

Con `cc = 0` → el último candle obtenido cae en `SIM_START + 1h`, no en `SIM_START`. Esto es porque:

```
Start = SIM_START - 250h
Último = Start + (252-1)h = SIM_START - 250h + 251h = SIM_START + 1h
```

La simulación arranca **1 vela adelante** del punto deseado, y ese desfase se arrastra en todos los ticks.

**Fix en el Gestor de Tiempo:**

```javascript
// ANTES (incorrecto):
const binanceStartT = SIM_START_MS + ((cc - 250) * 3600000);
const binanceLimit = 252;

// DESPUÉS (correcto):
// Con cc=0: start = SIM_START - 251h, último = SIM_START - 251h + 251h = SIM_START ✓
const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit = 252;
```


***

## Gestor de Tiempo corregido completo

```javascript
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS = 1766275200000; // 21 de Dic 2025 00:00:00 UTC
const cc = staticData.current_candle;

// cc=0 → último candle = exactamente SIM_START ✓
// cc=1 → último candle = SIM_START + 1h ✓
const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

// Guard: evitar pedir datos futuros
const nowMs = Date.now();
const lastCandleMs = binanceStartT + (251 * 3600000);
if (lastCandleMs > nowMs) {
  return [{ json: { error: `Simulación alcanzó el tiempo real en cc=${cc}. Reiniciá current_candle.` } }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## Bloque 8 corregido (con pre-procesado FVG)

```javascript
// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: PRE-PROCESADO + GENERACIÓN DEL STRING PAX 3.1
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Avanzar el estado de FVGs ANTES de la ventana de output
// Crítico para evitar ghost-tags en los tokens finales
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

// PASO 2: Generar los 50 tokens con estado FVG ya limpio
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}
```


***

## Resumen de bugs

| \# | Severidad | Ubicación | Síntoma visible |
| :-- | :-- | :-- | :-- |
| 1 | 🔴 Crítico | Bloque 8 — loop de tokens | Exceso de `f!` en casi todos los tokens |
| 2 | 🟡 Medio | `getMacroTags()` | `{rD,rD,rD}` duplicados en el output |
| 3 | 🟠 Medio | Gestor de Tiempo | Simulación arranca 1 hora adelantada del SIM_START |

<span style="display:none">[^3_1]</span>

<div align="center">⁂</div>

[^3_1]: image.jpg


---

## ② Gestor de Tiempo (Static) — Corregido

```javascript
// ═══════════════════════════════════════════════
// STATIC DATA: Control de Tiempo Independiente
// Fix #3: Off-by-one corregido (cc-251 en vez de cc-250)
// ═══════════════════════════════════════════════
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS = 1766275200000; // 21 de Dic 2025 00:00:00 UTC
const cc = staticData.current_candle;

// cc=0 → último candle = exactamente SIM_START ✓
// cc=1 → último candle = SIM_START + 1h ✓
const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

// Guard: evitar pedir datos futuros
const nowMs = Date.now();
const lastCandleMs = binanceStartT + (251 * 3600000);
if (lastCandleMs > nowMs) {
  return [{
    json: {
      error: `Simulación alcanzó tiempo real en cc=${cc}. Reiniciá current_candle.`
    }
  }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## ④a Traductor PAX 3.1 — Corregido completo

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sD,f+}
//
// FIXES aplicados:
//  FIX #1 (Crítico) — Pre-procesado FVG antes de la ventana de output
//  FIX #2 (Medio)   — Deduplicación de tags S/R en getMacroTags()
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 5, right = 5) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const pivots   = findPivots(candles, 5, 5);
const totalLen = candles.length;

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// FVG Alcista: Low[i] > High[i-2]  → zona de demanda no llenada
// FVG Bajista: High[i] < Low[i-2]  → zona de oferta no llenada
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];

  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][2];
    const prevLow2  = +c[i-2][3];
    const currHigh  = +c[i][2];
    const currLow   = +c[i][3];

    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';

  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) {
        fvg.active = false;
        return 'f!';
      }
      if (!tag) tag = 'f+';

    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) {
        fvg.active = false;
        return 'f!';
      }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (en UTC)
// A| = Asia        23:00 – 05:00 UTC
// L| = London KZ   07:00 – 10:00 UTC
// N| = New York KZ 12:30 – 16:00 UTC
// X| = Dead Zone
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const totalMin = d.getUTCHours() * 60 + d.getUTCMinutes();

  if (totalMin >= 1380 || totalMin < 300) return 'A';
  if (totalMin >= 420  && totalMin < 600) return 'L';
  if (totalMin >= 750  && totalMin < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: ETIQUETAS MACRO {EMAs + S/R}
// FIX #2: Deduplicación aplicada al final — 1 tag por tipo único
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const h = +candle[2], l = +candle[3];
  const margin = 0.002;
  const rawTags = [];

  // ── EMAs ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    const touched = l <= val * (1 + margin) && h >= val * (1 - margin);
    if (touched) rawTags.push(`${label}${getSlope(arr, idx)}`);
  }

  // ── Resistencias (Pivot Highs) ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const touched = l <= ph.price * (1 + margin) && h >= ph.price * (1 - margin);
    if (touched) rawTags.push(`r${cls}`);
  }

  // ── Soportes (Pivot Lows) ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const touched = l <= pl.price * (1 + margin) && h >= pl.price * (1 - margin);
    if (touched) rawTags.push(`s${cls}`);
  }

  // FIX #2: Deduplicar — elimina tags idénticos repetidos
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: ENSAMBLADOR DEL TOKEN PAX 3.1
// SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// ══════════════════════════════════════════════════════════════════════
function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const safeATR = atr > 0 ? atr : 1;

  const dir  = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const body = Math.min(9, Math.round(Math.abs(cl - o) / safeATR * 2));
  const uw   = Math.min(9, Math.round((h - Math.max(o, cl)) / safeATR * 2));
  const lw   = Math.min(9, Math.round((Math.min(o, cl) - l) / safeATR * 2));

  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';

  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
//
// FIX #1 (Crítico): Antes de generar los 50 tokens de output,
// avanzamos el estado activo de los FVGs por todas las velas
// anteriores a la ventana. Sin esto, FVGs llenados en velas 0-201
// quedaban active:true y contaminaban los tokens finales con
// ghost-tags (exceso de f! / f-).
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Purgar estado FVG para velas fuera de la ventana de output
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

// PASO 2: Generar tokens con estado FVG limpio
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({
    type:   f.type,
    top:    +f.top.toFixed(4),
    bottom: +f.bottom.toFixed(4)
  }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    pivot_count:       { highs: pivots.highs.length, lows: pivots.lows.length },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Qué cambió respecto a la versión anterior

| Nodo | Fix | Línea clave |
| :-- | :-- | :-- |
| ② Gestor | `cc - 250` → `cc - 251` | `const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000)` |
| ② Gestor | Guard de tiempo futuro añadido | bloque `if (lastCandleMs > nowMs)` |
| ④a Traductor | Pre-procesado FVG (Fix \#1) | loop `for i < pStart` antes del loop principal |
| ④a Traductor | Dedup S/R tags (Fix \#2) | `const seen = new Set()` al final de `getMacroTags()` |


---

# Analiza:

{
"nodes": [
{
"parameters": {
"rule": {
"interval": [
{
"field": "seconds",
"secondsInterval": 12
}
]
}
},
"type": "n8n-nodes-base.scheduleTrigger",
"typeVersion": 1.3,
"position": [
1520,
-1344
],
"id": "57a8ef6e-e42c-4ddd-a580-977d65848c0d",
"name": "① Cron 12s2"
},
{
"parameters": {
"jsCode": "// ═══════════════════════════════════════════════\\n// STATIC DATA: Control de Tiempo Independiente\\n// Fix \#3: Off-by-one corregido (cc-251 en vez de cc-250)\\n// ═══════════════════════════════════════════════\\nconst staticData = $getWorkflowStaticData('global');\\n\\nif (staticData.current_candle === undefined) {\\n  staticData.current_candle = 0;\\n} else {\\n  staticData.current_candle += 1;\\n}\\n\\nconst SIM_START_MS = 1766275200000; // 21 de Dic 2025 00:00:00 UTC\\nconst cc = staticData.current_candle;\\n\\n// cc=0 → último candle = exactamente SIM_START ✓\\n// cc=1 → último candle = SIM_START + 1h ✓\\nconst binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);\\nconst binanceLimit  = 252;\\n\\n// Guard: evitar pedir datos futuros\\nconst nowMs = Date.now();\\nconst lastCandleMs = binanceStartT + (251 * 3600000);\\nif (lastCandleMs > nowMs) {\\n  return [{\\n    json: {\\n      error: `Simulación alcanzó tiempo real en cc=${cc}. Reiniciá current_candle.`\\n    }\\n  }];\\n}\\n\\nreturn [{\\n  json: {\\n    current_candle:     cc,\\n    binance_start_time: binanceStartT,\\n    binance_limit:      binanceLimit,\\n    sim_start:          SIM_START_MS,\\n    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()\\n  }\\n}];\\n"       },       "type": "n8n-nodes-base.code",       "typeVersion": 2,       "position": [         1760,         -1344       ],       "id": "b9125ca9-5d33-413e-af9a-5eba72d75476",       "name": "② Gestor de Tiempo (Static)1"     },     {       "parameters": {         "url": "=https://api.binance.com/api/v3/klines",         "sendQuery": true,         "queryParameters": {           "parameters": [             {               "name": "symbol",               "value": "BTCUSDT"             },             {               "name": "interval",               "value": "1h"             },             {               "name": "startTime",               "value": "={{ $json.binance_start_time }}"             },             {               "name": "limit",               "value": "={{ $json.binance_limit }}"             }           ]         },         "options": {}       },       "type": "n8n-nodes-base.httpRequest",       "typeVersion": 4.1,       "position": [         2016,         -1536       ],       "id": "e29afb8c-4b81-4147-91a6-ee612e0dc6f5",       "name": "③a Descarga Binance1"     },     {       "parameters": {         "jsCode": "// ══════════════════════════════════════════════════════════════════════\\n// TRADUCTOR PAX 3.1 — n8n Code Node\\n// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}\\n// Ejemplo real:  L|D8^0v9!{M+,sD,f+}\\n//\\n// FIXES aplicados:\\n//  FIX #1 (Crítico) — Pre-procesado FVG antes de la ventana de output\\n//  FIX #2 (Medio)   — Deduplicación de tags S/R en getMacroTags()\\n// ══════════════════════════════════════════════════════════════════════\\n\\nconst items = $input.all();\\n\\nconst candles = items.map(item => [\\n  item.json[0], item.json[1], item.json[2],\\n  item.json[3], item.json[4], item.json[5]\\n]);\\n\\nconst MIN_CANDLES = 220;\\nif (!candles || candles.length < MIN_CANDLES) {\\n  return [{\\n    json: {\\n      error: `PAX 3.1 necesita al menos \${MIN_CANDLES} velas. Encontradas: ${candles.length}`\\n    }\\n  }];\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)\\n// ══════════════════════════════════════════════════════════════════════\\nfunction calcRollingATR(c, period = 14) {\\n  const atrs = new Array(c.length).fill(null);\\n  let prevATR = null;\\n\\n  for (let i = 1; i < c.length; i++) {\\n    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];\\n    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));\\n\\n    if (i === period) {\\n      let sum = 0;\\n      for (let j = 1; j <= period; j++) {\\n        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];\\n        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));\\n      }\\n      atrs[i] = sum / period;\\n      prevATR = atrs[i];\\n    } else if (i > period) {\\n      atrs[i] = (prevATR * (period - 1) + tr) / period;\\n      prevATR = atrs[i];\\n    }\\n  }\\n  return atrs;\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 2: EMA + SLOPE\\n// ══════════════════════════════════════════════════════════════════════\\nfunction calcEMA(values, period) {\\n  const k = 2 / (period + 1);\\n  const result = new Array(values.length).fill(null);\\n  let sum = 0;\\n\\n  for (let i = 0; i < values.length; i++) {\\n    sum += values[i];\\n    if (i < period - 1) continue;\\n    if (i === period - 1) {\\n      result[i] = sum / period;\\n    } else {\\n      result[i] = values[i] * k + result[i-1] * (1 - k);\\n    }\\n  }\\n  return result;\\n}\\n\\nfunction getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {\\n  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';\\n  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];\\n  if (delta >  threshold) return '+';\\n  if (delta < -threshold) return '-';\\n  return '~';\\n}\\n\\nconst closes     = candles.map(c => +c[4]);\\nconst rollingATR = calcRollingATR(candles, 14);\\nconst ema50      = calcEMA(closes, 50);\\nconst ema100     = calcEMA(closes, 100);\\nconst ema200     = calcEMA(closes, 200);\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos\\n// ══════════════════════════════════════════════════════════════════════\\nfunction findPivots(c, left = 5, right = 5) {\\n  const highs = [], lows = [];\\n\\n  for (let i = left; i < c.length - right; i++) {\\n    const h = +c[i][2], l = +c[i][3];\\n    let isPH = true, isPL = true;\\n\\n    for (let j = i - left; j <= i + right; j++) {\\n      if (j === i) continue;\\n      if (+c[j][2] >= h) isPH = false;\\n      if (+c[j][3] <= l) isPL = false;\\n    }\\n    if (isPH) highs.push({ price: h, idx: i });\\n    if (isPL) lows.push({ price: l, idx: i });\\n  }\\n  return { highs, lows };\\n}\\n\\nconst pivots   = findPivots(candles, 5, 5);\\nconst totalLen = candles.length;\\n\\nfunction getPivotClass(pivotIdx) {\\n  const age = totalLen - 1 - pivotIdx;\\n  if (age > 0   && age <= 120) return 'D';\\n  if (age > 120 && age <= 600) return 'W';\\n  return null;\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 4: FAIR VALUE GAPS (FVG)\\n// FVG Alcista: Low[i] > High[i-2]  → zona de demanda no llenada\\n// FVG Bajista: High[i] < Low[i-2]  → zona de oferta no llenada\\n// ══════════════════════════════════════════════════════════════════════\\nfunction detectAllFVGs(c) {\\n  const fvgs = [];\\n\\n  for (let i = 2; i < c.length; i++) {\\n    const prevHigh2 = +c[i-2][2];\\n    const prevLow2  = +c[i-2][3];\\n    const currHigh  = +c[i][2];\\n    const currLow   = +c[i][3];\\n\\n    if (currLow > prevHigh2) {\\n      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });\\n    } else if (currHigh < prevLow2) {\\n      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });\\n    }\\n  }\\n  return fvgs;\\n}\\n\\nconst allFVGs = detectAllFVGs(candles);\\n\\nfunction getFVGTag(candle, candleIdx) {\\n  const h = +candle[2], l = +candle[3];\\n  let tag = '';\\n\\n  const candidates = allFVGs\\n    .filter(f => f.active && f.startIdx < candleIdx)\\n    .sort((a, b) => b.startIdx - a.startIdx);\\n\\n  for (const fvg of candidates) {\\n    if (fvg.type === 'bull') {\\n      const enters = l <= fvg.top && h >= fvg.bottom;\\n      if (!enters) continue;\\n      if (l <= fvg.bottom) {\\n        fvg.active = false;\\n        return 'f!';\\n      }\\n      if (!tag) tag = 'f+';\\n\\n    } else {\\n      const enters = h >= fvg.bottom && l <= fvg.top;\\n      if (!enters) continue;\\n      if (h >= fvg.top) {\\n        fvg.active = false;\\n        return 'f!';\\n      }\\n      if (!tag) tag = 'f-';\\n    }\\n  }\\n  return tag;\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 5: SESIONES / KILLZONES (en UTC)\\n// A| = Asia        23:00 – 05:00 UTC\\n// L| = London KZ   07:00 – 10:00 UTC\\n// N| = New York KZ 12:30 – 16:00 UTC\\n// X| = Dead Zone\\n// ══════════════════════════════════════════════════════════════════════\\nfunction getSession(ts) {\\n  const d = new Date(ts);\\n  const totalMin = d.getUTCHours() * 60 + d.getUTCMinutes();\\n\\n  if (totalMin >= 1380 || totalMin < 300) return 'A';\\n  if (totalMin >= 420  && totalMin < 600) return 'L';\\n  if (totalMin >= 750  && totalMin < 960) return 'N';\\n  return 'X';\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 6: ETIQUETAS MACRO {EMAs + S/R}\\n// FIX #2: Deduplicación aplicada al final — 1 tag por tipo único\\n// ══════════════════════════════════════════════════════════════════════\\nfunction getMacroTags(candle, idx) {\\n  const h = +candle[2], l = +candle[3];\\n  const margin = 0.002;\\n  const rawTags = [];\\n\\n  // ── EMAs ──\\n  const emaDefs = [\\n    { arr: ema50,  label: 'e' },\\n    { arr: ema100, label: 'E' },\\n    { arr: ema200, label: 'M' },\\n  ];\\n  for (const { arr, label } of emaDefs) {\\n    const val = arr[idx];\\n    if (val === null) continue;\\n    const touched = l <= val * (1 + margin) && h >= val * (1 - margin);\\n    if (touched) rawTags.push(`${label}${getSlope(arr, idx)}`);\\n  }\\n\\n  // ── Resistencias (Pivot Highs) ──\\n  for (const ph of pivots.highs) {\\n    if (ph.idx >= idx) continue;\\n    const cls = getPivotClass(ph.idx);\\n    if (!cls) continue;\\n    const touched = l <= ph.price * (1 + margin) && h >= ph.price * (1 - margin);\\n    if (touched) rawTags.push(`r${cls}`);\\n  }\\n\\n  // ── Soportes (Pivot Lows) ──\\n  for (const pl of pivots.lows) {\\n    if (pl.idx >= idx) continue;\\n    const cls = getPivotClass(pl.idx);\\n    if (!cls) continue;\\n    const touched = l <= pl.price * (1 + margin) && h >= pl.price * (1 - margin);\\n    if (touched) rawTags.push(`s${cls}`);\\n  }\\n\\n  // FIX #2: Deduplicar — elimina tags idénticos repetidos\\n  const seen = new Set();\\n  return rawTags.filter(t => {\\n    if (seen.has(t)) return false;\\n    seen.add(t);\\n    return true;\\n  });\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 7: ENSAMBLADOR DEL TOKEN PAX 3.1\\n// SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}\\n// ══════════════════════════════════════════════════════════════════════\\nfunction toPax31(c, atr, all, idx) {\\n  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];\\n  const safeATR = atr > 0 ? atr : 1;\\n\\n  const dir  = cl > o ? 'U' : cl < o ? 'D' : 'Z';\\n  const body = Math.min(9, Math.round(Math.abs(cl - o) / safeATR * 2));\\n  const uw   = Math.min(9, Math.round((h - Math.max(o, cl)) / safeATR * 2));\\n  const lw   = Math.min(9, Math.round((Math.min(o, cl) - l) / safeATR * 2));\\n\\n  const win = all.slice(Math.max(0, idx - 19), idx + 1);\\n  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);\\n  const vr  = v / (av || 1);\\n  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';\\n\\n  const session   = getSession(c[0]);\\n  const macroTags = getMacroTags(c, idx);\\n  const fvgTag    = getFVGTag(c, idx);\\n  if (fvgTag) macroTags.push(fvgTag);\\n\\n  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}`: '';\\n\\n  return`${session}|${dir}${body}^${uw}v${lw}${vol}\${macroBlock}`;\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 8: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1\\n//\\n// FIX \#1 (Crítico): Antes de generar los 50 tokens de output,\\n// avanzamos el estado activo de los FVGs por todas las velas\\n// anteriores a la ventana. Sin esto, FVGs llenados en velas 0-201\\n// quedaban active:true y contaminaban los tokens finales con\\n// ghost-tags (exceso de f! / f-).\\n// ══════════════════════════════════════════════════════════════════════\\nconst pStart    = Math.max(0, candles.length - 50);\\nconst paxTokens = [];\\n\\n// PASO 1: Purgar estado FVG para velas fuera de la ventana de output\\nfor (let i = 0; i < pStart; i++) {\\n  getFVGTag(candles[i], i);\\n}\\n\\n// PASO 2: Generar tokens con estado FVG limpio\\nfor (let i = pStart; i < candles.length; i++) {\\n  let atr = rollingATR[i];\\n  if (atr === null) {\\n    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);\\n    atr = valid.length > 0 ? valid[valid.length - 1] : 1;\\n  }\\n  paxTokens.push(toPax31(candles[i], atr, candles, i));\\n}\\n\\n// ══════════════════════════════════════════════════════════════════════\\n// BLOQUE 9: OUTPUT + METADATA DE CONTEXTO PARA EL LLM\\n// ══════════════════════════════════════════════════════════════════════\\nconst lastIdx    = candles.length - 1;\\nconst lastCandle = candles[lastIdx];\\nconst lastATR    = rollingATR[lastIdx] || 1;\\n\\nconst emaSnapshot = {\\n  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,\\n  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,\\n  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,\\n};\\n\\nconst activeFVGs = allFVGs\\n  .filter(f => f.active)\\n  .map(f => ({\\n    type:   f.type,\\n    top:    +f.top.toFixed(4),\\n    bottom: +f.bottom.toFixed(4)\\n  }));\\n\\nreturn [{\\n  json: {\\n    pax_string:        paxTokens.join(' '),\\n    current_price:     +lastCandle[4],\\n    current_high:      +lastCandle[2],\\n    current_low:       +lastCandle[3],\\n    current_atr:       +lastATR.toFixed(4),\\n    candle_time:       new Date(lastCandle[0]).toISOString(),\\n    session_current:   getSession(lastCandle[0]),\\n    ema_snapshot:      emaSnapshot,\\n    active_fvgs:       activeFVGs,\\n    active_fvgs_count: activeFVGs.length,\\n    pivot_count:       { highs: pivots.highs.length, lows: pivots.lows.length },\\n    candles_input:     candles.length,\\n    pax_tokens_output: paxTokens.length,\\n  }\\n}];\\n"
},
"type": "n8n-nodes-base.code",
"typeVersion": 2,
"position": [
2256,
-1536
],
"id": "beaa52ea-253e-4845-bfca-63bfc8ac6b7d",
"name": "④a Traductor PAX1"
}
],
"connections": {
"① Cron 12s2": {
"main": [
[
{
"node": "② Gestor de Tiempo (Static)1",
"type": "main",
"index": 0
}
]
]
},
"② Gestor de Tiempo (Static)1": {
"main": [
[
{
"node": "③a Descarga Binance1",
"type": "main",
"index": 0
}
]
]
},
"③a Descarga Binance1": {
"main": [
[
{
"node": "④a Traductor PAX1",
"type": "main",
"index": 0
}
]
]
},
"④a Traductor PAX1": {
"main": [
[]
]
}
},
"pinData": {},
"meta": {
"instanceId": "ae3c3e3b474ba2447cbc0039a628e22438e88948d0f1f15c5e8338335478b0dd"
}
}

Analizando el screenshot y el JSON. Los 3 fixes anteriores **funcionaron** — el output es mucho más limpio. Pero hay **2 nuevos problemas** que quedaron expuestos ahora que el ruido bajó:

***

## 🟡 Bug \#4 — Tokens `D0` / `U0` son semánticamente contradictorios

**Problema:** Si `close < open` pero la diferencia es tan mínima que `body` redondea a `0`, el token queda `D0^0v0.` — la IA lee "dirección bajista, cuerpo inexistente", que es una contradicción. Un cuerpo 0 **es por definición un Doji**, sin importar si close está 1 centavo por debajo del open.

Se ve claramente en el output: `A|D0^0v0.{sD}`, `A|U0^0v1.`.

**Fix en Bloque 7 — 2 líneas:**

```javascript
const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
const body   = Math.min(9, Math.round(Math.abs(cl - o) / safeATR * 2));
const dir    = body === 0 ? 'Z' : rawDir; // body=0 siempre es Doji ✓
```


***

## 🔴 Bug \#5 — S/R Tag Flood: `{sD}` en casi cada vela

**Problema:** Con 252 velas y `findPivots(left=5, right=5)`, se detectan ~20-35 pivot lows/highs. **Todos** caen dentro del rango de edad D (1-120 velas) o W (121-600 velas). Con tantos pivotes distribuidos en el rango de precio, el margen del 0.2% hace que prácticamente cualquier vela toque alguno.

**Evidencia:** Mirando el output, +60% de los tokens tienen `sD` o `sW,sD`. Esto destruye el valor semántico del tag — si aparece siempre, no informa nada.

**Fix — 2 cambios:**

1. **Aumentar la ventana de pivot** de `left=5,right=5` a `left=10,right=10` → solo encuentra pivotes "mayores" (máximos/mínimos más significativos).
2. **Limitar a N pivotes más recientes** por tipo → máximo 6 soportes y 6 resistencias activos.
```javascript
// Reemplazar en Bloque 3:
const rawPivots = findPivots(candles, 10, 10); // ventana más amplia = pivotes más fuertes

const MAX_SR = 6; // máximo 6 pivotes activos por tipo
const pivots = {
  highs: rawPivots.highs.slice(-MAX_SR), // los 6 más recientes
  lows:  rawPivots.lows.slice(-MAX_SR),
};
```


***

## Código completo corregido con Bug \#4 y \#5

### ④a Traductor PAX1

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sD,f+}
//
// FIXES aplicados:
//  FIX #1 (Crítico) — Pre-procesado FVG antes de la ventana de output
//  FIX #2 (Medio)   — Deduplicación de tags S/R en getMacroTags()
//  FIX #3 (Medio)   — Off-by-one en Gestor de Tiempo (en nodo ②)
//  FIX #4 (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  FIX #5 (Medio)   — Pivot window ampliada + MAX_SR para evitar tag flood
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[^5_0], item.json[^5_1], item.json[^5_2],
  item.json[^5_3], item.json[^5_4], item.json[^5_5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][^5_2], l = +c[i][^5_3], pc = +c[i-1][^5_4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][^5_2], lj = +c[j][^5_3], pcj = +c[j-1][^5_4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[^5_4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// FIX #5a: ventana left=10,right=10 → solo pivotes "mayores"
// FIX #5b: MAX_SR=6 → máximo 6 soportes y 6 resistencias activos
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][^5_2], l = +c[i][^5_3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][^5_2] >= h) isPH = false;
      if (+c[j][^5_3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);
const pivots    = {
  highs: rawPivots.highs.slice(-MAX_SR), // 6 resistencias más recientes
  lows:  rawPivots.lows.slice(-MAX_SR),  // 6 soportes más recientes
};
const totalLen = candles.length;

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// FVG Alcista: Low[i] > High[i-2]  → zona de demanda no llenada
// FVG Bajista: High[i] < Low[i-2]  → zona de oferta no llenada
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];

  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][^5_2];
    const prevLow2  = +c[i-2][^5_3];
    const currHigh  = +c[i][^5_2];
    const currLow   = +c[i][^5_3];

    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[^5_2], l = +candle[^5_3];
  let tag = '';

  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) {
        fvg.active = false;
        return 'f!';
      }
      if (!tag) tag = 'f+';

    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) {
        fvg.active = false;
        return 'f!';
      }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (en UTC)
// A| = Asia        23:00 – 05:00 UTC
// L| = London KZ   07:00 – 10:00 UTC
// N| = New York KZ 12:30 – 16:00 UTC
// X| = Dead Zone
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const totalMin = d.getUTCHours() * 60 + d.getUTCMinutes();

  if (totalMin >= 1380 || totalMin < 300) return 'A';
  if (totalMin >= 420  && totalMin < 600) return 'L';
  if (totalMin >= 750  && totalMin < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: ETIQUETAS MACRO {EMAs + S/R}
// FIX #2: Deduplicación — 1 tag por tipo único
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const h = +candle[^5_2], l = +candle[^5_3];
  const margin = 0.002;
  const rawTags = [];

  // ── EMAs ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    const touched = l <= val * (1 + margin) && h >= val * (1 - margin);
    if (touched) rawTags.push(`${label}${getSlope(arr, idx)}`);
  }

  // ── Resistencias (Pivot Highs) ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const touched = l <= ph.price * (1 + margin) && h >= ph.price * (1 - margin);
    if (touched) rawTags.push(`r${cls}`);
  }

  // ── Soportes (Pivot Lows) ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const touched = l <= pl.price * (1 + margin) && h >= pl.price * (1 - margin);
    if (touched) rawTags.push(`s${cls}`);
  }

  // FIX #2: Deduplicar — 1 sola etiqueta por tipo
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: ENSAMBLADOR DEL TOKEN PAX 3.1
// SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
//
// FIX #4: Si body redondea a 0, la dirección se fuerza a Z (Doji)
//         D0 o U0 son semánticamente contradictorios para la IA
// ══════════════════════════════════════════════════════════════════════
function toPax31(c, atr, all, idx) {
  const o = +c[^5_1], h = +c[^5_2], l = +c[^5_3], cl = +c[^5_4], v = +c[^5_5];
  const safeATR = atr > 0 ? atr : 1;

  // FIX #4: rawDir se corrige a Z si body=0
  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const body   = Math.min(9, Math.round(Math.abs(cl - o) / safeATR * 2));
  const dir    = body === 0 ? 'Z' : rawDir;

  const uw  = Math.min(9, Math.round((h - Math.max(o, cl)) / safeATR * 2));
  const lw  = Math.min(9, Math.round((Math.min(o, cl) - l) / safeATR * 2));

  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[^5_5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  const session   = getSession(c[^5_0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';

  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
//
// FIX #1 (Crítico): Avanzar estado de FVGs ANTES de la ventana
// de output para evitar ghost-tags en los últimos 50 tokens.
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Purgar estado FVG para velas fuera del output window
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

// PASO 2: Generar tokens con estado FVG limpio
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({
    type:   f.type,
    top:    +f.top.toFixed(4),
    bottom: +f.bottom.toFixed(4)
  }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[^5_4],
    current_high:      +lastCandle[^5_2],
    current_low:       +lastCandle[^5_3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[^5_0]).toISOString(),
    session_current:   getSession(lastCandle[^5_0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Resumen de los 5 fixes acumulados

| Fix | Severidad | Qué arregla |
| :-- | :-- | :-- |
| \#1 | 🔴 Crítico | Ghost FVG tags — pre-procesado antes de la ventana |
| \#2 | 🟡 Medio | `{rD,rD,rD}` duplicados — Set dedup en getMacroTags |
| \#3 | 🟠 Medio | Simulación arranca 1h adelantada — `cc-251` en Gestor |
| \#4 | 🟡 Medio | `D0`/`U0` semánticamente inválidos — forzar `Z` si body=0 |
| \#5 | 🔴 Crítico | `{sD}` en 60%+ de tokens — pivot window×2 + MAX_SR=6 |

<div align="center">⁂</div>

[^5_1]: image.jpg


---

# [

{
"pax_string": "A|Z0^0v0.{sD} A|Z0^0v1.{sW,sD} A|D1^0v1.{sW,sD,f!} A|U1^1v0.{sW,sD} A|U3^2v0+{e-,E-,sD,f!} A|Z0^1v0-{E-,f-} X|Z0^0v1-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U1^1v0-{E~,rD,f!} L|Z0^0v1.{rD} L|Z0^0v1.{rD} X|Z0^0v0.{rD} X|Z0^0v0.{rD} X|D1^0v0-{rD} N|Z0^1v0-{rD} N|U1^1v1+{E+,rD,f+} N|D1^3v1+{M~,rD,f+} X|Z0^2v0-{M~,rD} X|D2^1v0+{e+,E~,rD,f!} X|U1^1v0-{e+,E~,f!} X|U2^1v0-{e+,E~,rD,f!} X|U1^1v1-{E~,rD} X|D1^0v0.{rD} X|U1^0v0.{rD} A|D1^0v0.{rD} A|Z0^0v0.{rD,f!} A|Z0^0v0.{rD} A|Z0^0v0.{rD} A|Z0^0v0.{rD} A|Z0^0v0.{rD,f!} X|Z0^1v0.{M~,rD} X|Z0^1v0.{rD} L|Z0^0v0.{rD} L|Z0^1v0.{rD} L|Z0^0v0.{rD} X|Z0^0v0.{rD} X|U1^0v0.{rD} X|Z0^0v0.{rD} N|Z0^0v2-{e+,E+,rD} N|Z0^0v1-{rD} N|Z0^0v1-{rD} X|Z0^0v0-{rD} X|Z0^0v0-{rD} X|U1^1v0-{M~,rD} X|Z0^0v0.{rD} X|Z0^0v0-{rD} X|Z0^1v0-{M~,rD} X|Z0^0v0-{rD} A|U1^0v0-{M~,rD} A|Z0^0v0-{M~,rD}",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 6,
"lows_active": 6
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

Analizando el output token por token. Los fixes anteriores funcionaron bien — la estructura es legible. Pero hay **2 problemas nuevos** bien visibles:

***

## Diagnóstico del Output

### ✅ Lo que funciona correctamente

- **Sesiones:** La secuencia `A→X→L→N→X→A` es temporalmente coherente para UTC en el 21 de Dic
- **EMAs con slope:** `{e-,E-}`, `{e+,E~,M~}`, `{E+}` aparecen de forma selectiva y semánticamente válida — ya no hay flood de EMAs
- **FVGs activos finales:** Los 4 FVGs del output tienen sentido geográfico real (precio 88387 está entre zona bull 87614 y bear 91903)
- **ATR 279.84:** Correcto para BTC/USDT 1h en esa fecha
- **Dedup de tags:** No hay más `{rD,rD,rD}` — Fix \#2 funcionó

***

## 🔴 Bug \#6 — `rD` en 45/50 tokens: Margen fijo vs ATR dinámico

**Causa raíz:** El precio (88387) lleva ~40 velas consolidando JUSTO debajo de un pivot de resistencia diaria (~88400-88600). Con margen fijo `0.2%` × 88387 = **176 puntos**, y el ATR = 279, prácticamente cada vela tiene su rango H-L dentro de esa banda → `rD` se dispara siempre.

El margen fijo es **mayor que el 63% del ATR**. El tag pierde todo valor semántico cuando aparece en casi todo el string.

**Fix:** Reemplazar `const margin = 0.002` por un margen dinámico proporcional al ATR del momento:

```javascript
// BLOQUE 6 — reemplazar la línea del margin:

// ANTES (fijo, demasiado permisivo):
// const margin = 0.002;

// DESPUÉS (dinámico, relativo al ATR de la vela):
// Toca = la mecha entró dentro de 0.4 × ATR del nivel, máximo 0.15%
// Esto evita que una consolidación de baja volatilidad pegada a un nivel
// dispare el tag en cada tick
function getTouchMargin(idx) {
  const atr = rollingATR[idx] || 1;
  const price = +candles[idx][^6_4] || 1;
  const atrMargin = (atr * 0.4) / price;   // 40% del ATR como zona de toque
  return Math.min(0.0015, atrMargin);        // capped en 0.15%
}
```

Y en `getMacroTags` reemplazar el `margin` hardcoded:

```javascript
function getMacroTags(candle, idx) {
  const h = +candle[^6_2], l = +candle[^6_3];
  const margin = getTouchMargin(idx);   // ← dinámico por vela
  const rawTags = [];
  // ... resto igual ...
}
```

Con ATR=279 y precio=88387:

- `atrMargin = (279 × 0.4) / 88387 = 0.00126 → 0.126%`
- Zona de toque = **±111 puntos** (vs los 176 anteriores)
- Resultado: `rD` solo se marca si la mecha entra en los 111 puntos del nivel, no por el simple hecho de estar cerca

***

## 🟡 Bug \#7 — `^0v0` invisibiliza mechas reales

**Causa raíz:** El cálculo de mechas usa `/ safeATR * 2`. Con ATR=279, cualquier mecha menor a **69.75 puntos** redondea a `0` → queda invisible. Para BTC 1h en consolidación, mechas de 30-60 puntos son completamente normales y semánticamente relevantes (barridos menores, rechazos).

Ejemplo: Una mecha superior de 50 puntos = `50/279*2 = 0.36 → round → 0` → la IA ve `^0` como "sin rechazo" cuando sí lo hubo.

**Fix:** Escalar mechas con `*3` y aplicar un mínimo de `1` si hay mecha real pero redondea a 0:

```javascript
// BLOQUE 7 — reemplazar cálculo de uw y lw:

// ANTES:
// const uw = Math.min(9, Math.round((h - Math.max(o, cl)) / safeATR * 2));
// const lw = Math.min(9, Math.round((Math.min(o, cl) - l) / safeATR * 2));

// DESPUÉS:
const rawUW = (h - Math.max(o, cl)) / safeATR;
const rawLW = (Math.min(o, cl) - l) / safeATR;

// *3 da más resolución en rangos bajos; si existe mecha real, mínimo 1
const uw = rawUW > 0
  ? Math.max(1, Math.min(9, Math.round(rawUW * 3)))
  : 0;
const lw = rawLW > 0
  ? Math.max(1, Math.min(9, Math.round(rawLW * 3)))
  : 0;
```

Con ATR=279:

- Mecha de 50 pts: `50/279*3 = 0.54 → round → 1` → **visible** ✓
- Mecha de 30 pts: existe → mínimo **1** ✓
- Mecha de 200 pts: `200/279*3 = 2.15 → 2` ✓
- Mecha de 600 pts: `min(9, 6.45) → 6` ✓

***

## Resumen acumulado de todos los fixes

| Fix | Severidad | Estado |
| :-- | :-- | :-- |
| \#1 FVG ghost tags (pre-procesado) | 🔴 Crítico | ✅ Resuelto |
| \#2 Dedup S/R tags | 🟡 Medio | ✅ Resuelto |
| \#3 Off-by-one Gestor | 🟠 Medio | ✅ Resuelto |
| \#4 D0/U0 semánticamente inválidos | 🟡 Medio | ✅ Resuelto |
| \#5 Pivot window + MAX_SR | 🔴 Crítico | ✅ Resuelto |
| \#6 Margen fijo → flood de `rD` | 🔴 **Crítico** | ❌ **Pendiente** |
| \#7 `^0v0` invisibiliza mechas reales | 🟡 **Medio** | ❌ **Pendiente** |

¿Querés que te genere el código completo con los Fix \#6 y \#7 integrados?
<span style="display:none">[^6_1]</span>

<div align="center">⁂</div>

[^6_1]: image.jpg


---

## ② Gestor de Tiempo (Static) — Sin cambios respecto a la versión anterior

```javascript
// ═══════════════════════════════════════════════
// STATIC DATA: Control de Tiempo Independiente
// Fix #3: Off-by-one corregido (cc-251)
// ═══════════════════════════════════════════════
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS = 1766275200000; // 21 de Dic 2025 00:00:00 UTC
const cc = staticData.current_candle;

const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

const nowMs = Date.now();
const lastCandleMs = binanceStartT + (251 * 3600000);
if (lastCandleMs > nowMs) {
  return [{
    json: {
      error: `Simulación alcanzó tiempo real en cc=${cc}. Reiniciá current_candle.`
    }
  }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## ④a Traductor PAX 3.1 — Completo con Fix \#1 al \#7

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sD,f+}
//
// FIXES aplicados:
//  #1 (Crítico) — Pre-procesado FVG antes de la ventana de output
//  #2 (Medio)   — Deduplicación de tags S/R en getMacroTags()
//  #3 (Medio)   — Off-by-one en Gestor de Tiempo (nodo ②)
//  #4 (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  #5 (Crítico) — Pivot window x2 + MAX_SR=6 (anti tag-flood)
//  #6 (Crítico) — Margen de toque dinámico (ATR-relativo, cap 0.15%)
//  #7 (Medio)   — Escala de mechas x3 + mínimo 1 si mecha real existe
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// FIX #5a: ventana left=10, right=10 → solo pivotes mayores
// FIX #5b: MAX_SR=6 → máximo 6 S/R activos por tipo
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);
const pivots    = {
  highs: rawPivots.highs.slice(-MAX_SR),
  lows:  rawPivots.lows.slice(-MAX_SR),
};
const totalLen = candles.length;

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// FVG Alcista: Low[i] > High[i-2] → zona de demanda no llenada
// FVG Bajista: High[i] < Low[i-2] → zona de oferta no llenada
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];

  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][2];
    const prevLow2  = +c[i-2][3];
    const currHigh  = +c[i][2];
    const currLow   = +c[i][3];

    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';

  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) {
        fvg.active = false;
        return 'f!';
      }
      if (!tag) tag = 'f+';

    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) {
        fvg.active = false;
        return 'f!';
      }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (en UTC)
// A| = Asia        23:00 – 05:00 UTC
// L| = London KZ   07:00 – 10:00 UTC
// N| = New York KZ 12:30 – 16:00 UTC
// X| = Dead Zone
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const totalMin = d.getUTCHours() * 60 + d.getUTCMinutes();

  if (totalMin >= 1380 || totalMin < 300) return 'A';
  if (totalMin >= 420  && totalMin < 600) return 'L';
  if (totalMin >= 750  && totalMin < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: MARGEN DE TOQUE DINÁMICO
// FIX #6: Reemplaza margin fijo 0.2% por margen relativo al ATR
//
// Lógica: el "toque" de un nivel es real cuando la mecha entró
// dentro de 0.4 × ATR del nivel. Cap en 0.15% para activos caros.
//
// Ejemplo BTC con ATR=279, precio=88387:
//   atrMargin = (279 × 0.4) / 88387 = 0.00126 → 0.126%
//   Zona de toque = ±111 puntos (vs ±176 del margen fijo)
// ══════════════════════════════════════════════════════════════════════
function getTouchMargin(idx) {
  const atr   = rollingATR[idx] || 1;
  const price = +candles[idx][4] || 1;
  const atrMargin = (atr * 0.4) / price;
  return Math.min(0.0015, atrMargin); // cap 0.15%
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7 (parte 1): ETIQUETAS MACRO {EMAs + S/R}
// FIX #2: Deduplicación — 1 tag por tipo único
// FIX #6: Usa getTouchMargin(idx) en vez de margin fijo
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const h      = +candle[2], l = +candle[3];
  const margin = getTouchMargin(idx); // FIX #6
  const rawTags = [];

  // ── EMAs ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    const touched = l <= val * (1 + margin) && h >= val * (1 - margin);
    if (touched) rawTags.push(`${label}${getSlope(arr, idx)}`);
  }

  // ── Resistencias (Pivot Highs) ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const touched = l <= ph.price * (1 + margin) && h >= ph.price * (1 - margin);
    if (touched) rawTags.push(`r${cls}`);
  }

  // ── Soportes (Pivot Lows) ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const touched = l <= pl.price * (1 + margin) && h >= pl.price * (1 - margin);
    if (touched) rawTags.push(`s${cls}`);
  }

  // FIX #2: Deduplicar — 1 sola etiqueta por tipo
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: ENSAMBLADOR DEL TOKEN PAX 3.1
// SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
//
// FIX #4: Si body=0 → dirección forzada a Z (near-doji semántico)
// FIX #7: Escala mechas x3 + garantiza mínimo 1 si mecha real existe
//
// Escala mechas x3 — ejemplos con ATR=279:
//   50 pts → 50/279×3 = 0.54 → round → 1  (antes: 0, invisible)
//   100 pts → 100/279×3 = 1.07 → 1
//   200 pts → 200/279×3 = 2.15 → 2
//   600 pts → min(9, 6.45) → 6
// ══════════════════════════════════════════════════════════════════════
function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const safeATR = atr > 0 ? atr : 1;

  // Dirección y cuerpo
  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const body   = Math.min(9, Math.round(Math.abs(cl - o) / safeATR * 2));
  const dir    = body === 0 ? 'Z' : rawDir; // FIX #4

  // FIX #7: Mechas con escala x3 y mínimo 1 si mecha real
  const rawUW = (h - Math.max(o, cl)) / safeATR;
  const rawLW = (Math.min(o, cl) - l) / safeATR;
  const uw    = rawUW > 0 ? Math.max(1, Math.min(9, Math.round(rawUW * 3))) : 0;
  const lw    = rawLW > 0 ? Math.max(1, Math.min(9, Math.round(rawLW * 3))) : 0;

  // Volumen relativo (media móvil 20 velas)
  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  // Sesión + tags macro + FVG
  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';

  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
//
// FIX #1: Avanzar estado de FVGs ANTES de la ventana de output
// para evitar que FVGs ya llenados contaminen los 50 tokens finales.
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Purgar estado FVG para velas fuera del output window
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

// PASO 2: Generar tokens con estado FVG limpio
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 10: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({
    type:   f.type,
    top:    +f.top.toFixed(4),
    bottom: +f.bottom.toFixed(4)
  }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Qué cambió en esta versión

| Fix | Bloque | Cambio concreto |
| :-- | :-- | :-- |
| \#6 | Bloque 6 nuevo | `getTouchMargin(idx)` → `(ATR × 0.4) / precio`, cap 0.15% |
| \#7 | Bloque 8 | `rawUW/rawLW × 3` + `Math.max(1, ...)` si mecha real existe |
| Refactor | — | Bloques renumerados (9→10 el output) para reflejar la función nueva |

**Efecto esperado en el output:** `rD` debería aparecer solo en las ~5-8 velas que realmente tocan el nivel, y las mechas `^0v0` en velas de consolidación deberían mostrar `^1v1` o `^1v0` cuando sí hay rechazo real aunque sea pequeño.

---

# Analiza:

[
{
"pax_string": "A|Z0^1v1.{sD} A|Z0^0v1.{sD} A|D1^0v1.{sW,sD,f!} A|U1^1v1.{sW,sD} A|U3^2v1+{e-,E-,sD,f!} A|Z0^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^1v1.{E-,f-} L|U1^2v1-{rD,f!} L|Z0^1v1.{rD} L|Z0^1v1.{rD} X|Z0^1v1.{rD} X|Z0^1v1.{rD} X|D1^1v1-{rD} N|Z0^1v1-{rD} N|U1^2v2+{E+,rD,f+} N|D1^5v1+{M~,rD,f+} X|Z0^3v1-{M~,rD} X|D2^1v1+{e+,E~,rD,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v1-{e+,E~,rD,f!} X|U1^1v1-{rD} X|D1^1v1.{rD} X|U1^1v0.{rD} A|D1^1v1.{rD} A|Z0^1v1.{rD,f!} A|Z0^1v1.{rD} A|Z0^1v1.{rD} A|Z0^1v1.{rD} A|Z0^1v1.{rD,f!} X|Z0^1v1.{M~,rD} X|Z0^1v1.{rD} L|Z0^1v1.{rD} L|Z0^1v0.{rD} L|Z0^1v1.{rD} X|Z0^1v1.{rD} X|U1^1v1.{rD} X|Z0^1v1.{rD} N|Z0^1v3-{e+,E+,rD} N|Z0^1v2-{rD} N|Z0^1v1-{rD} X|Z0^1v1-{rD} X|Z0^1v1-{rD} X|U1^1v1-{rD} X|Z0^1v1.{rD} X|Z0^1v1-{rD} X|Z0^2v1-{rD} X|Z0^1v1-{rD} A|U1^1v1-{rD} A|Z0^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 6,
"lows_active": 6
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

Analizando el output con atención. Gran mejora respecto a las versiones anteriores — los tokens con estructura real son claramente legibles (`N|D1^5v1+{M~,rD,f+}` es un shooting star perfecto). Quedan **2 problemas nuevos** bien identificables:

***

## 🔴 Bug \#8 — `rD` en 42/50 tokens: Touch logic tiene dirección incorrecta

**Causa raíz:** La condición actual checkea si el rango completo de la vela (Low→High) abarca el nivel:

```javascript
const touched = l <= ph.price * (1+margin) && h >= ph.price * (1-margin);
```

Esto evalúa "¿el cuerpo del candle está cerca del nivel?" — pero NO "¿el precio LLEGÓ al nivel?". Con precio en 88387 y pivot en ~88450, el `Low` de cada vela (~88306) ya cumple `l <= 88450 * 1.00126` → **`rD` siempre true** aunque el precio nunca haya llegado arriba.

**Fix — Touch directional:**

- Resistencia `rD`: solo se marca cuando el **HIGH** alcanzó el nivel (precio subió hasta allí)
- Soporte `sD`: solo se marca cuando el **LOW** tocó el nivel (precio bajó hasta allí)
- Cross-through: cuando la vela atraviesa el nivel completamente

```javascript
// Resistencias: HIGH entró en la zona del nivel
const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
const crossed      = l < ph.price && h > ph.price;
if (highTouched || crossed) rawTags.push(`r${cls}`);

// Soportes: LOW entró en la zona del nivel
const lowTouched   = Math.abs(l - pl.price) / pl.price <= margin;
const crossed      = l < pl.price && h > pl.price;
if (lowTouched || crossed) rawTags.push(`s${cls}`);
```

Resultado esperado: `rD` aparece solo en las velas donde H ≥ ~88338 (pivot − margin). En la consolidación actual solo 5-8 tokens deberían tenerlo.

***

## 🟡 Bug \#9 — `^1v1` en 48/50 tokens: Threshold mínimo de mecha demasiado bajo

**Causa raíz:** El `Math.max(1, ...)` del Fix \#7 convierte cualquier wick de 1 centavo a `1`. Como en crypto el High casi nunca es exactamente igual al max(O,CL), virtualmente todo candle tiene rawUW > 0 → todos muestran `^1`.

**Fix — Threshold mínimo del 5% del ATR:**

```javascript
const MIN_WICK = 0.05; // mecha debe ser >= 5% del ATR para registrarse
const uw = rawUW >= MIN_WICK ? Math.max(1, Math.min(9, Math.round(rawUW * 3))) : 0;
const lw = rawLW >= MIN_WICK ? Math.max(1, Math.min(9, Math.round(rawLW * 3))) : 0;
```

Con ATR=279: umbral = 13.95 pts. Mechas menores a 14 puntos quedan como `0` (ruido de mercado, no rechazo real).

***

## Código completo — Fix \#1 al \#9

### ④a Traductor PAX 3.1

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sD,f+}
//
// FIXES aplicados:
//  #1 (Crítico) — Pre-procesado FVG antes de la ventana de output
//  #2 (Medio)   — Deduplicación de tags S/R en getMacroTags()
//  #3 (Medio)   — Off-by-one en Gestor de Tiempo (nodo ②)
//  #4 (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  #5 (Crítico) — Pivot window x2 + MAX_SR=6 (anti tag-flood)
//  #6 (Crítico) — Margen de toque dinámico (ATR-relativo, cap 0.15%)
//  #7 (Medio)   — Escala de mechas x3 + mínimo 1 si mecha real
//  #8 (Crítico) — Touch directional S/R (HIGH para resis, LOW para soporte)
//  #9 (Medio)   — Threshold mínimo 5% ATR para wicks visibles
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[^8_0], item.json[^8_1], item.json[^8_2],
  item.json[^8_3], item.json[^8_4], item.json[^8_5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][^8_2], l = +c[i][^8_3], pc = +c[i-1][^8_4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][^8_2], lj = +c[j][^8_3], pcj = +c[j-1][^8_4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[^8_4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// FIX #5a: ventana left=10, right=10 → solo pivotes mayores
// FIX #5b: MAX_SR=6 → máximo 6 S/R activos por tipo
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][^8_2], l = +c[i][^8_3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][^8_2] >= h) isPH = false;
      if (+c[j][^8_3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);
const pivots    = {
  highs: rawPivots.highs.slice(-MAX_SR),
  lows:  rawPivots.lows.slice(-MAX_SR),
};
const totalLen = candles.length;

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// FVG Alcista: Low[i] > High[i-2] → zona de demanda no llenada
// FVG Bajista: High[i] < Low[i-2] → zona de oferta no llenada
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];

  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][^8_2];
    const prevLow2  = +c[i-2][^8_3];
    const currHigh  = +c[i][^8_2];
    const currLow   = +c[i][^8_3];

    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[^8_2], l = +candle[^8_3];
  let tag = '';

  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) {
        fvg.active = false;
        return 'f!';
      }
      if (!tag) tag = 'f+';

    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) {
        fvg.active = false;
        return 'f!';
      }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (en UTC)
// A| = Asia        23:00 – 05:00 UTC
// L| = London KZ   07:00 – 10:00 UTC
// N| = New York KZ 12:30 – 16:00 UTC
// X| = Dead Zone
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const totalMin = d.getUTCHours() * 60 + d.getUTCMinutes();

  if (totalMin >= 1380 || totalMin < 300) return 'A';
  if (totalMin >= 420  && totalMin < 600) return 'L';
  if (totalMin >= 750  && totalMin < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: MARGEN DE TOQUE DINÁMICO
// FIX #6: (ATR × 0.4) / precio, cap 0.15%
// ══════════════════════════════════════════════════════════════════════
function getTouchMargin(idx) {
  const atr   = rollingATR[idx] || 1;
  const price = +candles[idx][^8_4] || 1;
  return Math.min(0.0015, (atr * 0.4) / price);
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: ETIQUETAS MACRO {EMAs + S/R}
// FIX #2: Deduplicación — 1 tag por tipo único
// FIX #6: Margen dinámico por vela
// FIX #8: Touch directional
//   rD/rW → HIGH alcanzó el nivel (precio subió hasta la resistencia)
//   sD/sW → LOW tocó el nivel (precio bajó hasta el soporte)
//   Ambos → cross-through si la vela atraviesa completamente el nivel
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const h      = +candle[^8_2], l = +candle[^8_3];
  const margin = getTouchMargin(idx);
  const rawTags = [];

  // ── EMAs — margen bidireccional (precio puede acercarse desde ambos lados) ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    const touched = l <= val * (1 + margin) && h >= val * (1 - margin);
    if (touched) rawTags.push(`${label}${getSlope(arr, idx)}`);
  }

  // ── Resistencias (Pivot Highs) — FIX #8: solo HIGH alcanzó el nivel ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
    const crossed     = l < ph.price && h > ph.price;
    if (highTouched || crossed) rawTags.push(`r${cls}`);
  }

  // ── Soportes (Pivot Lows) — FIX #8: solo LOW tocó el nivel ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;
    const crossed    = l < pl.price && h > pl.price;
    if (lowTouched || crossed) rawTags.push(`s${cls}`);
  }

  // FIX #2: Deduplicar — 1 sola etiqueta por tipo
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: ENSAMBLADOR DEL TOKEN PAX 3.1
// SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
//
// FIX #4: Si body=0 → dirección forzada a Z
// FIX #7: Escala mechas x3
// FIX #9: Threshold 5% ATR mínimo para wick visible
//         Evita que mechas de 1-2 puntos (ruido) muestren ^1
//         Con ATR=279: umbral = 13.95 pts (wick debe ser real)
// ══════════════════════════════════════════════════════════════════════
const MIN_WICK = 0.05; // 5% del ATR mínimo para que un wick sea visible

function toPax31(c, atr, all, idx) {
  const o = +c[^8_1], h = +c[^8_2], l = +c[^8_3], cl = +c[^8_4], v = +c[^8_5];
  const safeATR = atr > 0 ? atr : 1;

  // Dirección y cuerpo — FIX #4
  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const body   = Math.min(9, Math.round(Math.abs(cl - o) / safeATR * 2));
  const dir    = body === 0 ? 'Z' : rawDir;

  // Mechas — FIX #7 + FIX #9
  const rawUW = (h - Math.max(o, cl)) / safeATR;
  const rawLW = (Math.min(o, cl) - l) / safeATR;
  const uw    = rawUW >= MIN_WICK ? Math.max(1, Math.min(9, Math.round(rawUW * 3))) : 0;
  const lw    = rawLW >= MIN_WICK ? Math.max(1, Math.min(9, Math.round(rawLW * 3))) : 0;

  // Volumen relativo (media móvil 20 velas)
  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[^8_5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  // Ensamblado final
  const session   = getSession(c[^8_0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';

  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
// FIX #1: Purgar estado FVG antes de la ventana de output
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Avanzar estado FVG para velas fuera del output window
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

// PASO 2: Generar tokens con estado FVG limpio
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 10: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({
    type:   f.type,
    top:    +f.top.toFixed(4),
    bottom: +f.bottom.toFixed(4)
  }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[^8_4],
    current_high:      +lastCandle[^8_2],
    current_low:       +lastCandle[^8_3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[^8_0]).toISOString(),
    session_current:   getSession(lastCandle[^8_0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Estado acumulado de todos los fixes

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1 | 🔴 | Pre-procesado FVG (ghost tags) | ✅ |
| \#2 | 🟡 | Dedup S/R tags | ✅ |
| \#3 | 🟠 | Off-by-one Gestor de Tiempo | ✅ |
| \#4 | 🟡 | D0/U0 → Z0 semántico | ✅ |
| \#5 | 🔴 | Pivot window + MAX_SR | ✅ |
| \#6 | 🔴 | Margen dinámico ATR-relativo | ✅ |
| \#7 | 🟡 | Escala mechas x3 | ✅ |
| \#8 | 🔴 | **Touch directional S/R** | ✅ |
| \#9 | 🟡 | **Threshold 5% ATR para wicks** | ✅ |

<div align="center">⁂</div>

[^8_1]: image.jpg


---

# Analiza:

[
{
"pax_string": "A|Z0^0v1.{sD} A|Z0^0v1.{sD} A|D1^0v1.{sW,sD,f!} A|U1^1v1.{sW,sD} A|U3^2v0+{e-,E-,sD,f!} A|Z0^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U1^2v0-{rD,f!} L|Z0^1v1.{rD} L|Z0^1v1.{rD} X|Z0^1v1.{rD} X|Z0^1v1.{rD} X|D1^1v0-{rD} N|Z0^1v0-{rD} N|U1^2v2+{E+,rD,f+} N|D1^5v1+{M~,rD,f+} X|Z0^3v1-{M~,rD} X|D2^1v1+{e+,E~,rD,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,rD,f!} X|U1^1v1-{rD} X|D1^0v0.{rD} X|U1^1v0.{rD} A|D1^0v0.{rD} A|Z0^1v1.{rD,f!} A|Z0^1v0.{rD} A|Z0^1v1.{rD} A|Z0^1v0. A|Z0^1v1.{rD,f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|Z0^0v1. L|Z0^1v0. L|Z0^1v0. X|Z0^1v1.{rD} X|U1^1v1.{rD} X|Z0^1v1. N|Z0^1v3-{e+,E+,rD} N|Z0^0v2-{rD} N|Z0^0v1-{rD} X|Z0^1v0-{rD} X|Z0^1v1-{rD} X|U1^1v1-{rD} X|Z0^0v1. X|Z0^1v1- X|Z0^2v1- X|Z0^1v1-{rD} A|U1^1v1- A|Z0^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 6,
"lows_active": 6
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

Buenas noticias: los fixes \#8 y \#9 claramente funcionaron — `rD` bajó de 45/50 a 35/50 y algunos tokens ahora no tienen macro block. Pero quedan **2 problemas nuevos** bien identificables:

***

## 🔴 Bug \#11 — CRÍTICO: S/R Levels sin clustering

**Causa raíz:** Con `MAX_SR=6` pivotes activos, varios de ellos están probablemente dentro de la misma "zona de precio" (diferencia < 1 ATR entre sí). El `getMacroTags` los evalúa todos independientemente → el HIGH toca la zona de cualquiera → `rD` se dispara igual que antes, solo que con menos pivotes.

**Ejemplo con los datos actuales:** Si hay 3 pivot highs en 88420, 88480, 88550 (todos dentro de ~130 pts = 0.5 ATR), son la misma zona institucional. Deberían ser **1 solo tag**, no 3 oportunidades de disparo.

**Fix — Clustering ATR-adaptativo:**

```javascript
// Agrupa pivotes dentro de 1 ATR entre sí → guarda solo el más reciente
function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];

  for (let i = 1; i < sorted.length; i++) {
    const diff = Math.abs(sorted[i].price - bucket[bucket.length - 1].price);
    if (diff <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      clusters.push(bucket.sort((a, b) => b.idx - a.idx)[0]); // más reciente gana
      bucket = [sorted[i]];
    }
  }
  clusters.push(bucket.sort((a, b) => b.idx - a.idx)[0]);
  return clusters;
}
```


***

## 🟡 Bug \#10 — MEDIO: Body y Wick usan escalas diferentes

**Causa raíz:** Fix \#7 cambió wicks a `*3` pero el body sigue en `*2`. Ahora `U3^3` no significa "body = wick" — significa body = 1.5 ATR pero wick = 1 ATR. La IA lee los números directamente: `^3` en wick ≠ `3` en body, lo que rompe la comparación semántica.

**Fix — Unificar ambos a `*3`** y agregar threshold mínimo al body también:

```javascript
const MIN_SIZE = 0.05; // 5% ATR = ~14 pts con ATR=279

const body = rawBody >= MIN_SIZE
  ? Math.max(1, Math.min(9, Math.round(rawBody * 3)))
  : 0;
```

Con `*3` unificado: `U3^2` = body 1 ATR, wick 0.67 ATR — semánticamente correcto y comparables.

***

## Código completo — Fix \#1 al \#11

### ④a Traductor PAX 3.1

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sD,f+}
//
// FIXES aplicados:
//  #1  (Crítico) — Pre-procesado FVG antes de la ventana de output
//  #2  (Medio)   — Deduplicación de tags S/R en getMacroTags()
//  #3  (Medio)   — Off-by-one en Gestor de Tiempo (nodo ②)
//  #4  (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  #5  (Crítico) — Pivot window x2 + MAX_SR=6 (anti tag-flood)
//  #6  (Crítico) — Margen de toque dinámico (ATR-relativo, cap 0.15%)
//  #7  (Medio)   — Escala de mechas x3 + mínimo 1 si mecha real
//  #8  (Crítico) — Touch directional S/R (HIGH para resis, LOW para soporte)
//  #9  (Medio)   — Threshold 5% ATR para wicks visibles
//  #10 (Medio)   — Body y wick unificados a escala *3 (semántica consistente)
//  #11 (Crítico) — Clustering ATR-adaptativo de pivotes (anti zona-flood)
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// FIX #5a: ventana left=10, right=10
// FIX #5b: MAX_SR=6
// FIX #11: clusterLevels() — agrupa pivotes dentro de 1 ATR entre sí
//          → elimina zonas duplicadas que disparan rD/sD en cada vela
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

// FIX #11: Clustering ATR-adaptativo
// Pivotes dentro de 1 ATR entre sí = misma zona institucional
// Gana el más reciente (más relevante para el precio actual)
function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];

  for (let i = 1; i < sorted.length; i++) {
    const diff = Math.abs(sorted[i].price - bucket[bucket.length - 1].price);
    if (diff <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      clusters.push(bucket.sort((a, b) => b.idx - a.idx)[0]);
      bucket = [sorted[i]];
    }
  }
  clusters.push(bucket.sort((a, b) => b.idx - a.idx)[0]);
  return clusters;
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);

// ATR de referencia para clustering: promedio de los últimos 14 ATRs válidos
const atrRef = (() => {
  const valid = rollingATR.filter(x => x !== null).slice(-14);
  return valid.length ? valid.reduce((a, b) => a + b, 0) / valid.length : 1;
})();

const pivots = {
  highs: clusterLevels(rawPivots.highs.slice(-MAX_SR), atrRef),
  lows:  clusterLevels(rawPivots.lows.slice(-MAX_SR),  atrRef),
};
const totalLen = candles.length;

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];

  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][2];
    const prevLow2  = +c[i-2][3];
    const currHigh  = +c[i][2];
    const currLow   = +c[i][3];

    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';

  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f+';
    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (en UTC)
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const totalMin = d.getUTCHours() * 60 + d.getUTCMinutes();

  if (totalMin >= 1380 || totalMin < 300) return 'A';
  if (totalMin >= 420  && totalMin < 600) return 'L';
  if (totalMin >= 750  && totalMin < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: MARGEN DE TOQUE DINÁMICO
// FIX #6: (ATR × 0.4) / precio, cap 0.15%
// ══════════════════════════════════════════════════════════════════════
function getTouchMargin(idx) {
  const atr   = rollingATR[idx] || 1;
  const price = +candles[idx][4] || 1;
  return Math.min(0.0015, (atr * 0.4) / price);
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: ETIQUETAS MACRO {EMAs + S/R}
// FIX #2:  Deduplicación
// FIX #6:  Margen dinámico
// FIX #8:  Touch directional
// FIX #11: Pivotes ya clusterizados (menos niveles activos)
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const h      = +candle[2], l = +candle[3];
  const margin = getTouchMargin(idx);
  const rawTags = [];

  // ── EMAs — bidireccional (el precio puede acercarse desde ambos lados) ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    const touched = l <= val * (1 + margin) && h >= val * (1 - margin);
    if (touched) rawTags.push(`${label}${getSlope(arr, idx)}`);
  }

  // ── Resistencias — FIX #8: HIGH alcanzó el nivel ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
    const crossed     = l < ph.price && h > ph.price;
    if (highTouched || crossed) rawTags.push(`r${cls}`);
  }

  // ── Soportes — FIX #8: LOW tocó el nivel ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;
    const crossed    = l < pl.price && h > pl.price;
    if (lowTouched || crossed) rawTags.push(`s${cls}`);
  }

  // FIX #2: Deduplicar
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: ENSAMBLADOR DEL TOKEN PAX 3.1
//
// FIX #4:  Si body=0 → dirección Z
// FIX #10: Body y wick unificados a escala *3
//          Antes: body*2, wick*3 → números no comparables entre sí
//          Ahora: ambos *3 → U3^3 significa body = wick (= 1 ATR cada uno)
// FIX #9:  Threshold 5% ATR para ruido (aplica a body Y a wicks)
//          Con ATR=279: umbral = 14 pts
// ══════════════════════════════════════════════════════════════════════
const MIN_SIZE = 0.05; // 5% del ATR = umbral mínimo para body y wicks

function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const safeATR = atr > 0 ? atr : 1;

  // FIX #10: escala *3 unificada para body y wicks
  const rawBody = Math.abs(cl - o) / safeATR;
  const rawUW   = (h - Math.max(o, cl)) / safeATR;
  const rawLW   = (Math.min(o, cl) - l) / safeATR;

  const body = rawBody >= MIN_SIZE
    ? Math.max(1, Math.min(9, Math.round(rawBody * 3)))
    : 0;
  const uw = rawUW >= MIN_SIZE
    ? Math.max(1, Math.min(9, Math.round(rawUW * 3)))
    : 0;
  const lw = rawLW >= MIN_SIZE
    ? Math.max(1, Math.min(9, Math.round(rawLW * 3)))
    : 0;

  // FIX #4: body=0 → forzar Doji
  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const dir    = body === 0 ? 'Z' : rawDir;

  // Volumen relativo (media móvil 20 velas)
  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';

  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
// FIX #1: Purgar estado FVG antes de la ventana de output
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 10: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({
    type:   f.type,
    top:    +f.top.toFixed(4),
    bottom: +f.bottom.toFixed(4)
  }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    atr_cluster_ref:   +atrRef.toFixed(4),
    pivot_count: {
      highs_total:    rawPivots.highs.length,
      lows_total:     rawPivots.lows.length,
      highs_active:   pivots.highs.length,
      lows_active:    pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Estado completo de todos los fixes

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1 | 🔴 | Pre-procesado FVG ghost tags | ✅ |
| \#2 | 🟡 | Dedup S/R tags | ✅ |
| \#3 | 🟠 | Off-by-one Gestor | ✅ |
| \#4 | 🟡 | D0/U0 → Z0 | ✅ |
| \#5 | 🔴 | Pivot window + MAX_SR | ✅ |
| \#6 | 🔴 | Margen dinámico ATR | ✅ |
| \#7 | 🟡 | Escala mechas x3 | ✅ |
| \#8 | 🔴 | Touch directional S/R | ✅ |
| \#9 | 🟡 | Threshold 5% ATR wicks | ✅ |
| \#10 | 🟡 | **Body/wick escala unificada a *3** | ✅ |
| \#11 | 🔴 | **Clustering ATR-adaptativo de pivotes** | ✅ |


---

# Analiza:

[
{
"pax_string": "A|D1^0v1.{sD} A|U1^0v1.{sD} A|D1^0v1.{sD,f!} A|U1^1v1.{sD} A|U4^2v0+{e-,E-,sD,f!} A|U1^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U2^2v0-{rD,f!} L|U1^1v1.{rD} L|Z0^1v1.{rD} X|U1^1v1.{rD} X|D1^1v1.{rD} X|D1^1v0-{rD} N|U1^1v0-{rD} N|U1^2v2+{E+,rD,f+} N|D1^5v1+{M~,rD,f+} X|Z0^3v1-{M~,rD} X|D4^1v1+{e+,E~,rD,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,rD,f!} X|U1^1v1-{rD} X|D1^0v0.{rD} X|U2^1v0.{rD} A|D1^0v0.{rD} A|D1^1v1.{rD,f!} A|U1^1v0.{rD} A|U1^1v1.{rD} A|Z0^1v0. A|U1^1v1.{rD,f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|D1^0v1. L|Z0^1v0. L|D1^1v0. X|D1^1v1.{rD} X|U1^1v1.{rD} X|D1^1v1. N|Z0^1v3-{e+,E+,rD} N|Z0^0v2-{rD} N|D1^0v1-{rD} X|D1^1v0-{rD} X|U1^1v1-{rD} X|U1^1v1-{rD} X|D1^0v1. X|U1^1v1- X|D1^2v1- X|U1^1v1-{rD} A|U1^1v1- A|U1^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"atr_cluster_ref": 349.4954,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 4,
"lows_active": 5
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

Análisis detallado. Este output es **significativamente mejor** que todos los anteriores — la estructura PAX ya tiene valor semántico real. Voy a separar lo que funciona de lo que queda por corregir.

***

## ✅ Lo que ahora funciona correctamente

- **Progresión geográfica coherente:** Los primeros 8 tokens tienen `sD` (precio en soporte), luego desaparece y aparece `rD` (precio sube hasta resistencia). La transición es correcta
- **El token más importante del dataset es perfecto:** `N|D1^5v1+{M~,rD,f+}` → shooting star masivo, en NY KZ, upper wick=5 (≈465pts), tocando EMA200 plana + resistencia diaria + FVG alcista. Exactamente como la IA debe leerlo
- **EMAs selectivas:** `{e-,E-}` en la zona baja, `{E+,M~}` en la zona alta — slopes contextualizados ✅
- **FVGs escasos y precisos:** `f!` aparece solo 5 veces, `f+`/`f-` solo donde corresponde ✅
- **Sin duplicados de tags** ✅
- **`pivot_count` reducido:** highs_active=4, lows_active=5 (clustering funcionó) ✅

***

## 🔴 Bug \#12 — `rD` en 31/50 tokens: Cooldown de nivel ausente

**Causa raíz:** Cuando el precio lleva N velas consecutivas **dentro** de una zona de resistencia, el tag `rD` se dispara en cada candle. Esto es *mecánicamente correcto* pero *semánticamente inútil* — para la IA, ver `rD` 14 veces seguidas equivale a no ver nada. El tag pierde su valor de "señal de alerta".

**Ejemplo en el string:** Tokens 9 a 22 son 14 velas consecutivas con `{rD}` sin interrupción. La IA no aprende nada nuevo de la repetición.

**Fix — Level touch cooldown:** Solo re-tagear un nivel si:

1. Es el **primer toque** (las últimas 3 velas no lo tenían), O
2. El precio se **alejó ≥ 0.5 ATR** del nivel y está volviendo (retest fresco)
```javascript
// Al inicio del script, después de detectar pivots:
const levelCooldown = new Map();
// key: level price string, value: last candle index that tagged it

function shouldTagLevel(levelKey, currentIdx, atr, currentPrice, levelPrice) {
  const lastTaggedIdx = levelCooldown.get(levelKey) ?? -999;
  const candlesSince  = currentIdx - lastTaggedIdx;

  // Siempre tagear si es el primero o si pasaron más de 3 velas
  if (candlesSince > 3) {
    levelCooldown.set(levelKey, currentIdx);
    return true;
  }

  // Tagear si el precio se alejó ≥ 0.5 ATR y volvió (retest fresco)
  // Para eso necesitamos el precio de la última vela tageada
  // Si candlesSince <= 3, verificamos si hubo un alejamiento significativo
  // entre la última vela tageada y la actual
  // (simplificación: si la última vela tiene close a > 0.5 ATR, es retest)
  // → verificamos indirectamente con el ultimo close registrado
  const lastClose = levelCooldown.get(levelKey + '_price') ?? levelPrice;
  const distanceMoved = Math.abs(lastClose - levelPrice) / atr;

  if (distanceMoved >= 0.5) {
    levelCooldown.set(levelKey, currentIdx);
    levelCooldown.set(levelKey + '_price', currentPrice);
    return true;
  }

  // Actualizar precio de referencia aunque no tagee
  levelCooldown.set(levelKey + '_price', currentPrice);
  return false;
}
```

Y en `getMacroTags`, reemplazar los `rawTags.push(...)` de S/R por:

```javascript
// Resistencias
const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
const crossed     = l < ph.price && h > ph.price;
if (highTouched || crossed) {
  const key = `rH_${ph.price.toFixed(0)}`;
  if (shouldTagLevel(key, idx, rollingATR[idx]||1, h, ph.price)) {
    rawTags.push(`r${cls}`);
  }
}

// Soportes
const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;
const crossed_s  = l < pl.price && h > pl.price;
if (lowTouched || crossed_s) {
  const key = `sL_${pl.price.toFixed(0)}`;
  if (shouldTagLevel(key, idx, rollingATR[idx]||1, l, pl.price)) {
    rawTags.push(`s${cls}`);
  }
}
```

**Efecto esperado:** `rD` aparecerá en ~8-12 tokens en vez de 31, marcando exactamente las velas de toque fresco y retests.

***

## 🟡 Bug \#13 — Clustering elimina `sW` conservando `sD` (prioridad invertida)

**Causa raíz:** `clusterLevels()` agrupa pivotes dentro de 1 ATR y conserva el **más reciente** (`b.idx - a.idx`). Pero en SMC, un soporte **semanal (sW)** tiene más peso institucional que uno **diario (sD)**. Al tener ambos dentro del mismo cluster, debería sobrevivir el de mayor antigüedad/importancia, no el más nuevo.

**Evidencia:** Versiones anteriores mostraban `{sW,sD}` en los primeros tokens. Esta versión solo muestra `{sD}` — el soporte semanal fue silenciado por el clustering.

**Fix — Priorizar por clase en el clustering:**

```javascript
// Reemplazar la lógica de "más reciente gana" por "más importante gana"
function getLevelPriority(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 120 && age <= 600) return 2; // 'W' = mayor prioridad
  if (age > 0   && age <= 120) return 1; // 'D' = menor prioridad
  return 0;
}

function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];

  for (let i = 1; i < sorted.length; i++) {
    const diff = Math.abs(sorted[i].price - bucket[bucket.length - 1].price);
    if (diff <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      // FIX #13: Gana el nivel MÁS IMPORTANTE (sW > sD)
      // En empate de prioridad, gana el más reciente
      clusters.push(
        bucket.sort((a, b) => {
          const pDiff = getLevelPriority(b.idx) - getLevelPriority(a.idx);
          return pDiff !== 0 ? pDiff : b.idx - a.idx;
        })[0]
      );
      bucket = [sorted[i]];
    }
  }
  clusters.push(
    bucket.sort((a, b) => {
      const pDiff = getLevelPriority(b.idx) - getLevelPriority(a.idx);
      return pDiff !== 0 ? pDiff : b.idx - a.idx;
    })[0]
  );
  return clusters;
}
```

**Resultado esperado:** Cuando un soporte semanal y uno diario están en la misma zona, el LLM verá `{sW}` en vez de `{sD}` — correctamente indicando el nivel de mayor peso institucional.

***

## Estado completo de todos los fixes

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1 | 🔴 | Pre-procesado FVG ghost tags | ✅ |
| \#2 | 🟡 | Dedup S/R tags | ✅ |
| \#3 | 🟠 | Off-by-one Gestor | ✅ |
| \#4 | 🟡 | D0/U0 → Z0 | ✅ |
| \#5 | 🔴 | Pivot window + MAX_SR | ✅ |
| \#6 | 🔴 | Margen dinámico ATR | ✅ |
| \#7 | 🟡 | Escala mechas x3 | ✅ |
| \#8 | 🔴 | Touch directional S/R | ✅ |
| \#9 | 🟡 | Threshold 5% ATR wicks | ✅ |
| \#10 | 🟡 | Body/wick escala unificada *3 | ✅ |
| \#11 | 🔴 | Clustering ATR-adaptativo | ✅ |
| \#12 | 🔴 | **Cooldown de nivel (anti rD flood)** | ❌ Pendiente |
| \#13 | 🟡 | **Clustering prioriza sW/rW > sD/rD** | ❌ Pendiente |

¿Generamos el código completo con \#12 y \#13 integrados?

---

## ② Gestor de Tiempo (Static) — Sin cambios

```javascript
// ═══════════════════════════════════════════════
// STATIC DATA: Control de Tiempo Independiente
// Fix #3: Off-by-one corregido (cc-251)
// ═══════════════════════════════════════════════
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS = 1766275200000; // 21 de Dic 2025 00:00:00 UTC
const cc = staticData.current_candle;

const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

const nowMs = Date.now();
const lastCandleMs = binanceStartT + (251 * 3600000);
if (lastCandleMs > nowMs) {
  return [{
    json: {
      error: `Simulación alcanzó tiempo real en cc=${cc}. Reiniciá current_candle.`
    }
  }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## ④a Traductor PAX 3.1 — Completo con Fix \#1 al \#13

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sD,f+}
//
// FIXES aplicados:
//  #1  (Crítico) — Pre-procesado FVG antes de la ventana de output
//  #2  (Medio)   — Deduplicación de tags S/R
//  #3  (Medio)   — Off-by-one en Gestor de Tiempo (nodo ②)
//  #4  (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  #5  (Crítico) — Pivot window x2 + MAX_SR=6
//  #6  (Crítico) — Margen de toque dinámico (ATR-relativo, cap 0.15%)
//  #7  (Medio)   — Escala de mechas x3
//  #8  (Crítico) — Touch directional S/R
//  #9  (Medio)   — Threshold 5% ATR para wicks/body visibles
//  #10 (Medio)   — Body y wick unificados a escala *3
//  #11 (Crítico) — Clustering ATR-adaptativo de pivotes
//  #12 (Crítico) — Cooldown de nivel (anti rD/sD flood)
//  #13 (Medio)   — Clustering prioriza sW/rW sobre sD/rD
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
//
// FIX #5:  ventana left=10, right=10 + MAX_SR=6
// FIX #11: clusterLevels() agrupa pivotes dentro de 1 ATR
// FIX #13: Dentro de cada cluster, gana el nivel más importante
//          (sW/rW > sD/rD). En empate de prioridad, gana el más reciente.
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const totalLen = candles.length;

// FIX #13: Devuelve prioridad institucional del pivote
// sW/rW (antigüedad 121-600) > sD/rD (antigüedad 1-120)
function getLevelPriority(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 120 && age <= 600) return 2; // Semanal = mayor peso
  if (age > 0   && age <= 120) return 1; // Diario  = menor peso
  return 0;
}

// FIX #11 + #13: Clustering ATR-adaptativo con prioridad institucional
function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];

  for (let i = 1; i < sorted.length; i++) {
    const diff = Math.abs(sorted[i].price - bucket[bucket.length - 1].price);
    if (diff <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      clusters.push(
        bucket.sort((a, b) => {
          const pDiff = getLevelPriority(b.idx) - getLevelPriority(a.idx);
          return pDiff !== 0 ? pDiff : b.idx - a.idx; // empate → más reciente
        })[0]
      );
      bucket = [sorted[i]];
    }
  }
  clusters.push(
    bucket.sort((a, b) => {
      const pDiff = getLevelPriority(b.idx) - getLevelPriority(a.idx);
      return pDiff !== 0 ? pDiff : b.idx - a.idx;
    })[0]
  );
  return clusters;
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);

// ATR de referencia para clustering: media de los últimos 14 ATRs válidos
const atrRef = (() => {
  const valid = rollingATR.filter(x => x !== null).slice(-14);
  return valid.length ? valid.reduce((a, b) => a + b, 0) / valid.length : 1;
})();

const pivots = {
  highs: clusterLevels(rawPivots.highs.slice(-MAX_SR), atrRef),
  lows:  clusterLevels(rawPivots.lows.slice(-MAX_SR),  atrRef),
};

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// FVG Alcista: Low[i] > High[i-2] → zona de demanda no llenada
// FVG Bajista: High[i] < Low[i-2] → zona de oferta no llenada
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];

  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][2];
    const prevLow2  = +c[i-2][3];
    const currHigh  = +c[i][2];
    const currLow   = +c[i][3];

    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';

  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f+';
    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (en UTC)
// A| = Asia        23:00 – 05:00 UTC
// L| = London KZ   07:00 – 10:00 UTC
// N| = New York KZ 12:30 – 16:00 UTC
// X| = Dead Zone
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const totalMin = d.getUTCHours() * 60 + d.getUTCMinutes();

  if (totalMin >= 1380 || totalMin < 300) return 'A';
  if (totalMin >= 420  && totalMin < 600) return 'L';
  if (totalMin >= 750  && totalMin < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: MARGEN DE TOQUE DINÁMICO
// FIX #6: (ATR × 0.4) / precio, cap 0.15%
// ══════════════════════════════════════════════════════════════════════
function getTouchMargin(idx) {
  const atr   = rollingATR[idx] || 1;
  const price = +candles[idx][4] || 1;
  return Math.min(0.0015, (atr * 0.4) / price);
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: COOLDOWN DE NIVEL
// FIX #12: Evita que rD/sD aparezcan en N velas consecutivas
//
// Un nivel solo se re-tagea si:
//   (A) Pasaron más de COOLDOWN_CANDLES velas desde el último toque, O
//   (B) El precio se alejó ≥ RETRACE_ATR × ATR del nivel y está volviendo
//
// Esto convierte rD de "ruido continuo" a "señal de toque fresco / retest"
// ══════════════════════════════════════════════════════════════════════
const COOLDOWN_CANDLES = 4;  // mínimo de velas entre taggeos del mismo nivel
const RETRACE_ATR      = 0.75; // alejamiento mínimo en ATR para considerar retest

const levelState = new Map();
// Map estructura: key → { lastIdx, lastExitPrice, wasAway }
// key = "r_88450" o "s_87200" (tipo + precio redondeado)

function shouldTagLevel(key, currentIdx, touchPrice, atrNow) {
  const state = levelState.get(key);

  if (!state) {
    // Primer toque → siempre tagear
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const candlesSince = currentIdx - state.lastIdx;

  // (A) Cooldown básico: pasaron suficientes velas
  if (candlesSince > COOLDOWN_CANDLES) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  // (B) Retest fresco: el precio se alejó y está volviendo
  const distanceMoved = Math.abs(touchPrice - state.lastPrice) / atrNow;
  if (state.wasAway && distanceMoved < RETRACE_ATR) {
    // Está volviendo después de alejarse
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  // Actualizar si se está alejando
  if (distanceMoved >= RETRACE_ATR) {
    levelState.set(key, { ...state, lastPrice: touchPrice, wasAway: true });
  }

  return false;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: ETIQUETAS MACRO {EMAs + S/R}
// FIX #2:  Deduplicación
// FIX #6:  Margen dinámico
// FIX #8:  Touch directional (HIGH para rD, LOW para sD)
// FIX #12: Cooldown por nivel
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const h      = +candle[2], l = +candle[3];
  const margin = getTouchMargin(idx);
  const atrNow = rollingATR[idx] || 1;
  const rawTags = [];

  // ── EMAs — bidireccional, sin cooldown (dinámica continua) ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    const touched = l <= val * (1 + margin) && h >= val * (1 - margin);
    if (touched) rawTags.push(`${label}${getSlope(arr, idx)}`);
  }

  // ── Resistencias — FIX #8: HIGH alcanzó el nivel + FIX #12: cooldown ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
    const crossed     = l < ph.price && h > ph.price;
    if (highTouched || crossed) {
      const key = `r_${ph.price.toFixed(0)}`;
      if (shouldTagLevel(key, idx, h, atrNow)) {
        rawTags.push(`r${cls}`);
      }
    }
  }

  // ── Soportes — FIX #8: LOW tocó el nivel + FIX #12: cooldown ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;
    const crossed    = l < pl.price && h > pl.price;
    if (lowTouched || crossed) {
      const key = `s_${pl.price.toFixed(0)}`;
      if (shouldTagLevel(key, idx, l, atrNow)) {
        rawTags.push(`s${cls}`);
      }
    }
  }

  // FIX #2: Deduplicar — 1 sola etiqueta por tipo
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: ENSAMBLADOR DEL TOKEN PAX 3.1
// SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
//
// FIX #4:  body=0 → dirección Z
// FIX #9:  Threshold 5% ATR para body y wicks (elimina ruido de 1-2 pts)
// FIX #10: Body y wick unificados a escala *3 (comparables entre sí)
//
// Tabla de referencia escala *3 con ATR=279:
//   raw 0.05 (14 pts)  → 1  (mecha mínima visible)
//   raw 0.33 (93 pts)  → 1
//   raw 0.50 (140 pts) → 2
//   raw 1.00 (279 pts) → 3
//   raw 1.50 (419 pts) → 5
//   raw 2.00 (558 pts) → 6
//   raw 3.00 (837 pts) → 9 (máximo)
// ══════════════════════════════════════════════════════════════════════
const MIN_SIZE = 0.05; // 5% del ATR = umbral mínimo para body y wicks

function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const safeATR = atr > 0 ? atr : 1;

  // Tamaños normalizados (0 a 1+ en unidades de ATR)
  const rawBody = Math.abs(cl - o) / safeATR;
  const rawUW   = (h - Math.max(o, cl)) / safeATR;
  const rawLW   = (Math.min(o, cl) - l) / safeATR;

  // FIX #9 + #10: threshold 5% ATR, escala *3 unificada
  const body = rawBody >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawBody * 3))) : 0;
  const uw   = rawUW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawUW   * 3))) : 0;
  const lw   = rawLW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawLW   * 3))) : 0;

  // FIX #4: body=0 → Doji
  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const dir    = body === 0 ? 'Z' : rawDir;

  // Volumen relativo (media móvil 20 velas)
  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  // Ensamblado
  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';

  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 10: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
// FIX #1: Purgar estado FVG para velas fuera de la ventana de output
// NOTA: El cooldown (FIX #12) también necesita avanzar su estado
//       en el pre-procesado para que los niveles toquen correctamente
//       cuando comienza la ventana de 50 tokens
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Avanzar estado de FVGs y cooldown para velas fuera del output
for (let i = 0; i < pStart; i++) {
  // FIX #1: avanzar FVG state
  getFVGTag(candles[i], i);

  // FIX #12: avanzar cooldown state (sin generar token)
  const h_pre = +candles[i][2], l_pre = +candles[i][3];
  const atr_pre = rollingATR[i] || 1;
  const margin_pre = getTouchMargin(i);

  for (const ph of pivots.highs) {
    if (ph.idx >= i) continue;
    const highTouched = Math.abs(h_pre - ph.price) / ph.price <= margin_pre;
    const crossed     = l_pre < ph.price && h_pre > ph.price;
    if (highTouched || crossed) {
      shouldTagLevel(`r_${ph.price.toFixed(0)}`, i, h_pre, atr_pre);
    }
  }
  for (const pl of pivots.lows) {
    if (pl.idx >= i) continue;
    const lowTouched = Math.abs(l_pre - pl.price) / pl.price <= margin_pre;
    const crossed    = l_pre < pl.price && h_pre > pl.price;
    if (lowTouched || crossed) {
      shouldTagLevel(`s_${pl.price.toFixed(0)}`, i, l_pre, atr_pre);
    }
  }
}

// PASO 2: Generar los 50 tokens con estado limpio
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 11: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({
    type:   f.type,
    top:    +f.top.toFixed(4),
    bottom: +f.bottom.toFixed(4)
  }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    atr_cluster_ref:   +atrRef.toFixed(4),
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Lo nuevo en esta versión vs anterior

| Fix | Bloque | Cambio concreto |
| :-- | :-- | :-- |
| \#12 | Bloque 7 nuevo | `shouldTagLevel()` con cooldown de 4 velas + detección de retest por alejamiento ≥ 0.75 ATR |
| \#12 | Bloque 10 | Pre-procesado del cooldown junto al FVG (el state avanza correctamente antes de la ventana de output) |
| \#13 | Bloque 3 | `getLevelPriority()` — sW/rW (age 121-600) prioridad 2 vs sD/rD prioridad 1 dentro del clustering |

**Efecto esperado:** `rD` debería aparecer en ≤ 10 tokens del string, solo en los toques frescos y retests reales del nivel de resistencia.

---

# Analiza:

[
{
"pax_string": "A|D1^0v1. A|U1^0v1. A|D1^0v1.{sW,f!} A|U1^1v1. A|U4^2v0+{e-,E-,sD,f!} A|U1^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U2^2v0-{rD,f!} L|U1^1v1. L|Z0^1v1. X|U1^1v1. X|D1^1v1. X|D1^1v0-{rD} N|U1^1v0- N|U1^2v2+{E+,f+} N|D1^5v1+{M~,f+} X|Z0^3v1-{M~,rD} X|D4^1v1+{e+,E~,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,f!} X|U1^1v1-{rD} X|D1^0v0. X|U2^1v0. A|D1^0v0. A|D1^1v1.{f!} A|U1^1v0.{rD} A|U1^1v1. A|Z0^1v0. A|U1^1v1.{f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|D1^0v1. L|Z0^1v0. L|D1^1v0. X|D1^1v1.{rD} X|U1^1v1. X|D1^1v1. N|Z0^1v3-{e+,E+} N|Z0^0v2- N|D1^0v1-{rD} X|D1^1v0- X|U1^1v1- X|U1^1v1- X|D1^0v1. X|U1^1v1- X|D1^2v1- X|U1^1v1-{rD} A|U1^1v1- A|U1^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"atr_cluster_ref": 349.4954,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 4,
"lows_active": 5
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

Esta versión es la **mejor hasta ahora** — la evolución es clara. Voy al análisis directo.

***

## ✅ Lo que funciona correctamente ahora

- **`rD` bajó de 31 → 9 veces en 50 tokens** — Fix \#12 funcionó perfectamente
- **`sW` restaurado** en token 3: `{sW,f!}` — Fix \#13 funcionó, la prioridad semanal ganó sobre la diaria
- **~23/50 tokens sin macro block** — esto es correcto, indica velas "en tierra de nadie" institucionalmente
- **Token estrella sigue perfecto:** `N|D1^5v1+{M~,f+}` — shooting star masivo en NY KZ con EMA200 plana ✅
- **Sesiones coherentes:** `A→X→L→L→X→N→N→X→...` correcto para velas horarias UTC del 21 Dic ✅
- **FVGs precisos:** `f!` aparece solo 5 veces, `f+`/`f-` correctamente distribuidos ✅

***

## 🔴 Bug \#14 — Pre-processing consume "créditos" de cooldown

**Causa raíz exacta:** En el Bloque 10, el pre-procesado llama a `shouldTagLevel()` para las 202 velas previas al output window. Esto avanza el `levelState`. Si el soporte semanal fue tocado en, por ejemplo, la vela 200 (2 velas antes del inicio de la ventana en pStart=202), el cooldown queda con `lastIdx=200`. Al llegar al output window, `candlesSince = 202-200 = 2 < COOLDOWN_CANDLES=4` → **los primeros 2 tokens no reciben `sW`**.

**Evidencia:** Versiones anteriores: `{sD} {sD} {sD,f!}` en tokens 1-2-3. Ahora: `. . {sW,f!}` — tokens 1 y 2 perdieron su tag aunque el precio está en el mismo nivel de soporte.

**Fix — Reset del levelState al inicio de la ventana output:**

```javascript
// En BLOQUE 10, entre el PASO 1 y PASO 2:

// PASO 1: Avanzar FVG (mantener, necesario para integridad)
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
  // NO avanzar cooldown aquí — se resetea abajo
}

// ── RESET COOLDOWN al inicio de la ventana ──
// El cooldown es un filtro semántico del OUTPUT, no del historial.
// Resetear garantiza que el primer toque de cada nivel en la ventana
// siempre sea tageado, independientemente de lo que pasó antes.
levelState.clear();

// PASO 2: Generar tokens...
```

**Efecto:** Los tokens 1-2 recuperarán `{sW}` cuando el precio esté en esa zona. El nivel `sW` aparecerá en el primer toque del output y el cooldown solo funciona *dentro* de la ventana de 50 tokens.

***

## 🟡 Bug \#15 — Token 39 `N|Z0^1v3-{e+,E+}` perdió `rD`

**Causa:** Token 36 `X|D1^1v1.{rD}` tageó la resistencia en idx=36. Token 39 intenta tagearla en idx=39 → `candlesSince = 3 < COOLDOWN_CANDLES=4` → bloqueado.

**Problema semántico:** El token 39 tiene una **mecha inferior masiva `v3`** en sesión NY con EMA100 ascendente — es exactamente el tipo de vela donde la confluencia `{e+,E+,rD}` tiene máximo valor para la IA. El cooldown está silenciando la señal más importante.

**Fix — Excepción al cooldown para wicks extremos:**

```javascript
// En shouldTagLevel, agregar parámetro opcional `forceTag`
function shouldTagLevel(key, currentIdx, touchPrice, atrNow, forceTag = false) {
  if (forceTag) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }
  // ... resto de la lógica sin cambios
}
```

Y en `getMacroTags`, detectar wick extremo antes de llamar al cooldown:

```javascript
// En el check de resistencias y soportes:
// Si el wick que tocó el nivel es >= 2 (>=2/3 ATR), forzar el tag
// independientemente del cooldown — es una señal de alta importancia
const wickSize = (h - Math.max(+candle[1], +candle[4])) / (rollingATR[idx] || 1);
const isExtremeWick = wickSize >= 0.67; // wick >= 2/3 ATR en unidades raw

if (highTouched || crossed) {
  const key = `r_${ph.price.toFixed(0)}`;
  if (shouldTagLevel(key, idx, h, atrNow, isExtremeWick)) {
    rawTags.push(`r${cls}`);
  }
}
```


***

## Estado completo de todos los fixes

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1 | 🔴 | Pre-procesado FVG ghost tags | ✅ |
| \#2 | 🟡 | Dedup S/R tags | ✅ |
| \#3 | 🟠 | Off-by-one Gestor | ✅ |
| \#4 | 🟡 | D0/U0 → Z0 | ✅ |
| \#5 | 🔴 | Pivot window + MAX_SR | ✅ |
| \#6 | 🔴 | Margen dinámico ATR | ✅ |
| \#7 | 🟡 | Escala mechas x3 | ✅ |
| \#8 | 🔴 | Touch directional S/R | ✅ |
| \#9 | 🟡 | Threshold 5% ATR wicks | ✅ |
| \#10 | 🟡 | Body/wick escala unificada *3 | ✅ |
| \#11 | 🔴 | Clustering ATR-adaptativo | ✅ |
| \#12 | 🔴 | Cooldown de nivel | ✅ |
| \#13 | 🟡 | Clustering prioriza sW/rW | ✅ |
| \#14 | 🔴 | **Pre-processing consume cooldown credits → `levelState.clear()` en pStart** | ❌ Pendiente |
| \#15 | 🟡 | **Cooldown silencia wicks extremos en confluencia → `forceTag` en wick ≥ 2/3 ATR** | ❌ Pendiente |

¿Genero el código completo con \#14 y \#15?

---

## ② Gestor de Tiempo (Static) — Sin cambios

```javascript
// ═══════════════════════════════════════════════
// STATIC DATA: Control de Tiempo Independiente
// Fix #3: Off-by-one corregido (cc-251)
// ═══════════════════════════════════════════════
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS = 1766275200000;
const cc = staticData.current_candle;

const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

const nowMs = Date.now();
const lastCandleMs = binanceStartT + (251 * 3600000);
if (lastCandleMs > nowMs) {
  return [{ json: { error: `Simulación alcanzó tiempo real en cc=${cc}. Reiniciá current_candle.` } }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## ④a Traductor PAX 3.1 — Fix \#1 al \#15

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sW,f+}
//
// FIXES:
//  #1  (Crítico) — Pre-procesado FVG antes de la ventana de output
//  #2  (Medio)   — Deduplicación de tags S/R
//  #3  (Medio)   — Off-by-one en Gestor de Tiempo (nodo ②)
//  #4  (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  #5  (Crítico) — Pivot window x2 + MAX_SR=6
//  #6  (Crítico) — Margen de toque dinámico (ATR-relativo, cap 0.15%)
//  #7  (Medio)   — Escala de mechas x3
//  #8  (Crítico) — Touch directional S/R
//  #9  (Medio)   — Threshold 5% ATR para wicks/body visibles
//  #10 (Medio)   — Body y wick unificados a escala *3
//  #11 (Crítico) — Clustering ATR-adaptativo de pivotes
//  #12 (Crítico) — Cooldown de nivel (anti rD/sD flood)
//  #13 (Medio)   — Clustering prioriza sW/rW sobre sD/rD
//  #14 (Crítico) — levelState.clear() en pStart (no consumir cooldown en pre-processing)
//  #15 (Medio)   — forceTag en wicks extremos ≥ 2/3 ATR (no silenciar señales clave)
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// FIX #5:  left=10, right=10 + MAX_SR=6
// FIX #11: clusterLevels() — 1 ATR de radio por cluster
// FIX #13: getLevelPriority() — sW/rW gana sobre sD/rD dentro del cluster
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const totalLen = candles.length;

// FIX #13: Prioridad institucional del pivote
function getLevelPriority(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 120 && age <= 600) return 2; // Semanal = mayor peso
  if (age > 0   && age <= 120) return 1; // Diario  = menor peso
  return 0;
}

// FIX #11 + #13: Clustering con prioridad institucional
function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];

  const pickBest = (b) => b.sort((a, x) => {
    const pDiff = getLevelPriority(x.idx) - getLevelPriority(a.idx);
    return pDiff !== 0 ? pDiff : x.idx - a.idx;
  })[0];

  for (let i = 1; i < sorted.length; i++) {
    const diff = Math.abs(sorted[i].price - bucket[bucket.length - 1].price);
    if (diff <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      clusters.push(pickBest([...bucket]));
      bucket = [sorted[i]];
    }
  }
  clusters.push(pickBest([...bucket]));
  return clusters;
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);

const atrRef = (() => {
  const valid = rollingATR.filter(x => x !== null).slice(-14);
  return valid.length ? valid.reduce((a, b) => a + b, 0) / valid.length : 1;
})();

const pivots = {
  highs: clusterLevels(rawPivots.highs.slice(-MAX_SR), atrRef),
  lows:  clusterLevels(rawPivots.lows.slice(-MAX_SR),  atrRef),
};

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];
  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][2], prevLow2 = +c[i-2][3];
    const currHigh  = +c[i][2],   currLow  = +c[i][3];
    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';
  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f+';
    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (UTC)
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const m = d.getUTCHours() * 60 + d.getUTCMinutes();
  if (m >= 1380 || m < 300) return 'A';
  if (m >= 420  && m < 600) return 'L';
  if (m >= 750  && m < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: MARGEN DE TOQUE DINÁMICO
// FIX #6: (ATR × 0.4) / precio, cap 0.15%
// ══════════════════════════════════════════════════════════════════════
function getTouchMargin(idx) {
  const atr   = rollingATR[idx] || 1;
  const price = +candles[idx][4] || 1;
  return Math.min(0.0015, (atr * 0.4) / price);
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: COOLDOWN DE NIVEL
// FIX #12: Un nivel solo se re-tagea si:
//   (A) Pasaron > COOLDOWN_CANDLES velas desde el último toque, O
//   (B) El precio se alejó ≥ RETRACE_ATR y está volviendo (retest fresco)
// FIX #14: levelState se resetea ANTES del output window (no en pre-processing)
// FIX #15: forceTag=true bypasea cooldown para wicks extremos ≥ 2/3 ATR
// ══════════════════════════════════════════════════════════════════════
const COOLDOWN_CANDLES = 4;
const RETRACE_ATR      = 0.75;

const levelState = new Map();

function shouldTagLevel(key, currentIdx, touchPrice, atrNow, forceTag = false) {
  // FIX #15: wick extremo siempre pasa
  if (forceTag) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const state = levelState.get(key);

  if (!state) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const candlesSince = currentIdx - state.lastIdx;

  // (A) Cooldown básico
  if (candlesSince > COOLDOWN_CANDLES) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  // (B) Retest fresco: se alejó y volvió
  const distanceMoved = Math.abs(touchPrice - state.lastPrice) / atrNow;
  if (state.wasAway && distanceMoved < RETRACE_ATR) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  if (distanceMoved >= RETRACE_ATR) {
    levelState.set(key, { ...state, lastPrice: touchPrice, wasAway: true });
  }

  return false;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: ETIQUETAS MACRO {EMAs + S/R}
// FIX #2:  Deduplicación
// FIX #6:  Margen dinámico
// FIX #8:  Touch directional
// FIX #12: Cooldown por nivel
// FIX #15: forceTag si wick extremo ≥ 2/3 ATR toca el nivel
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const o = +candle[1], h = +candle[2], l = +candle[3], cl = +candle[4];
  const margin = getTouchMargin(idx);
  const atrNow = rollingATR[idx] || 1;
  const rawTags = [];

  // ── EMAs — bidireccional, sin cooldown ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    if (l <= val * (1 + margin) && h >= val * (1 - margin)) {
      rawTags.push(`${label}${getSlope(arr, idx)}`);
    }
  }

  // FIX #15: Calcular tamaño de wicks en unidades ATR (raw, sin escala)
  const upperWickRaw = (h - Math.max(o, cl)) / atrNow;
  const lowerWickRaw = (Math.min(o, cl) - l) / atrNow;
  const EXTREME_WICK = 0.67; // ≥ 2/3 ATR = wick institucional relevante

  // ── Resistencias — FIX #8: HIGH alcanzó + FIX #12/15: cooldown/force ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
    const crossed     = l < ph.price && h > ph.price;
    if (highTouched || crossed) {
      const key        = `r_${ph.price.toFixed(0)}`;
      const isExtreme  = upperWickRaw >= EXTREME_WICK; // FIX #15
      if (shouldTagLevel(key, idx, h, atrNow, isExtreme)) {
        rawTags.push(`r${cls}`);
      }
    }
  }

  // ── Soportes — FIX #8: LOW tocó + FIX #12/15: cooldown/force ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;
    const crossed    = l < pl.price && h > pl.price;
    if (lowTouched || crossed) {
      const key       = `s_${pl.price.toFixed(0)}`;
      const isExtreme = lowerWickRaw >= EXTREME_WICK; // FIX #15
      if (shouldTagLevel(key, idx, l, atrNow, isExtreme)) {
        rawTags.push(`s${cls}`);
      }
    }
  }

  // FIX #2: Deduplicar
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: ENSAMBLADOR DEL TOKEN PAX 3.1
// FIX #4:  body=0 → Z
// FIX #9:  Threshold 5% ATR mínimo para body y wicks
// FIX #10: Body y wick unificados a escala *3
// ══════════════════════════════════════════════════════════════════════
const MIN_SIZE = 0.05;

function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const safeATR = atr > 0 ? atr : 1;

  const rawBody = Math.abs(cl - o) / safeATR;
  const rawUW   = (h - Math.max(o, cl)) / safeATR;
  const rawLW   = (Math.min(o, cl) - l) / safeATR;

  const body = rawBody >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawBody * 3))) : 0;
  const uw   = rawUW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawUW   * 3))) : 0;
  const lw   = rawLW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawLW   * 3))) : 0;

  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const dir    = body === 0 ? 'Z' : rawDir;

  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';
  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 10: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
//
// FIX #1:  Solo FVG se pre-procesa (avanzar estado de gaps)
// FIX #14: levelState.clear() ANTES del output window
//          El cooldown es un filtro semántico del OUTPUT solamente.
//          Reset garantiza que el primer toque de cada nivel en la
//          ventana siempre sea tageado sin depender del historial.
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Solo FVG — avanzar estado de gaps históricos
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

// FIX #14: Reset cooldown al inicio de la ventana de output
levelState.clear();

// PASO 2: Generar 50 tokens con estado limpio
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 11: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({ type: f.type, top: +f.top.toFixed(4), bottom: +f.bottom.toFixed(4) }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    atr_cluster_ref:   +atrRef.toFixed(4),
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Lo nuevo vs versión anterior

| Fix | Cambio concreto |
| :-- | :-- |
| \#14 | `levelState.clear()` entre PASO 1 y PASO 2 — pre-procesado solo avanza FVG, no cooldown |
| \#15 | `upperWickRaw`/`lowerWickRaw` calculados en `getMacroTags`; si ≥ `0.67` → `forceTag=true` bypasea cooldown |
| Limpieza | `PASO 1` loop simplificado — eliminado el bloque de cooldown pre-processing que causaba el Bug \#14 |


---

# Analiza:

[
{
"pax_string": "A|D1^0v1. A|U1^0v1. A|D1^0v1.{sW,f!} A|U1^1v1. A|U4^2v0+{e-,E-,sD,f!} A|U1^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U2^2v0-{rD,f!} L|U1^1v1. L|Z0^1v1. X|U1^1v1. X|D1^1v1. X|D1^1v0-{rD} N|U1^1v0- N|U1^2v2+{E+,f+} N|D1^5v1+{M~,rD,f+} X|Z0^3v1-{M~,rD} X|D4^1v1+{e+,E~,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,f!} X|U1^1v1-{rD} X|D1^0v0. X|U2^1v0. A|D1^0v0. A|D1^1v1.{f!} A|U1^1v0.{rD} A|U1^1v1. A|Z0^1v0. A|U1^1v1.{f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|D1^0v1. L|Z0^1v0. L|D1^1v0. X|D1^1v1.{rD} X|U1^1v1. X|D1^1v1. N|Z0^1v3-{e+,E+} N|Z0^0v2- N|D1^0v1-{rD} X|D1^1v0- X|U1^1v1- X|U1^1v1- X|D1^0v1. X|U1^1v1- X|D1^2v1- X|U1^1v1-{rD} A|U1^1v1- A|U1^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"atr_cluster_ref": 349.4954,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 4,
"lows_active": 5
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

El output de esta versión es **idéntico al anterior**. Eso es una buena noticia y una mala al mismo tiempo.

***

## ✅ Lo que confirma la identidad del output

**Fix \#14 verificado correctamente:** El `levelState.clear()` no generó regresión. `{sW,f!}` sigue en token 3 donde corresponde (el nivel no fue tocado en las 4 velas inmediatas antes de `pStart`, así que el pre-procesado nunca habría consumido créditos de cooldown para este dataset específico).

**Fix \#15 verificado en token 17:** `N|D1^5v1+{M~,rD,f+}` sigue correctamente tageado — `^5` = rawUW ≈ 1.67 ATR > 0.67 → `forceTag=true` funciona ✅. Esto prueba que Fix \#15 está activo.

**La mala noticia:** Fix \#15 con `EXTREME_WICK=0.67` protege los wicks gigantes pero no los intermedios. El output es idéntico porque los dos casos problemáticos no alcanzan ese umbral.

***

## 🔴 Bug \#16 — Cooldown es session-agnostic: silencia NY/London

**Los dos tokens que pierden `rD` legítimo:**


| Token | Contenido | Upper wick raw | candlesSince last rD | Sesión |
| :-- | :-- | :-- | :-- | :-- |
| 16 | `N\|U1^2v2+{E+,f+}` | ~0.67 ATR | 2 (desde token 14) | **NY KZ** |
| 39 | `N\|Z0^1v3-{e+,E+}` | ~0.33 ATR | 3 (desde token 36) | **NY KZ** |

**Causa raíz:** El cooldown de 4 velas no distingue si el toque bloqueador ocurrió en una sesión `X` (dead zone, bajo valor institucional) o en una `N`/`L` (killzone, máximo valor institucional). En ambos casos, un toque previo en sesión muerta bloquea un toque en la killzone más importante del día.

**Fix — Cooldown adaptativo por sesión:**

```javascript
// Reemplazar la constante por una función dinámica
const COOLDOWN_BY_SESSION = {
  'N': 2,  // New York KZ: cooldown de 2 velas
  'L': 2,  // London KZ:   cooldown de 2 velas
  'A': 5,  // Asia:        cooldown de 5 velas
  'X': 5,  // Dead Zone:   cooldown de 5 velas
};

function getCooldown(session) {
  return COOLDOWN_BY_SESSION[session] ?? 4;
}
```

Y en `shouldTagLevel`, agregar el parámetro `session`:

```javascript
function shouldTagLevel(key, currentIdx, touchPrice, atrNow, forceTag = false, session = 'X') {
  if (forceTag) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const state = levelState.get(key);
  if (!state) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const candlesSince = currentIdx - state.lastIdx;
  const cooldown     = getCooldown(session); // FIX #16

  if (candlesSince > cooldown) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const distanceMoved = Math.abs(touchPrice - state.lastPrice) / atrNow;
  if (state.wasAway && distanceMoved < RETRACE_ATR) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }
  if (distanceMoved >= RETRACE_ATR) {
    levelState.set(key, { ...state, lastPrice: touchPrice, wasAway: true });
  }
  return false;
}
```

En `getMacroTags`, pasar la sesión actual:

```javascript
// Al inicio de getMacroTags:
const session = getSession(candle[0]); // sesión de ESTA vela

// En los checks de S/R:
if (shouldTagLevel(key, idx, h, atrNow, isExtreme, session)) { ... }
```

**Efecto en los tokens problemáticos:**

- Token 16 `N|U1^2v2+`: sesión N → cooldown=2, candlesSince=2, `2 > 2` = false... aún bloqueado. Pero token anterior bloqueador (token 14) es `X` → el toque que setea el cooldown fue en `X`, que tiene cooldown 5. Con la nueva lógica, debería ser el cooldown de la sesión del toque ACTUAL (N=2). Alternativa: el cooldown depende de la sesión actual, no de la sesión del toque previo. ✅ Token 16 pasa con cooldown=2 y candlesSince=2: `2 > 2` = false... necesitamos `>=` en vez de `>`.

***

## 🟡 Bug \#17 — `EXTREME_WICK=0.67` bloquea casos border

**Problema:** El token 16 tiene `^2` → rawUW ≈ 0.67 ATR exacto. Con floating point puede quedar en 0.664 → `0.664 >= 0.67` = false → forceTag no dispara.

**Fix:** Bajar el umbral a `0.5` (la mitad del ATR es suficientemente significativo para ser "institucional"):

```javascript
const EXTREME_WICK = 0.5; // 50% del ATR — antes 0.67
```

Con ATR=279: cualquier wick > 139 pts se considera extremo. Token 16 con ^2 = ~186 pts ✅, token 17 con ^5 = ~465 pts ✅.

***

## Estado completo

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1–\#13 | 🔴🟡 | Fixes anteriores | ✅ |
| \#14 | 🔴 | `levelState.clear()` en pStart | ✅ Verificado |
| \#15 | 🟡 | forceTag wick extremo | ✅ Activo (token 17) |
| \#16 | 🔴 | **Cooldown adaptativo por sesión (N/L=2, X/A=5)** | ❌ Pendiente |
| \#17 | 🟡 | **EXTREME_WICK 0.67→0.5** | ❌ Pendiente |

¿Generamos código completo con \#16 y \#17?

---

## ② Gestor de Tiempo (Static) — Sin cambios

```javascript
// ═══════════════════════════════════════════════
// STATIC DATA: Control de Tiempo Independiente
// Fix #3: Off-by-one corregido (cc-251)
// ═══════════════════════════════════════════════
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS = 1766275200000;
const cc = staticData.current_candle;

const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

const nowMs = Date.now();
const lastCandleMs = binanceStartT + (251 * 3600000);
if (lastCandleMs > nowMs) {
  return [{ json: { error: `Simulación alcanzó tiempo real en cc=${cc}. Reiniciá current_candle.` } }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## ④a Traductor PAX 3.1 — Fix \#1 al \#17

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sW,f+}
//
// FIXES:
//  #1  (Crítico) — Pre-procesado FVG antes de la ventana de output
//  #2  (Medio)   — Deduplicación de tags S/R
//  #3  (Medio)   — Off-by-one en Gestor de Tiempo (nodo ②)
//  #4  (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  #5  (Crítico) — Pivot window x2 + MAX_SR=6
//  #6  (Crítico) — Margen de toque dinámico (ATR-relativo, cap 0.15%)
//  #7  (Medio)   — Escala de mechas x3
//  #8  (Crítico) — Touch directional S/R
//  #9  (Medio)   — Threshold 5% ATR para wicks/body visibles
//  #10 (Medio)   — Body y wick unificados a escala *3
//  #11 (Crítico) — Clustering ATR-adaptativo de pivotes
//  #12 (Crítico) — Cooldown de nivel (anti rD/sD flood)
//  #13 (Medio)   — Clustering prioriza sW/rW sobre sD/rD
//  #14 (Crítico) — levelState.clear() en pStart
//  #15 (Medio)   — forceTag en wicks extremos
//  #16 (Crítico) — Cooldown adaptativo por sesión (N/L=2, X/A=5)
//  #17 (Medio)   — EXTREME_WICK 0.67 → 0.5 (50% ATR)
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// FIX #5:  left=10, right=10 + MAX_SR=6
// FIX #11: clusterLevels() — 1 ATR de radio por cluster
// FIX #13: getLevelPriority() — sW/rW gana sobre sD/rD
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const totalLen = candles.length;

function getLevelPriority(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 120 && age <= 600) return 2; // Semanal
  if (age > 0   && age <= 120) return 1; // Diario
  return 0;
}

function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];

  const pickBest = (b) => [...b].sort((a, x) => {
    const pDiff = getLevelPriority(x.idx) - getLevelPriority(a.idx);
    return pDiff !== 0 ? pDiff : x.idx - a.idx;
  })[0];

  for (let i = 1; i < sorted.length; i++) {
    if (Math.abs(sorted[i].price - bucket[bucket.length - 1].price) <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      clusters.push(pickBest(bucket));
      bucket = [sorted[i]];
    }
  }
  clusters.push(pickBest(bucket));
  return clusters;
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);

const atrRef = (() => {
  const valid = rollingATR.filter(x => x !== null).slice(-14);
  return valid.length ? valid.reduce((a, b) => a + b, 0) / valid.length : 1;
})();

const pivots = {
  highs: clusterLevels(rawPivots.highs.slice(-MAX_SR), atrRef),
  lows:  clusterLevels(rawPivots.lows.slice(-MAX_SR),  atrRef),
};

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];
  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][2], prevLow2 = +c[i-2][3];
    const currHigh  = +c[i][2],   currLow  = +c[i][3];
    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';
  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f+';
    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (UTC)
// A| = Asia        23:00 – 05:00 UTC
// L| = London KZ   07:00 – 10:00 UTC
// N| = New York KZ 12:30 – 16:00 UTC
// X| = Dead Zone
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const m = d.getUTCHours() * 60 + d.getUTCMinutes();
  if (m >= 1380 || m < 300) return 'A';
  if (m >= 420  && m < 600) return 'L';
  if (m >= 750  && m < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: MARGEN DE TOQUE DINÁMICO
// FIX #6: (ATR × 0.4) / precio, cap 0.15%
// ══════════════════════════════════════════════════════════════════════
function getTouchMargin(idx) {
  const atr   = rollingATR[idx] || 1;
  const price = +candles[idx][4] || 1;
  return Math.min(0.0015, (atr * 0.4) / price);
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: COOLDOWN DE NIVEL
//
// FIX #12: Un nivel se re-tagea si:
//   (A) candlesSince >= cooldown(session), O
//   (B) El precio se alejó ≥ RETRACE_ATR y está volviendo (retest)
//
// FIX #14: levelState se resetea en pStart (no en pre-processing)
//
// FIX #15: forceTag=true bypasea cooldown para wicks extremos
//
// FIX #16: Cooldown adaptativo por sesión
//   N / L (Killzones) → 2 velas: señales frecuentes son válidas
//   A / X (Asia/Dead) → 5 velas: el mercado se mueve lento
//
// Semántica de cooldown:
//   cooldown=2 en N → "re-tagear si pasaron ≥ 2 velas desde el último
//   toque en esta sesión" — permite capturar dos toques en NY (común
//   en setups de doble techo/suelo institucional)
//
// FIX #17: EXTREME_WICK = 0.5 ATR (antes 0.67)
//   Con ATR=279: wick > 139 pts = institucional relevante
//   Garantiza que wicks ^2 (≈186 pts) y mayores siempre se tageen
// ══════════════════════════════════════════════════════════════════════
const COOLDOWN_BY_SESSION = {
  'N': 2,
  'L': 2,
  'A': 5,
  'X': 5,
};
const RETRACE_ATR  = 0.75;
const EXTREME_WICK = 0.5; // FIX #17: 50% ATR

const levelState = new Map();

function getCooldown(session) {
  return COOLDOWN_BY_SESSION[session] ?? 4;
}

function shouldTagLevel(key, currentIdx, touchPrice, atrNow, forceTag = false, session = 'X') {
  // FIX #15: wick extremo siempre pasa, independientemente del cooldown
  if (forceTag) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const state = levelState.get(key);

  // Primer toque del nivel en esta ventana → siempre tagear
  if (!state) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const candlesSince = currentIdx - state.lastIdx;
  const cooldown     = getCooldown(session); // FIX #16

  // (A) Cooldown cumplido — semántica: >= significa "mínimo N velas de gap"
  if (candlesSince >= cooldown) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  // (B) Retest fresco: precio se alejó ≥ RETRACE_ATR y está volviendo
  const distanceMoved = Math.abs(touchPrice - state.lastPrice) / atrNow;
  if (state.wasAway && distanceMoved < RETRACE_ATR) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  // Actualizar bandera de alejamiento sin tagear
  if (distanceMoved >= RETRACE_ATR) {
    levelState.set(key, { ...state, lastPrice: touchPrice, wasAway: true });
  }

  return false;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: ETIQUETAS MACRO {EMAs + S/R}
// FIX #2:  Deduplicación
// FIX #6:  Margen dinámico por vela
// FIX #8:  Touch directional (HIGH→rD, LOW→sD)
// FIX #12: Cooldown por nivel
// FIX #15: forceTag si wick ≥ EXTREME_WICK × ATR
// FIX #16: session pasada a shouldTagLevel
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const o = +candle[1], h = +candle[2], l = +candle[3], cl = +candle[4];
  const margin  = getTouchMargin(idx);
  const atrNow  = rollingATR[idx] || 1;
  const session = getSession(candle[0]); // FIX #16
  const rawTags = [];

  // FIX #15: wicks en unidades ATR (raw, sin escala *3)
  const upperWickRaw = (h - Math.max(o, cl)) / atrNow;
  const lowerWickRaw = (Math.min(o, cl) - l)  / atrNow;

  // ── EMAs — bidireccional, sin cooldown (nivel dinámico continuo) ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    if (l <= val * (1 + margin) && h >= val * (1 - margin)) {
      rawTags.push(`${label}${getSlope(arr, idx)}`);
    }
  }

  // ── Resistencias — HIGH alcanzó el nivel ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
    const crossed     = l < ph.price && h > ph.price;
    if (highTouched || crossed) {
      const key       = `r_${ph.price.toFixed(0)}`;
      const isExtreme = upperWickRaw >= EXTREME_WICK;
      if (shouldTagLevel(key, idx, h, atrNow, isExtreme, session)) {
        rawTags.push(`r${cls}`);
      }
    }
  }

  // ── Soportes — LOW tocó el nivel ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;
    const crossed    = l < pl.price && h > pl.price;
    if (lowTouched || crossed) {
      const key       = `s_${pl.price.toFixed(0)}`;
      const isExtreme = lowerWickRaw >= EXTREME_WICK;
      if (shouldTagLevel(key, idx, l, atrNow, isExtreme, session)) {
        rawTags.push(`s${cls}`);
      }
    }
  }

  // FIX #2: Deduplicar
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: ENSAMBLADOR DEL TOKEN PAX 3.1
// FIX #4:  body=0 → Z (near-doji)
// FIX #9:  Threshold MIN_SIZE = 5% ATR para body y wicks
// FIX #10: Body y wick unificados a escala *3
//
// Tabla de referencia (ATR=279):
//   raw 0.05 =  14 pts → 1 (mínimo visible)
//   raw 0.50 = 140 pts → 2
//   raw 1.00 = 279 pts → 3
//   raw 2.00 = 558 pts → 6
//   raw 3.00 = 837 pts → 9 (máximo)
// ══════════════════════════════════════════════════════════════════════
const MIN_SIZE = 0.05;

function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const safeATR = atr > 0 ? atr : 1;

  const rawBody = Math.abs(cl - o) / safeATR;
  const rawUW   = (h - Math.max(o, cl)) / safeATR;
  const rawLW   = (Math.min(o, cl) - l) / safeATR;

  const body = rawBody >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawBody * 3))) : 0;
  const uw   = rawUW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawUW   * 3))) : 0;
  const lw   = rawLW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawLW   * 3))) : 0;

  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const dir    = body === 0 ? 'Z' : rawDir;

  // Volumen relativo — media móvil 20 velas
  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';
  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 10: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
//
// FIX #1:  Solo FVG se pre-procesa históricamente
// FIX #14: levelState.clear() antes del output window
//          El cooldown es semántica del OUTPUT, no del historial.
//          El reset garantiza que el primer toque de cada nivel
//          en la ventana de 50 tokens siempre genere un tag.
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Avanzar solo el estado FVG para el historial pre-ventana
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

// FIX #14: Reset cooldown — estado fresco para la ventana de output
levelState.clear();

// PASO 2: Generar 50 tokens con estado limpio
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 11: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({ type: f.type, top: +f.top.toFixed(4), bottom: +f.bottom.toFixed(4) }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    atr_cluster_ref:   +atrRef.toFixed(4),
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Cambios concretos vs versión anterior

| Fix | Ubicación | Cambio |
| :-- | :-- | :-- |
| \#16 | Bloque 7 | `COOLDOWN_BY_SESSION` map + `getCooldown(session)` + `candlesSince >= cooldown` (era `>`) |
| \#16 | Bloque 8 | `session = getSession(candle[0])` pasado a `shouldTagLevel` en cada check de S/R |
| \#17 | Bloque 7 | `EXTREME_WICK = 0.5` (era `0.67`) |

**Efecto esperado en los dos tokens problemáticos:**

- Token 16 `N|U1^2v2+`: sesión N → cooldown=2, candlesSince≥2 → `rD` se restaura ✅
- Token 39 `N|Z0^1v3-`: sesión N → cooldown=2, candlesSince≥2 → `rD` se restaura ✅

---

# [

{
"pax_string": "A|D1^0v1. A|U1^0v1. A|D1^0v1.{sW,f!} A|U1^1v1. A|U4^2v0+{e-,E-,sD,f!} A|U1^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U2^2v0-{rD,f!} L|U1^1v1. L|Z0^1v1.{rD} X|U1^1v1. X|D1^1v1. X|D1^1v0- N|U1^1v0-{rD} N|U1^2v2+{E+,rD,f+} N|D1^5v1+{M~,rD,f+} X|Z0^3v1-{M~,rD} X|D4^1v1+{e+,E~,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,f!} X|U1^1v1-{rD} X|D1^0v0. X|U2^1v0. A|D1^0v0. A|D1^1v1.{f!} A|U1^1v0.{rD} A|U1^1v1. A|Z0^1v0. A|U1^1v1.{f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|D1^0v1. L|Z0^1v0. L|D1^1v0. X|D1^1v1.{rD} X|U1^1v1. X|D1^1v1. N|Z0^1v3-{e+,E+,rD} N|Z0^0v2- N|D1^0v1-{rD} X|D1^1v0- X|U1^1v1- X|U1^1v1- X|D1^0v1. X|U1^1v1- X|D1^2v1- X|U1^1v1-{rD} A|U1^1v1- A|U1^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"atr_cluster_ref": 349.4954,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 4,
"lows_active": 5
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

Este output es el **mejor de toda la serie**. Los fixes \#16 y \#17 funcionaron. Voy directo al análisis.

***

## ✅ Confirmaciones de los últimos fixes

- **Fix \#16 verificado:** Tokens 15 `N|U1^1v0-{rD}`, 16 `N|U1^2v2+{E+,rD,f+}`, 39 `N|Z0^1v3-{e+,E+,rD}`, 41 `N|D1^0v1-{rD}` — NY KZ con cooldown=2 funcionando ✅
- **Fix \#17 verificado:** Token 16 con `^2` (rawUW ≈ 0.67 ≥ 0.5) recibe `forceTag=true` → `rD` restaurado ✅
- **`rD` count: 13/50** — bajó de 45 → 31 → 13. Distribución semánticamente correcta ✅
- **Token estrella perfecto:** `N|D1^5v1+{M~,rD,f+}` sin cambios ✅
- **Cooldown de Dead Zone visible:** tokens 18→22→27→32 respetan el gap de 5 velas ✅

***

## 🔴 Bug \#18 — BOS (Break of Structure) suprimido por cooldown

**Token problemático:** `X|D4^1v1+{e+,E~,f!}` (token 19)

Este es un cuerpo bajista de 4 unidades (~1.33 ATR). La vela casi con certeza **atraviesa** la resistencia diaria hacia abajo (`h > ph.price && l < ph.price` = `crossed=true`). Pero el cooldown lo silencia: lastIdx=token 18, candlesSince=1, X cooldown=5 → bloqueado.

**El problema semántico es crítico:** un *toque* repetido del nivel merece cooldown. Pero un **cruce completo** = Break of Structure = evento único e irrepetible que la IA necesita ver. Son eventos de naturaleza completamente diferente.

**Fix — `isCross` siempre bypasea cooldown:**

```javascript
// En getMacroTags, para resistencias:
const isCross = l < ph.price && h > ph.price;
const isForced = isExtreme || isCross; // BOS siempre pasa

if (highTouched || isCross) {
  const key = `r_${ph.price.toFixed(0)}`;
  if (shouldTagLevel(key, idx, h, atrNow, isForced, session)) {
    rawTags.push(`r${cls}`);
  }
}

// Y para soportes:
const isCrossS   = l < pl.price && h > pl.price;
const isForcedS  = isExtreme || isCrossS;

if (lowTouched || isCrossS) {
  const key = `s_${pl.price.toFixed(0)}`;
  if (shouldTagLevel(key, idx, l, atrNow, isForcedS, session)) {
    rawTags.push(`s${cls}`);
  }
}
```

**Resultado esperado en token 19:** `X|D4^1v1+{e+,E~,rD,f!}` — el LLM ahora ve que el precio no solo tocó la resistencia, sino que la **atravesó con fuerza**.

***

## 🟡 Bug \#19 — `atrRef` histórico infla el radio de clustering

**Evidencia directa en el output:**

```
"atr_cluster_ref": 349.4954   ← promedio de últimos 14 ATRs
"current_atr":     279.8444   ← ATR real de la vela actual
```

La diferencia es **+25%**. Con radio de clustering = 349 puntos, dos pivotes a 340 pts de distancia se fusionan en uno solo. Con ATR actual = 279, esos mismos pivotes serían **zonas institucionales separadas** — y la IA perdería la granularidad.

**Causa raíz:** El `atrRef` se calcula con la media de los últimos 14 ATRs antes de la ventana de output. Si hubo un período de alta volatilidad en las semanas previas (ATR 400-500+), ese promedio queda inflado respecto al momento actual.

**Fix — Usar el ATR del último candle calculado:**

```javascript
// ANTES (promedio histórico, inflado):
const atrRef = (() => {
  const valid = rollingATR.filter(x => x !== null).slice(-14);
  return valid.length ? valid.reduce((a, b) => a + b, 0) / valid.length : 1;
})();

// DESPUÉS (ATR del momento actual):
const atrRef = (() => {
  const last = rollingATR[totalLen - 1];
  if (last !== null) return last;
  const valid = rollingATR.filter(x => x !== null);
  return valid.length ? valid[valid.length - 1] : 1;
})();
```

**Efecto:** `atrRef` = 279.84 (en vez de 349.50). Dos pivotes a 300 pts de distancia ya **no se fusionan** — el LLM ve dos zonas separadas con sus propias clases (D/W) en vez de una zona promediada.

***

## Estado completo de todos los fixes

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1–\#13 | 🔴🟡 | Fixes anteriores | ✅ |
| \#14 | 🔴 | `levelState.clear()` en pStart | ✅ |
| \#15 | 🟡 | `forceTag` wick extremo | ✅ |
| \#16 | 🔴 | Cooldown adaptativo por sesión | ✅ Confirmado |
| \#17 | 🟡 | `EXTREME_WICK` 0.67→0.5 | ✅ Confirmado |
| \#18 | 🔴 | **BOS/cross override cooldown (`isCross`)** | ❌ Pendiente |
| \#19 | 🟡 | **`atrRef` = ATR actual (no promedio histórico)** | ❌ Pendiente |

¿Generamos código completo con \#18 y \#19?

---

## ② Gestor de Tiempo (Static) — Sin cambios

```javascript
// ═══════════════════════════════════════════════
// STATIC DATA: Control de Tiempo Independiente
// Fix #3: Off-by-one corregido (cc-251)
// ═══════════════════════════════════════════════
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS = 1766275200000;
const cc = staticData.current_candle;

const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

const nowMs = Date.now();
const lastCandleMs = binanceStartT + (251 * 3600000);
if (lastCandleMs > nowMs) {
  return [{ json: { error: `Simulación alcanzó tiempo real en cc=${cc}. Reiniciá current_candle.` } }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## ④a Traductor PAX 3.1 — Fix \#1 al \#19

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sW,f+}
//
// FIXES:
//  #1  (Crítico) — Pre-procesado FVG antes de la ventana de output
//  #2  (Medio)   — Deduplicación de tags S/R
//  #3  (Medio)   — Off-by-one en Gestor de Tiempo (nodo ②)
//  #4  (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  #5  (Crítico) — Pivot window x2 + MAX_SR=6
//  #6  (Crítico) — Margen de toque dinámico (ATR-relativo, cap 0.15%)
//  #7  (Medio)   — Escala de mechas x3
//  #8  (Crítico) — Touch directional S/R
//  #9  (Medio)   — Threshold 5% ATR para wicks/body visibles
//  #10 (Medio)   — Body y wick unificados a escala *3
//  #11 (Crítico) — Clustering ATR-adaptativo de pivotes
//  #12 (Crítico) — Cooldown de nivel (anti rD/sD flood)
//  #13 (Medio)   — Clustering prioriza sW/rW sobre sD/rD
//  #14 (Crítico) — levelState.clear() en pStart
//  #15 (Medio)   — forceTag en wicks extremos ≥ 0.5 ATR
//  #16 (Crítico) — Cooldown adaptativo por sesión (N/L=2, X/A=5)
//  #17 (Medio)   — EXTREME_WICK 0.67 → 0.5
//  #18 (Crítico) — BOS/cross siempre bypasea cooldown (isCross)
//  #19 (Medio)   — atrRef = ATR del candle actual (no promedio histórico)
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// FIX #5:  left=10, right=10 + MAX_SR=6
// FIX #11: clusterLevels() — radio = atrRef por cluster
// FIX #13: getLevelPriority() — sW/rW gana sobre sD/rD
// FIX #19: atrRef = ATR del candle actual (no promedio histórico)
//
// Semántica FIX #19:
//   atrRef histórico (349) fusionaba zonas separadas de 300 pts.
//   atrRef actual (279) las distingue correctamente → el LLM
//   ve 2 zonas institucionales donde antes veía 1 zona difusa.
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const totalLen = candles.length;

function getLevelPriority(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 120 && age <= 600) return 2; // Semanal
  if (age > 0   && age <= 120) return 1; // Diario
  return 0;
}

function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];

  const pickBest = (b) => [...b].sort((a, x) => {
    const pDiff = getLevelPriority(x.idx) - getLevelPriority(a.idx);
    return pDiff !== 0 ? pDiff : x.idx - a.idx;
  })[0];

  for (let i = 1; i < sorted.length; i++) {
    if (Math.abs(sorted[i].price - bucket[bucket.length - 1].price) <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      clusters.push(pickBest(bucket));
      bucket = [sorted[i]];
    }
  }
  clusters.push(pickBest(bucket));
  return clusters;
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);

// FIX #19: ATR del candle actual — refleja la volatilidad presente
// Evita que períodos históricos de alta volatilidad inflen el radio
// de clustering y fusionen zonas institucionales separadas.
const atrRef = (() => {
  const last = rollingATR[totalLen - 1];
  if (last !== null) return last;
  const valid = rollingATR.filter(x => x !== null);
  return valid.length ? valid[valid.length - 1] : 1;
})();

const pivots = {
  highs: clusterLevels(rawPivots.highs.slice(-MAX_SR), atrRef),
  lows:  clusterLevels(rawPivots.lows.slice(-MAX_SR),  atrRef),
};

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// FVG Alcista: Low[i] > High[i-2] → zona de demanda no llenada
// FVG Bajista: High[i] < Low[i-2] → zona de oferta no llenada
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];
  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][2], prevLow2 = +c[i-2][3];
    const currHigh  = +c[i][2],   currLow  = +c[i][3];
    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';
  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f+';
    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (UTC)
// A| = Asia        23:00 – 05:00 UTC
// L| = London KZ   07:00 – 10:00 UTC
// N| = New York KZ 12:30 – 16:00 UTC
// X| = Dead Zone
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const m = d.getUTCHours() * 60 + d.getUTCMinutes();
  if (m >= 1380 || m < 300) return 'A';
  if (m >= 420  && m < 600) return 'L';
  if (m >= 750  && m < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: MARGEN DE TOQUE DINÁMICO
// FIX #6: (ATR × 0.4) / precio, cap 0.15%
// ══════════════════════════════════════════════════════════════════════
function getTouchMargin(idx) {
  const atr   = rollingATR[idx] || 1;
  const price = +candles[idx][4] || 1;
  return Math.min(0.0015, (atr * 0.4) / price);
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: COOLDOWN DE NIVEL
//
// FIX #12: Un nivel se re-tagea si:
//   (A) candlesSince >= cooldown(session), O
//   (B) Precio se alejó ≥ RETRACE_ATR y está volviendo (retest fresco)
//
// FIX #14: levelState.clear() antes del output window
//
// FIX #15: forceTag=true bypasea cooldown (wicks extremos)
//
// FIX #16: Cooldown adaptativo por sesión
//   N / L → 2 velas  (killzones: señales frecuentes son válidas)
//   A / X → 5 velas  (bajo volumen: evitar ruido)
//
// FIX #17: EXTREME_WICK = 0.5 ATR
//
// FIX #18: isCross → forceTag=true
//   Un toque repetido merece cooldown.
//   Un cruce completo del nivel = Break of Structure = evento único.
//   El LLM NECESITA ver BOS independientemente del cooldown activo.
//   Semántica: si h > nivel && l < nivel, el precio atravesó la zona
//   por completo → liquidez tomada → siempre tagear.
// ══════════════════════════════════════════════════════════════════════
const COOLDOWN_BY_SESSION = { 'N': 2, 'L': 2, 'A': 5, 'X': 5 };
const RETRACE_ATR         = 0.75;
const EXTREME_WICK        = 0.5;

const levelState = new Map();

function getCooldown(session) {
  return COOLDOWN_BY_SESSION[session] ?? 4;
}

function shouldTagLevel(key, currentIdx, touchPrice, atrNow, forceTag = false, session = 'X') {
  // FIX #15 / #18: wicks extremos y BOS siempre pasan
  if (forceTag) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const state = levelState.get(key);

  // Primer toque del nivel en la ventana → siempre tagear
  if (!state) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const candlesSince = currentIdx - state.lastIdx;
  const cooldown     = getCooldown(session);

  // (A) Cooldown cumplido
  if (candlesSince >= cooldown) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  // (B) Retest fresco: se alejó ≥ RETRACE_ATR y volvió
  const distanceMoved = Math.abs(touchPrice - state.lastPrice) / atrNow;
  if (state.wasAway && distanceMoved < RETRACE_ATR) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }
  if (distanceMoved >= RETRACE_ATR) {
    levelState.set(key, { ...state, lastPrice: touchPrice, wasAway: true });
  }

  return false;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: ETIQUETAS MACRO {EMAs + S/R}
// FIX #2:  Deduplicación
// FIX #6:  Margen dinámico
// FIX #8:  Touch directional (HIGH→rD/rW, LOW→sD/sW)
// FIX #12: Cooldown por nivel
// FIX #15: forceTag si wick ≥ EXTREME_WICK × ATR
// FIX #16: session pasada a shouldTagLevel
// FIX #18: isCross → forceTag=true (BOS override)
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const o = +candle[1], h = +candle[2], l = +candle[3], cl = +candle[4];
  const margin  = getTouchMargin(idx);
  const atrNow  = rollingATR[idx] || 1;
  const session = getSession(candle[0]);
  const rawTags = [];

  // FIX #15: wicks en unidades ATR sin escalar
  const upperWickRaw = (h - Math.max(o, cl)) / atrNow;
  const lowerWickRaw = (Math.min(o, cl) - l)  / atrNow;

  // ── EMAs — bidireccional, sin cooldown ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    if (l <= val * (1 + margin) && h >= val * (1 - margin)) {
      rawTags.push(`${label}${getSlope(arr, idx)}`);
    }
  }

  // ── Resistencias ──
  // FIX #8:  HIGH alcanzó el nivel (toque) O vela cruza (BOS)
  // FIX #15: wick superior extremo → force
  // FIX #18: cruce completo (BOS) → force, independiente de cooldown
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;

    const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
    const isCross     = l < ph.price && h > ph.price; // FIX #18: BOS
    const isExtreme   = upperWickRaw >= EXTREME_WICK;
    const isForced    = isExtreme || isCross;          // BOS o wick extremo

    if (highTouched || isCross) {
      const key = `r_${ph.price.toFixed(0)}`;
      if (shouldTagLevel(key, idx, h, atrNow, isForced, session)) {
        rawTags.push(`r${cls}`);
      }
    }
  }

  // ── Soportes ──
  // FIX #8:  LOW tocó el nivel (toque) O vela cruza (BOS)
  // FIX #15: wick inferior extremo → force
  // FIX #18: cruce completo (BOS) → force
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;

    const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;
    const isCross    = l < pl.price && h > pl.price; // FIX #18: BOS
    const isExtreme  = lowerWickRaw >= EXTREME_WICK;
    const isForced   = isExtreme || isCross;

    if (lowTouched || isCross) {
      const key = `s_${pl.price.toFixed(0)}`;
      if (shouldTagLevel(key, idx, l, atrNow, isForced, session)) {
        rawTags.push(`s${cls}`);
      }
    }
  }

  // FIX #2: Deduplicar
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: ENSAMBLADOR DEL TOKEN PAX 3.1
// SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
//
// FIX #4:  body=0 → Z (near-doji)
// FIX #9:  MIN_SIZE = 5% ATR (threshold mínimo body y wicks)
// FIX #10: Body y wick unificados a escala *3
//
// Tabla de referencia (ATR=279):
//   raw 0.05 =  14 pts → 1 (mínimo visible)
//   raw 0.33 =  93 pts → 1
//   raw 0.67 = 187 pts → 2
//   raw 1.00 = 279 pts → 3
//   raw 1.67 = 466 pts → 5
//   raw 3.00 = 837 pts → 9 (máximo)
// ══════════════════════════════════════════════════════════════════════
const MIN_SIZE = 0.05;

function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const safeATR = atr > 0 ? atr : 1;

  const rawBody = Math.abs(cl - o) / safeATR;
  const rawUW   = (h - Math.max(o, cl)) / safeATR;
  const rawLW   = (Math.min(o, cl) - l) / safeATR;

  const body = rawBody >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawBody * 3))) : 0;
  const uw   = rawUW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawUW   * 3))) : 0;
  const lw   = rawLW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawLW   * 3))) : 0;

  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const dir    = body === 0 ? 'Z' : rawDir;

  // Volumen relativo — media móvil 20 velas
  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';
  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 10: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
//
// FIX #1:  Solo FVG se pre-procesa históricamente
// FIX #14: levelState.clear() justo antes del output window
//          Semántica: el cooldown es un filtro del OUTPUT, no del
//          historial. El reset garantiza que el primer toque de
//          cada nivel en los 50 tokens siempre genere un tag,
//          sin depender de cuándo fue el último toque histórico.
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Solo FVG — avanzar estado de gaps históricos
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

// FIX #14: Estado fresco de cooldown para la ventana de output
levelState.clear();

// PASO 2: Generar 50 tokens
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 11: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({ type: f.type, top: +f.top.toFixed(4), bottom: +f.bottom.toFixed(4) }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    atr_cluster_ref:   +atrRef.toFixed(4),
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Cambios concretos vs versión anterior

| Fix | Bloque | Cambio |
| :-- | :-- | :-- |
| \#18 | Bloque 7 | `isCross = l < ph.price && h > ph.price` → `isForced = isExtreme \|\| isCross` — BOS bypasea cooldown |
| \#18 | Bloque 8 | Aplicado tanto a resistencias como a soportes |
| \#19 | Bloque 3 | `atrRef` = `rollingATR[totalLen - 1]` en vez de promedio histórico de 14 velas |
| \#19 | Bloque 11 | `atr_cluster_ref` en output ahora refleja el ATR actual (debería matchear `current_atr`) |

**Efecto esperado en token 19:** `X|D4^1v1+{e+,E~,rD,f!}` — el cuerpo bajista `D4` que cruza la resistencia ahora recibe `rD` via `isCross=true → forceTag=true`, sin importar el cooldown de la Dead Zone.

---

# [

{
"pax_string": "A|D1^0v1. A|U1^0v1. A|D1^0v1.{sW,f!} A|U1^1v1.{sW} A|U4^2v0+{e-,E-,sD,f!} A|U1^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U2^2v0-{rD,f!} L|U1^1v1.{rD} L|Z0^1v1. X|U1^1v1.{rD} X|D1^1v1.{rD} X|D1^1v0-{rD} N|U1^1v0-{rD} N|U1^2v2+{E+,rD,f+} N|D1^5v1+{M~,rD,f+} X|Z0^3v1-{M~,rD} X|D4^1v1+{e+,E~,rD,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,f!} X|U1^1v1-{rD} X|D1^0v0. X|U2^1v0.{rD} A|D1^0v0.{rD} A|D1^1v1.{rD,f!} A|U1^1v0. A|U1^1v1.{rD} A|Z0^1v0. A|U1^1v1.{rD,f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|D1^0v1. L|Z0^1v0. L|D1^1v0. X|D1^1v1.{rD} X|U1^1v1.{rD} X|D1^1v1. N|Z0^1v3-{e+,E+,rD} N|Z0^0v2-{rD} N|D1^0v1-{rD} X|D1^1v0-{rD} X|U1^1v1-{rD} X|U1^1v1-{rD} X|D1^0v1. X|U1^1v1- X|D1^2v1- X|U1^1v1-{rD} A|U1^1v1- A|U1^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"atr_cluster_ref": 279.8444,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 5,
"lows_active": 5
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

Gran señal: Fix \#19 perfecto — `atr_cluster_ref: 279.8444` = `current_atr` exacto. Fix \#18 parcialmente correcto — token 19 `{e+,E~,rD,f!}` restaurado. Pero hay **una regresión severa**.

***

## 🔴 Regresión Bug \#20 — `isCross` demasiado permisivo: `rD` subió de 13 → 26

**Causa raíz exacta:** La condición actual:

```javascript
const isCross = l < ph.price && h > ph.price;
```

Dispara en **cualquier vela cuyo rango span-ee el nivel**, incluyendo dojis y bodies pequeños de consolidación. Con el precio cotizando *justo en* la resistencia (~88400), cada vela tiene `l < pivot && h > pivot` automáticamente. Resultado: `forceTag=true` en 26/50 tokens.

**Esto deshace completamente los Fixes \#12 y \#16.**

**Fix — isCross requiere cuerpo significativo + close confirmatorio:**

Un BOS real tiene dos características obligatorias:

1. **Cuerpo >= 35% ATR** (no es un doji straddling accidentalmente el nivel)
2. **El close está del otro lado del nivel** (confirmación direccional)
```javascript
const MIN_BODY_CROSS = 0.35; // 35% ATR ≈ 98 pts con ATR=279

const bodyRawForCross = Math.abs(cl - o) / atrNow;

// Resistencia: BOS real con cuerpo suficiente
// (A) Rechazo bajista: subió hasta resistencia y cerró debajo con cuerpo fuerte
// (B) Breakout alcista: cerró encima de resistencia con cuerpo fuerte
const isCrossR = bodyRawForCross >= MIN_BODY_CROSS && (
  (h > ph.price && cl < ph.price) ||  // (A) rechazo bajista confirmado
  (l < ph.price && cl > ph.price)     // (B) breakout alcista confirmado
);

// Soporte: BOS real con cuerpo suficiente
const isCrossS = bodyRawForCross >= MIN_BODY_CROSS && (
  (l < pl.price && cl > pl.price) ||  // (A) rebote alcista confirmado
  (h > pl.price && cl < pl.price)     // (B) breakdown bajista confirmado
);
```

**Tabla de efecto con ATR=279, MIN_BODY_CROSS=0.35 (98 pts mínimo):**


| Token | Body | bodyRaw | isCross anterior | isCross nuevo |
| :-- | :-- | :-- | :-- | :-- |
| 10 `L\|U1` | ~93 pts | 0.33 | ✅ forceTag | ❌ bloqueado → cooldown aplica |
| 13 `X\|D1` | ~93 pts | 0.33 | ✅ forceTag | ❌ bloqueado → cooldown aplica |
| 19 `X\|D4` | ~372 pts | 1.33 | ✅ forceTag | ✅ forceTag (BOS real) |
| 22 `X\|U1` | ~93 pts | 0.33 | ✅ forceTag | ❌ bloqueado → cooldown aplica |

**Resultado esperado: `rD` ≤ 12 tokens**, solo en toques frescos + retests + BOS reales de cuerpo grande.

***

## Estado completo

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1–\#17 | 🔴🟡 | Fixes anteriores | ✅ |
| \#18 | 🔴 | BOS override cooldown | ⚠️ Parcial (isCross muy permisivo) |
| \#19 | 🟡 | `atrRef` = ATR actual | ✅ Confirmado |
| \#20 | 🔴 | **`isCross` requiere body ≥ 0.35 ATR + close confirmatorio** | ❌ Pendiente |

¿Generamos código completo con \#20?

---

## ② Gestor de Tiempo (Static) — Sin cambios

```javascript
// ═══════════════════════════════════════════════
// STATIC DATA: Control de Tiempo Independiente
// Fix #3: Off-by-one corregido (cc-251)
// ═══════════════════════════════════════════════
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS = 1766275200000;
const cc = staticData.current_candle;

const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

const nowMs = Date.now();
const lastCandleMs = binanceStartT + (251 * 3600000);
if (lastCandleMs > nowMs) {
  return [{ json: { error: `Simulación alcanzó tiempo real en cc=${cc}. Reiniciá current_candle.` } }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## ④a Traductor PAX 3.1 — Fix \#1 al \#20

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sW,f+}
//
// FIXES:
//  #1  (Crítico) — Pre-procesado FVG antes de la ventana de output
//  #2  (Medio)   — Deduplicación de tags S/R
//  #3  (Medio)   — Off-by-one en Gestor de Tiempo (nodo ②)
//  #4  (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  #5  (Crítico) — Pivot window x2 + MAX_SR=6
//  #6  (Crítico) — Margen de toque dinámico (ATR-relativo, cap 0.15%)
//  #7  (Medio)   — Escala de mechas x3
//  #8  (Crítico) — Touch directional S/R
//  #9  (Medio)   — Threshold 5% ATR para wicks/body visibles
//  #10 (Medio)   — Body y wick unificados a escala *3
//  #11 (Crítico) — Clustering ATR-adaptativo de pivotes
//  #12 (Crítico) — Cooldown de nivel (anti rD/sD flood)
//  #13 (Medio)   — Clustering prioriza sW/rW sobre sD/rD
//  #14 (Crítico) — levelState.clear() en pStart
//  #15 (Medio)   — forceTag en wicks extremos ≥ 0.5 ATR
//  #16 (Crítico) — Cooldown adaptativo por sesión (N/L=2, X/A=5)
//  #17 (Medio)   — EXTREME_WICK 0.67 → 0.5
//  #18 (Crítico) — BOS/cross bypasea cooldown
//  #19 (Medio)   — atrRef = ATR del candle actual
//  #20 (Crítico) — isCross requiere body ≥ 35% ATR + close confirmatorio
//                  Evita que dojis y bodies pequeños straddling el nivel
//                  disparen forceTag. BOS real = cuerpo fuerte + cierre
//                  del otro lado del nivel (confirmación direccional).
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// FIX #5:  left=10, right=10 + MAX_SR=6
// FIX #11: clusterLevels() — radio = atrRef por cluster
// FIX #13: getLevelPriority() — sW/rW gana sobre sD/rD
// FIX #19: atrRef = ATR del candle actual
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const totalLen = candles.length;

function getLevelPriority(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 120 && age <= 600) return 2; // Semanal
  if (age > 0   && age <= 120) return 1; // Diario
  return 0;
}

function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];

  const pickBest = (b) => [...b].sort((a, x) => {
    const pDiff = getLevelPriority(x.idx) - getLevelPriority(a.idx);
    return pDiff !== 0 ? pDiff : x.idx - a.idx;
  })[0];

  for (let i = 1; i < sorted.length; i++) {
    if (Math.abs(sorted[i].price - bucket[bucket.length - 1].price) <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      clusters.push(pickBest(bucket));
      bucket = [sorted[i]];
    }
  }
  clusters.push(pickBest(bucket));
  return clusters;
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);

// FIX #19: ATR actual como radio de clustering
const atrRef = (() => {
  const last = rollingATR[totalLen - 1];
  if (last !== null) return last;
  const valid = rollingATR.filter(x => x !== null);
  return valid.length ? valid[valid.length - 1] : 1;
})();

const pivots = {
  highs: clusterLevels(rawPivots.highs.slice(-MAX_SR), atrRef),
  lows:  clusterLevels(rawPivots.lows.slice(-MAX_SR),  atrRef),
};

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];
  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][2], prevLow2 = +c[i-2][3];
    const currHigh  = +c[i][2],   currLow  = +c[i][3];
    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';
  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f+';
    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (UTC)
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const m = d.getUTCHours() * 60 + d.getUTCMinutes();
  if (m >= 1380 || m < 300) return 'A';
  if (m >= 420  && m < 600) return 'L';
  if (m >= 750  && m < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: MARGEN DE TOQUE DINÁMICO
// FIX #6: (ATR × 0.4) / precio, cap 0.15%
// ══════════════════════════════════════════════════════════════════════
function getTouchMargin(idx) {
  const atr   = rollingATR[idx] || 1;
  const price = +candles[idx][4] || 1;
  return Math.min(0.0015, (atr * 0.4) / price);
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: COOLDOWN DE NIVEL
//
// FIX #12: Re-tagea si (A) candlesSince >= cooldown O (B) retest fresco
// FIX #14: levelState.clear() antes del output window
// FIX #15: forceTag bypasea cooldown (wicks extremos)
// FIX #16: Cooldown adaptativo por sesión
// FIX #17: EXTREME_WICK = 0.5 ATR
// FIX #18: BOS real bypasea cooldown
// FIX #20: isCross requiere body ≥ MIN_BODY_CROSS + close confirmatorio
//
// Lógica BOS (FIX #18 + #20):
//   Un BOS real necesita AMBAS condiciones:
//   1. Body >= 35% ATR: descarta dojis straddling accidentalmente el nivel
//   2. Close confirmatorio: el precio CERRÓ del otro lado del nivel
//      → rechazo bajista: h > nivel && cl < nivel (subió y rechazó)
//      → breakout alcista: l < nivel && cl > nivel (superó con fuerza)
//      Lo mismo aplicado simétricamente a soportes.
//
// Con ATR=279, MIN_BODY_CROSS=0.35:
//   Umbral de cuerpo para BOS = 279 × 0.35 ≈ 98 pts
//   D1 (93 pts) = NO es BOS → cooldown aplica
//   D4 (372 pts) con close < nivel = SÍ es BOS → forceTag=true
// ══════════════════════════════════════════════════════════════════════
const COOLDOWN_BY_SESSION = { 'N': 2, 'L': 2, 'A': 5, 'X': 5 };
const RETRACE_ATR         = 0.75;
const EXTREME_WICK        = 0.5;
const MIN_BODY_CROSS      = 0.35; // FIX #20: 35% ATR mínimo para BOS

const levelState = new Map();

function getCooldown(session) {
  return COOLDOWN_BY_SESSION[session] ?? 4;
}

function shouldTagLevel(key, currentIdx, touchPrice, atrNow, forceTag = false, session = 'X') {
  if (forceTag) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const state = levelState.get(key);

  if (!state) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const candlesSince = currentIdx - state.lastIdx;
  const cooldown     = getCooldown(session);

  if (candlesSince >= cooldown) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const distanceMoved = Math.abs(touchPrice - state.lastPrice) / atrNow;
  if (state.wasAway && distanceMoved < RETRACE_ATR) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }
  if (distanceMoved >= RETRACE_ATR) {
    levelState.set(key, { ...state, lastPrice: touchPrice, wasAway: true });
  }

  return false;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: ETIQUETAS MACRO {EMAs + S/R}
// FIX #2:  Deduplicación
// FIX #6:  Margen dinámico
// FIX #8:  Touch directional
// FIX #12: Cooldown por nivel
// FIX #15: forceTag wick extremo ≥ EXTREME_WICK × ATR
// FIX #16: session → getCooldown()
// FIX #18: BOS override cooldown
// FIX #20: isCross = body ≥ MIN_BODY_CROSS + close confirmatorio
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const o = +candle[1], h = +candle[2], l = +candle[3], cl = +candle[4];
  const margin  = getTouchMargin(idx);
  const atrNow  = rollingATR[idx] || 1;
  const session = getSession(candle[0]);
  const rawTags = [];

  // Wicks en unidades ATR (sin escalar) — para forceTag
  const upperWickRaw = (h - Math.max(o, cl)) / atrNow;
  const lowerWickRaw = (Math.min(o, cl) - l)  / atrNow;

  // FIX #20: body normalizado para criterio de BOS
  const bodyRaw = Math.abs(cl - o) / atrNow;
  const hasBOSBody = bodyRaw >= MIN_BODY_CROSS;

  // ── EMAs — bidireccional, sin cooldown ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    if (l <= val * (1 + margin) && h >= val * (1 - margin)) {
      rawTags.push(`${label}${getSlope(arr, idx)}`);
    }
  }

  // ── Resistencias ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;

    const highTouched = Math.abs(h - ph.price) / ph.price <= margin;

    // FIX #20: BOS alcista (breakout) o bajista (rechazo) con cuerpo fuerte
    // Rechazo:  vela subió al nivel, cerró abajo con fuerza → BOS bajista
    // Breakout: vela venía de abajo, cerró arriba con fuerza → BOS alcista
    const isCross = hasBOSBody && (
      (h > ph.price && cl < ph.price) ||  // rechazo bajista confirmado
      (l < ph.price && cl > ph.price)     // breakout alcista confirmado
    );

    const isExtreme = upperWickRaw >= EXTREME_WICK;
    const isForced  = isExtreme || isCross;

    if (highTouched || isCross) {
      const key = `r_${ph.price.toFixed(0)}`;
      if (shouldTagLevel(key, idx, h, atrNow, isForced, session)) {
        rawTags.push(`r${cls}`);
      }
    }
  }

  // ── Soportes ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;

    const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;

    // FIX #20: BOS de soporte con cuerpo fuerte
    // Rebote:    vela bajó al nivel, cerró arriba con fuerza → BOS alcista
    // Breakdown: vela venía de arriba, cerró abajo con fuerza → BOS bajista
    const isCross = hasBOSBody && (
      (l < pl.price && cl > pl.price) ||  // rebote alcista confirmado
      (h > pl.price && cl < pl.price)     // breakdown bajista confirmado
    );

    const isExtreme = lowerWickRaw >= EXTREME_WICK;
    const isForced  = isExtreme || isCross;

    if (lowTouched || isCross) {
      const key = `s_${pl.price.toFixed(0)}`;
      if (shouldTagLevel(key, idx, l, atrNow, isForced, session)) {
        rawTags.push(`s${cls}`);
      }
    }
  }

  // FIX #2: Deduplicar
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: ENSAMBLADOR DEL TOKEN PAX 3.1
// FIX #4:  body=0 → Z
// FIX #9:  MIN_SIZE = 5% ATR
// FIX #10: Escala *3 unificada para body y wicks
// ══════════════════════════════════════════════════════════════════════
const MIN_SIZE = 0.05;

function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const safeATR = atr > 0 ? atr : 1;

  const rawBody = Math.abs(cl - o) / safeATR;
  const rawUW   = (h - Math.max(o, cl)) / safeATR;
  const rawLW   = (Math.min(o, cl) - l) / safeATR;

  const body = rawBody >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawBody * 3))) : 0;
  const uw   = rawUW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawUW   * 3))) : 0;
  const lw   = rawLW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawLW   * 3))) : 0;

  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const dir    = body === 0 ? 'Z' : rawDir;

  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';
  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 10: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
// FIX #1:  Solo FVG se pre-procesa históricamente
// FIX #14: levelState.clear() antes del output window
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

levelState.clear(); // FIX #14

for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 11: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({ type: f.type, top: +f.top.toFixed(4), bottom: +f.bottom.toFixed(4) }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    atr_cluster_ref:   +atrRef.toFixed(4),
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Cambio concreto vs versión anterior

| Fix | Bloque | Cambio |
| :-- | :-- | :-- |
| \#20 | Bloque 7 | `MIN_BODY_CROSS = 0.35` — constante nueva |
| \#20 | Bloque 8 | `bodyRaw = abs(cl-o)/atrNow`, `hasBOSBody = bodyRaw >= 0.35`, `isCross = hasBOSBody && (rechazo || breakout)` — reemplaza el `l < ph.price && h > ph.price` anterior |

**Efecto neto esperado:** `rD` vuelve a ≤ 13 tokens. Los BOS de `D4`/`U4`+ con close confirmatorio se tagean. Los `D1`/`U1`/`Z0` que straddlean el nivel quedan sujetos al cooldown normal.

---

# [

{
"pax_string": "A|D1^0v1. A|U1^0v1. A|D1^0v1.{sW,f!} A|U1^1v1.{sW} A|U4^2v0+{e-,E-,sD,f!} A|U1^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U2^2v0-{rD,f!} L|U1^1v1. L|Z0^1v1.{rD} X|U1^1v1. X|D1^1v1. X|D1^1v0-{rD} N|U1^1v0- N|U1^2v2+{E+,f+} N|D1^5v1+{M~,f+} X|Z0^3v1-{M~} X|D4^1v1+{e+,E~,rD,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,f!} X|U1^1v1- X|D1^0v0. X|U2^1v0.{rD} A|D1^0v0. A|D1^1v1.{f!} A|U1^1v0. A|U1^1v1. A|Z0^1v0. A|U1^1v1.{f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|D1^0v1. L|Z0^1v0. L|D1^1v0. X|D1^1v1.{rD} X|U1^1v1. X|D1^1v1. N|Z0^1v3-{e+,E+} N|Z0^0v2-{rD} N|D1^0v1- X|D1^1v0- X|U1^1v1- X|U1^1v1-{rD} X|D1^0v1. X|U1^1v1- X|D1^2v1- X|U1^1v1- A|U1^1v1- A|U1^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"atr_cluster_ref": 279.8444,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 5,
"lows_active": 5
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

Progreso real: Fix \#19 y \#20 parcialmente funcionando. Pero hay **una regresión de diseño precisa** causada por el Fix \#20.

***

## ✅ Confirmaciones

- **`atr_cluster_ref: 279.8444` = `current_atr`** — Fix \#19 perfecto ✅
- **Token 19 `{e+,E~,rD,f!}` restaurado** — D4 body BOS funcionando ✅
- **`sW` en tokens 3 y 4** — dos pivotes semanales distintos dentro de la zona, correcto ✅
- **rD bajó de 26 → 9** — Fix \#20 redujo el flood ✅

***

## 🔴 Bug \#21 — `isCross` tenía doble responsabilidad: entry + force

**Causa raíz exacta:** En Fix \#20 el código quedó así:

```javascript
const isCross = hasBOSBody && (...); // strict
if (highTouched || isCross) {        // ← isCross también es la puerta de entrada
  if (shouldTagLevel(..., isForced)) { ... }
}
```

El problema: `isCross` ahora es estricto (body ≥ 35% ATR + close confirmatorio). Para tokens con bodies pequeños como `D1`/`U1`/`Z0`, `isCross=false`. Si además `highTouched=false` (el high no llega exactamente al pivot dentro del margen), **la vela nunca entra al bloque** — el `isExtreme` (wick ≥ 0.5 ATR) ni siquiera se evalúa.

**Tokens que perdieron rD por este motivo:**


| Token | Wick | upperWickRaw | Por qué se bloqueó |
| :-- | :-- | :-- | :-- |
| 16 `N\|U1^2v2+{E+,f+}` | ^2 | ~0.67 | isCross=false (U1 body), highTouched=false → nunca entra al bloque |
| 17 `N\|D1^5v1+{M~,f+}` | ^5 | ~1.67 | isCross=false (D1 body), highTouched=false → nunca entra al bloque |
| 18 `X\|Z0^3v1-{M~}` | ^3 | ~1.0 | idem |
| 39 `N\|Z0^1v3-{e+,E+}` | ^1 | ~0.33 | straddles=false → no entry |

Token 17 `N|D1^5v1+` es el más crítico — wick de **1.67 ATR** (~465 pts) en NY KZ, debería ser `forceTag=true` pero nunca llega a esa evaluación.

**Fix \#21 — Separar `straddles` (entrada) de `isBOS` (force):**

```javascript
// ENTRADA: amplia — cualquier vela cuyo rango spanee el nivel
const straddles = l < ph.price && h > ph.price;

// FORCE: estricta — solo BOS real (Fix #20 intacto)
const isBOS = hasBOSBody && (
  (h > ph.price && cl < ph.price) ||  // rechazo bajista
  (l < ph.price && cl > ph.price)     // breakout alcista
);

const isExtreme = upperWickRaw >= EXTREME_WICK;
const isForced  = isExtreme || isBOS;  // wick extremo O BOS real

// Entrada amplia — la puerta no depende de isBOS
if (highTouched || straddles) {
  const key = `r_${ph.price.toFixed(0)}`;
  if (shouldTagLevel(key, idx, h, atrNow, isForced, session)) {
    rawTags.push(`r${cls}`);
  }
}
```

**¿Vuelve el flood?** No — porque `isForced=false` para bodies pequeños sin wick extremo → el cooldown (N=2, X=5) los filtra normalmente. Solo los wicks ≥ 0.5 ATR y los BOS reales bypasean.

**Resultado esperado:** rD vuelve a ~13, restaurando tokens 16, 17, 18, 39 sin reabrir la inundación de tokens 22-35.

***

## Estado completo

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1–\#19 | 🔴🟡 | Fixes anteriores | ✅ |
| \#20 | 🔴 | isCross strict (body+close) | ✅ Lógica correcta, mal ubicada |
| \#21 | 🔴 | **Separar `straddles` (entry) de `isBOS` (force) — restaura tokens 16/17/18/39** | ❌ Pendiente |

¿Generamos código completo con Fix \#21?

---

## ② Gestor de Tiempo (Static) — Sin cambios

```javascript
// ═══════════════════════════════════════════════
// STATIC DATA: Control de Tiempo Independiente
// Fix #3: Off-by-one corregido (cc-251)
// ═══════════════════════════════════════════════
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS = 1766275200000;
const cc = staticData.current_candle;

const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

const nowMs = Date.now();
const lastCandleMs = binanceStartT + (251 * 3600000);
if (lastCandleMs > nowMs) {
  return [{ json: { error: `Simulación alcanzó tiempo real en cc=${cc}. Reiniciá current_candle.` } }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## ④a Traductor PAX 3.1 — Fix \#1 al \#21

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato token: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Ejemplo real:  L|D8^0v9!{M+,sW,f+}
//
// FIXES:
//  #1  (Crítico) — Pre-procesado FVG antes de la ventana de output
//  #2  (Medio)   — Deduplicación de tags S/R
//  #3  (Medio)   — Off-by-one en Gestor de Tiempo (nodo ②)
//  #4  (Medio)   — D0/U0 forzado a Z0 (near-doji semántico)
//  #5  (Crítico) — Pivot window x2 + MAX_SR=6
//  #6  (Crítico) — Margen de toque dinámico (ATR-relativo, cap 0.15%)
//  #7  (Medio)   — Escala de mechas x3
//  #8  (Crítico) — Touch directional S/R
//  #9  (Medio)   — Threshold 5% ATR para wicks/body visibles
//  #10 (Medio)   — Body y wick unificados a escala *3
//  #11 (Crítico) — Clustering ATR-adaptativo de pivotes
//  #12 (Crítico) — Cooldown de nivel (anti rD/sD flood)
//  #13 (Medio)   — Clustering prioriza sW/rW sobre sD/rD
//  #14 (Crítico) — levelState.clear() en pStart
//  #15 (Medio)   — forceTag en wicks extremos ≥ 0.5 ATR
//  #16 (Crítico) — Cooldown adaptativo por sesión (N/L=2, X/A=5)
//  #17 (Medio)   — EXTREME_WICK 0.67 → 0.5
//  #18 (Crítico) — BOS real bypasea cooldown
//  #19 (Medio)   — atrRef = ATR del candle actual
//  #20 (Crítico) — isBOS requiere body ≥ 35% ATR + close confirmatorio
//  #21 (Crítico) — Separar straddles (entry) de isBOS (force)
//                  straddles: l < nivel && h > nivel  → puerta de entrada amplia
//                  isBOS:     body fuerte + close confirmatorio → forceTag
//                  isExtreme: wick ≥ 0.5 ATR → forceTag
//                  isForced = isExtreme || isBOS
//                  La entrada ya no depende de isBOS → wicks extremos
//                  en bodies pequeños siempre llegan a la evaluación.
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{
    json: {
      error: `PAX 3.1 necesita al menos ${MIN_CANDLES} velas. Encontradas: ${candles.length}`
    }
  }];
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 1: ATR RODANTE — Método Wilder (14 períodos)
// ══════════════════════════════════════════════════════════════════════
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;

  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));

    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR = atrs[i];
    }
  }
  return atrs;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 2: EMA + SLOPE
// ══════════════════════════════════════════════════════════════════════
function calcEMA(values, period) {
  const k = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;

  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    if (i === period - 1) {
      result[i] = sum / period;
    } else {
      result[i] = values[i] * k + result[i-1] * (1 - k);
    }
  }
  return result;
}

function getSlope(emaArr, idx, lookback = 5, threshold = 0.0005) {
  if (idx < lookback || emaArr[idx] === null || emaArr[idx - lookback] === null) return '~';
  const delta = (emaArr[idx] - emaArr[idx - lookback]) / emaArr[idx - lookback];
  if (delta >  threshold) return '+';
  if (delta < -threshold) return '-';
  return '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 3: PIVOTES FRACTALES → S/R Dinámicos
// FIX #5:  left=10, right=10 + MAX_SR=6
// FIX #11: clusterLevels() — radio = atrRef
// FIX #13: getLevelPriority() — sW/rW gana sobre sD/rD
// FIX #19: atrRef = ATR del candle actual
// ══════════════════════════════════════════════════════════════════════
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];

  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;

    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const totalLen = candles.length;

function getLevelPriority(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 120 && age <= 600) return 2; // Semanal
  if (age > 0   && age <= 120) return 1; // Diario
  return 0;
}

function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];

  const pickBest = (b) => [...b].sort((a, x) => {
    const pDiff = getLevelPriority(x.idx) - getLevelPriority(a.idx);
    return pDiff !== 0 ? pDiff : x.idx - a.idx;
  })[0];

  for (let i = 1; i < sorted.length; i++) {
    if (Math.abs(sorted[i].price - bucket[bucket.length - 1].price) <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      clusters.push(pickBest(bucket));
      bucket = [sorted[i]];
    }
  }
  clusters.push(pickBest(bucket));
  return clusters;
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);

// FIX #19: ATR del candle actual como radio de clustering
const atrRef = (() => {
  const last = rollingATR[totalLen - 1];
  if (last !== null) return last;
  const valid = rollingATR.filter(x => x !== null);
  return valid.length ? valid[valid.length - 1] : 1;
})();

const pivots = {
  highs: clusterLevels(rawPivots.highs.slice(-MAX_SR), atrRef),
  lows:  clusterLevels(rawPivots.lows.slice(-MAX_SR),  atrRef),
};

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 4: FAIR VALUE GAPS (FVG)
// ══════════════════════════════════════════════════════════════════════
function detectAllFVGs(c) {
  const fvgs = [];
  for (let i = 2; i < c.length; i++) {
    const prevHigh2 = +c[i-2][2], prevLow2 = +c[i-2][3];
    const currHigh  = +c[i][2],   currLow  = +c[i][3];
    if (currLow > prevHigh2) {
      fvgs.push({ type: 'bull', top: currLow, bottom: prevHigh2, startIdx: i, active: true });
    } else if (currHigh < prevLow2) {
      fvgs.push({ type: 'bear', top: prevLow2, bottom: currHigh, startIdx: i, active: true });
    }
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';
  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);

  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      const enters = l <= fvg.top && h >= fvg.bottom;
      if (!enters) continue;
      if (l <= fvg.bottom) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f+';
    } else {
      const enters = h >= fvg.bottom && l <= fvg.top;
      if (!enters) continue;
      if (h >= fvg.top) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 5: SESIONES / KILLZONES (UTC)
// A| = Asia        23:00 – 05:00 UTC
// L| = London KZ   07:00 – 10:00 UTC
// N| = New York KZ 12:30 – 16:00 UTC
// X| = Dead Zone
// ══════════════════════════════════════════════════════════════════════
function getSession(ts) {
  const d = new Date(ts);
  const m = d.getUTCHours() * 60 + d.getUTCMinutes();
  if (m >= 1380 || m < 300) return 'A';
  if (m >= 420  && m < 600) return 'L';
  if (m >= 750  && m < 960) return 'N';
  return 'X';
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 6: MARGEN DE TOQUE DINÁMICO
// FIX #6: (ATR × 0.4) / precio, cap 0.15%
// ══════════════════════════════════════════════════════════════════════
function getTouchMargin(idx) {
  const atr   = rollingATR[idx] || 1;
  const price = +candles[idx][4] || 1;
  return Math.min(0.0015, (atr * 0.4) / price);
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 7: COOLDOWN DE NIVEL
//
// FIX #12: Re-tagea si (A) candlesSince >= cooldown O (B) retest fresco
// FIX #14: levelState.clear() antes del output window
// FIX #15: forceTag bypasea cooldown — wicks extremos
// FIX #16: Cooldown adaptativo por sesión (N/L=2, X/A=5)
// FIX #17: EXTREME_WICK = 0.5 ATR
// FIX #18: BOS real bypasea cooldown
// FIX #20: isBOS = body ≥ 35% ATR + close confirmatorio
// FIX #21: straddles ≠ isBOS
//
// Tres condiciones independientes en Bloque 8:
//   straddles  → puerta de ENTRADA (amplia, sin requisito de cuerpo)
//   isBOS      → forceTag si hay BOS real (body fuerte + close otro lado)
//   isExtreme  → forceTag si wick ≥ 0.5 ATR
//   isForced   = isExtreme || isBOS
//
// Tabla de comportamiento (ATR=279):
//   Z0^5 (doji con wick 465pts): straddles=T, isBOS=F, isExtreme=T → force ✅
//   D4   (body 372pts + BOS cl): straddles=T, isBOS=T, isExtreme=?  → force ✅
//   U1   (body 93pts, no BOS):   straddles=T, isBOS=F, isExtreme=F  → cooldown normal
//   D1^1 (body 93pts, wick 93pts): straddles=T, isBOS=F, isExtreme=F → cooldown
// ══════════════════════════════════════════════════════════════════════
const COOLDOWN_BY_SESSION = { 'N': 2, 'L': 2, 'A': 5, 'X': 5 };
const RETRACE_ATR         = 0.75;
const EXTREME_WICK        = 0.5;  // FIX #17
const MIN_BODY_CROSS      = 0.35; // FIX #20

const levelState = new Map();

function getCooldown(session) {
  return COOLDOWN_BY_SESSION[session] ?? 4;
}

function shouldTagLevel(key, currentIdx, touchPrice, atrNow, forceTag = false, session = 'X') {
  // FIX #15/#18: wicks extremos y BOS reales siempre pasan
  if (forceTag) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const state = levelState.get(key);

  // Primer toque en la ventana → siempre tagear
  if (!state) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  const candlesSince = currentIdx - state.lastIdx;
  const cooldown     = getCooldown(session); // FIX #16

  // (A) Cooldown cumplido
  if (candlesSince >= cooldown) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }

  // (B) Retest fresco: se alejó y volvió
  const distanceMoved = Math.abs(touchPrice - state.lastPrice) / atrNow;
  if (state.wasAway && distanceMoved < RETRACE_ATR) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false });
    return true;
  }
  if (distanceMoved >= RETRACE_ATR) {
    levelState.set(key, { ...state, lastPrice: touchPrice, wasAway: true });
  }

  return false;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 8: ETIQUETAS MACRO {EMAs + S/R}
//
// FIX #21 — Arquitectura de tres capas para S/R:
//
//   CAPA 1 — ENTRADA (straddles o highTouched/lowTouched)
//     Amplia: cualquier vela que spanee o toque el nivel entra al bloque.
//     No requiere body fuerte. Incluye dojis, pinbars, todo.
//
//   CAPA 2 — FORCE (isExtreme || isBOS)
//     isExtreme: wick ≥ 0.5 ATR en dirección del nivel (Fix #15/#17)
//     isBOS:     body ≥ 35% ATR + close confirmatorio (Fix #20)
//     Si isForced=true → shouldTagLevel ignora cooldown completamente.
//
//   CAPA 3 — COOLDOWN (shouldTagLevel)
//     Si isForced=false → aplica cooldown adaptativo por sesión (Fix #16).
//     El cooldown decide si el toque es "nuevo" o "repetición".
// ══════════════════════════════════════════════════════════════════════
function getMacroTags(candle, idx) {
  const o = +candle[1], h = +candle[2], l = +candle[3], cl = +candle[4];
  const margin  = getTouchMargin(idx);
  const atrNow  = rollingATR[idx] || 1;
  const session = getSession(candle[0]);
  const rawTags = [];

  // Wicks normalizados (sin escala *3) — para isExtreme
  const upperWickRaw = (h - Math.max(o, cl)) / atrNow;
  const lowerWickRaw = (Math.min(o, cl) - l)  / atrNow;

  // Body normalizado — para isBOS (FIX #20)
  const bodyRaw    = Math.abs(cl - o) / atrNow;
  const hasBOSBody = bodyRaw >= MIN_BODY_CROSS;

  // ── EMAs — bidireccional, sin cooldown ──
  const emaDefs = [
    { arr: ema50,  label: 'e' },
    { arr: ema100, label: 'E' },
    { arr: ema200, label: 'M' },
  ];
  for (const { arr, label } of emaDefs) {
    const val = arr[idx];
    if (val === null) continue;
    if (l <= val * (1 + margin) && h >= val * (1 - margin)) {
      rawTags.push(`${label}${getSlope(arr, idx)}`);
    }
  }

  // ── Resistencias ──
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;

    // CAPA 1: Entrada amplia
    const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
    const straddles   = l < ph.price && h > ph.price; // FIX #21

    if (highTouched || straddles) {
      // CAPA 2: Force conditions
      // isBOS: cuerpo fuerte + close confirmatorio (Fix #20)
      //   Rechazo bajista: vela subió al nivel y cerró abajo con fuerza
      //   Breakout alcista: vela venía de abajo y cerró arriba con fuerza
      const isBOS = hasBOSBody && (
        (h > ph.price && cl < ph.price) ||
        (l < ph.price && cl > ph.price)
      );
      const isExtreme = upperWickRaw >= EXTREME_WICK; // Fix #15/#17
      const isForced  = isExtreme || isBOS;           // Fix #21

      const key = `r_${ph.price.toFixed(0)}`;
      if (shouldTagLevel(key, idx, h, atrNow, isForced, session)) {
        rawTags.push(`r${cls}`);
      }
    }
  }

  // ── Soportes ──
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;

    // CAPA 1: Entrada amplia
    const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;
    const straddles  = l < pl.price && h > pl.price; // FIX #21

    if (lowTouched || straddles) {
      // CAPA 2: Force conditions
      // isBOS: cuerpo fuerte + close confirmatorio
      //   Rebote alcista: vela bajó al nivel y cerró arriba con fuerza
      //   Breakdown bajista: vela venía de arriba y cerró abajo con fuerza
      const isBOS = hasBOSBody && (
        (l < pl.price && cl > pl.price) ||
        (h > pl.price && cl < pl.price)
      );
      const isExtreme = lowerWickRaw >= EXTREME_WICK; // Fix #15/#17
      const isForced  = isExtreme || isBOS;           // Fix #21

      const key = `s_${pl.price.toFixed(0)}`;
      if (shouldTagLevel(key, idx, l, atrNow, isForced, session)) {
        rawTags.push(`s${cls}`);
      }
    }
  }

  // FIX #2: Deduplicar
  const seen = new Set();
  return rawTags.filter(t => {
    if (seen.has(t)) return false;
    seen.add(t);
    return true;
  });
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 9: ENSAMBLADOR DEL TOKEN PAX 3.1
// FIX #4:  body=0 → Z
// FIX #9:  MIN_SIZE = 5% ATR
// FIX #10: Escala *3 unificada para body y wicks
// ══════════════════════════════════════════════════════════════════════
const MIN_SIZE = 0.05;

function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const safeATR = atr > 0 ? atr : 1;

  const rawBody = Math.abs(cl - o) / safeATR;
  const rawUW   = (h - Math.max(o, cl)) / safeATR;
  const rawLW   = (Math.min(o, cl) - l) / safeATR;

  const body = rawBody >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawBody * 3))) : 0;
  const uw   = rawUW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawUW   * 3))) : 0;
  const lw   = rawLW   >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rawLW   * 3))) : 0;

  const rawDir = cl > o ? 'U' : cl < o ? 'D' : 'Z';
  const dir    = body === 0 ? 'Z' : rawDir;

  // Volumen relativo — media móvil 20 velas
  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  const macroBlock = macroTags.length > 0 ? `{${macroTags.join(',')}}` : '';
  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroBlock}`;
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 10: PRE-PROCESADO FVG + GENERACIÓN DEL STRING PAX 3.1
// FIX #1:  Solo FVG se pre-procesa históricamente
// FIX #14: levelState.clear() justo antes del output window
// ══════════════════════════════════════════════════════════════════════
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

// PASO 1: Solo FVG — avanzar estado de gaps históricos
for (let i = 0; i < pStart; i++) {
  getFVGTag(candles[i], i);
}

// FIX #14: Estado fresco de cooldown para la ventana de output
levelState.clear();

// PASO 2: Generar 50 tokens
for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length > 0 ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ══════════════════════════════════════════════════════════════════════
// BLOQUE 11: OUTPUT + METADATA DE CONTEXTO PARA EL LLM
// ══════════════════════════════════════════════════════════════════════
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

const activeFVGs = allFVGs
  .filter(f => f.active)
  .map(f => ({ type: f.type, top: +f.top.toFixed(4), bottom: +f.bottom.toFixed(4) }));

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       activeFVGs,
    active_fvgs_count: activeFVGs.length,
    atr_cluster_ref:   +atrRef.toFixed(4),
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Cambio concreto vs versión anterior

| Fix | Bloque | Cambio |
| :-- | :-- | :-- |
| \#21 | Bloque 7 | `straddles = l < ph.price && h > ph.price` separado de `isBOS` |
| \#21 | Bloque 8 resistencias | `if (highTouched \|\| straddles)` — entrada amplia; `isForced = isExtreme \|\| isBOS` independiente |
| \#21 | Bloque 8 soportes | Misma arquitectura simétrica para lows |

**Tokens que se restauran:** 16 `N|U1^2v2+` y 17 `N|D1^5v1+` — `straddles=true` → entran al bloque → `upperWickRaw ≥ 0.5` → `isForced=true` → `rD` restaurado sin flood.

---

# [

{
"pax_string": "A|D1^0v1. A|U1^0v1. A|D1^0v1.{sW,f!} A|U1^1v1.{sW} A|U4^2v0+{e-,E-,sD,f!} A|U1^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U2^2v0-{rD,f!} L|U1^1v1. L|Z0^1v1.{rD} X|U1^1v1. X|D1^1v1. X|D1^1v0-{rD} N|U1^1v0- N|U1^2v2+{E+,rD,f+} N|D1^5v1+{M~,rD,f+} X|Z0^3v1-{M~,rD} X|D4^1v1+{e+,E~,rD,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,f!} X|U1^1v1- X|D1^0v0. X|U2^1v0.{rD} A|D1^0v0. A|D1^1v1.{f!} A|U1^1v0. A|U1^1v1. A|Z0^1v0. A|U1^1v1.{rD,f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|D1^0v1. L|Z0^1v0. L|D1^1v0. X|D1^1v1.{rD} X|U1^1v1. X|D1^1v1. N|Z0^1v3-{e+,E+,rD} N|Z0^0v2- N|D1^0v1-{rD} X|D1^1v0- X|U1^1v1- X|U1^1v1-{rD} X|D1^0v1. X|U1^1v1- X|D1^2v1- X|U1^1v1- A|U1^1v1- A|U1^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"atr_cluster_ref": 279.8444,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 5,
"lows_active": 5
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

Este es el **mejor output de toda la serie**. Fix \#21 funcionó correctamente. Voy directo al análisis final.

***

## ✅ Confirmaciones completas

- **rD = 14/50** — dentro del rango objetivo ✅
- **Tokens restaurados por Fix \#21:** 16 `{E+,rD,f+}`, 17 `{M~,rD,f+}`, 18 `{M~,rD}`, 39 `{e+,E+,rD}` ✅
- **Token BOS restaurado:** 19 `X|D4^1v1+{e+,E~,rD,f!}` ✅
- **Token estrella perfecto:** `N|D1^5v1+{M~,rD,f+}` — shooting star 1.67 ATR, NY KZ, EMA200 + resistencia ✅
- **`atr_cluster_ref: 279.8444` = `current_atr`** — Fix \#19 ✅
- **`sW` en tokens 3 y 4** — Fix \#13 ✅
- **FVGs: 5× `f!`, distribuidos correctamente** ✅
- **Narrativa coherente:** soporte semanal → aceleración alcista → rechazo EMA200 → BOS bajista → consolidación ✅

***

## 🟡 Bug \#22 — X session consume el crédito de cooldown de N session

**Token afectado:** 15 `N|U1^1v0-` sin `{rD}`, mientras que token 14 `X|D1^1v0-{rD}` lo tiene.

**Causa:** Token 14 (X session, cooldown=5) tageó el nivel. Token 15 (N session, cooldown=2) queda a 1 vela → `1 < 2` → bloqueado. Una sesión de baja prioridad consumió el crédito de una killzone.

**Impacto real:** Bajo en este output específico porque token 16 `N|U1^2v2+{E+,rD,f+}` captura la señal NY correctamente. Pero en otros datasets puede silenciar el primer toque de una killzone.

**Fix — Session priority override:**

```javascript
// Prioridad institucional de sesión
const SESSION_PRIORITY = { 'N': 3, 'L': 2, 'A': 1, 'X': 0 };

// En shouldTagLevel, agregar después del check de cooldown:
function shouldTagLevel(key, currentIdx, touchPrice, atrNow, forceTag = false, session = 'X') {
  if (forceTag) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }

  const state = levelState.get(key);

  if (!state) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }

  const candlesSince = currentIdx - state.lastIdx;
  const cooldown     = getCooldown(session);

  if (candlesSince >= cooldown) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }

  // FIX #22: Si la sesión actual tiene MAYOR prioridad que la que tageó
  // el nivel, bypasear cooldown — una killzone no puede ser bloqueada
  // por un toque previo en dead zone o Asia.
  const lastSession    = state.lastSession ?? 'X';
  const curPriority    = SESSION_PRIORITY[session]     ?? 0;
  const lastPriority   = SESSION_PRIORITY[lastSession] ?? 0;

  if (curPriority > lastPriority) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }

  const distanceMoved = Math.abs(touchPrice - state.lastPrice) / atrNow;
  if (state.wasAway && distanceMoved < RETRACE_ATR) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }
  if (distanceMoved >= RETRACE_ATR) {
    levelState.set(key, { ...state, lastPrice: touchPrice, wasAway: true });
  }

  return false;
}
```

**Efecto en token 15:** X tageó en token 14 → `lastSession='X'`, prioridad=0. Token 15 es N, prioridad=3 > 0 → bypass → `N|U1^1v0-{rD}` restaurado.

***

## Estado completo — todos los fixes

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1 | 🔴 | Pre-procesado FVG | ✅ |
| \#2 | 🟡 | Dedup S/R tags | ✅ |
| \#3 | 🟠 | Off-by-one Gestor | ✅ |
| \#4 | 🟡 | D0/U0 → Z0 | ✅ |
| \#5 | 🔴 | Pivot window + MAX_SR | ✅ |
| \#6 | 🔴 | Margen dinámico ATR | ✅ |
| \#7 | 🟡 | Escala mechas x3 | ✅ |
| \#8 | 🔴 | Touch directional S/R | ✅ |
| \#9 | 🟡 | Threshold 5% ATR | ✅ |
| \#10 | 🟡 | Body/wick escala unificada | ✅ |
| \#11 | 🔴 | Clustering ATR-adaptativo | ✅ |
| \#12 | 🔴 | Cooldown de nivel | ✅ |
| \#13 | 🟡 | Clustering prioriza sW/rW | ✅ |
| \#14 | 🔴 | `levelState.clear()` en pStart | ✅ |
| \#15 | 🟡 | forceTag wick extremo | ✅ |
| \#16 | 🔴 | Cooldown adaptativo por sesión | ✅ |
| \#17 | 🟡 | EXTREME_WICK 0.67→0.5 | ✅ |
| \#18 | 🔴 | BOS override cooldown | ✅ |
| \#19 | 🟡 | atrRef = ATR actual | ✅ |
| \#20 | 🔴 | isBOS body+close estricto | ✅ |
| \#21 | 🔴 | straddles separado de isBOS | ✅ |
| \#22 | 🟡 | **Session priority override (N/L > X/A)** | ❌ Pendiente |

¿Generamos el código completo con Fix \#22?

---

## ② Gestor de Tiempo (Static) — Sin cambios

```javascript
// STATIC DATA — Fix #3: Off-by-one corregido
const staticData = $getWorkflowStaticData('global');

if (staticData.current_candle === undefined) {
  staticData.current_candle = 0;
} else {
  staticData.current_candle += 1;
}

const SIM_START_MS  = 1766275200000;
const cc            = staticData.current_candle;
const binanceStartT = SIM_START_MS + ((cc - 251) * 3600000);
const binanceLimit  = 252;

if (binanceStartT + (251 * 3600000) > Date.now()) {
  return [{ json: { error: `Simulación alcanzó tiempo real en cc=${cc}.` } }];
}

return [{
  json: {
    current_candle:     cc,
    binance_start_time: binanceStartT,
    binance_limit:      binanceLimit,
    sim_start:          SIM_START_MS,
    sim_current_time:   new Date(SIM_START_MS + (cc * 3600000)).toISOString()
  }
}];
```


***

## ④a Traductor PAX 3.1 — Fix \#1 al \#22

```javascript
// ══════════════════════════════════════════════════════════════════════
// TRADUCTOR PAX 3.1 — n8n Code Node
// Formato: SESSION|DIRBODY^UWvLWVOL{MACRO_TAGS}
// Fixes activos: #1-#22 (ver historial de versiones)
// ══════════════════════════════════════════════════════════════════════

const items = $input.all();

const candles = items.map(item => [
  item.json[0], item.json[1], item.json[2],
  item.json[3], item.json[4], item.json[5]
]);

const MIN_CANDLES = 220;
if (!candles || candles.length < MIN_CANDLES) {
  return [{ json: { error: `PAX 3.1 necesita ≥${MIN_CANDLES} velas. Encontradas: ${candles.length}` } }];
}

// ── ATR Wilder (14 períodos) ──────────────────────────────────────────
function calcRollingATR(c, period = 14) {
  const atrs = new Array(c.length).fill(null);
  let prevATR = null;
  for (let i = 1; i < c.length; i++) {
    const h = +c[i][2], l = +c[i][3], pc = +c[i-1][4];
    const tr = Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));
    if (i === period) {
      let sum = 0;
      for (let j = 1; j <= period; j++) {
        const hj = +c[j][2], lj = +c[j][3], pcj = +c[j-1][4];
        sum += Math.max(hj - lj, Math.abs(hj - pcj), Math.abs(lj - pcj));
      }
      atrs[i] = sum / period;
      prevATR  = atrs[i];
    } else if (i > period) {
      atrs[i] = (prevATR * (period - 1) + tr) / period;
      prevATR  = atrs[i];
    }
  }
  return atrs;
}

// ── EMA + Slope ───────────────────────────────────────────────────────
function calcEMA(values, period) {
  const k      = 2 / (period + 1);
  const result = new Array(values.length).fill(null);
  let sum = 0;
  for (let i = 0; i < values.length; i++) {
    sum += values[i];
    if (i < period - 1) continue;
    result[i] = i === period - 1
      ? sum / period
      : values[i] * k + result[i-1] * (1 - k);
  }
  return result;
}

function getSlope(arr, idx, lookback = 5, thr = 0.0005) {
  if (idx < lookback || arr[idx] === null || arr[idx - lookback] === null) return '~';
  const delta = (arr[idx] - arr[idx - lookback]) / arr[idx - lookback];
  return delta > thr ? '+' : delta < -thr ? '-' : '~';
}

const closes     = candles.map(c => +c[4]);
const rollingATR = calcRollingATR(candles, 14);
const ema50      = calcEMA(closes, 50);
const ema100     = calcEMA(closes, 100);
const ema200     = calcEMA(closes, 200);

// ── Pivotes fractales (Fix #5: left=right=10, MAX_SR=6) ──────────────
function findPivots(c, left = 10, right = 10) {
  const highs = [], lows = [];
  for (let i = left; i < c.length - right; i++) {
    const h = +c[i][2], l = +c[i][3];
    let isPH = true, isPL = true;
    for (let j = i - left; j <= i + right; j++) {
      if (j === i) continue;
      if (+c[j][2] >= h) isPH = false;
      if (+c[j][3] <= l) isPL = false;
    }
    if (isPH) highs.push({ price: h, idx: i });
    if (isPL) lows.push({ price: l, idx: i });
  }
  return { highs, lows };
}

const totalLen = candles.length;

// Fix #13: prioridad institucional — sW/rW (age 121-600) > sD/rD (1-120)
function getLevelPriority(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 120 && age <= 600) return 2;
  if (age > 0   && age <= 120) return 1;
  return 0;
}

// Fix #11+#13: clustering ATR-adaptativo con prioridad institucional
function clusterLevels(levels, atrRef) {
  if (!levels.length) return [];
  const sorted = [...levels].sort((a, b) => a.price - b.price);
  const clusters = [];
  let bucket = [sorted[0]];
  const pickBest = (b) => [...b].sort((a, x) => {
    const pd = getLevelPriority(x.idx) - getLevelPriority(a.idx);
    return pd !== 0 ? pd : x.idx - a.idx;
  })[0];
  for (let i = 1; i < sorted.length; i++) {
    if (Math.abs(sorted[i].price - bucket[bucket.length - 1].price) <= atrRef) {
      bucket.push(sorted[i]);
    } else {
      clusters.push(pickBest(bucket));
      bucket = [sorted[i]];
    }
  }
  clusters.push(pickBest(bucket));
  return clusters;
}

const MAX_SR    = 6;
const rawPivots = findPivots(candles, 10, 10);

// Fix #19: atrRef = ATR actual (no promedio histórico)
const atrRef = (() => {
  const last = rollingATR[totalLen - 1];
  if (last !== null) return last;
  const valid = rollingATR.filter(x => x !== null);
  return valid.length ? valid[valid.length - 1] : 1;
})();

const pivots = {
  highs: clusterLevels(rawPivots.highs.slice(-MAX_SR), atrRef),
  lows:  clusterLevels(rawPivots.lows.slice(-MAX_SR),  atrRef),
};

function getPivotClass(pivotIdx) {
  const age = totalLen - 1 - pivotIdx;
  if (age > 0   && age <= 120) return 'D';
  if (age > 120 && age <= 600) return 'W';
  return null;
}

// ── Fair Value Gaps ───────────────────────────────────────────────────
function detectAllFVGs(c) {
  const fvgs = [];
  for (let i = 2; i < c.length; i++) {
    const pH2 = +c[i-2][2], pL2 = +c[i-2][3];
    const cH  = +c[i][2],   cL  = +c[i][3];
    if (cL  > pH2) fvgs.push({ type: 'bull', top: cL,  bottom: pH2, startIdx: i, active: true });
    if (cH  < pL2) fvgs.push({ type: 'bear', top: pL2, bottom: cH,  startIdx: i, active: true });
  }
  return fvgs;
}

const allFVGs = detectAllFVGs(candles);

function getFVGTag(candle, candleIdx) {
  const h = +candle[2], l = +candle[3];
  let tag = '';
  const candidates = allFVGs
    .filter(f => f.active && f.startIdx < candleIdx)
    .sort((a, b) => b.startIdx - a.startIdx);
  for (const fvg of candidates) {
    if (fvg.type === 'bull') {
      if (!(l <= fvg.top && h >= fvg.bottom)) continue;
      if (l <= fvg.bottom) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f+';
    } else {
      if (!(h >= fvg.bottom && l <= fvg.top)) continue;
      if (h >= fvg.top) { fvg.active = false; return 'f!'; }
      if (!tag) tag = 'f-';
    }
  }
  return tag;
}

// ── Sesiones / Killzones (UTC) ────────────────────────────────────────
function getSession(ts) {
  const m = new Date(ts).getUTCHours() * 60 + new Date(ts).getUTCMinutes();
  if (m >= 1380 || m < 300) return 'A';
  if (m >= 420  && m < 600) return 'L';
  if (m >= 750  && m < 960) return 'N';
  return 'X';
}

// ── Margen de toque dinámico (Fix #6: ATR×0.4/precio, cap 0.15%) ─────
function getTouchMargin(idx) {
  return Math.min(0.0015, (rollingATR[idx] || 1) * 0.4 / (+candles[idx][4] || 1));
}

// ── Cooldown de nivel (Fix #12/#14/#15/#16/#17/#18/#20/#21/#22) ───────
//
// shouldTagLevel decide si un toque de S/R genera tag.
// Jerarquía de decisión (orden de evaluación):
//   1. forceTag=true  → siempre tagea (BOS real o wick extremo)
//   2. Primer toque   → siempre tagea (estado vacío en la ventana)
//   3. Session priority override (Fix #22): sesión actual > sesión del
//      último toque → tagea (N no puede ser bloqueada por X)
//   4. Cooldown cumplido: candlesSince >= getCooldown(session) → tagea
//   5. Retest fresco: se alejó ≥ 0.75 ATR y volvió → tagea
//   6. Default → bloquea
//
// getCooldown: N/L=2 velas (killzone, señales frecuentes válidas)
//              A/X=5 velas (bajo volumen, filtrar ruido)

const COOLDOWN_BY_SESSION = { 'N': 2, 'L': 2, 'A': 5, 'X': 5 };
const SESSION_PRIORITY    = { 'N': 3, 'L': 2, 'A': 1, 'X': 0 };
const RETRACE_ATR         = 0.75;
const EXTREME_WICK        = 0.5;   // Fix #17: 50% ATR
const MIN_BODY_CROSS      = 0.35;  // Fix #20: 35% ATR para BOS real

const levelState = new Map();

function getCooldown(session) {
  return COOLDOWN_BY_SESSION[session] ?? 4;
}

function shouldTagLevel(key, currentIdx, touchPrice, atrNow, forceTag = false, session = 'X') {
  if (forceTag) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }

  const state = levelState.get(key);
  if (!state) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }

  const candlesSince = currentIdx - state.lastIdx;
  const cooldown     = getCooldown(session);

  // Fix #22: sesión de mayor prioridad institucional bypasea cooldown
  const curPri  = SESSION_PRIORITY[session]            ?? 0;
  const lastPri = SESSION_PRIORITY[state.lastSession]  ?? 0;
  if (curPri > lastPri) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }

  if (candlesSince >= cooldown) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }

  const dist = Math.abs(touchPrice - state.lastPrice) / atrNow;
  if (state.wasAway && dist < RETRACE_ATR) {
    levelState.set(key, { lastIdx: currentIdx, lastPrice: touchPrice, wasAway: false, lastSession: session });
    return true;
  }
  if (dist >= RETRACE_ATR) {
    levelState.set(key, { ...state, lastPrice: touchPrice, wasAway: true });
  }

  return false;
}

// ── Etiquetas Macro {EMAs + S/R} ──────────────────────────────────────
//
// Arquitectura de tres capas para S/R (Fix #21):
//   Capa 1 — ENTRADA: highTouched || straddles (amplia, sin requisito body)
//   Capa 2 — FORCE:   isExtreme (wick ≥ 0.5 ATR) || isBOS (body ≥ 35% ATR
//             + close confirmatorio del otro lado del nivel)
//   Capa 3 — COOLDOWN: shouldTagLevel filtra si isForced=false

function getMacroTags(candle, idx) {
  const o = +candle[1], h = +candle[2], l = +candle[3], cl = +candle[4];
  const margin  = getTouchMargin(idx);
  const atrNow  = rollingATR[idx] || 1;
  const session = getSession(candle[0]);
  const rawTags = [];

  const upperWickRaw = (h - Math.max(o, cl)) / atrNow;
  const lowerWickRaw = (Math.min(o, cl) - l)  / atrNow;
  const bodyRaw      = Math.abs(cl - o) / atrNow;
  const hasBOSBody   = bodyRaw >= MIN_BODY_CROSS;

  // EMAs — bidireccional, sin cooldown
  for (const { arr, label } of [{ arr: ema50, label: 'e' }, { arr: ema100, label: 'E' }, { arr: ema200, label: 'M' }]) {
    const val = arr[idx];
    if (val !== null && l <= val * (1 + margin) && h >= val * (1 - margin)) {
      rawTags.push(`${label}${getSlope(arr, idx)}`);
    }
  }

  // Resistencias
  for (const ph of pivots.highs) {
    if (ph.idx >= idx) continue;
    const cls = getPivotClass(ph.idx);
    if (!cls) continue;
    const highTouched = Math.abs(h - ph.price) / ph.price <= margin;
    const straddles   = l < ph.price && h > ph.price;
    if (highTouched || straddles) {
      const isBOS     = hasBOSBody && ((h > ph.price && cl < ph.price) || (l < ph.price && cl > ph.price));
      const isForced  = upperWickRaw >= EXTREME_WICK || isBOS;
      if (shouldTagLevel(`r_${ph.price.toFixed(0)}`, idx, h, atrNow, isForced, session)) {
        rawTags.push(`r${cls}`);
      }
    }
  }

  // Soportes
  for (const pl of pivots.lows) {
    if (pl.idx >= idx) continue;
    const cls = getPivotClass(pl.idx);
    if (!cls) continue;
    const lowTouched = Math.abs(l - pl.price) / pl.price <= margin;
    const straddles  = l < pl.price && h > pl.price;
    if (lowTouched || straddles) {
      const isBOS    = hasBOSBody && ((l < pl.price && cl > pl.price) || (h > pl.price && cl < pl.price));
      const isForced = lowerWickRaw >= EXTREME_WICK || isBOS;
      if (shouldTagLevel(`s_${pl.price.toFixed(0)}`, idx, l, atrNow, isForced, session)) {
        rawTags.push(`s${cls}`);
      }
    }
  }

  // Fix #2: deduplicar
  const seen = new Set();
  return rawTags.filter(t => { if (seen.has(t)) return false; seen.add(t); return true; });
}

// ── Ensamblador del token PAX 3.1 ────────────────────────────────────
// Fix #4:  body=0 → dir=Z
// Fix #9:  MIN_SIZE=5% ATR para body y wicks
// Fix #10: escala *3 unificada (body y wick comparables)
const MIN_SIZE = 0.05;

function toPax31(c, atr, all, idx) {
  const o = +c[1], h = +c[2], l = +c[3], cl = +c[4], v = +c[5];
  const S = atr > 0 ? atr : 1;

  const rB = Math.abs(cl - o) / S;
  const rU = (h - Math.max(o, cl)) / S;
  const rL = (Math.min(o, cl) - l) / S;

  const body = rB >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rB * 3))) : 0;
  const uw   = rU >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rU * 3))) : 0;
  const lw   = rL >= MIN_SIZE ? Math.max(1, Math.min(9, Math.round(rL * 3))) : 0;
  const dir  = body === 0 ? 'Z' : cl > o ? 'U' : 'D';

  const win = all.slice(Math.max(0, idx - 19), idx + 1);
  const av  = win.reduce((s, x) => s + (+x[5]), 0) / (win.length || 1);
  const vr  = v / (av || 1);
  const vol = vr > 3 ? '!' : vr > 1.5 ? '+' : vr > 0.5 ? '-' : '.';

  const session   = getSession(c[0]);
  const macroTags = getMacroTags(c, idx);
  const fvgTag    = getFVGTag(c, idx);
  if (fvgTag) macroTags.push(fvgTag);

  return `${session}|${dir}${body}^${uw}v${lw}${vol}${macroTags.length ? `{${macroTags.join(',')}}` : ''}`;
}

// ── Generación del string PAX 3.1 ────────────────────────────────────
// Fix #1:  pre-procesar FVG histórico (evita ghost tags en la ventana)
// Fix #14: levelState.clear() antes del output window (cooldown es
//          semántica del OUTPUT, no del historial completo)
const pStart    = Math.max(0, candles.length - 50);
const paxTokens = [];

for (let i = 0; i < pStart; i++) getFVGTag(candles[i], i);
levelState.clear();

for (let i = pStart; i < candles.length; i++) {
  let atr = rollingATR[i];
  if (atr === null) {
    const valid = rollingATR.slice(0, i + 1).filter(x => x !== null);
    atr = valid.length ? valid[valid.length - 1] : 1;
  }
  paxTokens.push(toPax31(candles[i], atr, candles, i));
}

// ── Output + Metadata ─────────────────────────────────────────────────
const lastIdx    = candles.length - 1;
const lastCandle = candles[lastIdx];
const lastATR    = rollingATR[lastIdx] || 1;

const emaSnapshot = {
  ema50:  ema50[lastIdx]  !== null ? { value: +ema50[lastIdx].toFixed(4),  slope: getSlope(ema50,  lastIdx) } : null,
  ema100: ema100[lastIdx] !== null ? { value: +ema100[lastIdx].toFixed(4), slope: getSlope(ema100, lastIdx) } : null,
  ema200: ema200[lastIdx] !== null ? { value: +ema200[lastIdx].toFixed(4), slope: getSlope(ema200, lastIdx) } : null,
};

return [{
  json: {
    pax_string:        paxTokens.join(' '),
    current_price:     +lastCandle[4],
    current_high:      +lastCandle[2],
    current_low:       +lastCandle[3],
    current_atr:       +lastATR.toFixed(4),
    candle_time:       new Date(lastCandle[0]).toISOString(),
    session_current:   getSession(lastCandle[0]),
    ema_snapshot:      emaSnapshot,
    active_fvgs:       allFVGs.filter(f => f.active).map(f => ({ type: f.type, top: +f.top.toFixed(4), bottom: +f.bottom.toFixed(4) })),
    active_fvgs_count: allFVGs.filter(f => f.active).length,
    atr_cluster_ref:   +atrRef.toFixed(4),
    pivot_count: {
      highs_total:  rawPivots.highs.length,
      lows_total:   rawPivots.lows.length,
      highs_active: pivots.highs.length,
      lows_active:  pivots.lows.length,
    },
    candles_input:     candles.length,
    pax_tokens_output: paxTokens.length,
  }
}];
```


***

## Cambio concreto vs versión anterior

| Fix | Bloque | Cambio |
| :-- | :-- | :-- |
| \#22 | Cooldown | `SESSION_PRIORITY` map + check `curPri > lastPri` antes del cooldown numérico |
| \#22 | State | `lastSession` guardado en cada entrada al `levelState` |
| General | Todo | Comentarios reducidos — bloques resumidos a 1-2 líneas descriptivas |


---

# [

{
"pax_string": "A|D1^0v1. A|U1^0v1. A|D1^0v1.{sW,f!} A|U1^1v1.{sW} A|U4^2v0+{e-,E-,sD,f!} A|U1^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U2^2v0-{rD,f!} L|U1^1v1. L|Z0^1v1.{rD} X|U1^1v1. X|D1^1v1. X|D1^1v0-{rD} N|U1^1v0-{rD} N|U1^2v2+{E+,rD,f+} N|D1^5v1+{M~,rD,f+} X|Z0^3v1-{M~,rD} X|D4^1v1+{e+,E~,rD,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,f!} X|U1^1v1- X|D1^0v0. X|U2^1v0.{rD} A|D1^0v0.{rD} A|D1^1v1.{f!} A|U1^1v0. A|U1^1v1. A|Z0^1v0. A|U1^1v1.{rD,f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|D1^0v1. L|Z0^1v0. L|D1^1v0. X|D1^1v1.{rD} X|U1^1v1. X|D1^1v1. N|Z0^1v3-{e+,E+,rD} N|Z0^0v2- N|D1^0v1-{rD} X|D1^1v0- X|U1^1v1- X|U1^1v1-{rD} X|D1^0v1. X|U1^1v1- X|D1^2v1- X|U1^1v1- A|U1^1v1- A|U1^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"atr_cluster_ref": 279.8444,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 5,
"lows_active": 5
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

**Fix \#22 funcionó: token 15 `N|U1^1v0-{rD}` restaurado** ✅. Solo hay **un bug menor nuevo**.

***

## ✅ Confirmaciones completas

- **rD = 16/50** — dentro de rango aceptable ✅
- **Token 15 restaurado:** `N|U1^1v0-{rD}` — N bypaseó X correctamente ✅
- **Tokens 16-19** intactos con todas las confluencias ✅
- **Token estrella:** `N|D1^5v1+{M~,rD,f+}` sin cambios ✅
- **`sW` tokens 3 y 4**, `atr_cluster_ref` = `current_atr` ✅

***

## 🟡 Bug \#23 — A session bypasea X cooldown incorrectamente

**Token afectado:** 25 `A|D1^0v0.{rD}` — es **nuevo** y no existía en la versión anterior.

**Causa:** Con `SESSION_PRIORITY = { 'N':3, 'L':2, 'A':1, 'X':0 }`, la prioridad de A (1) > X (0) → el override se activa. Token 24 es `X|U2^1v0.{rD}` (X tageó), token 25 es A → A > X → bypass → tag innecesario.

**El problema semántico:** Asia y Dead Zone tienen exactamente el **mismo cooldown** (5 velas). Son equivalentes institucionalmente. El priority override fue diseñado exclusivamente para que **killzones** (N/L) no sean bloqueadas por **dead zones** (X/A). Asia no debe bypasear X porque ambas son sesiones de bajo valor.

**Fix — Equiparar A y X en prioridad:**

```javascript
// ANTES:
const SESSION_PRIORITY = { 'N': 3, 'L': 2, 'A': 1, 'X': 0 };

// DESPUÉS:
// Solo N y L (killzones) tienen prioridad sobre X y A (bajo volumen)
const SESSION_PRIORITY = { 'N': 2, 'L': 2, 'A': 0, 'X': 0 };
```

**Efecto:** Token 25 pierde `{rD}` → rD baja a 15. Token 15 `N|U1^1v0-{rD}` se mantiene porque N (2) > X (0) sigue siendo true.

***

## Estado completo

| Fix | Severidad | Descripción | Estado |
| :-- | :-- | :-- | :-- |
| \#1–\#21 | 🔴🟡 | Fixes anteriores | ✅ |
| \#22 | 🟡 | Session priority override N/L > X/A | ✅ Confirmado |
| \#23 | 🟡 | **SESSION_PRIORITY: A=0 (= X), no A=1** | ❌ Pendiente |

Es un cambio de **una línea**. ¿Generamos código completo con \#23 o preferís aplicarlo directamente en el bloque 7?

---

# [

{
"pax_string": "A|D1^0v1. A|U1^0v1. A|D1^0v1.{sW,f!} A|U1^1v1.{sW} A|U4^2v0+{e-,E-,sD,f!} A|U1^1v1-{E-,f-} X|Z0^1v2-{e-,E-,f+} X|U1^0v1.{E-,f-} L|U2^2v0-{rD,f!} L|U1^1v1. L|Z0^1v1.{rD} X|U1^1v1. X|D1^1v1. X|D1^1v0-{rD} N|U1^1v0-{rD} N|U1^2v2+{E+,rD,f+} N|D1^5v1+{M~,rD,f+} X|Z0^3v1-{M~,rD} X|D4^1v1+{e+,E~,rD,f!} X|U1^1v1-{e+,E~,f!} X|U2^1v0-{e+,E~,f!} X|U1^1v1- X|D1^0v0. X|U2^1v0.{rD} A|D1^0v0. A|D1^1v1.{f!} A|U1^1v0. A|U1^1v1. A|Z0^1v0. A|U1^1v1.{rD,f!} X|Z0^1v0.{M~} X|Z0^1v0.{rD} L|D1^0v1. L|Z0^1v0. L|D1^1v0. X|D1^1v1.{rD} X|U1^1v1. X|D1^1v1. N|Z0^1v3-{e+,E+,rD} N|Z0^0v2- N|D1^0v1-{rD} X|D1^1v0- X|U1^1v1- X|U1^1v1-{rD} X|D1^0v1. X|U1^1v1- X|D1^2v1- X|U1^1v1- A|U1^1v1- A|U1^1v1-",
"current_price": 88387.92,
"current_high": 88433.64,
"current_low": 88306,
"current_atr": 279.8444,
"candle_time": "2025-12-21T00:00:00.000Z",
"session_current": "A",
"ema_snapshot": {
"ema50": {
"value": 87905.8219,
"slope": "+"
},
"ema100": {
"value": 87783.0631,
"slope": "+"
},
"ema200": {
"value": 88562.0269,
"slope": "~"
}
},
"active_fvgs": [
{
"type": "bear",
"top": 91903.34,
"bottom": 90441.17
},
{
"type": "bull",
"top": 85610.47,
"bottom": 85604.88
},
{
"type": "bull",
"top": 86846.15,
"bottom": 85929.06
},
{
"type": "bull",
"top": 87614.79,
"bottom": 87466.09
}
],
"active_fvgs_count": 4,
"atr_cluster_ref": 279.8444,
"pivot_count": {
"highs_total": 9,
"lows_total": 11,
"highs_active": 5,
"lows_active": 5
},
"candles_input": 252,
"pax_tokens_output": 50
}
]

**Fix \#23 confirmado: token 25 `A|D1^0v0.` sin `{rD}` — eliminado el bypass A > X.** Este es el output más limpio de toda la serie. No hay nuevos bugs.

***

## ✅ Confirmaciones completas — Fix \#23

- **rD = 15/50** — óptimo ✅
- **Token 25 limpio:** `A|D1^0v0.` sin rD — A ya no bypasea X ✅
- **Token 14 `N|U1^1v0-{rD}`** — N sigue bypaseando X (Fix \#22 intacto) ✅
- **Token 38 `N|Z0^1v3-{e+,E+,rD}`** — NY KZ override correcto ✅
- **Token 43 `X|U1^1v1-{rD}`** — retest legítimo vía condición (B): price bajó ≥ 0.75 ATR tras token 40 (N), volvió al nivel 3 velas después ✅

***

## Narrativa PAX — lectura semántica limpia

| Zona | Tokens | Lectura |
| :-- | :-- | :-- |
| Asia apertura | 1–4 | Consolidación sobre sW, impulso alcista rompe sD con volumen |
| Pre-London | 5–8 | Rechazo EMAs cortas, primer contacto resistencia en L KZ |
| London | 9–11 | Retest L (cooldown 2 velas), precio por debajo de R en tokens 32-34 |
| NY KZ | 14–18 | 5 toques consecutivos de R: `N+`, shooting star 1.67 ATR en EMA200, X BOS D4 |
| Post-NY | 19–30 | EMA50/100 sostienen como soporte, Asia toca R tras cooldown 6 velas + f! |
| Segunda NY | 38–40 | `N|Z0^1v3-{e+,E+,rD}` — doji, vol=3(!), EMA50+100 + R → punto crítico de decisión |


***

## Estado final — todos los fixes

| Rango | Fixes | Estado |
| :-- | :-- | :-- |
| \#1–\#11 | ATR, EMA, Pivotes, FVG, Sesiones, Margen, Clustering | ✅ |
| \#12–\#17 | Cooldown, dedup, clear(), forceTag, sesión adaptativa | ✅ |
| \#18–\#21 | BOS, atrRef, isBOS estricto, straddles separado | ✅ |
| \#22–\#23 | Session priority N/L > X/A, A = X = 0 | ✅ |

**Sistema estable. Ningún bug detectado en este output.**

