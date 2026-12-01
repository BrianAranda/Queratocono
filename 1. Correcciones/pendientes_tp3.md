<!-- LTeX: enabled=false -->
# Arreglos del escrito a partir de la corrección del TP3

Sale de `comentarios_catedra_tp3a.md` (escrito) y de `comentarios_catedra_tp3b.md` (presentación, con tres pedidos que también valen para el informe). Las páginas son las de la compilación actual y pueden moverse a medida que cambie el texto. Estado del informe al 28/11/2026 en la rama `tp4`: 76 páginas.

**Cómo se lleva:** `- [ ]` pendiente, `- [x]` resuelto. Al lado de cada grupo va quién lo tiene asignado (sugerido).

## 1. Estructura y extensión (lo más importante)

Las 100 páginas que menciona la cátedra son la cota superior del documento final, no una meta. El informe actual está por debajo de ese límite. El pedido concreto es poner el foco en el apartado de resultados y equilibrar el estudio financiero respecto del marco teórico.

Los comentarios de la cátedra pueden tener errores. Antes de aplicar cada uno se revisa si es correcto y, si no lo es, se anota por qué no se aplicó o se aplicó distinto.

### Estudio financiero a 5 páginas (Fabricio)

Hoy ocupa 18 páginas (de la 39 a la 56). El marco teórico ocupa 5.

- [x] Dejar en el documento principal una reseña breve de Estudio de mercado, Presupuesto, Gestión de riesgos y de las fuentes, condiciones, garantías y amortización del crédito. Todo el detalle pasa al Anexo del estudio financiero.
- [x] Revisar qué de "Usuarios y usos" hasta "Flujo de caja" ya está escrito en otro capítulo (por ejemplo usuarios, competencia y riesgos en Contextualización) y dejarlo en un solo lugar.
- [x] Mantener en el documento principal, como marcó la cátedra con "sí", el Precio final del servicio, la TREMA, el VAN, la TIR, el Análisis de sensibilidad, "¿Es atractivo para el inversionista?" y las Consideraciones sobre el esquema de financiamiento.
- [x] Mantener los dos gráficos de flujo de caja (Figuras 10 y 11) y agregar un párrafo que explique qué muestran y qué pasa en cada tramo.
- [x] Ordenar el arranque del capítulo como sugiere la cátedra: presentar el precio y pasar directo a la parte de evaluación.

  **Aplicado:** el capítulo pasó de 18 a 8 páginas.
  - Queda una sección "Mercado, presupuesto y riesgos" de una página, con cuatro párrafos rotulados (mercado, factibilidad, presupuesto y riesgos), y un resumen del financiamiento. La competencia remite a la Tabla 1 de Antecedentes, sin repetirla.
  - Todo el detalle (estudio de mercado, factibilidad, presupuesto, riesgos e impacto temporal, líneas del FCM, destino de los fondos, condiciones, garantías y amortización anual) pasó al principio del Anexo del estudio financiero, con las mismas etiquetas de tabla. Se corrigieron de paso una oración rota sobre R10, "Cabe destacar", "Sus usuarios de KERALYTIX" y la reserva de contingencia, que decía dos meses cuando la metodología dice uno.
  - La tabla resumen del flujo de los seis años se sacó, porque el anexo ya tenía la misma información con más detalle.
  - El flujo de caja explica qué es cada color de los gráficos y qué pasa en el primer año, en el peor momento (fin del año 2) y desde el año 3.
  - Se acortó el texto del precio, que repetía su tabla, y las Consideraciones pasaron a cinco puntos breves.

  **Para revisar con Fabricio:** no llega a 5 páginas porque las secciones marcadas con "sí" y los dos gráficos ya ocupan unas 7. Para bajar más habría que mover algo de lo marcado. Además, se sacó la oración que decía que con un precio de \$150.000 la TIR era del 18,3 %, porque la tabla de sensibilidad da 22,3 % para ese mismo caso. Hay que confirmar cuál de los dos valores es el correcto.

### Resultados (los dos)

- [x] Seguir construyendo el apartado de resultados. La sección "Análisis de modelos y resultados preliminares" (páginas 29 a 38) ya existe. Falta revisar si los resultados son demasiado optimistas, como anotó Fabricio en su commit.
- [x] Definir si el capítulo se sigue llamando "Desarrollo" o pasa a "Resultados". Era un comentario del TP2 que sigue abierto.
- [x] Escribir el capítulo de Conclusiones. Hoy solo tiene la sección Líneas futuras.

  **Aplicado:** se agregó el capítulo Resultados (evaluación interna, prototipo web con capturas, correspondencia entre objetivos y resultados y alcance de los resultados) y se separó de Desarrollo lo que es método. Desarrollo suma la sección Aplicación web. Las Conclusiones tienen siete párrafos. Queda por definir con Fabricio si se informa la corrida con el 20 % de los pacientes o la corrida completa que se usó en la presentación.

## 2. Correcciones puntuales del texto (Brian)

### Resumen

- [x] "PALABRAS CLAVE" no va como título. Pasarlo a una línea que empiece con "Palabras clave:" seguida de la lista.

### Análisis del problema (página 7)

- [x] Primera oración: "El queratocono es una enfermedad que deforma progresivamente la córnea." Lo que sigue va en una oración nueva.
- [x] "la experiencia del profesional" pasa a "la experiencia del profesional de oftalmología".
- [x] "llegando en estadios medios y avanzados a necesitar intervención quirúrgica" pasa a "donde se requiere intervención quirúrgica inmediata".

  **Aplicado distinto:** quedó "hasta llegar a etapas medias y avanzadas donde se requiere intervención quirúrgica", sin "inmediata". La cirugía en queratocono avanzado se indica según la evolución de cada caso y no siempre es inmediata, así que la palabra exageraba la urgencia.
