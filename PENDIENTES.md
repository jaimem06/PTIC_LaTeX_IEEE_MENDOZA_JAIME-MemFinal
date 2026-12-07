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

## 0b. Revisión con el libro de requisitos y casos de uso de la UNL (3 de diciembre de 2026)

Referencia: Chamba et al. (2025), *Análisis y diseño preliminar de software basado en el modelado de requisitos y casos de uso*. Está en la bibliografía como `Chamba_RequisitosCU_2025`.

**Corregido en la tesis.**

- **Metodología, Actividad 1 del OE1:**
  - sigue el proceso del libro (requisitos → glosario → dominio → casos de uso → especificación) y lo cita;
  - como evidencia de elicitación declara solo lo que consta en el Anexo A: la validación con el cliente y los prototipos iniciales.
- **Resultados 7.1.1:**
  - **Requisitos no funcionales:** tabla Código | Categoría | Descripción con el texto de los RNF01–RNF14 del documento de arquitectura. Se resolvió el antiguo `% PENDIENTE` de los RNF.
  - **Glosario de términos del dominio:** Tabla 9, con 19 términos.
  - **Lista de casos de uso con trazabilidad a los RF:** Tabla 11, con CU01–CU26.
  - **Especificación de CU05 y CU12:** Tablas 12 y 13, con la plantilla del libro y en el formato acción del actor / respuesta del sistema.
- **Diagramas de casos de uso:**
  - generalización de actores: el líder y el colaborador son especializaciones del técnico de campo, y el administrador hereda del técnico;
  - se quitaron los «include» que solo usaba un caso de uso: «Capturar ubicación y fotos», «Adjuntar 3 a 5 fotos» y los del inventario colaborativo;
  - nombres sin paréntesis tipo menú;
  - nuevo actor «Colaborador»;
  - se eliminaron los cruces de líneas.
- **Modelo de dominio:**
  - se quitaron los conceptos de implementación (Registro local, Estado de sincronización, Formulario compartido, dirección de red, identificador del teléfono, archivos, mapa offline);
  - los atributos tienen tipo y visibilidad;
  - las asociaciones tienen nombre y multiplicidad;
  - las referencias a otros conceptos («quién lo registró», «autor») pasaron a ser asociaciones con Usuario o Integrante.

**Pendiente en los anexos (están firmados en Drive; solo los puedes cambiar tú).**

- [ ] **Anexo B, requisitos funcionales:**
  - Están escritos como historias de usuario («Como usuario investigador, quiero…») sin criterios de aceptación. El libro (p. 33) los exige para ese formato. La otra opción es reescribirlos como lista: «El sistema permitirá: Al técnico de campo, …».
  - El texto de RF17 aparece repetido al final del bloque del investigador.
- [ ] **Anexo B, requisitos no funcionales:**
  - RNF13 dice que los conflictos se resuelven con LWW, pero el prototipo los evita con la edición por rol.
  - Solo RNF06 tiene un umbral medible. El libro (p. 36–37) pide criterios verificables.
- [ ] **Anexo B, requisitos que faltan:** no hay requisitos para la elección del tenant, el modo prueba, el trabajo en cadena, la bitácora, la atención de reportes, el aviso de nuevos reportes ni la asignación o descarte de reportes (CU02, CU04, CU13, CU14, CU20, CU21 y CU26).
- [ ] **Anexo B, requisitos sin implementar:** RF03 (recuperar contraseña) y RF28 (solicitar cuenta) no están implementados (los enlaces de la pantalla de inicio no hacen nada), y RF02 lo está solo en parte. Decide si se implementan o se retiran.
- [ ] **Anexo B, glosario:** mezcla tecnologías (React Native, SQLite, ORM, SHA-256) con términos del dominio. El libro (p. 67) pide solo términos del dominio. La tesis ya tiene un glosario del dominio (Tabla 9).
- [ ] **Anexo B, modelo de dominio:** incluye atributos de implementación (`timestamp_local`, rutas locales de fotos, `ip_maestro`, contraseña con hash). El libro (p. 69) los excluye. Además, los nombres no coinciden con los de la tesis: Investigador y Maestro/Esclavo en el anexo, frente a Técnico de campo y Líder/Colaborador en la tesis.
- [ ] **Anexo B, casos de uso:** solo tiene una descripción resumida. Conviene agregar las especificaciones con la plantilla del libro (p. 96–97); la tesis ya trae CU05 y CU12 como modelo.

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

- [x] **Anexos A a G** (requisitos IEEE 830, arquitectura v2.0, guía de uso, plan de validación firmado, encuesta, declaración de uso de IA e informe de usabilidad firmado): incorporados el 2 de diciembre de 2026 con letra, título y enlace a Drive (sin insertar los PDF). Para agregar otro, añade un bloque `\anexoEnlace` en `secciones/14_anexos.tex`.
- [ ] **Datos personales en el documento del Anexo A:** la sección «Personal involucrado» muestra teléfonos celulares y correos, y el enlace es público. Confirmar si deben quedar visibles o subir a Drive una versión sin ellos.
- [ ] **Resumen y Abstract:** no mencionan la validación de usabilidad (SUS 75,63). Decidir si se agrega sin pasar de 250 palabras.
- [x] **Declaración de uso de IA:** incorporada como Anexo F y citada en la sección 6.6.5 (2 de diciembre de 2026).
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

- [x] Scripts y resultados de la evaluación versionados en el commit `7459396` (2 de diciembre de 2026).
- [x] Defecto de reanudación de sesión corregido en `7459396`; evaluación repetida con las mismas semillas. La tesis ya usa los valores nuevos (Tablas 14 y 17, texto de 7.2.3, Discusión, Conclusiones, Recomendaciones, Resumen y Abstract) y 422 pruebas automatizadas.
- [ ] Opcional: decidir el tiempo de espera del líder ante cortes largos (con 180 s quedan 66 de 120 árboles como borrador) y repetir la evaluación si se cambia.
