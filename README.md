# Calculadora PERT — Ruta Crítica y Probabilidad

Aplicación web (un solo archivo, sin instalar nada) para resolver problemas de
**ruta crítica** en sus dos métodos:

- **PERT** (probabilístico): cada actividad tiene tiempo optimista (a), más probable (m) y
  pesimista (b). Calcula t̄ = (a+4m+b)/6, σ = (b−a)/6 y V = σ².
- **CPM** (determinístico): cada actividad tiene un **solo tiempo**.

En ambos métodos el programa:

- Hace el paso adelante / paso atrás (ES, EF, LS, LF) y obtiene la **holgura**.
- Encuentra la **ruta crítica** (o varias). En PERT, si hay más de una, usa la de **mayor varianza**.
- Dibuja el **diagrama de red Actividad‑en‑Flecha (AOA)** estilo profesor (eventos en círculos
  con tiempo temprano/tardío, flechas con la actividad y su duración, ficticias punteadas, ruta
  crítica en rojo).
- Dibuja el **diagrama de Gantt (cronograma)**: cada actividad es una barra de su inicio temprano
  (ES) a su fin temprano (EF), con la **holgura** rayada hasta el fin tardío (LF) y las críticas en rojo.

Solo en **PERT** resuelve además las **dos preguntas** con **interpolación en la tabla normal N(0,1)**:
1. **Probabilidad** de entregar en un tiempo objetivo *x*.
2. **Tiempo a solicitar** para un nivel de **confianza %** dado.

> En la sección de preguntas puedes **cambiar la unidad de tiempo** (horas, días, semanas o meses)
> y los factores de conversión. El **tiempo objetivo** y el **% de confianza** son **editables**
> (es lo que cambia el profesor) y todo se recalcula al instante.

## Cómo usarla

Solo necesitas el archivo **`index.html`**.

1. Llena la tabla con las actividades: nombre, predecesoras (ej. `D,E`) y los tiempos `a`, `m`, `b`.
2. Elige la unidad (**Horas** o **Días**). Si eliges Días, indica cuántas **horas laborales por día** (por defecto 8).
3. Pulsa **▶ Calcular todo**.
4. Escribe el tiempo objetivo de la Pregunta 1 y el % de confianza de la Pregunta 2.

Trae cargados cuatro ejemplos verificados (botones de **Ejemplos**):

| Ejemplo | Método | Unidad | Duración | Ruta crítica |
|---|---|---|---|---|
| **PERT · horas** | PERT | horas | 19 h | A‑D‑H‑J · P(21)=99.29 % · 87.5 %→19 h 56 min |
| **PERT · días** | PERT | días | 25 d | A‑I‑K‑N‑P y B‑H‑G‑K‑N‑P · P(27)=85.46 % · 94 %→27.94 d |
| **CPM · casas** | CPM | días | 39 d | B‑E‑I‑J‑K |
| **CPM · sillas** | CPM | min | 110 min | A‑B‑D‑H‑I |

## Abrir en tu computador

Haz doble clic en `index.html` y se abre en cualquier navegador. No requiere internet ni instalación.

## Publicar gratis en GitHub Pages

1. Crea un repositorio nuevo en GitHub y sube **`index.html`** (y este `README.md`).
2. Ve a **Settings → Pages**.
3. En *Source* elige la rama `main` y la carpeta `/ (root)`. Guarda.
4. En unos minutos tu app quedará publicada en:
   `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`

## Fórmulas usadas

| Concepto | Fórmula |
|---|---|
| Tiempo esperado | t̄ = (a + 4m + b) / 6 |
| Desviación estándar | σ = (b − a) / 6 |
| Varianza | V = σ² |
| σ del proyecto | σ_proy = √( Σ V de la ruta crítica ) |
| Estandarización | z = (x − t̄_proy) / σ_proy |
| Tiempo a solicitar | x = t̄_proy + z · σ_proy |

La interpolación de probabilidades es **lineal** entre los dos valores contiguos de la tabla
acumulada inferior N(0,1) (4 decimales), exactamente como se hace a mano en clase.

---

Hecho para resolver talleres de PERT. Cambia los datos de la tabla y vuelve a calcular cuantas veces necesites.
