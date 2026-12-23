# Entrega · Proyecto Clase 8 · Ana encuentra qué esconde un total estable

**Rol:** Ana (Ventas, Distribuidora Solmar)  
**Periodo analizado:** julio–septiembre de 2026  
**Fuente:** tabla de ventas del caso (CSV, columnas `folio`, `fecha`, `vendedor`, `region`, `categoria`, `monto`)  
**Fecha de trabajo:** 23 de diciembre de 2026

---

## Cómo lo pedí al asistente

**Prompt enviado:**

```text
Actúa como analista de datos de Distribuidora Solmar. Te paso la tabla de ventas (folio, fecha, vendedor, región, categoría, monto) de julio a septiembre de 2026.

1. Antes de analizar, revisa la calidad de la tabla: cuántas filas y columnas leíste, celdas vacías, filas repetidas, fechas fuera del periodo, categorías escritas de varias formas y valores que parezcan imposibles. No corrijas nada sin decirme qué cambiaste.
2. Con los datos depurados, calcula el total por mes y por región, y dime qué hiciste con cada problema.
3. Propón una gráfica que muestre lo que el total mensual esconde: tipo, qué región resaltar, cómo empieza el eje y título que diga la conclusión.
4. Redacta un párrafo para dirección (máximo 5 líneas) con contexto, hallazgo y recomendación (qué, quién, para cuándo y cómo sabremos si funcionó).
5. Separa lo que sale de la tabla de lo que estás suponiendo y dame al menos dos cifras para revisar contra la tabla.
```

**Respuesta del asistente:**

```text
Leí 77 filas y 6 columnas. Encontré cinco problemas de calidad:
- V-3099 (2026-06-29, $17,400) está fuera del periodo: la única fila de junio. La excluí.
- V-3160 (2026-09-10, Elena Pardo, Centro, Limpieza, $33,100) está repetida en dos filas idénticas. Conservé una y excluí la copia.
- V-3127 (2026-08-01, Marco Leal, Sur, Oficina) no tiene monto. La dejé por confirmar y no la sumé.
- V-3106 dice "norte" en minúscula. Lo normalicé a "Norte": es la misma región.
- V-3151 (2026-09-02, Elena Pardo, Centro, Limpieza, $301,000) es unas diez veces un ticket normal. La dejé por confirmar y la excluí del cálculo primario.
Además hay 6 filas con vendedor "Sin asignar", todas de la región Norte ($187,600).

Totales depurados por mes: julio $707,500 (25 filas); agosto $686,000 (25 filas, más V-3127 sin monto); septiembre $675,800 (24 filas). El total parece estable, pero por región: Centro $192,500 → $256,500 → $325,500 (+69.1 %); Norte $257,600 → $183,600 → $46,500 (−81.9 %); Occidente $105,600 → $101,300 → $97,300 (−7.9 %); Sur $151,800 → $144,600 → $206,500 (+36.0 %). Norte es la única región que se desploma y en septiembre sus $46,500 están "Sin asignar".

Gráfica sugerida: barras agrupadas por mes, con Norte en rojo y las demás regiones en gris, eje Y desde $0 y título "El total estable esconde la caída de Norte".

Datos: los totales y las variaciones de arriba, las 6 filas "Sin asignar" y los 5 problemas con su folio.
Suposiciones: el periodo es julio–septiembre; V-3160 es una copia; V-3151 y V-3127 están por confirmar; "norte" = "Norte"; "Sin asignar" son ventas de Norte sin vendedor registrado; la caída de Norte es una asociación, no una causa comprobada.

Revisa: Norte julio = $16,500 + $25,600 + $39,300 + $36,100 + $39,600 + $38,900 + $38,400 + $23,200 = $257,600. Norte septiembre = $14,100 + $32,400 = $46,500. Centro septiembre = $659,600 − $33,100 − $301,000 = $325,500.
```

---

## 1. Calidad de la tabla

Encontré **cinco problemas de calidad** y documenté qué hice con cada uno:

