# Pendientes de la tesis

Estado al 2 de diciembre de 2026. La tesis compila sin errores ni referencias indefinidas (107 páginas). Los objetivos son los aprobados y no se modifican.

## 0. Revisión entre pares (Steven Luna y Wilman Morocho, 30/11 y 1/12/2026)

Las rúbricas están en `RevisioParesamiPersona/`. Cambios aplicados el 2 de diciembre de 2026:

| Observación | Revisor | Cambio |
|---|---|---|
| Faltan el objetivo general y los específicos en la Introducción | Steven y Wilman | Se añadieron, con la redacción literal aprobada, después de la pregunta de investigación. También siguen en la Sección 6.2. |
| El ODS aparece antes del movimiento 2 | Wilman | El párrafo del ODS 11, la Política de Transformación Digital y las líneas UNL pasó al movimiento 3 (propuesta y aporte). |
| Falta una figura en Trabajos relacionados | Wilman | Nueva Figura 5 (TikZ): los diez trabajos agrupados en tres líneas, con el aporte y el vacío de cada una y la posición del TIC. |
| Referencia rota en la p. 79 («Tabla eftab:ejecucion») | Steven | Corregido el `\ref{tab:ejecucion}`. |
| Redundancia entre las leyendas de las figuras y el texto | Wilman | Se quitaron de los 24 diagramas UML (`ArbolEc-Movil/documentation/diagrams`) los títulos, los subtítulos, las notas explicativas y los avisos «Continúa en la página». En el modelo de dominio, «ver página N» se cambió por el nombre del bloque. Los PNG se reexportaron y se copiaron a `images/resultados/diagramas/`. |
| Las Conclusiones no mencionan la pregunta de investigación | Wilman | La conclusión 1 responde de forma explícita a la pregunta y al objetivo general, indicador por indicador. |
| La Conclusión 3 deja abierta la exactitud GNSS porque la Tabla 17 está pendiente | Steven | Ahora separa lo que mide el entorno simulado (la arquitectura no altera la coordenada) de lo que depende del receptor GNSS. Queda pendiente el dato real (ver sección 1). |
| Las Recomendaciones no hacen referencia a los trabajos relacionados | Wilman | Hay un párrafo inicial y siete recomendaciones. Se vinculan con [Herrera], [Zhao], [Veas-Castillo], [Moinard], [Iranzo] y [Bhoye]. Son nuevas la de exactitud posicional y la de evaluar el reporte ciudadano. |
| Bibliografía: fechas inconsistentes, mayúsculas, falta el lugar en conferencias, prefijo de página | Wilman | Ver detalle abajo. |
| Resultados con apartados pendientes | Steven y Wilman | Se mantienen hasta tener los datos de la prueba con dispositivos reales (decisión del autor, ver sección 1). |

Detalle de la bibliografía:
- **Fechas:** los meses escritos como `{jan}` o `{10}` aparecían como «jan 2022» y «10 2024»; ahora usan las macros de BibTeX (Jan., Oct.).
- **Mayúsculas:** se protegieron los nombres propios y las siglas que IEEEtran pasaba a minúscula (Rome, Loja, Kyoto City, Ecuadorian, Peru, Flutter, P2P, Byzantine, SQLite, GIS, ACID, SQuaRE, QField, Scrum, React Native, entre otros). El nombre de la revista de Mazurova ya no está todo en mayúsculas.
- **Lugar en conferencias:**
  - AICCSA 2023: Giza, Egipto, dic. 2023.
  - ICETEMS: Nagpur, India, mar. 2026. Es la 3.ª edición; la entrada decía «ICETEMS 2025» por error.
- **Prefijo de página:**
  - Los rangos escritos con «–» salían como «p. 22–28»; ahora salen como «pp.».
  - Los números de artículo salen como «Art. no.» (IEEE). Para eso se modificó `format.pages` en el `IEEEtran.bst` local.
- **Otros:**
  - FIPS 180-4 pasó a informe técnico (antes se imprimía con comillas duplicadas).
  - Se unificaron las notas «consultado el…».

