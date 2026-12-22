# CEIM Izaje & Camión Pluma (PWA)

Aplicación web progresiva (PWA) pensada para repasar pruebas y criterios operativos de **camión pluma articulado** e **izaje**, combinando un banco de preguntas editable con referencias técnicas alineadas al enfoque **CEIM / PALFINGER** y lineamientos de transporte/izaje tipo **MEL (Escondida/BHP)**.

> Nota: es una herramienta de apoyo para estudio y preparación; no reemplaza inducciones, planes de izaje aprobados ni certificaciones formales en faena.

## Qué incluye hoy

* **Simulador y banco editable (25 preguntas base):** modos **Estudio** y **Examen**, filtro por categoría (señales manuales ASME, cálculo de cargas, eslingas y ángulos, estabilización y terreno, levante complejo y riesgos, operación y pre-uso), puntaje acumulado en `localStorage`, exportación a JSON y formulario para agregar preguntas propias.
* **Soporte offline (PWA):** instalación en teléfono mediante `manifest.json` y caché local con Service Worker (`ceim-izaje-v2`).

## Enfoque planificado / roadmap

* **Calculadoras de terreno:** volumen y masa (prisma, cilindro y tubería hueca), peso bruto, % de utilización, factor de ángulo ($L/H$), reducción de grilletes ($0^\circ / 45^\circ / 90^\circ$) y conversor de unidades.
* **Validador de plan y complejidad:** apoyo para revisar límites de viento, criterios de izaje complejo y controles FEL / cierres perimetrales.
* **Comparativa dual:** tabla rápida entre criterios de manual operativo y estándar corporativo.
* **Base SQLite / seed (`db/`, `data/`, `scripts/`):** esquemas y scripts opcionales para depurar preguntas y marcar ítems con señales recortadas (`needs_image_review`).

## Instalar en el teléfono

1. Abre `https://izajepro2-glitch.github.io/ceim-izaje-app/` en Chrome (Android) o Safari (iOS).
2. Abre el menú del navegador y selecciona **Agregar a pantalla de inicio** o **Instalar app**.
3. Si ya la tenías instalada antes de actualizar el Service Worker, cierra y reabre la app (o haz recarga forzada) para tomar `ceim-izaje-v2`.

## Estructura del repositorio

* `index.html` — Interfaz, simulador, persistencia local, exportación y registro de preguntas.
* `manifest.json` — Metadatos y configuración de instalación de la PWA.
* `sw.js` — Caché offline (`ceim-izaje-v2`) y limpieza de cachés anteriores.
* `README.md` — Documentación general del proyecto.
