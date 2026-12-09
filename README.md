# HAVI: de la banca que te dice qué pasó a la que te ayuda a decidir

Proyecto del equipo **FoxCoding** para el **Datathon Hey Banco 2026**, celebrado en el Tecnológico de Monterrey.

Hey Banco nos dio dos conjuntos de datos: cerca de 50 mil interacciones anonimizadas entre clientes y su asistente virtual **Havi**, y un perfil sintético de clientes y productos. El reto era encontrar dónde se rompe la experiencia del cliente y proponer cómo resolverlo.

Nuestra respuesta tiene dos partes:

1. **Diagnóstico ("La fricción invisible").** Clasificamos cada mensaje por intención, tema y emoción para medir qué temas generan más frustración, miedo o urgencia, y cuántos clientes afectan.
2. **Propuesta (HAVI prescriptivo).** Un prototipo de app en el que Havi deja de solo responder preguntas: avisa antes de que haya un problema, recomienda acciones (ahorrar, invertir, pausar un gasto) y ajusta el tono según cómo se siente el cliente.

## Enlaces

| Qué | Dónde |
|-----|-------|
| Presentación y dashboard (dar clic en **Vista usuario**) | https://heyia-e8e97.web.app/ |
| Prototipo de la app HAVI | https://hey-banco.vercel.app/ |
| Notebook de ciencia de datos (EDA y modelos) | [Google Colab](https://colab.research.google.com/drive/1bkh_mDo6JgdXSGFcyvg6__vrKwewrqdd?usp=sharing) |

## Cómo funciona

```mermaid
flowchart LR
    subgraph Datos["1 · Datos de Hey Banco"]
        A[Conversaciones con Havi<br/>50k mensajes]
        B[Clientes y productos<br/>sintéticos]
    end

    subgraph Analisis["2 · Análisis en R"]
        C[Limpieza de texto] --> D[Intención<br/>queja / consulta / positivo]
        D --> E[Tema<br/>p. ej. transferencias, tarjeta, acceso]
        D --> F[Sentimiento y emoción<br/>frustración, miedo, urgencia...]
        E --> G[Matriz impacto × fricción]
        F --> G
        G --> H[Prioridades de negocio<br/>problema estructural, quick win...]
    end

    subgraph Producto["3 · Producto"]
        I[Dashboard<br/>La fricción invisible]
        J[App HAVI<br/>alertas y recomendaciones]
    end

    A --> C
    B --> I
    H --> I
    H --> J
```

**Paso a paso:**

1. **Limpieza.** Se normaliza cada mensaje del cliente: minúsculas, sin acentos, sin signos ni números, sin palabras vacías ("hola", "gracias", "por favor"...).
2. **Intención.** Reglas de palabras clave separan cada mensaje en *queja* ("no puedo", "error", "rechazado"), *consulta* ("cómo", "dónde", "puedo") o *positivo*.
3. **Tema.** Las quejas y consultas se asignan a categorías concretas: problemas con transferencias, tarjeta rechazada, acceso, cargos no reconocidos, cashback, inversiones, etc.
4. **Sentimiento y emoción.** Se calcula el sentimiento con `syuzhet` y se detecta la emoción dominante con un diccionario adaptado a banca: frustración, urgencia, miedo, confusión, confianza o interés.
5. **Fricción e impacto.** Por tema se calcula el *volumen* (cuántos mensajes), la *fricción* (porcentaje con emoción negativa) y la *severidad* (el miedo pesa más que la urgencia). Con eso se arma una matriz estilo consultoría que separa problemas estructurales, dolores puntuales, oportunidades de optimización y temas menores.
6. **Impacto de negocio.** A cada caso negativo se le asigna un costo estimado para ordenar qué conviene atender primero.
7. **Producto.** Los hallazgos alimentan el dashboard (que además cruza los perfiles de clientes y productos) y el diseño de la app HAVI.

## Los datos

### Conversaciones con Havi (`data/raw/conversaciones/`)

Mensajes de clientes con el asistente virtual, anonimizados y en español.

- **49,999 interacciones**, **24,119 conversaciones**, **15,025 usuarios**, de enero a noviembre de 2025 (las fechas están desplazadas, pero conservan el orden).
- Cada fila es un turno: lo que escribió el cliente (`input`), lo que respondió Havi (`output`), la fecha, el id de conversación, el id de usuario y el canal (texto o voz).
- La mayoría de las conversaciones son de un solo turno; agrupando por `conv_id` se reconstruyen las de varios turnos.

Detalle completo en [data/raw/conversaciones/README.md](data/raw/conversaciones/README.md).

### Clientes y productos (`data/raw/clientes_productos/`)

Datos **100 % sintéticos** que simulan la base de clientes de Hey Banco.

- **`hey_clientes.csv`**: un registro por usuario con edad, género, estado, ocupación, ingreso, antigüedad, si es Hey Pro, score de buró, días desde el último login, satisfacción (NPS) y señales de uso atípico.
- **`hey_productos.csv`**: los productos de cada usuario (débito, tarjetas de crédito, créditos personal/auto/nómina, inversión, seguros, cuenta de negocios) con saldo, límite, utilización, tasa y mensualidad.

Ambas tablas se unen por `user_id`. El diccionario completo está en [DICCIONARIO_DATOS.md](data/raw/clientes_productos/DICCIONARIO_DATOS.md). Contempla también una tabla de transacciones (`hey_transacciones.csv`) que no está incluida en este repositorio.

### Resultados del análisis (`data/processed/`)

| Archivo | Contenido |
|---------|-----------|
| `dataset_con_sentimiento_emociones.csv` | Las 50k conversaciones con intención, tema, sentimiento, emoción y clúster emoción-tema |
| `quejas_clasificadas.csv` / `.xlsx` | Solo quejas, con su categoría |
| `consultas_clasificadas.csv` / `.xlsx` | Solo consultas, con su categoría y sentimiento |
| `otros_consultas.csv` | Consultas que no encajaron en ninguna categoría (para revisión manual) |

## Estructura del repositorio

```
.
├── data/
│   ├── raw/                 Datos originales entregados por Hey Banco
│   │   ├── conversaciones/
│   │   └── clientes_productos/
│   └── processed/           Salidas del análisis en R
├── analysis/                Proyecto de R (abrir analysis.Rproj)
│   ├── 01_limpieza_clasificacion_sentimiento.R
│   ├── 02_nlp_intencion_emociones.R
│   ├── 03_auto_insights.R
│   ├── 04_matriz_impacto_friccion.R
│   └── 05_estrategia_negocio.R
├── dashboard/               Presentación y dashboard (HTML estático)
├── web/                     Prototipo de la app HAVI (Next.js)
└── docs/                    Reporte de resultados y bitácora de decisiones
```

## Cómo correrlo

**Análisis (R).** Abre `analysis/analysis.Rproj` en RStudio y ejecuta los scripts en orden. Las rutas son relativas a `analysis/`. Paquetes usados: `readr`, `dplyr`, `tidyr`, `stringr`, `tidytext`, `stopwords`, `syuzhet`, `ggplot2`, `ggrepel`, `scales`.

**Dashboard.** Es una página estática que lee los CSV que tiene al lado, así que necesita servirse por HTTP (abrir el archivo directamente bloquea la carga de los CSV):

```bash
cd dashboard
python -m http.server 8000
# abrir http://localhost:8000
```

**App HAVI.**

```bash
cd web
npm install
npm run dev
# abrir http://localhost:3000
```

La app es un prototipo de interfaz: usa datos de ejemplo (`web/lib/mock-data.ts`) y no se conecta a un backend.

## Arquitectura propuesta

Para producción planteamos desplegar HAVI en AWS: Python sobre AWS Lambda, Amazon Bedrock y Amazon Lex para la parte conversacional, Amazon S3 y Aurora Serverless para los datos, y enmascaramiento de datos personales con cifrado AES-256. Esta arquitectura está descrita en la presentación; el código de este repositorio no la implementa.

## Equipo

**FoxCoding**, Datathon Hey Banco 2026.
