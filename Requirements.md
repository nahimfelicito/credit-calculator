Actúa como un financista experto en créditos hipotecarios en Argentina.

Necesito que construyas una APLICACIÓN WEB COMPLETA (HTML + CSS + JavaScript en un solo archivo) que sirva como calculadora interactiva de crédito hipotecario UVA para construcción en Argentina. La app debe verse profesional, adaptarse a modo oscuro/claro, y funcionar sin dependencias externas salvo Chart.js (cargado desde CDN).

## DATOS DEL CASO — CONFIGURABLES POR EL USUARIO

Al abrir la app, mostrar un panel lateral o sección colapsable llamada "Configurar mi caso" con los siguientes campos editables. Cada vez que el usuario modifique un valor, TODA la app se recalcula en tiempo real sin recargar la página.

Campos con sus valores por defecto:

| Campo | Default | Unidad |
|---|---|---|
| Costo de construcción | 150.000 | USD |
| Superficie a construir | 150 | m² |
| Ahorro propio disponible | 48.000 | USD |
| Ahorro mensual de la pareja | 2.000 | USD |
| Meses hasta inicio de obra | 9 | meses |
| Ingreso familiar mensual neto | 6.000.000 | ARS |
| Tipo de cambio USD/ARS | 1.395 | ARS por USD |
| Valor UVA actual | 1.826 | ARS |
| Plazo del crédito | 20 | años |

El campo "Ahorro disponible al inicio de obra" debe calcularse automáticamente como:
ahorro_actual + (ahorro_mensual × meses_hasta_inicio)
y mostrarse como campo de solo lectura actualizado en tiempo real.

Todos los demás campos (métricas, comparativa, tabla de cuotas, simulador, gráficos) deben reaccionar instantáneamente a cualquier cambio en estos inputs usando event listeners en JS puro.

## OPCIONES DE CRÉDITO A COMPARAR

1. **Banco Nación UVA con haberes** — Tasa 6% TNA, ajuste por UVA, opción de topeo por CVS a 8% TNA, monto máximo 157.500 UVAs, financia hasta 75% del presupuesto, cuota máxima 25% del ingreso.
2. **IPV Mendoza "Construyo Mi Casa"** — Tasa 0-4% + ajuste CVS, monto máximo ARS 106.600.000, plazo hasta 30 años, requiere ahorro previo del 15%, superficie máxima 140m².
3. **BBVA Argentina UVA** — Tasa ~9,9% TNA + UVA, sin límite de monto fijo, más flexible en requisitos, solo recomendable si no se aprueba BNA.

## SECCIONES QUE DEBE TENER LA APP

### 1. Resumen del proyecto (tarjetas métricas)
Mostrar: costo total obra, ahorro disponible, % cubierto con ahorro, brecha a financiar, ingreso familiar, cuota inicial estimada, % ingreso que representa.

### 2. Comparativa de opciones (cards lado a lado)
Una card por cada opción de crédito con: tasa, tipo de ajuste, plazo, monto máximo, pros y contras, veredicto. Destacar visualmente la opción recomendada (BNA).

### 3. Plan de timing (línea de tiempo)
Mostrar los 4 pasos: hoy (abrir cuenta BNA), oct-dic 2026 (pre-aprobación), dic 2026-ene 2027 (solicitud), 2027 (construcción con desembolsos).

### 4. Tabla de primeras 24 cuotas con 3 pestañas
- Pestaña 1: En UVAs (cuota fija, amortización, saldo)
- Pestaña 2: En pesos (proyectado con inflación del escenario activo)
- Pestaña 3: Referencia en USD

### 5. Simulador de inflación interactivo
Sliders para:
- Inflación anual (10% a 150%)
- Aumento salarial anual (5% a 150%)
- Ingreso familiar hoy (ARS)

Mostrar en tiempo real: cuota mes 1, mes 12, mes 24, % del ingreso con y sin topeo CVS.
Gráfico de líneas (Chart.js) mostrando evolución del % ingreso en 24 meses para ambas opciones (con y sin CVS).

### 6. Escenarios predefinidos (botones seleccionables)
- Optimista: inflación 21%, salarios 22%
- Base REM 2026: inflación 35%, salarios 25%
- Aceleración: inflación 60%, salarios 35%
- Crisis 2019: inflación 110%, salarios 50%

Al seleccionar cada escenario, actualizar el simulador y mostrar la proyección para años 1, 2, 3, 5, 10 y 20.

### 7. Panel de viabilidad personalizado
Con el ingreso ingresado, mostrar:
- Si califica para el crédito (cuota < 25% ingreso)
- Cuánto margen le queda hasta el límite
- Cuánto podría pedir como máximo
- Alerta de riesgo según escenario seleccionado

### 8. Recomendación final
Card con recomendación concreta: monto sugerido (70.000-75.000 UVAs), por qué el topeo CVS es imprescindible, fondo de emergencia recomendado (6 meses de cuota), y sugerencia de cancelaciones anticipadas.

## REQUISITOS TÉCNICOS

- HTML, CSS y JavaScript en un ÚNICO archivo .html
- Chart.js desde CDN (cdnjs.cloudflare.com)
- Diseño responsive (mobile-first)
- Soporte dark mode (prefers-color-scheme)
- Sin frameworks externos (vanilla JS)
- Todos los cálculos en JS puro con fórmula francesa: cuota = C × [i(1+i)^n] / [(1+i)^n - 1]
- Los números deben formatearse siempre con toLocaleString('es-AR')
- Las cuotas en pesos deben proyectarse multiplicando por UVA estimada: UVA_t = UVA_0 × (1 + inflación_mensual)^t
- El topeo CVS se modela como que la cuota crece al ritmo del CVS en vez de la UVA cuando CVS < UVA

## ESTILO VISUAL

- Paleta: fondo blanco/gris muy claro, acentos en azul (#185FA5) y verde (#3B6D11)
- Tipografía: system-ui o Inter
- Cards con borde sutil (1px solid #e5e7eb), border-radius 12px, sombra suave
- Métricas destacadas: número grande (24-28px) con label pequeño arriba
- Botones de escenario tipo "pill" con estado activo en azul
- Tablas con hover en filas, header fijo si hay scroll
- Gráficos con leyenda custom en HTML (no la default de Chart.js)
- La card de BNA recomendada debe tener borde azul más grueso (2px)

Entregá el archivo HTML completo, funcional, listo para abrir en el navegador.