## 1. Prueba con dispositivos reales (lo principal)

Llena la plantilla `Plantilla_prueba_dispositivos_reales.docx` y pásamela con:

- las exportaciones del teléfono del líder (Mis Registros → exportar JSON);
- los registros del servidor de ensayo;
- las coordenadas de referencia del receptor GNSS.

Con esos datos se completan:

| Dónde | Qué falta |
|---|---|
| `secciones/10_resultados.tex`, Tabla 14 (sección 7.2.2.2) | Ejecución de la prueba: fechas, teléfonos, árboles, cortes, registros, referencias e incidencias. |
| `secciones/10_resultados.tex`, Tabla 17 (sección 7.2.3.2) | Indicadores en A y B, incluida la exactitud geográfica (RMSE frente a la referencia GNSS). |
| `secciones/11_discusion.tex` | Comparar los resultados simulados con los reales; decidir si el TRL pasa de 4 a 5. |
| `secciones/12_conclusion.tex` | Añadir los resultados reales a la conclusión del OE2 y revisar la conclusión general. |
| `secciones/05_resumen.tex` y `06_abstract.tex` | Añadir los resultados reales sin pasar de 250 palabras. |
| `secciones/09_metodologia.tex` (sección 6.1.2) | Ajustarla solo si la prueba difiere de lo previsto (7 participantes, 12 árboles, 2 brigadas). |

## 2. Documentos que debes aportar

- [x] **Anexos A a F** (requisitos IEEE 830, arquitectura v2.0, guía de uso, plan, encuesta e informe de usabilidad): incorporados el 2 de diciembre de 2026 con letra, título y enlace a Drive (sin insertar los PDF). El índice y las instrucciones para agregar otros están en `anexos/README.md`.
- [ ] **Datos personales en el documento del Anexo A:** la sección «Personal involucrado» muestra teléfonos celulares y correos, y el enlace es público. Confirmar si deben quedar visibles o subir a Drive una versión sin ellos.
- [ ] **Resumen y Abstract:** no mencionan la validación de usabilidad (SUS 75,63). Decidir si se agrega sin pasar de 250 palabras.
- [ ] **Anexo de declaración de uso de IA:** la sección 6.6.5 lo menciona, pero no existe todavía. Debe incluir Claude Code (redacción, formato LaTeX y scripts de la evaluación simulada).
- [ ] **Dedicatoria y agradecimientos:** todavía tienen texto de ejemplo (`03_dedicatoria.tex`, `04_agradecimientos.tex`).
- [ ] **Certificación del director,** firmada (`main.tex`, dice "Documento pendiente de emisión").
- [ ] **Reporte de Compilatio actualizado,** y corregir el reporte de asesorías, que muestra "None" en el tema.

## 3. Datos que faltan confirmar

- [ ] Nombre exacto de la sublínea de investigación de la carrera (Introducción).
- [ ] URL o código del documento `UNL_Computacion_2020` (`referencias.bib`).
- [ ] Páginas del artículo `rdu_2022` (`referencias.bib`).
- [ ] Opcional: enunciado exacto de RNF01 a RNF14 si quieres una fila por requisito (`10_resultados.tex`, Tabla de requisitos no funcionales).

## 4. Con el director

- [ ] Informar que el OE2 se evalúa en dos entornos: simulado (ya ejecutado) y con dispositivos reales.
- [ ] Confirmar el nivel de madurez (TRL 4 ahora; TRL 5 si la prueba real confirma los resultados).

## 5. Repositorio de la aplicación (ArbolEc-Movil)

- [ ] Hacer commit de `scripts/evaluation/` y `documentation/evaluacion-oe2/`. La tesis cita la revisión `5b10da7` y esos archivos aún no están versionados.
- [ ] Opcional: corregir el defecto de reanudación de sesión que encontró la evaluación. Con cortes de 90 s o más, al volver a unirse se pierde lo escrito sin red. Si se corrige, repite `node scripts/evaluation/oe2-experiment.cjs` y actualiza las Tablas 13, 15 y 16.
