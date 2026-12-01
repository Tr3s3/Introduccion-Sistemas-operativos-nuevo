---
tipo: ejercicios
---

# Enunciados — Ejercicios de finales

> [!tip] Práctica para el final escrito
> Si tenés poco tiempo, empezá por E1, E3, E4, E7 y E8. Seguí con E5/E22, E6, E15 y E18. Intentá cada ejercicio por escrito y abrí su resolución para corregirte. Ahí vas a encontrar la teoría necesaria y los cálculos intermedios.

En estos ejercicios se direcciona por byte. Se usa la convención binaria de los modelos: 1 KB = $2^{10}$ B, 1 MB = $2^{20}$ B y 1 GB = $2^{30}$ B. Llamamos **entrada** a un registro de la tabla y **marco** a un bloque de RAM del tamaño de una página.

## Índice

- [[#E1. Bits, páginas y marcos|E1. Bits, páginas y marcos]]
- [[#E2. Tamaño óptimo de página|E2. Tamaño óptimo de página]]
- [[#E3. Modelo probabilístico de multiprogramación|E3. Modelo probabilístico de multiprogramación]]
- [[#E4. Gantt de multiprogramación con llegadas|E4. Gantt de multiprogramación con llegadas]]
- [[#E5. Tabla de páginas invertida|E5. Tabla de páginas invertida]]
- [[#E6. Tabla multinivel|E6. Tabla multinivel]]
- [[#E7. Fallo de página|E7. Fallo de página]]
- [[#E8. FIFO, segunda oportunidad y anomalía de Belady|E8. FIFO, segunda oportunidad y anomalía de Belady]]
- [[#E9. Asignación de memoria: first, next, best y worst fit|E9. Asignación de memoria: first, next, best y worst fit]]
- [[#E10. Fragmentación interna y externa|E10. Fragmentación interna y externa]]
- [[#E11. Mapa de bits vs. listas enlazadas|E11. Mapa de bits vs. listas enlazadas]]
- [[#E12. Multiprogramación y spooling|E12. Multiprogramación y spooling]]
- [[#E13. NRU, LRU y Aging|E13. NRU, LRU y Aging]]
- [[#E14. Casos trampa de bits|E14. Casos trampa de bits]]
- [[#E15. Traducción de dirección con tabla|E15. Traducción de dirección con tabla]]
- [[#E16. Gantt con E/S del 60 % y 90 %|E16. Gantt con E/S del 60 % y 90 %]]
- [[#E17. LRU por hardware: costo de memoria|E17. LRU por hardware: costo de memoria]]
- [[#E18. Segmentación con paginación: ¿cabe el proceso?|E18. Segmentación con paginación: ¿cabe el proceso?]]
- [[#E19. Multinivel 2×14 bits, páginas 64 B, 32 GB|E19. Multinivel 2×14 bits, páginas 64 B, 32 GB]]
- [[#E20. 64 bits, página 64 B, 32 GB física|E20. 64 bits, página 64 B, 32 GB física]]
- [[#E21. 12 bits, páginas 32 B, 256 B físicos|E21. 12 bits, páginas 32 B, 256 B físicos]]
- [[#E22. Tabla invertida 64 bits, 8 KB, 16 GB (factor 2)|E22. Tabla invertida 64 bits, 8 KB, 16 GB (factor 2)]]

---

## E1. Bits, páginas y marcos

**A. Parcial 2025, tema 2, inciso 5.** Dirección virtual de 64 bits, páginas de 8 KB y 32 GB de RAM. Calculá los bits de desplazamiento y de número de página, la cantidad de páginas virtuales, la cantidad de marcos y el espacio virtual direccionable. Proponé un tipo de tabla y distinguí los bits del número de página virtual de los necesarios para identificar un marco.

**B. Final del 26/02/2025, inciso 5.** Dirección virtual de 31 bits, con los 13 bits bajos para desplazamiento. Hallá el tamaño de página, la cantidad de páginas, los marcos con 512 MB de RAM y el tamaño en bytes de una tabla lineal completa con entradas de 32 bits.

**C. Finales del 07/02/2024 y del 12/02/2025, inciso 4.** Dirección virtual de 8 bits. Esta es la tabla completa. Cada fila indica una página, un campo binario de marco y su bit de presencia.

| Página | Marco | Presencia |
|---:|:---:|:---:|
| 0 | `01` | 1 |
| 1 | `00` | 0 |
| 2 | `11` | 1 |
| 3 | `00` | 1 |
| 4 | `10` | 1 |
| 5 | `00` | 0 |
| 6 | `00` | 0 |
| 7 | `00` | 0 |

Calculá el espacio virtual en bytes, los bits de página y de desplazamiento, el tamaño de página y la cantidad de páginas. Si toda la RAM está ocupada según esa tabla, deducí la cantidad de marcos y el tamaño de la RAM.

**D. Final del 26/02/2025, inciso 4.** Dirección virtual de 32 bits, páginas de 4 KB, RAM de 4 MB y entradas de tabla de 4 B. Demostrá numéricamente qué problema tiene una tabla lineal completa y proponé una alternativa.

**Fuentes.** [Febrero 2024, p. 1](zotero://open-pdf/library/items/BB62NELT?page=1) · [Febrero 2025, p. 1](zotero://open-pdf/library/items/TC5FMVWD?page=1) · [26/02/2025, p. 1](zotero://open-pdf/library/items/Y77IZKPB?page=1)

[[02 Resoluciones detalladas#E1. Bits, páginas y marcos|Ver resolución de E1]]

---

## E2. Tamaño óptimo de página

En cada caso calculá el tamaño de página que minimiza la suma de dos costos: el espacio de la tabla lineal y el desperdicio interno promedio de la última página. Armá la función de costo, explicá el significado de cada término y justificá el mínimo. Comentá un factor práctico adicional al elegir un tamaño real de página.

| Caso | Tamaño promedio de un proceso | Tamaño de una entrada |
|---|---:|---:|
| A. Parcial 2025, tema 1, inciso 2 | 8 KB | 4 B |
| B. Parcial 2025, tema 2, inciso 2 | 1 KB | 8 B |

**Fuentes.** [[Parcial2025.txt|Parcial 2025, OCR local]]

[[02 Resoluciones detalladas#E2. Tamaño óptimo de página|Ver resolución de E2]]

---

## E3. Modelo probabilístico de multiprogramación

Trabajá con una CPU y suponé independientes las esperas de E/S de los procesos.

**A. Práctica con el modelo.** Cada proceso espera E/S el 75 % del tiempo. Hallá el grado mínimo de multiprogramación que permite una utilización de CPU de al menos el 90 %. Comprobá con el entero anterior.

**B. Parcial 2023, tema 1, inciso 3 (adaptado).** Hay tres procesos con una espera de E/S del 50 % cada uno. Calculá la probabilidad de CPU ociosa, la utilización total y la utilización media atribuible a cada proceso bajo reparto equitativo.

**C. Variante con esperas distintas.** Dos procesos esperan E/S el 50 % y el 90 % del tiempo, respectivamente. Calculá la utilización total. Como extensión, calculá la cuota media de cada uno si el planificador reparte por mitades cuando ambos están listos y le da toda la CPU al único listo.

**D. Recuperatorio 2025, tema 2, inciso 2 (según el OCR local).** Explicá qué les pasa a la utilización global y a la cuota media individual cuando aumenta el grado de multiprogramación con procesos de igual espera. Justificá con un ejemplo numérico.

**Fuentes.** [[Parcial2023.txt|Parcial 2023, OCR local]] · [[Recu2025.txt|Recuperatorio 2025, OCR local]]

[[02 Resoluciones detalladas#E3. Modelo probabilístico de multiprogramación|Ver resolución de E3]]

---

## E4. Gantt de multiprogramación con llegadas

Interpretá las duraciones como minutos de CPU y el reloj como tiempo transcurrido. Aplicá el modelo de multiprogramación con reparto medio equitativo entre los procesos activos. Para cada caso, indicá los eventos, cuánto avanza cada proceso y la CPU pendiente al cerrar cada tramo. Marcá las horas de finalización y los intervalos sin procesos.

**Caso A (Parcial 2025 T1, `p = 0,5`).**

| Proceso | Llega | CPU |
|---|---:|---:|
| P1 | 12:00 | 2 min |
| P2 | 12:01 | 5 min |
| P3 | 12:15 | 3,5 min |

Calculá los momentos de finalización y dibujá el Gantt.

**Caso B (Parcial 2025 T2, `p = 0,5`).**

| Proceso | Llega | CPU |
|---|---:|---:|
| P1 | 17:00 | 9 min |
| P2 | 17:15 | 2,5 min |
| P3 | 17:23 | 2 min |

Calculá los momentos de finalización y dibujá el Gantt.

**Caso C (práctica basada en Resumen SAE, `p = 0,8`).**

| Trabajo | Llega | CPU requerida |
|---|---:|---:|
| 1 | 10:00 | 4 min |
| 2 | 10:10 | 4 min |
| 3 | 10:15 | 4 min |
| 4 | 10:20 | 4 min |

Prolongá la línea de tiempo hasta que terminen los cuatro trabajos. Conservá las fracciones o expresiones exactas durante el cálculo y expresá las horas finales en horas, minutos y segundos. El ejemplo adapta la convención del resumen SAE.

**Caso D (Final del 11/12/2024, inciso 1, `p = 0,5`).**

| Proceso | Llega | CPU |
|---|---:|---:|
| P1 | 12:00 | 2 min |
| P2 | 12:01 | 5 min |
| P3 | 12:09 | 2,5 min |

Dibujá el Gantt y calculá los fines. Prestá atención a qué trabajo sigue activo cuando llega P3.

**Fuentes.** [Resumen SAE, p. 6](zotero://open-pdf/library/items/LYV649K5?page=6) · [Final del 11/12/2024](zotero://select/library/items/I8XAC82P) · [[Parcial2025.txt|Parcial 2025, OCR local]]

[[02 Resoluciones detalladas#E4. Gantt de multiprogramación con llegadas|Ver resolución de E4]]

---

## E5. Tabla de páginas invertida

**A. Final del 03/07/2024, inciso 5.** Dirección virtual de 64 bits, páginas de 8 KB, RAM de 16 GB y tabla invertida con factor 2. Compará en cantidad de **entradas** la tabla lineal por proceso y la estructura invertida. Dibujá un esquema e indicá cuántos marcos físicos hay.

**B. Parcial 2025, tema 1, inciso 4.** Dirección virtual de 64 bits, páginas de 16 KB y RAM de 64 GB. Elegí un tipo de tabla. Calculá el desplazamiento, los bits de página virtual, las páginas virtuales, los marcos y los bits para identificar un marco. Indicá cuánto espacio virtual se puede direccionar y cuánta RAM hay disponible en el modelo.

**C. Finales del 27/11/2024 y 11/12/2024 (TLB).** Explicá qué guarda la TLB, cómo acelera la traducción y por qué necesita guardar una etiqueta de página virtual aunque una tabla lineal convencional pueda deducir la página de su posición.

**Fuentes.** [Final del 03/07/2024, p. 1](zotero://open-pdf/library/items/N2847VNN?page=1) · [Final del 27/11/2024](zotero://select/library/items/PNRWGK6Q) · [Final del 11/12/2024](zotero://select/library/items/I8XAC82P) · [[Parcial2025.txt|Parcial 2025, OCR local]]

[[02 Resoluciones detalladas#E5. Tabla de páginas invertida|Ver resolución de E5]]

---

## E6. Tabla multinivel

**A. Final del 03/07/2024, inciso 2 (ejemplo de la resolución del modelo).** Usá una dirección virtual de 32 bits, páginas de 4 KB y dos niveles de 10 bits. Dibujá los campos de dirección y el recorrido raíz → subtabla → marco. Indicá entradas por tabla, máximo de tablas con y sin la raíz y qué ahorro se obtiene si solo se usan algunas regiones virtuales.

**B. Finales del 07/02/2024 y del 12/02/2025, inciso 5.** Dirección virtual de 32 bits, páginas de 16 KB y tres niveles de igual ancho. Deducí el tamaño de cada campo. Dibujá los niveles y calculá las páginas virtuales y el máximo de tablas por nivel. Indicá el total con y sin raíz y explicá de qué depende la cantidad asignada en un proceso real.

**Fuentes.** [Final del 03/07/2024](zotero://open-pdf/library/items/N2847VNN?page=1) · [Febrero 2024, p. 1](zotero://open-pdf/library/items/BB62NELT?page=1) · [Febrero 2025, p. 1](zotero://open-pdf/library/items/TC5FMVWD?page=1)

[[02 Resoluciones detalladas#E6. Tabla multinivel|Ver resolución de E6]]

---

## E7. Fallo de página

**Final del 03/07/2024, inciso 4, y modelo de junio de 2026, inciso 3.** Una instrucción accede a una página válida del proceso que no está en RAM. Todos los marcos están ocupados. Dibujá y explicá el recorrido desde la detección hasta que se vuelve a ejecutar la instrucción. Incluí qué cambia si la víctima está modificada y qué traducciones debe actualizar el SO.

**Fuentes.** [Final del 03/07/2024](zotero://open-pdf/library/items/N2847VNN?page=1) · [Modelo de junio de 2026](zotero://select/library/items/RDPJIWEN)

[[02 Resoluciones detalladas#E7. Fallo de página|Ver resolución de E7]]

---

## E8. FIFO, segunda oportunidad y anomalía de Belady

**A. Final del 11/12/2024, inciso 4, y Parcial 2025, temas 1 y 2.** Explicá qué defecto tiene FIFO puro, cómo cambia la decisión al agregar el bit de referencia $R$ y por qué el reloj implementa la segunda oportunidad con menos trabajo de mantenimiento de la cola.

**B. Práctica de Belady.** La secuencia de referencias es `1,2,3,4,1,2,5,1,2,3,4,5`. Simulá FIFO con los marcos inicialmente vacíos, primero con 3 marcos y luego con 4. Registrá la cola de más antigua a más nueva después de cada acceso, indicá si hubo fallo y compará los totales.

**Fuentes.** [Final del 11/12/2024](zotero://select/library/items/I8XAC82P) · [[Parcial2025.txt|Parcial 2025, OCR local]]

[[02 Resoluciones detalladas#E8. FIFO, segunda oportunidad y anomalía de Belady|Ver resolución de E8]]

---

## E9. Asignación de memoria: first, next, best y worst fit

**TP2 2022, inciso 4 (adaptado).** Las particiones libres de tamaño fijo están ordenadas por dirección: 800, 300, 1500, 600, 700, 1000 y 1200 KB. Llegan tres procesos de 1000, 800 y 700 KB, en ese orden. Para cada política, partí del estado inicial y registrá qué partición asignás y cuánta capacidad queda sin usar dentro de ella. Una partición asignada se retira entera de la lista de huecos.

Usá *first fit*, *next fit*, *best fit* y *worst fit*. En *next fit* empezá en la primera partición para el primer proceso y luego retomá desde la siguiente a la última asignada, con recorrido circular. Si hay empate entre huecos, elegí el primero en orden de direcciones.

Compará el desperdicio de las cuatro políticas para esta secuencia. Explicá qué mejora y qué costo tienen Quick Fit y Buddy System.

**Fuentes.** [TP2 2022, p. 2](zotero://open-pdf/library/items/JH35H4S5?page=2)

[[02 Resoluciones detalladas#E9. Asignación de memoria: first, next, best y worst fit|Ver resolución de E9]]

---

## E10. Fragmentación interna y externa

**Final del 26/02/2025, inciso 2 (adaptado).** Definí fragmentación interna y externa, indicá en qué esquemas aparece cada una y justificá con estos casos:

- Una partición fija de 320 KB recibe un proceso de 200 KB. ¿Cuánto queda desaprovechado y dónde queda?
- Hay huecos libres separados de 100 KB y 80 KB. Llega un proceso de 150 KB que necesita una región contigua. ¿Puede entrar? ¿Qué cambiaría si se pudiera compactar?

Explicá qué efecto tiene usar paginación sobre ambos tipos de fragmentación.

**Fuentes.** [Final del 26/02/2025, p. 1](zotero://open-pdf/library/items/Y77IZKPB?page=1)

[[02 Resoluciones detalladas#E10. Fragmentación interna y externa|Ver resolución de E10]]

---

## E11. Mapa de bits vs. listas enlazadas

**Final del 03/07/2024, inciso 3, y finales de febrero de 2024 y 2025, inciso 3.** Explicá qué información guarda un mapa de bits y qué guarda cada nodo de una lista ordenada por dirección. Compará costos de búsqueda, tamaño de las estructuras y cómo se recupera un hueco al liberar un bloque.

**Aplicación breve.** En unidades numeradas desde 0, el bitmap es `11000101`, donde 0 es libre. Representá el mismo estado como lista de tramos ocupados y libres. Ubicá el primer hueco que pueda alojar un pedido de 3 unidades contiguas. Desde el estado original, ¿qué pasa con los tramos al liberar la unidad 5?

**Fuentes.** [Final del 03/07/2024](zotero://open-pdf/library/items/N2847VNN?page=1) · [Febrero 2025, p. 1](zotero://open-pdf/library/items/TC5FMVWD?page=1)

[[02 Resoluciones detalladas#E11. Mapa de bits vs. listas enlazadas|Ver resolución de E11]]

---

## E12. Multiprogramación y spooling

**Final del 03/07/2024, inciso 1, y modelo de junio de 2026, inciso 1.** Definí multiprogramación, ubicá su incorporación en la clasificación histórica de la cátedra y explicá qué problema de aprovechamiento de CPU resuelve. Relacionala con el spooling de los sistemas por lotes y explicá por qué sigue siendo útil en sistemas actuales.

**Aplicación a impresión.** Dos aplicaciones envían documentos a la misma impresora. Explicá cómo intervienen las aplicaciones, la cola de trabajos, el servicio de impresión y el dispositivo. ¿Qué trabajo espera y qué puede seguir haciendo la CPU?

**Fuentes.** [Final del 03/07/2024](zotero://open-pdf/library/items/N2847VNN?page=1) · [Modelo de junio de 2026](zotero://select/library/items/RDPJIWEN) · [[Recu2025.txt|Recuperatorio 2025, OCR local]]

[[02 Resoluciones detalladas#E12. Multiprogramación y spooling|Ver resolución de E12]]

---

## E13. NRU, LRU y Aging

**Final del 27/11/2024, inciso 4, y RepasoISO.** Compará NRU, LRU exacto, NFU y Aging. Para NRU indicá qué significan $R$ y $M$, cómo se forman las clases, cuál se prefiere y qué información se pierde al limpiar $R$. Para LRU, describí la decisión y el costo de mantener el orden exacto. Explicá cómo actualizan sus contadores NFU y Aging.

**Aplicación breve.** En este orden, las páginas A, B, C y D tienen pares $(R,M)$ iguales a $(1,0)$, $(0,1)$, $(1,1)$ y $(0,0)$. Elegí la víctima por NRU. Para Aging, considerá dos páginas X e Y con contadores de 4 bits `0110` y `1010`, y bits $R$ de 1 y 0. Actualizá ambos contadores en un tic y elegí la víctima si hubiera un fallo inmediatamente después.

**Fuentes.** [Final del 27/11/2024](zotero://select/library/items/PNRWGK6Q) · [RepasoISO, p. 6](zotero://open-pdf/library/items/CB3INZIW?page=6)

[[02 Resoluciones detalladas#E13. NRU, LRU y Aging|Ver resolución de E13]]

---

## E14. Casos trampa de bits

**A. Parcial 2024, tema 2 (según OCR local).** Dirección virtual de 36 bits, páginas de 5 KB y 16 GB de RAM. Explicá qué problema aparece al intentar partir la dirección virtual en campos binarios fijos y proponé un tamaño válido cercano.

**B. Final del 11/12/2024, inciso 5.** Dirección virtual de 9 bits, páginas de 8 B y 2 GB de RAM. Calculá bits de desplazamiento y de número de página, páginas virtuales, marcos físicos y espacio virtual direccionable. Discutí si un proceso puede mapear toda la RAM a la vez y qué ancho de dirección física haría falta para cubrirla.

**C. Final del 11/12/2024, inciso 3.** Dirección virtual de 52 bits, páginas de 2 KB. Calculá el desplazamiento, las páginas virtuales y cuánto ocuparía una tabla lineal completa si cada entrada midiera 4 B o 8 B. Justificá qué estructura usarías para evitar ese costo.

**Fuentes.** [Final del 11/12/2024](zotero://select/library/items/I8XAC82P) · [[Parcial2024.txt|Parcial 2024, OCR local]]

[[02 Resoluciones detalladas#E14. Casos trampa de bits|Ver resolución de E14]]

---

## E15. Traducción de dirección con tabla

**Final del 27/11/2024, inciso 5.** Dirección virtual de 16 bits, páginas de 4 KB. Las entradas de la tabla, en orden de páginas 0 a 15, son:

| Página | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---:|---:|---:|---:|---:|---:|---|---|---|---:|---|---:|---|---|---|---|
| Marco | 2 | 1 | 6 | 0 | 4 | 3 | — | — | — | 5 | — | 7 | — | — | — | — |

Para la dirección virtual decimal **20 500**, hallá la página, el desplazamiento y el marco en decimal y en binario. Escribí las direcciones virtual y física en 16 bits, como pide la hoja, y comprobá la traducción en decimal.

**Fuentes.** [Final del 27/11/2024, tabla del inciso 5](zotero://select/library/items/PNRWGK6Q)

[[02 Resoluciones detalladas#E15. Traducción de dirección con tabla|Ver resolución de E15]]

---

## E16. Gantt con E/S del 60 % y 90 %

Usá la misma convención de reparto medio que en E4. Armá la línea de tiempo por llegadas y finales. Los valores escritos con coma son minutos decimales de CPU. Conservá la precisión hasta informar el horario final.

**Caso A (modelo Diciembre 2025, inciso 2, `p = 0,6`).**

| Proceso | Llega | CPU |
|---|---:|---:|
| P1 | 13:00 | 2,32 min |
| P2 | 13:05 | 2,32 min |
| P3 | 13:12 | 4,00 min |

Calculá el momento de finalización de cada proceso y dibujá el Gantt.

**Caso B (variante de práctica que conserva los datos de la bóveda, `p = 0,9`).**

| Proceso | Llega | CPU |
|---|---:|---:|
| A | 15:00 | 1,38 min |
| B | 15:10 | 1,38 min |

Calculá el momento de finalización de cada proceso y dibujá el Gantt.

**Fuentes.** [Modelo Diciembre 2025](zotero://select/library/items/DHSGSBS8) · [Resumen SAE, p. 6](zotero://open-pdf/library/items/LYV649K5?page=6)

[[02 Resoluciones detalladas#E16. Gantt con E/S del 60 % y 90 %|Ver resolución de E16]]

---

## E17. LRU por hardware: costo de memoria

**Recuperatorio 2025, tema 2, inciso 4 (según OCR local).** Dirección virtual de 32 bits y páginas de 4 KB. Explicá el costo del LRU exacto por hardware con la matriz de bits. Primero calculá cuántas páginas virtuales hay. Después expresá el costo de la matriz en función de la cantidad de marcos $n$ y calculá cuánto ocuparía si se modelara una fila y una columna por página de todo el espacio virtual. Indicá qué dato adicional necesitás para calcular el costo real por marcos. Describí una aproximación más barata.

**Fuentes.** [[Recu2025.txt|Recuperatorio 2025, OCR local]]

[[02 Resoluciones detalladas#E17. LRU por hardware: costo de memoria|Ver resolución de E17]]

---

## E18. Segmentación con paginación: ¿cabe el proceso?

Se pagina cada segmento por separado. Una página no mezcla bytes de dos segmentos. Para decidir si caben todos los segmentos simultáneamente, usá el presupuesto total indicado en cada caso.

**A. Recuperatorio 2025, tema 2, inciso 3 (según el modelo transcrito).** Presupuesto de $2^{16}$ B para un proceso y páginas de 1 KB. Código: 30 145 B. Datos: 18 834 B. Pila: 14 870 B. Calculá las páginas por segmento y decidí si cabe el conjunto.

**B. Modelo de junio de 2026, inciso 2.** Interpretá los 16 bits como un presupuesto común de $2^{16}$ B para alojar simultáneamente al sistema operativo y al programa. Calculá las páginas de cada uno con páginas de 2 KB y después con páginas de 1 KB. Decidí en qué caso caben juntos.

| Segmento | Sistema operativo | Programa |
|---|---:|---:|
| Código | 10 648 B | 10 557 B |
| Datos | 4 329 B | 21 297 B |
| Pila | 5 633 B | 9 747 B |

**Fuentes.** [Modelo de junio de 2026](zotero://select/library/items/RDPJIWEN) · [[Recu2025.txt|Recuperatorio 2025, OCR local]]

[[02 Resoluciones detalladas#E18. Segmentación con paginación: ¿cabe el proceso?|Ver resolución de E18]]

---

## E19. Multinivel 2×14 bits, páginas 64 B, 32 GB

**Recuperatorio 2025, tema 2, inciso 1 (reconstrucción de la bóveda).** Una tabla multinivel usa dos índices de 14 bits, páginas de 64 B y 32 GB de RAM. Dibujá los campos de la dirección virtual. Calculá sus bits totales, la memoria virtual direccionable, las páginas y los marcos. Explicá qué debe poder guardar la entrada final de la tabla para apuntar a cualquier marco y cuál es el límite de un solo espacio virtual.

**Fuentes.** [[Recu2025.txt|Recuperatorio 2025, OCR local]]

[[02 Resoluciones detalladas#E19. Multinivel 2×14 bits, páginas 64 B, 32 GB|Ver resolución de E19]]

---

## E20. 64 bits, página 64 B, 32 GB física

**Variante de práctica de E19 con tabla lineal.** Dirección virtual de 64 bits, páginas de 64 B y 32 GB de RAM. Calculá el desplazamiento, los bits del número de página, las páginas virtuales, los marcos y la memoria virtual direccionable. Si la entrada ocupa 8 B, ¿cuánto ocuparía la tabla lineal completa? Compará una alternativa multinivel y una invertida.

[[02 Resoluciones detalladas#E20. 64 bits, página 64 B, 32 GB física|Ver resolución de E20]]

---

## E21. 12 bits, páginas 32 B, 256 B físicos

**Ejercicio de práctica.** Dirección virtual de 12 bits, páginas de 32 B y 256 B de RAM. Calculá bits de página, desplazamiento y marco, páginas virtuales, marcos físicos y espacio virtual direccionable. Dibujá ambos formatos de dirección y comprobá su ancho.

[[02 Resoluciones detalladas#E21. 12 bits, páginas 32 B, 256 B físicos|Ver resolución de E21]]

---

## E22. Tabla invertida 64 bits, 8 KB, 16 GB (factor 2)

**Modelo de junio de 2026, inciso 4, y final del 03/07/2024, inciso 5.** Retomá los datos de E5-A: 64 bits virtuales, páginas de 8 KB, 16 GB de RAM y factor 2 para dimensionar la estructura invertida. Dibujá la búsqueda a partir del par (proceso, página virtual), indicando dónde aparece el marco. Calculá los bits para identificar marcos y, si la capacidad de factor 2 se implementa como un arreglo, los bits para numerar sus posiciones. Compará con la cantidad de entradas de una tabla lineal.

**Fuentes.** [Final del 03/07/2024](zotero://open-pdf/library/items/N2847VNN?page=1) · [Modelo de junio de 2026](zotero://select/library/items/RDPJIWEN)

[[02 Resoluciones detalladas#E22. Tabla invertida 64 bits, 8 KB, 16 GB (factor 2)|Ver resolución de E22]]

---

## Preguntas teóricas de apoyo

- Programa vs. proceso; dónde se almacenan; cómo se pasan datos (IPC).
- Estados de un proceso y transiciones; estados con swapping.
- Multiprogramación y spooling: definición, generación, relación e importancia.
- Máquina virtual: hipervisor, JVM/CLR.
- Tablas multinivel e invertida: para qué se usan.
- Monolítico vs. microkernel.
- Creación y fin de procesos.
- Thrashing y conjunto de trabajo.