| # | Problema | Evidencia | Qué hice |
|---|---|---|---|
| 1 | **Venta fuera del periodo** | V-3099 · 2026-06-29 · Marco Leal · Sur · Limpieza · **$17,400**. Es la única fila de junio; la tabla corresponde a julio–septiembre. | **Excluir** del análisis. No se borra del archivo original; queda documentada. |
| 2 | **Fila duplicada** | V-3160 · 2026-09-10 · Elena Pardo · Centro · Limpieza · **$33,100** aparece dos veces (líneas 62 y 63) con todos los campos idénticos, incluido el folio. | **Conservar una y excluir la copia.** Resta $33,100 al total de septiembre. |
| 3 | **Monto vacío** | V-3127 · 2026-08-01 · Marco Leal · Sur · Oficina · **monto en blanco**. | **Dejarlo por confirmar.** No se imputa ni se rellena con un promedio; no suma. El total de agosto es un mínimo. |
| 4 | **Región escrita de dos formas** | V-3106 · 2026-07-06 · Raúl Cano · **"norte"** (minúscula) frente a "Norte" en el resto. | **Normalizar "norte" a "Norte"** para no contar dos categorías. Esa fila aporta $39,300 a Norte en julio. |
| 5 | **Valor imposible o extremo** | V-3151 · 2026-09-02 · Elena Pardo · Centro · Limpieza · **$301,000**. Es ~10 veces un ticket normal: el mayor monto del resto de la tabla es $41,300 y la mediana es $29,500. | **Dejarlo por confirmar.** No se corrige por mi cuenta (podría ser un cero de más, pero no hay certeza). Se aparta de los totales primarios; si se confirma, septiembre sube a $976,800 y el total ya no se ve estable. |

**Observación adicional (no es un error de formato):** hay **6 filas con vendedor "Sin asignar"**, todas de la región Norte, por **$187,600**: 4 en agosto ($141,100) y 2 en septiembre ($46,500). En septiembre, **el 100 % de las ventas de Norte ($46,500) está "Sin asignar"**. Se conservan como categoría, pero se marcan para revisión porque afectan la lectura de la caída de Norte.

**Efecto de la depuración en los totales mensuales:**

| Mes | Crudo | Depurado | Diferencia |
|---|---:|---:|---:|
| Julio | $707,500 | $707,500 | $0 |
| Agosto | $686,000 | $686,000* | $0 (sin contar V-3127) |
| Septiembre | $1,009,900 | $675,800 | −$334,100 |
| **Total jul–sep** | **$2,403,400** | **$2,069,300** | **−$334,100** |

\* Agosto queda incompleto hasta confirmar el monto de V-3127.  
La diferencia de septiembre es exactamente −$33,100 (copia de V-3160) − $301,000 (V-3151) = −$334,100. En crudo la tabla tiene 77 filas; depurada queda en 74 filas. Además, junio (V-3099) aporta $17,400 fuera del periodo.

---

## 2. Tu gráfica

![Gráfica: El total estable esconde la caída de Norte](img/datos-con-ia-proyecto-clase-8-grafica.svg)

**Descripción de la gráfica:**

- **Tipo:** barras agrupadas. Cada grupo es un mes (julio, agosto, septiembre) y dentro hay una barra por región (Centro, Norte, Occidente y Sur).
- **Qué resalté:** solo **Norte**, en rojo; las otras tres regiones van en gris. Una anotación marca **−81.9 % vs. julio**.
- **Eje:** empieza en **$0** y sube hasta $350,000, con marcas cada $50,000.
- **Título:** **"El total estable esconde la caída de Norte"**.
- **Qué deja ver:** los totales mensuales depurados son casi iguales ($707,500 → $686,000 → $675,800), pero Norte cae de $257,600 (julio) a $183,600 (agosto) y $46,500 (septiembre), mientras Centro sube de $192,500 a $325,500 y Sur de $151,800 a $206,500. Occidente se mantiene ($105,600 → $101,300 → $97,300).

| Región | Julio | Agosto | Septiembre | Variación jul → sep |
|---|---:|---:|---:|---:|
| Centro | $192,500 | $256,500 | $325,500 | +69.1 % |
| **Norte** | **$257,600** | **$183,600** | **$46,500** | **−81.9 %** |
| Occidente | $105,600 | $101,300 | $97,300 | −7.9 % |
| Sur | $151,800 | $144,600 | $206,500 | +36.0 % |
| **Total depurado** | **$707,500** | **$686,000*** | **$675,800** | **−4.5 %** |

\* No incluye V-3127 (monto vacío).

---

## 3. Tu párrafo para la dirección

