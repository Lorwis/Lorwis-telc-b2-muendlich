# Informe de estado y replanteo: práctica telc B2, Mündlicher Ausdruck

Fecha: 1 de diciembre de 2026
Carpeta revisada: `Proyectos_Web/Mündlichenpro/`

## 1. Alcance de la revisión

| Archivo | Estado de lectura |
|---|---|
| `Estudio_pedagigico./analisis-40-dias-practica-telc-b2.md` | Leído completo |
| `Projecto_web1/dia-1-telc-b2-muendlich.html` (1227 líneas) | Leídas líneas 1–625 y 1180–1227. El resto sigue la misma plantilla (40 tarjetas `tag-01` a `tag-40`) |
| `IA_ideas/Conversación con Obsidian.md` (1076 líneas) | Leído completo |
| `IA_ideas/IA Agentes — Automatizar práctica oral telc.pdf` | No leído (queda pendiente) |

Las carpetas `boda`, `cvdigital`, `Miralumia`, `Proyectos_Claud` y `proyectos_Terminal` no se revisaron.

## 2. Qué existe hoy

- **40 días de práctica** con un tema de Diskussion y otro de Problemlösung por día, dos Redemittel por tema y una consigna.
- **Interfaz HTML** de un solo archivo: 40 tarjetas visibles que se despliegan al pulsarlas, con escala telc de cuatro niveles y cuatro casillas de criterios.
- **Documentación**: análisis pedagógico, tres rúbricas para el Mündlicher Ausdruck y un Beschwerdebrief de referencia (todo en el Markdown de Obsidian).

## 3. Qué se cumple y qué no

| Requisito de la conversación | Estado | Evidencia |
|---|---|---|
| Mínimo 40 días con temas distintos | ✅ Cumple | 40 tarjetas en el HTML y 40 bloques en el análisis |
| Diskussion y Problemlösung en cada día | ✅ Cumple | Cada tarjeta tiene ambas secciones |
| Dos Redemittel por tema | ✅ Cumple | Revisado en las tarjetas visibles |
| Escala telc y cuatro criterios | ✅ Cumple | Bloque `criteria` en cada tarjeta |
| Tarjetas visibles y desplegables | ✅ Cumple | Función `toggleDay` |
| Tres rúbricas solo para Mündlicher Ausdruck | ⚠️ Parcial | Existen en el Markdown, pero no en el HTML, y sus totales no cuadran |
| Feedback: fortaleza, mejora y formulación concreta | ❌ No cumple | Solo hay casillas; no hay campos de texto |
| **Trazabilidad: guardar resultados de las prácticas** | ❌ No cumple | Las casillas se pierden al recargar; no hay almacenamiento ni exportación |
| Cubrir las tres partes del examen oficial | ❌ No cumple | Falta Teil 1 («Über Erfahrungen sprechen») |
| Tiempos de Diskussion coherentes | ⚠️ Contradictorio | Práctica: 60–90 s. El propio análisis dice ca. 5 min para Teil 2 |
| Nombres de archivo y carpeta correctos | ⚠️ Parcial | `dia-1-…` contiene 40 días; «Projecto», «pedagigico», «einschranken» |

## 4. Incoherencias detectadas

1. **Puntuación.** El Markdown asigna 7 / 7 / 7 / 4 puntos por criterio (25 por parte). La Rubrik 1 usa una escala de 1 a 4 por criterio (máximo 16 por parte) pero indica «/ 22» por parte, «/ 66» en total y 9 puntos extra. Ninguna cifra es consistente con las demás.
2. **Tiempo de Diskussion.** La práctica indica 60–90 s; el análisis de Obsidian indica unos 5 minutos para Teil 2.
3. **Nombres de las partes.** El proyecto usa «Problemlösung». El Übungstest oficial de 2019 llama a Teil 3 «Gemeinsam etwas planen».
4. **Formato de grupo.** El Obsidian indica que la prueba se hace en pareja. Según la fuente oficial, el Prüfungsgespräch puede ser con dos o tres participantes.
5. **Claim sin implementar.** El Obsidian dice que las tarjetas tienen «posibilidad de marcar fortalezas, áreas de mejora y formulaciones concretas». El HTML no tiene esos campos.

## 5. Contraste con el examen oficial

Según las fuentes de telc y de preparación, el Mündlicher Ausdruck B2 tiene tres partes: Teil 1 «Über Erfahrungen sprechen» (unos 1,5 minutos por persona, según el Obsidian y fuentes de preparación), Teil 2 «Diskussion» y Teil 3 «Gemeinsam etwas planen». El examen se hace con dos o tres participantes, dura unos 15 minutos y prevé 20 minutos de preparación.

Consecuencias para el proyecto:

- Falta una de las tres partes del examen oral (Teil 1), que hoy no tiene ni una tarjeta.
- Teil 2 y Teil 3 existen, pero con tiempos y nombres que hay que confirmar.
- No verifiqué todavía los cuatro criterios oficiales contra el documento de telc; hay que comprobarlo antes de fijar las rúbricas.

Fuentes consultadas:

- telc, Deutsch B2 Tipps zur Prüfungsvorbereitung (prelive.telc.net)
- telc, Übungstest 1 Deutsch B2 (shop.telc.net, 2019)
- telc, Prüfungstraining telc Deutsch B2, Probekapitel (telc.net)

## 6. Decisiones tomadas

1. Las prácticas son las de telc (no las de terminal).
2. Se usan los tiempos oficiales de práctica: 5 minutos por parte para Teil 2 (Diskussion) y Teil 3 (Gemeinsam etwas planen).
3. Teil 1 («Über Erfahrungen sprechen») no entra en la app; se practica aparte.

## 7. Qué se aplicó en esta versión

- **Registro (trazabilidad).** Cada evaluación se guarda en el navegador y se exporta a CSV con fecha, día, parte, nivel por criterio, total, fortaleza, mejora, formulación, duración, quién observa y observación. Los CSV se pueden importar de nuevo, así que el registro puede pasar entre el iPhone y el Mac.
- **Temporizador de 5 minutos** por parte, con el tiempo realmente usado guardado en el registro.
- **Escala única** de cuatro niveles (4 = B2 erfüllt … 1 = Nicht erfüllt). Puntuación interna de entrenamiento, sobre 16 por sesión. Ya no hay 7/7/7/4 ni «/ 22» ni «/ 66» en la app.
- **Notas del observador** en pestaña propia: día, parte y texto libre con el nombre de quien observa.
- **Inicio** con progreso de los 40 días, nivel medio, criterio más débil y sesiones por parte.
- **Teil 3** renombrada de «Problemlösung» a «Gemeinsam etwas planen». Los textos de tareas se mantienen, pero conviene revisarlos.
- **Typo** «einschranken» corregido en el análisis.

## 8. Pendiente

1. **Teil 3 con tareas de conflicto.** Unas 24 de las 40 tareas son «Findet eine Lösung» (resolver un conflicto). El examen oficial pide planear algo en conjunto. Hay que reequilibrar.
2. **Criterios oficiales.** No he verificado los cuatro criterios ni su ponderación contra el documento oficial de telc. La escala interna no debe presentarse como puntuación oficial.
3. **Tiempo de preparación.** En el examen hay 20 minutos de preparación; en la app no hay preparación guiada.
4. **Pruebas en navegador.** He comprobado la sintaxis del JavaScript, pero no he probado la app en iPhone ni en Safari. Hay que probar guardar, exportar e importar antes de usarla para evaluar.