- [x] "médicos con menos experiencia" pasa a "médicos con menos experiencia en el diagnóstico de la enfermedad".
- [x] "herramientas de asistencia al diagnóstico" pasa a "herramientas de asistencia para la toma de decisiones en el diagnóstico".

### Indicadores cuantitativos (página 7)

- [x] Expresar también la prevalencia en porcentaje (289 cada 100.000 habitantes es un 0,289 %).
- [x] Definir "consulta optométrica" la primera vez que aparece, porque es un término específico.

### Antecedentes (página 10)

- [x] Que la Tabla 1 entre entera en una página. Hoy empieza al pie de una página y sigue en la otra.

### Justificación (página 12)

- [x] Las tres citas del párrafo del *cross-linking* salieron como [?] en el PDF entregado. Las claves existen en el `.bib` y en una compilación actual se resuelven bien, así que fue un problema de compilación al armar la entrega. Antes de cada entrega hay que revisar que no queden [?] en el PDF.

### Objetivos (página 12)

- [x] El objetivo específico 4 no puede empezar con "Desarrollar", porque se repite con el objetivo general. Buscar otro verbo, por ejemplo "Implementar" (es el que ya usa la presentación).

  **Aplicado:** "Implementar una aplicación web...".

### Alcance del prototipo (página 13)

- [x] "funciona como una herramienta de apoyo" pasa a "herramienta de apoyo a la toma de decisiones del profesional en oftalmología".
- [x] "un resultado que el oftalmólogo interpreta y valida" pasa a "un resultado que el oftalmólogo interpreta y luego, con otras evidencias, valida".

### Limitaciones (página 14)

- [x] Actualizar el ítem "Falta de datos locales" con el estado real. Hoy se está en trámites legales con Roberto Albertazzi, y conviene decirlo igual que en el capítulo Desarrollo.

  **Aplicado:** el ítem dice que la solicitud a centros de Misiones y de otras provincias está en trámite legal. En Desarrollo, después de la tabla de centros, se agregó el contacto con Roberto Albertazzi por medio de Gonzalo Pozzo, la reunión y el trámite legal.

### Marco teórico (página 14)

- [x] Explicar al principio de "Queratocono: fisiopatología y diagnóstico" a qué se debe la enfermedad y por qué se la llama degenerativa, con cita.

  **Aplicado:** degenerativa porque el tejido pierde colágeno y cohesión entre fibras. Causa multifactorial, base genética más factores ambientales como el frotamiento y las alergias, con la cita de la revisión de fisiopatología (`kcn_fisio`) que ya estaba en el `.bib`.

### *Software* como producto médico (página 18)

- [x] "KERALYTIX entra en esta categoría. Analiza estudios" pasa a "KERALYTIX se cataloga en esta categoría, dado que analiza estudios".

### Propuesta metodológica (páginas 19 a 22)

- [x] Destacar en el texto las retroalimentaciones de cada fase, es decir, cuándo y por qué se vuelve a una etapa anterior. Hoy solo aparecen en la flecha "nuevas iteraciones" del esquema y en una oración de la segunda fase.

  **Aplicado:** una oración de retroalimentación en la primera, tercera, cuarta y quinta fase. La segunda ya la tenía.

## 3. Pedidos generales que también aplican al informe (los dos)

Vienen de la corrección de la presentación (`comentarios_catedra_tp3b.md`).

- [x] Cambiar verbos informales por vocabulario técnico. Por ejemplo, "dar un resultado" pasa a "brindar, proporcionar o entregar un resultado o predicción diagnóstica", y "dar un VAN positivo" pasa a "obtener o registrar un VAN positivo". Buscar "dar", "da" y "dio" en todo el informe.

  **Aplicado:** "dio un resultado" → "entregó un resultado", "no da resultados aceptables" → "los resultados no son aceptables", "da a la clase positiva un peso" → "asigna", "da el impacto" → "determina el impacto" y "dando un TIR... el VAN es positivo" → "La TIR... supera la TREMA y se obtiene un VAN positivo". "Dio origen" en la etimología de la marca se dejó porque es correcto. También se corrigió una oración rota de Desarrollo sobre los colores del Pentacam.
- [x] Elegir una sola denominación para los mapas, entre "topográfica", "tomográfica" y "mapa híbrido", y usarla en todo el trabajo. Si se elige una, explicar por qué la primera vez. El Orbscan combina topografía de Placido con barrido de hendidura, así que puede convenir definirlo una vez y después usar siempre el mismo término.

  **Aplicado:** se eligió "tomografía corneal", porque los mapas del Orbscan incluyen la cara posterior y el espesor. En el Marco teórico se explica la diferencia con la topografía, por qué el Orbscan se llama a veces híbrido y que se usa siempre el mismo término, con la cita nueva `topo_tomo` (Kanclerz y otros, 2021). Se reemplazó en el resumen, Contextualización, Estudio financiero, Conclusiones y el anexo. Falta la diapositiva 4 de la presentación ("el equipo de topografía"), que se deja para cuando Fabricio suba sus cambios. Quedan como "topografía" las menciones a trabajos de otros autores que usaron topografías y el arancel del nomenclador, que se llama así.
- [x] Definir los términos oftalmológicos para lectores de ingeniería, en el texto o en un glosario. Por ejemplo córnea, estadio subclínico, ectasia, *cross-linking*, dioptría, paquimetría, asfericidad, agudeza visual, optometría y topografía o tomografía corneal. La presentación ya tiene un glosario de respaldo que puede servir de base.

  **Aplicado:** capítulo Glosario después de la lista de tablas, con 23 términos en orden alfabético.