Contexto: revisamos la tabla de ventas de Distribuidora Solmar (74 filas depuradas) de julio a septiembre de 2026 para explicar por qué el total mensual se ve estable.  
Hallazgo: el total depurado apenas cambia ($707,500 → $686,000 → $675,800), pero esconde que Norte cayó 81.9 % ($257,600 → $46,500) y que en septiembre sus $46,500 están "Sin asignar", mientras Centro (+69.1 %) y Sur (+36.0 %) compensaron.  
Recomendación: que Ana y el supervisor de Norte revisen antes del 15 de octubre los pedidos "Sin asignar" y la caída de Norte, y que en noviembre midamos si Norte vuelve a vender al menos $150,000 al mes.  
Límite: es una señal para investigar, no una causa comprobada; V-3151 ($301,000) y V-3127 (monto vacío) quedan por confirmar.

---

## 4. Dato y suposición

### Lo que sale de la tabla (datos)

- Total depurado por mes: **julio $707,500** (25 filas), **agosto $686,000** (25 filas, sin V-3127), **septiembre $675,800** (24 filas).
- **Norte:** $257,600 → $183,600 → $46,500 (**−81.9 %** de julio a septiembre).
- **Centro:** $192,500 → $256,500 → $325,500 (**+69.1 %**).
- **Sur:** $151,800 → $144,600 → $206,500 (**+36.0 %**).
- **Occidente:** $105,600 → $101,300 → $97,300 (**−7.9 %**).
- **"Sin asignar":** 6 filas, todas en Norte, por **$187,600** (agosto $141,100; septiembre $46,500). En septiembre las 2 ventas de Norte están "Sin asignar".
- La tabla original tiene 77 filas y 6 columnas; tras depurar quedan 74 filas (una de ellas, V-3127, sin monto) y los 73 montos capturados suman **$2,069,300**.
- La mediana del ticket es **$29,500** y el mayor monto distinto de V-3151 es **$41,300**.

### Lo que estoy suponiendo (suposiciones)

- El periodo de análisis es **julio–septiembre de 2026**; la venta de junio (V-3099) queda fuera.
- V-3160 es **un error de captura**: la misma venta repetida, no dos ventas distintas.
- V-3151 ($301,000) es **probablemente un error de captura**; no lo corrijo ni lo uso en el análisis primario, pero podría ser una venta real y por eso queda por confirmar.
- V-3127 corresponde a una venta real **cuyo monto no se capturó**; no se imputa.
- **"norte" y "Norte"** son la misma región.
- Las filas **"Sin asignar"** son ventas de la región Norte sin vendedor registrado; no sabemos si son ventas de Norte sin atribuir o ventas de otro origen mal codificadas.
- La caída de Norte es una **asociación en los datos**; no sabemos si se debe a desempeño del vendedor, a un problema de registro, a estacionalidad o a demanda. La recomendación es investigar, no afirma causalidad.

---

## 5. Tu revisión

Comparé al menos dos cifras y puntos de la gráfica contra la tabla:

1. **Norte · julio = $257,600.** Suma de las 8 filas de Norte en julio: $16,500 + $25,600 + $39,300 + $36,100 + $39,600 + $38,900 + $38,400 + $23,200 = **$257,600**. Coincide con la gráfica. Incluye V-3106 ($39,300), que venía como "norte"; sin normalizarla, Norte daría $218,300.
2. **Norte · septiembre = $46,500.** Suma de 2 filas: V-3153 ($14,100) + V-3158 ($32,400) = **$46,500**. Coincide con la gráfica; ambas son "Sin asignar".
3. **Centro · septiembre = $325,500.** $659,600 del archivo original − $33,100 (copia duplicada de V-3160) − $301,000 (V-3151 por confirmar) = **$325,500**. Coincide con la gráfica.
4. **Total septiembre = $675,800.** Suma de las 4 regiones en la gráfica: $325,500 + $46,500 + $97,300 + $206,500 = **$675,800**. Coincide con el total de la tabla depurada.
5. **Total julio = $707,500.** $192,500 + $257,600 + $105,600 + $151,800 = **$707,500**. Coincide.

**Corrección durante la revisión:** en una primera pasada desconté V-3160 dos veces (al filtrar por folio eliminé también la venta buena). Al comparar Centro de septiembre contra la tabla, vi que solo debía quitar la copia duplicada: corregí Centro septiembre de $292,400 a **$325,500** y el total de septiembre de $642,700 a **$675,800**.