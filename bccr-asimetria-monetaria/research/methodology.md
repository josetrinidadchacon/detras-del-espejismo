# Metodología y reglas de evidencia

## 1. Unidad de análisis
Usar frecuencia diaria para operaciones MONEX cuando exista información; frecuencia mensual para series macroeconómicas comparables; frecuencia trimestral para variables disponibles solo con esa periodicidad. No mezclar frecuencias sin documentar la agregación.

## 2. Clasificación de operaciones cambiarias
Cada operación debe clasificarse en una y solo una categoría primaria, según la documentación oficial:
- `stabilization_buy`: compra de dólares por estabilización.
- `stabilization_sell`: venta de dólares por estabilización.
- `own_reserves_buy`: compra para acumulación de reservas propias.
- `own_reserves_sell`: venta asociada a operaciones propias, si existiera.
- `spnb_buy`: compra de dólares vinculada al SPNB.
- `spnb_sell`: venta de dólares vinculada al SPNB.
- `other` / `unknown`: solo cuando la fuente no permita clasificarla.

No inferir la categoría a partir del signo de la operación. Conservar la etiqueta original de la fuente y documentar cualquier reclasificación.

## 3. Episodios cambiarios
Definir episodios con reglas explícitas y análisis de sensibilidad. Registrar:
- inicio y fin;
- variación acumulada y anualizada del tipo de cambio;
- volatilidad;
- volumen negociado;
- condiciones internacionales;
- flujos privados disponibles;
- operaciones del BCCR por categoría.

Evitar seleccionar episodios únicamente porque respaldan una narrativa.

## 4. Política monetaria
Construir series de TPM, inflación general y subyacente, expectativas a 12 y 24 meses, tasas activas/pasivas o rendimientos comparables en colones y dólares, y tasas externas relevantes.

Para tasas reales, preferir tasas ex ante calculadas con expectativas compatibles en horizonte y definición. No restar inflación interanual observada a una tasa anualizada sin advertir la limitación.

## 5. Identificación y causalidad
La coincidencia temporal no demuestra causalidad. Para estimar efectos:
- distinguir decisiones anticipadas de sorpresas monetarias;
- controlar por tasas internacionales, riesgo, flujos de divisas y actividad;
- documentar supuestos de identificación;
- probar especificaciones alternativas;
- reportar intervalos de incertidumbre;
- no presentar escenarios contrafactuales como observaciones.

## 6. Jerarquía de evidencia
1. Datos y documentos oficiales originales.
2. Documentos técnicos y académicos con metodología verificable.
3. Investigación independiente.
4. Medios como pistas y contexto, no como sustituto de documentos primarios.

## 7. Registro de afirmaciones
Toda afirmación importante debe tener un ID en `sources/claim-evidence-register.csv`, fuente, página/tabla/serie, fecha, extracto o descripción precisa, interpretación y limitaciones.

## 8. Reproducibilidad
- No editar `data/raw/`.
- Guardar scripts y parámetros usados para producir `data/processed/`.
- Registrar unidades, periodicidad, cobertura, revisiones y valores faltantes.
- Conservar versiones descargadas cuando una serie oficial sea revisada.
