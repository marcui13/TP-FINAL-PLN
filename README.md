# TUIA NLP 2026 — Trabajo Práctico Final (TUIA Hogar)

Asistente virtual especializado para **TUIA Hogar** (cadena de electrodomésticos con 14 sucursales en Argentina), desarrollado íntegramente en Google Colab utilizando **modelos de lenguaje 100% locales** (sin APIs externas).

## Stack Tecnológico

- **LLM Local:** `Qwen/Qwen2.5-7B-Instruct` (cuantización 4-bit NF4 con `bitsandbytes`)
- **Embeddings:** `intfloat/multilingual-e5-base`
- **ReRanker:** `cross-encoder/mmarco-mMiniLMv2-L12-H384-v1`
- **Base de Datos Vectorial:** `ChromaDB` + búsqueda híbrida (`BM25Okapi` + RRF + ReRank)
- **Base de Datos Tabular:** `SQLite` + `Pandas` (generación dinámica de consultas SQL con soporte de `JOIN`)
- **Base de Datos de Grafos:** `RedisGraph` local (consultas `Cypher` generadas dinámicamente)
- **Agente Autónomo:** `LangChain` ReAct (`doc_search`, `table_search`, `graph_search`, `analytics_tool` con `matplotlib`)

---

## Estructura del Repositorio

```text
TP-FINAL-PLN/
├── TP_Final_PLN_TUIA_Hogar.ipynb   # Cuaderno principal (Ejercicio 1: RAG + Ejercicio 2: Agente ReAct)
├── .gitignore                      # Excluye dataset pesado, bases locales y temporales
├── README.md                       # Documentación del proyecto
└── Informe_TP_Final_PLN.pdf        # Informe técnico (se agrega tras la ejecución en Colab)
```

> **Nota sobre el dataset:** La carpeta `fuentes_de_informacion/` no se versiona en Git por su tamaño (~5.000 reseñas, 50 manuales, FAQs y CSVs). El cuaderno la carga automáticamente desde Google Drive o ruta local.

---

## Mapeo de Fuentes de Datos

| Archivo del Dataset | Fuente de Datos | Ejercicio 1 (RAG) | Ejercicio 2 (Agente) |
| :--- | :--- | :--- | :--- |
| `manuales_productos/` (50 `.md`) | Vectorial (`ChromaDB`) + Grafos (`RedisGraph`) | Procedimientos/soluciones + compatibilidad de repuestos | `doc_search`, `graph_search` |
| `faqs.json` (2.980 Q&A) | Vectorial (`ChromaDB`) | Preguntas frecuentes con metadata | `doc_search` |
| `resenas_usuarios/` (5.000 `.txt`) | Vectorial (`ChromaDB`) | Opiniones de usuarios con puntaje y provincia | `doc_search` |
| `productos.csv` (300) | Tabular (`SQLite`) + Grafos (`RedisGraph`) | Catálogo, precios, categorías y nodos `Producto` | `table_search`, `graph_search`, `analytics_tool` |
| `inventario_sucursales.csv` (4.088) | Tabular (`SQLite`) + Grafos (`RedisGraph`) | Stock/precio por sucursal y relaciones `[:EN_STOCK]` | `table_search`, `graph_search`, `analytics_tool` |
| `ventas_historicas.csv` (10.000) | Tabular (`SQLite`) | Consultas de ventas y rankings | `table_search`, `analytics_tool` |
| `vendedores.csv` (100) | Tabular (`SQLite`) | Rendimiento, sucursal y comisiones | `table_search`, `analytics_tool` |
| `tickets_soporte.csv` (2.000) | Tabular (`SQLite`) | Fallas, resolución y garantía (`JOIN` con `productos`) | `table_search`, `analytics_tool` |
| `devoluciones.csv` (800) | Tabular (`SQLite`) | Motivos, estado y reembolsos | `table_search`, `analytics_tool` |

---

## Cómo ejecutar en Google Colab

1. Subir o crear un acceso directo de la carpeta `fuentes_de_informacion` en Google Drive (por ejemplo, en `Mi unidad/TP-FINAL-PLN/fuentes_de_informacion`).
2. Abrir `TP_Final_PLN_TUIA_Hogar.ipynb` en **Google Colab**.
3. Seleccionar **Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU T4**.
4. Ejecutar todas las celdas en orden:
   - Instalación de dependencias y compilación/arranque local de `redis-server` con `redisgraph.so`.
   - Montaje de Google Drive y carga de modelos locales.
   - Indexación en ChromaDB, SQLite y RedisGraph.
   - Comparativa de clasificadores de intención, Checkpoint obligatorio y bucle conversacional (Ejercicio 1).
   - Ejecución de las pruebas del agente ReAct con generación de gráficos (Ejercicio 2).
