# GameSense — Tu Entrenador de Videojuegos con Inteligencia Artificial

## El problema
Nuestro sistema ayuda a jugadores de videojuegos competitivos tipo Battle Royale (Free Fire / PUBG Mobile) del CECyTEM Plantel 33 Capula a comprender qué factores determinan su rendimiento y cómo mejorar su estrategia, a partir de sus estadísticas de partidas (eliminaciones, posición final, tiempo de supervivencia, daño y precisión), sus consultas en lenguaje natural y sus capturas de pantalla, entregando un diagnóstico integral y recomendaciones tácticas accionables, porque hoy el jugador solo revisa cada partida de forma aislada sin identificar los patrones estadísticos ni visuales que explican sus derrotas.

## Los datos
Todos los archivos residen en la carpeta `datos/` y fueron estructurados, limpiados y documentados por Yoali:

| Archivo / Carpeta | Descripción y columnas principales | Origen |
| :--- | :--- | :--- |
| `datos/partidas.csv` | 100 registros de partidas con `id_partida`, `mapa`, `eliminaciones`, `posicion_final`, `tiempo_supervivencia_min`, `dano_total`, `precision_disparo` y `nivel_desempeno`. | Registros simulados realistas basados en métricas de partidas reales, etiquetados por el equipo. |
| `datos/consultas.csv` | 94 preguntas cotidianas de jugadores etiquetadas en 3 intenciones (`analizar_rendimiento`, `recomendacion_tactica`, `consulta_pantalla_hud`). | Redactadas y clasificadas manualmente por el equipo. |
| `datos/catalogo_pantallas.csv` | Catálogo descriptivo de las 3 interfaces evaluadas (`victoria_booyah`, `eliminacion_derrota`, `inventario_loot`) con patrón detectado y acción recomendada. | Documentación propia de interfaces de juego. |
| `datos/capturas_ejemplo/` | 12 imágenes de referencia (4 por categoría en formato `.png`) organizadas en subcarpetas homónimas al catálogo. | Capturas de referencia generadas con paletas HUD representativas. |
| `datos/pruebas.csv` | Matriz de 8 casos de prueba (normales, límite, error y sorpresa) con resultados esperados. | Casos diseñados para validación del pipeline. |

## Los tres submódulos
- **Submódulo 1 — Machine Learning (`RandomForestClassifier`):** Entrena con el 75% de `partidas.csv` (validado con el 25% restante, alcanzando **96.0% de exactitud**) para clasificar cualquier partida nueva en `alto_rendimiento`, `requiere_ajuste_tactico` o `riesgo_eliminacion_temprana`, comparándola contra el promedio de mejores y peores partidas.
- **Submódulo 2 — Procesamiento de Lenguaje Natural (`TfidfVectorizer` + `MultinomialNB` + `SpeechRecognition`):** Limpia y vectoriza preguntas escritas o transcritas por voz para clasificar la intención del jugador (**87.5% de exactitud** en prueba, reproducido con el split estratificado actual) y devolver diagnósticos personalizados. La consulta aislada `precision` se enruta a análisis de rendimiento.
- **Submódulo 3 — Visión Artificial (Histogramas RGB + Similitud Coseno):** Extrae vectores normalizados de color en espacio RGB de las capturas subidas y los compara contra las imágenes de `datos/capturas_ejemplo/` para identificar si la pantalla corresponde a victoria, derrota o gestión de inventario.

## Cómo se instala
```bash
pip install -r requirements.txt
```

## Cómo se ejecuta
```bash
streamlit run app.py
```

## Enlace de la app
- Repositorio y despliegue en Streamlit Community Cloud: `https://gamesense-338-yoali.streamlit.app` *(verificar disponibilidad en rama `main`)*.

## Pruebas
| Caso | Entrada principal | Resultado esperado | Resultado obtenido | ¿Pasó? |
| :--- | :--- | :--- | :--- | :--- |
| Normal 1 | 8 kills, Top 1, 18 min, 2100 daño, 45% precisión + captura victoria | `alto_rendimiento` + `victoria_booyah` | `alto_rendimiento` + `victoria_booyah` | Sí |
| Normal 2 | 1 kill, Top 34, 3 min, 210 daño + pregunta sobre caída | `riesgo_eliminacion_temprana` + `recomendacion_tactica` | `riesgo_eliminacion_temprana` + `recomendacion_tactica` | Sí |
| Normal 3 | 4 kills, Top 8, 12 min + captura de mochila | `requiere_ajuste_tactico` + `inventario_loot` | `requiere_ajuste_tactico` + `inventario_loot` | Sí |
| Límite 1 | Consulta de 1 palabra (`"precision"`) + valores mínimos | Clasifica sin detenerse | `riesgo_eliminacion_temprana` + `analizar_rendimiento` | Sí |
| Límite 2 | Consulta de 1 palabra (`"ganar"`) + valores máximos | Clasifica sin detenerse | `alto_rendimiento` + `recomendacion_tactica` | Sí |
| Error 1 | Consulta vacía (`""`) | Muestra `st.warning` sin caerse | Aviso controlado mostrado | Sí |
| Error 2 | Métricas fuera de rango o archivo corrupto en cargador de imagen | Muestra `st.warning` para métricas y `st.error` para imagen sin caerse | Avisos controlados en ambos casos | Sí |
| Sorpresa 1 | Pregunta combinada sobre mucho daño y pocas bajas | `recomendacion_tactica` coherente | `recomendacion_tactica` | Sí |

## Limitaciones
- **Limitación honesta:** El módulo de Visión Artificial clasifica capturas mediante comparación de histogramas de color RGB y similitud coseno en lugar de una red neuronal convolucional profunda (CNN), por lo que puede confundir capturas externas con iluminación muy distinta a las referencias. Como siguiente paso, se ampliaría el dataset visual con capturas reales en distintas resoluciones y se integraría reconocimiento óptico de caracteres (OCR) para leer cifras directamente del marcador.

## Equipo
- **Yoali** — Desarrollo integral del pipeline (recolección y limpieza de datos, entrenamiento de modelos S1/S2/S3, interfaz en Streamlit, documentación y pruebas) — CECyTEM Plantel 33 Capula, Grupo 338.
