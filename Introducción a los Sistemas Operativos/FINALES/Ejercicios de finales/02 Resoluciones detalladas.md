---
tipo: resolucion
---

# Resoluciones detalladas — Ejercicios de finales

Intentá primero el ejercicio en [[01 Enunciados]]. Al corregirte, comprobá el planteo, los pasos intermedios y las unidades. Las resoluciones usan la convención binaria de los modelos.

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

[[01 Enunciados#E1. Bits, páginas y marcos|Volver al enunciado de E1]]

### Teoría mínima

La CPU emite una **dirección virtual**. La MMU usa el número de página para obtener un **marco físico** y conserva el desplazamiento. Una página de $2^d$ bytes tiene posiciones de $0$ a $2^d-1$, de modo que los $d$ bits bajos alcanzan para enumerarlas. Si la dirección virtual tiene $V$ bits, sus $V-d$ bits restantes admiten $2^{V-d}$ páginas. En RAM de $F$ bytes hay $\lfloor F/2^d\rfloor$ marcos completos.

![[traduccion_direccion.svg]]

### A. 64 bits, 8 KB de página y 32 GB de RAM

1. Convertí la página: $8$ KB $=2^{13}$ B. El desplazamiento tiene **13 bits**.
2. Restá $64-13=51$. Los **51 bits** de página permiten **$2^{51}$ páginas virtuales**.
3. Dividí la RAM por el tamaño de un marco: $2^{35}/2^{13}=2^{22}$ marcos. **22 bits** identifican esos marcos.
4. El espacio virtual es **$2^{64}$ B** (16 EiB). Se puede usar una tabla invertida con una entrada base por marco o una multinivel que asigne subtablas según el uso. El número de página virtual sigue teniendo 51 bits en ambos esquemas.

**Comprobación.** $2^{51}$ páginas de $2^{13}$ B cubren $2^{64}$ B virtuales. $2^{22}$ marcos de $2^{13}$ B cubren $2^{35}$ B físicos.

### B. 31 bits y 13 bits bajos de desplazamiento

1. Los 13 bits bajos recorren $2^{13}$ posiciones: **8 KB por página**.
2. Quedan $31-13=18$ bits para elegir **$2^{18}=262\,144$ páginas**.
3. Con $512$ MB $=2^{29}$ B hay $2^{29}/2^{13}=2^{16}=65\,536$ marcos.
4. Cada entrada tiene $32/8=4$ B. La tabla lineal pesa $2^{18}\cdot4=2^{20}$ B, **1 MB**.

### C. Dirección de 8 bits y tabla completa de ocho filas

1. La dirección puede representar $2^8=256$ bytes. Las 8 filas requieren **3 bits de página**.
2. Restan $8-3=5$ bits de desplazamiento. Cada página tiene **32 B** y $8\cdot32=256$ B confirma la capacidad virtual.
3. Contá solo filas con presencia 1. Las páginas 0, 2, 3 y 4 ocupan los marcos 1, 3, 0 y 2. Hay **4 marcos** y con la RAM llena su tamaño es **128 B**. El campo `00` de una fila ausente carece de significado para la traducción.

### D. Tabla lineal en una PC de 4 MB

1. Una página de 4 KB usa 12 bits bajos. El número de página usa $32-12=20$ bits.
2. Hay $2^{20}$ entradas de 4 B: **4 MB para una sola tabla lineal**, tanto como toda la RAM. Faltaría lugar incluso para las páginas del proceso.
3. Hay $2^{22}/2^{12}=2^{10}=1024$ marcos. Una tabla invertida crece con esos marcos. Una tabla multinivel también reduce la memoria usada si el espacio es disperso. Para dar el tamaño en bytes de cualquiera de las alternativas hace falta conocer su formato.

**Teoría de apoyo.** [[4.1.3 Cálculo de bits, páginas y marcos]] · [Final del 26/02/2025, incisos 4 y 5](zotero://open-pdf/library/items/Y77IZKPB?page=1)

---

## E2. Tamaño óptimo de página

[[01 Enunciados#E2. Tamaño óptimo de página|Volver al enunciado de E2]]

### Teoría y derivación

En el modelo, un proceso de tamaño medio $P$ ocupa aproximadamente $P/s$ páginas de $s$ bytes. Con una entrada de $E$ bytes por página, la tabla cuesta $PE/s$ bytes. El desperdicio de la última página va de cero a casi una página. Si las terminaciones se distribuyen aproximadamente de forma uniforme, el desperdicio medio es $s/2$.

$$
C(s)=\frac{s}{2}+\frac{PE}{s},\qquad s>0
$$

1. Derivá cada costo: $C'(s)=1/2-PE/s^2$.
2. Igualá a cero y despejá: $s^2=2PE$, por lo que $s=\sqrt{2PE}$.
3. Comprobá que es un mínimo. $C''(s)=2PE/s^3>0$ para $P,E,s>0$. En ese punto, ambos costos valen lo mismo: $s/2=PE/s$.

### A. Proceso promedio de 8 KB y entrada de 4 B

$P=8192$ B. $s=\sqrt{2\cdot8192\cdot4}=\sqrt{65\,536}=\mathbf{256}$ **B**. Comprobación: $8192/256=32$ entradas de 4 B dan 128 B de tabla, igual a $256/2$.

### B. Proceso promedio de 1 KB y entrada de 8 B

$P=1024$ B. $s=\sqrt{2\cdot1024\cdot8}=\sqrt{16\,384}=\mathbf{128}$ **B**. Comprobación: $1024/128=8$ entradas de 8 B dan 64 B de tabla, igual a $128/2$.

**Qué escribir sobre la elección real.** El modelo contempla el tamaño de la tabla y la fragmentación interna media. En una arquitectura concreta también influyen la cobertura de la TLB y el costo de traer una página desde almacenamiento. Si el mínimo teórico cae entre dos tamaños permitidos, evaluá $C(s)$ para ambos y elegí el de menor costo.

**Teoría de apoyo.** [Administración de Memoria Virtual, pp. 34–36](zotero://open-pdf/library/items/D59ELJVN?page=34)

---

## E3. Modelo probabilístico de multiprogramación

[[01 Enunciados#E3. Modelo probabilístico de multiprogramación|Volver al enunciado de E3]]

### Teoría mínima

Con una CPU, alcanza con que un proceso esté listo para que haya trabajo. La CPU queda ociosa si **todos** esperan E/S a la vez. Si las esperas son independientes, se multiplican sus probabilidades. Con igual fracción de espera $p$ y $n$ procesos, la ociosidad es $p^n$ y la utilización es $U=1-p^n$. Es una estimación que simplifica las correlaciones entre procesos y el costo de planificación.

![[utilizacion_cpu_1_menos_p_n.svg]]

### A. Grado mínimo para el 90 %

1. Convertí el objetivo a ociosidad máxima: $1-0{,}90=0{,}10$.
2. Despejá $0{,}75^n\le 0{,}10$. Como $\log(0{,}75)<0$, al dividir se invierte la desigualdad: $n\ge\log(0{,}10)/\log(0{,}75)\approx8{,}004$.
3. El mínimo es **9 procesos**. Comprobá el límite: $1-0{,}75^8\approx89{,}9887\%$, todavía debajo del objetivo. Con 9 resulta aproximadamente **92,49 %**.

### B. Tres procesos, cada uno espera el 50 %

1. La probabilidad de que todos esperen es $0{,}50^3=0{,}125$ (**12,5 % de ociosidad**).
2. La utilización total es $1-0{,}125=0{,}875$ (**87,5 %**).
3. Con reparto medio equitativo, a cada proceso se le atribuye $0{,}875/3\approx0{,}2917$ (**29,17 %** del tiempo de reloj). Las tres cuotas suman 87,5 % antes de redondear.

### C. Esperas del 50 % y 90 %

La ociosidad es $0{,}5\cdot0{,}9=0{,}45$. Por complemento, la utilización total es **55 %**. Para repartirla, enumerá cuándo puede ejecutar cada proceso:

| Estado | Probabilidad | Quién recibe CPU |
|---|---:|---|
| Solo P1 listo | $0{,}5\cdot0{,}9=0{,}45$ | P1 |
| Solo P2 listo | $0{,}5\cdot0{,}1=0{,}05$ | P2 |
| Ambos listos | $0{,}5\cdot0{,}1=0{,}05$ | Mitad para cada uno |
| Ambos esperan | $0{,}5\cdot0{,}9=0{,}45$ | CPU ociosa |

Cuotas: P1 $=45+2{,}5=47{,}5\%$, P2 $=5+2{,}5=7{,}5\%$. Sumadas dan 55 %.

### D. Utilización global y cuota individual

Con $p=0{,}5$, para $n=1,2,3$ la utilización total pasa de **50 %** a **75 %** y a **87,5 %**. La cuota media por proceso pasa de **50 %** a **37,5 %** y a **29,17 %**. Hay menos tiempo ocioso, pero cada proceso comparte el tiempo disponible con más competidores.

**Teoría de apoyo.** [[2.5.2 Modelo probabilístico — U = 1 − pⁿ]] · [Resumen SAE, p. 6](zotero://open-pdf/library/items/LYV649K5?page=6)

---

## E4. Gantt de multiprogramación con llegadas

[[01 Enunciados#E4. Gantt de multiprogramación con llegadas|Volver al enunciado de E4]]

### Teoría mínima y método

El modelo del resumen SAE toma la CPU útil de un tramo, $U=1-p^n$, y la reparte en promedio entre los $n$ procesos activos. Cada proceso avanza a una tasa $r=U/n$ en **minutos de CPU por minuto de reloj**. El Gantt marca los intervalos de permanencia de los procesos. El reparto representa un promedio sobre cada intervalo.

1. Anotá la CPU pendiente $C_i$ de cada proceso que ya llegó y sigue activo.
2. Calculá cuándo terminaría el proceso con menor $C_i$ si la tasa siguiera fija: faltan $\min(C_i)/r$ minutos de reloj.
3. Compará ese fin con la próxima llegada. Avanzá hasta el primer evento. Restá $r\Delta t$ a todos los procesos activos durante esos $\Delta t$ minutos.
4. Retirá los que quedaron en cero, admití los que llegan y recalculá $n$. Si coinciden eventos, registralos juntos. Si la lista queda vacía, marcá el intervalo ocioso.

### A. Parcial 2025, tema 1

Al llegar P2, P1 ya consumió $1\cdot0{,}5=0{,}5$ min de CPU. Entre ambos, la tasa es $0{,}75/2=0{,}375$. P1 termina tras $1{,}5/0{,}375=4$ min de reloj. Ese final ocurre antes de la llegada de P3.

| Tramo | Activos | $r$ | CPU consumida por activo | CPU pendiente al cierre |
|---|---|---:|---:|---|
| 12:00–12:01 | P1 | 0,5 | 0,5 | P1: 1,5 |
| 12:01–12:05 | P1, P2 | 0,375 | 1,5 | P1: 0, P2: 3,5 |
| 12:05–12:12 | P2 | 0,5 | 3,5 | P2: 0 |
| 12:12–12:15 | — | — | — | CPU ociosa |
| 12:15–12:22 | P3 | 0,5 | 3,5 | P3: 0 |

**Finales:** P1 **12:05**, P2 **12:12**, P3 **12:22**.

![[gantt_parcial_2025_t1.svg]]

### B. Parcial 2025, tema 2

P1 consume 7,5 min de CPU antes de la primera llegada y le faltan 1,5. Con P2 activo, termina cuatro minutos después. P2 queda con 1 min de CPU y termina solo antes de P3.

| Tramo | Activos | $r$ | CPU consumida por activo | CPU pendiente al cierre |
|---|---|---:|---:|---|
| 17:00–17:15 | P1 | 0,5 | 7,5 | P1: 1,5 |
| 17:15–17:19 | P1, P2 | 0,375 | 1,5 | P1: 0, P2: 1 |
| 17:19–17:21 | P2 | 0,5 | 1 | P2: 0 |
| 17:21–17:23 | — | — | — | CPU ociosa |
| 17:23–17:27 | P3 | 0,5 | 2 | P3: 0 |

**Finales:** P1 **17:19**, P2 **17:21**, P3 **17:27**.

![[gantt_parcial_2025_t2.svg]]

### C. Cuatro trabajos con 80 % de espera

Tomá $t=0$ a las 10:00. Cada cifra del último campo es CPU pendiente en minutos al cerrar el tramo, antes de sumar una llegada. Conservá $61/375$ como tasa cuando hay tres trabajos. El extracto SAE aproxima esa tasa a 0,16 en su explicación.

| Tramo o duración en minutos de reloj | Activos | $r$ | CPU pendiente al cierre |
|---|---|---:|---|
| $0\to10$ | 1 | $1/5$ | 1: 2 |
| $10\to15$ | 1, 2 | $9/50$ | 1: 1,1, 2: 3,1 |
| $15\to20$ | 1, 2, 3 | $61/375$ | 1: $43/150$, 2: $343/150$, 3: $239/75$ |
| $(43/150)/(369/2500)$ | 1, 2, 3, 4 | $369/2500$ | 1: 0, 2: 2, 3: 2,9, 4: $557/150$ |
| $2/(61/375)$ | 2, 3, 4 | $61/375$ | 2: 0, 3: 0,9, 4: $257/150$ |
| $0{,}9/(9/50)=5$ | 3, 4 | $9/50$ | 3: 0, 4: $61/75$ |
| $(61/75)/(1/5)$ | 4 | $1/5$ | 4: 0 |

**Finales al segundo más cercano:** T1 **10:21:57**, T2 **10:34:14**, T3 **10:39:14**, T4 **10:43:18**. Para comprobar, por ejemplo, T2 consume $0{,}9+61/75+43/150+2=4$ min de CPU.

El Gantt queda así, con los eventos expresados al segundo más cercano. Una marca indica que el trabajo está activo durante el tramo.

| Trabajo | 10:00–10:10 | 10:10–10:15 | 10:15–10:20 | 10:20–10:21:57 | 10:21:57–10:34:14 | 10:34:14–10:39:14 | 10:39:14–10:43:18 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| T1 | ● | ● | ● | ● | | | |
| T2 | | ● | ● | ● | ● | | |
| T3 | | | ● | ● | ● | ● | |
| T4 | | | | ● | ● | ● | ● |

### D. Final del 11/12/2024

Hasta 12:05, el cálculo coincide con A. P2 necesita 3,5 min de CPU al terminar P1. A las 12:09 todavía le queda $3{,}5-4\cdot0{,}5=1{,}5$ min, así que comparte con P3 desde ese momento.

| Tramo | Activos | $r$ | CPU por activo | CPU pendiente al cierre |
|---|---|---:|---:|---|
| 12:00–12:01 | P1 | 0,5 | 0,5 | P1: 1,5 |
| 12:01–12:05 | P1, P2 | 0,375 | 1,5 | P1: 0, P2: 3,5 |
| 12:05–12:09 | P2 | 0,5 | 2 | P2: 1,5 |
| 12:09–12:13 | P2, P3 | 0,375 | 1,5 | P2: 0, P3: 1 |
| 12:13–12:15 | P3 | 0,5 | 1 | P3: 0 |

**Finales:** P1 **12:05**, P2 **12:13**, P3 **12:15**. El Gantt muestra el solapamiento entre P2 y P3.

| Proceso | 12:00–12:01 | 12:01–12:05 | 12:05–12:09 | 12:09–12:13 | 12:13–12:15 |
|---|:---:|:---:|:---:|:---:|:---:|
| P1 | ● | ● | | | |
| P2 | | ● | ● | ● | |
| P3 | | | | ● | ● |

**Teoría de apoyo.** [Resumen SAE, p. 6](zotero://open-pdf/library/items/LYV649K5?page=6) · [Final del 11/12/2024, inciso 1](zotero://select/library/items/I8XAC82P)

---

## E5. Tabla de páginas invertida

[[01 Enunciados#E5. Tabla de páginas invertida|Volver al enunciado de E5]]

### Teoría mínima

Una tabla lineal tiene una entrada por página virtual de cada proceso. La tabla invertida básica tiene una entrada por marco físico de todo el sistema. Para conocer el marco de una página virtual hay que buscar el par **(identificador de proceso, número de página virtual)**. Es habitual acelerar esa búsqueda con un índice hash y una TLB. Un factor de sobredimensionamiento amplía la estructura de búsqueda y conserva el número de marcos.

![[tabla_invertida.svg]]

### A. 64 bits, 8 KB, 16 GB y factor 2

1. $8$ KB $=2^{13}$ B. Hay $64-13=51$ bits de página virtual y **$2^{51}$ entradas** en una tabla lineal completa por proceso.
2. La RAM tiene $2^{34}/2^{13}=2^{21}$ **marcos**. La tabla invertida básica tiene $2^{21}$ registros de residentes, uno por marco.
3. Al dimensionar la estructura con factor 2, reservás **$2^{22}$ posiciones**. Mostrá las dos cantidades en el esquema. Los 16 GB físicos siguen siendo 16 GB. Para dibujar el recorrido de búsqueda, usá el esquema de E22.

### B. 64 bits, 16 KB y 64 GB

1. $16$ KB $=2^{14}$ B, por lo que el desplazamiento usa **14** bits.
2. Quedan **50** bits de página virtual y **$2^{50}$** páginas. El espacio virtual es **$2^{64}$ B**.
3. $64$ GB $=2^{36}$ B. Hay $2^{36-14}=2^{22}$ marcos, identificables con **22 bits**.
4. Una tabla invertida básica crece con esos $2^{22}$ marcos, frente a los $2^{50}$ registros de la lineal por proceso. Hay **64 GB físicos** en el modelo y parte puede destinarse a estructuras del SO.

### C. Qué identifica la TLB

1. La MMU compara la página de la dirección virtual con las etiquetas guardadas en la TLB. Si hay coincidencia para ese espacio de direcciones, obtiene el marco y puede verificar los permisos directamente.
2. Una tabla lineal usa el número de página como **índice**. En la TLB, una traducción reciente puede estar en distintas posiciones. Por eso se guarda la etiqueta de página virtual, y también el identificador del espacio de direcciones cuando el diseño lo usa.
3. Ante un fallo de TLB se consulta la estructura de páginas. Si la página está presente se recupera la traducción. Si falta una página válida, se atiende un fallo de página como en E7.

![[slide_tlb.png]]

**Teoría de apoyo.** [Administración de Memoria Virtual, pp. 14–17](zotero://open-pdf/library/items/D59ELJVN?page=14)

---

## E6. Tabla multinivel

[[01 Enunciados#E6. Tabla multinivel|Volver al enunciado de E6]]

### Teoría mínima

Una tabla multinivel divide el número de página en varios índices. La raíz apunta a subtablas y una entrada del último nivel identifica el marco. Si hay $b$ bits para un índice, **cada tabla de ese nivel** tiene $2^b$ posiciones. La cantidad de tablas del nivel siguiente depende de cuántas entradas padre apunten a subtablas.

### A. Dos niveles de 10 bits

1. La página de 4 KB usa 12 bits bajos. La dirección se lee como `[raíz: 10 | subtabla: 10 | desplazamiento: 12]`.
2. El primer índice elige una de $2^{10}=1024$ entradas de la raíz. Esa entrada conduce a una subtabla, donde el segundo índice elige una de 1024 páginas.
3. Con cobertura completa hay **1 raíz y 1024 subtablas**, en total **1025 tablas**. Se cubren $1024\cdot1024=2^{20}$ páginas.
4. Cada subtabla cubre $1024\cdot4$ KB $=4$ MB virtuales. Si el proceso usa dos regiones separadas de 4 MB que caen bajo dos índices de raíz distintos, alcanza con la raíz y dos subtablas. Ese ahorro depende de la distribución de las páginas usadas.

![[tabla_multinivel_32_bits.svg]]

### B. Tres niveles de igual ancho

1. La página de 16 KB usa **14 bits**. Quedan $32-14=18$ para los tres índices, **6 bits por nivel**.
2. Dibujá `[N1: 6 | N2: 6 | N3: 6 | desplazamiento: 14]`. Cada índice selecciona una de las 64 entradas de la tabla a la que llegaste.
3. Con todas las ramas ocupadas, N1 tiene **1** tabla, N2 **64** y N3 **$64\cdot64=4096$**.
4. El máximo es **4161 tablas**, o **4160 subtablas** al excluir la raíz. Las hojas tienen $4096\cdot64=262\,144=2^{18}$ entradas para las páginas virtuales.
5. Si solo usás una página, necesitás una tabla en cada nivel de esa rama. La cantidad real depende de cuántas ramas se usen.

```text
Raíz ──índice N1──→ Tabla N2 ──índice N2──→ Tabla N3 ──índice N3──→ Marco
                                                                       + desplazamiento
```

**Comprobación.** $2^{18}$ páginas de $2^{14}$ B cubren $2^{32}$ bytes. Sumá las **tablas** por nivel y multiplicá índices para contar **páginas**.

**Teoría de apoyo.** [[4.2.2 Tablas multinivel e invertidas]] · [Final del 12/02/2025, inciso 5](zotero://open-pdf/library/items/TC5FMVWD?page=1)

---

## E7. Fallo de página

[[01 Enunciados#E7. Fallo de página|Volver al enunciado de E7]]

### Teoría mínima

La tabla indica si una página válida del proceso está presente en RAM. Si falta, el hardware genera una excepción síncrona y entrega el control al SO. La entrada de la víctima tiene un bit de modificación $M$. Si $M=1$, la copia en RAM contiene cambios que hay que preservar.

### Paso a paso con todos los marcos ocupados

1. **Detectar y validar.** La MMU encuentra que la página no está presente. La excepción da al SO la dirección del acceso. El SO confirma que el acceso es válido y localiza el respaldo de la página. Un acceso ilegal toma la vía de error.
2. **Elegir un marco.** Como no hay marcos libres, el SO aplica el algoritmo de reemplazo y elige una víctima.
3. **Retirar la traducción anterior.** Marcá la página víctima como no presente e invalidá su traducción en la TLB si está cacheada. Si $M=1$, guardá primero el contenido modificado antes de reutilizar el marco. Si $M=0$ y el respaldo está actualizado, el contenido se puede descartar.
4. **Traer la página solicitada.** Cargala en el marco liberado. El proceso puede quedar bloqueado durante la E/S y otro puede ocupar la CPU.
5. **Publicar y reintentar.** Actualizá la entrada de la página solicitada con el marco y el bit de presencia. Cuando el proceso vuelva a ejecutar, se reintenta la instrucción que originó el fallo.

```text
Acceso a página válida ausente
                ↓
Excepción al SO → elegir víctima → invalidar traducción anterior
                ↓
         ¿Víctima modificada?
           ├─ Sí → guardar cambios
           └─ No → descartar copia en RAM si hay respaldo vigente
                ↓
Cargar página → actualizar tabla → reintentar instrucción
```

**Ejemplo.** Si la víctima V está en el marco 6 y $M=1$, guardás V y quitás su traducción. Cargás la página pedida P en el marco 6, actualizás P→6 y reintentás. Si la víctima estaba limpia y tenía respaldo válido, se evita esa escritura.

**Teoría de apoyo.** [[4.3.1 Pasos de un fallo de página]] · [Administración de Memoria Virtual, sección de fallos](zotero://open-pdf/library/items/D59ELJVN?page=37)

---

## E8. FIFO, segunda oportunidad y anomalía de Belady

[[01 Enunciados#E8. FIFO, segunda oportunidad y anomalía de Belady|Volver al enunciado de E8]]

### A. FIFO, segunda oportunidad y reloj

1. **FIFO puro.** Retira la página que ingresó primero. Un acierto deja la cola igual, incluso si la página más antigua acaba de usarse.
2. **Segunda oportunidad.** En un fallo con memoria llena, mirá la cabeza. Si $R=0$, reemplazala. Si $R=1$, limpiá $R$, movela al final y volvé a mirar la cabeza. Por ejemplo, con cola `A:R1, B:R0, C:R1`, A pasa al final con $R=0$ y sale B.
3. **Reloj.** Mantené los marcos en orden circular y un puntero a la próxima candidata. Para $R=1$, limpialo y avanzá. Para $R=0$, reemplazá y dejá el puntero en el marco siguiente. Así se evita mover nodos de una cola. En el peor caso todavía se recorren varios marcos.

![[slide_reloj.png]]

### B. Simulación de Belady

En cada acierto conservá el orden FIFO. En cada fallo agregá la referencia al final y quitá la cabeza si ya no hay espacio. Por ejemplo, al entrar 4 en el cuarto paso, con 3 marcos sale 1, mientras que con 4 marcos todavía hay lugar.

| Paso | Referencia | Cola con 3 marcos | Fallo | Cola con 4 marcos | Fallo |
|---:|---:|---|:---:|---|:---:|
| 1 | 1 | 1 | Sí | 1 | Sí |
| 2 | 2 | 1, 2 | Sí | 1, 2 | Sí |
| 3 | 3 | 1, 2, 3 | Sí | 1, 2, 3 | Sí |
| 4 | 4 | 2, 3, 4 | Sí | 1, 2, 3, 4 | Sí |
| 5 | 1 | 3, 4, 1 | Sí | 1, 2, 3, 4 | — |
| 6 | 2 | 4, 1, 2 | Sí | 1, 2, 3, 4 | — |
| 7 | 5 | 1, 2, 5 | Sí | 2, 3, 4, 5 | Sí |
| 8 | 1 | 1, 2, 5 | — | 3, 4, 5, 1 | Sí |
| 9 | 2 | 1, 2, 5 | — | 4, 5, 1, 2 | Sí |
| 10 | 3 | 2, 5, 3 | Sí | 5, 1, 2, 3 | Sí |
| 11 | 4 | 5, 3, 4 | Sí | 1, 2, 3, 4 | Sí |
| 12 | 5 | 5, 3, 4 | — | 2, 3, 4, 5 | Sí |

**Resultado.** Con 3 marcos hay **9 fallos** y con 4 hay **10** para la misma secuencia. El aumento demuestra la anomalía de Belady para FIFO en este caso. LRU y el óptimo conservan la propiedad de inclusión de páginas al aumentar el número de marcos, lo que impide esa anomalía.

**Teoría de apoyo.** [Administración de Memoria Virtual, pp. 18–23](zotero://open-pdf/library/items/D59ELJVN?page=18) · [[4.4.2 Segunda oportunidad y algoritmo del reloj]]

---

## E9. Asignación de memoria: first, next, best y worst fit

[[01 Enunciados#E9. Asignación de memoria: first, next, best y worst fit|Volver al enunciado de E9]]

### Teoría mínima

Los cuatro criterios asignan un hueco que admite el pedido. *First fit* se detiene en el primero que alcanza. *Next fit* retoma desde el punto convenido y gira al inicio si hace falta. *Best fit* elige el menor que alcanza. *Worst fit* elige el mayor. Las particiones del ejercicio son fijas, así que la capacidad sobrante de una asignación queda **dentro** de la partición ocupada.

### Recorrido

1. Para el primer proceso (1000 KB), los candidatos son 1500, 1000 y 1200. *First* y *next* toman 1500, *best* toma 1000 y *worst* toma 1500.
2. Retirá esa partición. Para el proceso de 800 KB, *first* reinicia y toma 800, mientras *next* retoma después de 1500, salta 600 y 700 y toma 1000. *Best* encuentra 800 exactos y *worst* toma el mayor restante, 1200.
3. Para 700 KB, *first* y *best* toman 700. *Next* toma 1200 al continuar después de 1000. *Worst* toma 1000.

| Política | Para 1000 KB | Para 800 KB | Para 700 KB | Desperdicio interno |
|---|---:|---:|---:|---:|
| First fit | 1500 (sobran 500) | 800 (0) | 700 (0) | **500 KB** |
| Next fit | 1500 (500) | 1000 (200) | 1200 (500) | **1200 KB** |
| Best fit | 1000 (0) | 800 (0) | 700 (0) | **0 KB** |
| Worst fit | 1500 (500) | 1200 (400) | 1000 (300) | **1200 KB** |

**Comprobación.** La carga útil suma 2500 KB. Con *worst fit* se asignan $1500+1200+1000=3700$ KB y se desperdician $3700-2500=1200$ KB. En esta secuencia *best fit* aprovecha mejor los bloques. Si el enunciado permite dividir huecos, el remanente se devuelve a la lista de libres y la cuenta de desperdicio cambia.

**Quick Fit y Buddy.** Quick Fit mantiene listas para tamaños frecuentes y acelera la búsqueda de esos tamaños. Fusionar huecos al liberar puede exigir estructuras adicionales. Buddy divide en mitades de potencias de dos y permite fusionar dos mitades hermanas libres. Redondear el pedido al bloque permitido puede dejar desperdicio interno.

**Teoría de apoyo.** [TP2 2022, p. 2, ejercicio 4](zotero://open-pdf/library/items/JH35H4S5?page=2) · [[3.4.2 Listas enlazadas]]

---

## E10. Fragmentación interna y externa

[[01 Enunciados#E10. Fragmentación interna y externa|Volver al enunciado de E10]]

### Método

Ubicá primero los bytes desaprovechados. Si están dentro de un bloque asignado, medí la diferencia entre bloque y pedido. Si son libres, sumalos y compará el pedido también con el tamaño del hueco más grande.

1. **Interna.** La partición fija entrega 320 KB al proceso que usa 200 KB. Quedan **120 KB dentro del bloque**. Otro proceso no puede ocupar ese sobrante mientras siga asignado. También ocurre en la última página de un bloque paginado. Páginas o clases de bloque más pequeñas pueden reducir el desperdicio.
2. **Externa.** Los huecos libres de 100 y 80 KB suman 180 KB, pero el mayor mide 100 KB. El proceso de 150 KB contiguos **no cabe**. Si es posible reubicar bloques y compactar, queda un hueco de 180 KB y el proceso deja 30 KB libres.
3. **Con paginación**, el proceso puede ocupar marcos separados y evita la necesidad de un gran hueco contiguo para sus páginas. Todavía puede sobrar espacio dentro de la última página que se le asignó.

![[fragmentacion_interna_externa.svg]]

**Teoría de apoyo.** [[3.3.3 Fragmentación interna y externa]] · [Final del 26/02/2025, inciso 2](zotero://open-pdf/library/items/Y77IZKPB?page=1)

---

## E11. Mapa de bits vs. listas enlazadas

[[01 Enunciados#E11. Mapa de bits vs. listas enlazadas|Volver al enunciado de E11]]

### Qué representa y cómo se opera

- **Mapa de bits.** Usa un bit por unidad de asignación. Para un pedido de $k$ unidades contiguas se busca una racha de al menos $k$ ceros. Liberar consiste en poner a cero los bits de la región. Los huecos contiguos quedan en una sola racha.
- **Lista ordenada por dirección.** Cada nodo registra tipo (ocupado o hueco), inicio, longitud y enlace. Para asignar, se comparan directamente las longitudes de los huecos. Para liberar, se marca el tramo y se fusiona con vecinos libres contiguos. Una lista doble facilita acceder al anterior.
- **Comparación.** Para $N$ unidades, el bitmap ocupa $N$ bits. La lista consume espacio según la cantidad de tramos y los campos de cada nodo. Una búsqueda sencilla puede favorecer a la lista si hay pocos tramos. Un bitmap puede recorrer varias unidades por palabra de máquina. La elección depende de qué operación y qué distribución se comparan.

![[slide_bitmap_vs_listas.png]]

### Aplicación

1. Agrupá los bits consecutivos iguales de `11000101`: ocupado (0, 2), libre (2, 3), ocupado (5, 1), libre (6, 1), ocupado (7, 1). Cada par indica inicio y longitud.
2. El primer tramo de al menos 3 libres empieza en **2** y termina en **4**.
3. Volvé al estado original para liberar la unidad 5. Se unen los espacios 2–4, 5 y 6, con un solo nodo **libre (2, 5)**. El bitmap pasa a `11000001`.

**Teoría de apoyo.** [Tanenbaum, Introducción a Memoria, pp. 11–13 del extracto](zotero://open-pdf/library/items/A5T4K3LZ?page=11) · [Final del 03/07/2024, inciso 3](zotero://open-pdf/library/items/N2847VNN?page=1)

---

## E12. Multiprogramación y spooling

[[01 Enunciados#E12. Multiprogramación y spooling|Volver al enunciado de E12]]

### Teoría mínima

La **multiprogramación** mantiene varios trabajos disponibles. Si uno se bloquea esperando E/S, el planificador puede darle la CPU a otro que esté listo. En el recorrido histórico de la cátedra aparece en la **tercera generación** de computadoras. La idea sigue presente cuando un proceso espera disco o red y otro puede avanzar.

El **spooling** guarda trabajos de entrada o salida en una cola, típicamente respaldada por disco. En los sistemas por lotes, tener trabajos de entrada en disco reducía la dependencia del ritmo del lector de tarjetas. En impresión, la cola desacopla la entrega de los documentos de la velocidad con que la impresora puede procesarlos.

### Aplicación a la impresión

1. Las aplicaciones remiten los documentos al servicio de impresión, que crea entradas en la cola.
2. El servicio espera a que el dispositivo esté disponible y elige qué trabajo enviar. Mientras se imprime el primero, el segundo queda en espera en la cola.
3. Las aplicaciones pueden seguir trabajando después de entregar sus datos al servicio. Si alguna se bloquea, el SO puede aprovechar la CPU con otro proceso listo.
4. Con un dispositivo de acceso serial y sin cola administrada, el segundo envío tendría que esperar a que el dispositivo estuviera libre o reintentarse.

**Respuesta corta para el escrito.** La multiprogramación mantiene ocupada la CPU alternando trabajos cuando alguno espera E/S. El spooling organiza trabajos pendientes para que las aplicaciones y un periférico lento operen a su propio ritmo. Pueden cooperar porque, mientras el periférico consume la cola, la CPU puede ejecutar otros procesos.

**Teoría de apoyo.** [Introducción a los Sistemas Operativos, diapositiva 11](zotero://open-pdf/library/items/FEFNYTE6?page=11) · [[1.3.2 Multiprogramación, spooling y tiempo compartido]]

---

## E13. NRU, LRU y Aging

[[01 Enunciados#E13. NRU, LRU y Aging|Volver al enunciado de E13]]

### NRU: elegir por clase

$R$ indica si la página se referenció desde la última limpieza. $M$ indica si tiene cambios pendientes de preservar. El SO limpia periódicamente $R$ y mantiene $M$ aunque borre $R$. La clase se obtiene con $2R+M$.

| Clase | $R$ | $M$ | Interpretación |
|---:|---:|---:|---|
| 0 | 0 | 0 | Sin referencia reciente y limpia |
| 1 | 0 | 1 | Sin referencia reciente y modificada |
| 2 | 1 | 0 | Referenciada recientemente y limpia |
| 3 | 1 | 1 | Referenciada recientemente y modificada |

Elegí de la clase más baja que tenga candidatos. NRU pierde la información fina del orden de accesos dentro de cada clase, así que puede elegir cualquiera dentro de ella. Aging retiene más historia reciente con sus contadores.

**Aplicación.** A está en clase 2, B en 1, C en 3 y D en 0. Sale **D**. B pudo haber sido escrita antes de la última limpieza de $R$.

### LRU, NFU y Aging

- **LRU exacto** elige la página cuya última referencia ocurrió hace más tiempo. En la matriz de $n\times n$, un acceso a $i$ pone la fila $i$ en uno y luego la columna $i$ en cero. Leé cada fila como **número binario** y elegí la menor. Actualizar el orden en cada acceso cuesta hardware o tiempo.
- **NFU** suma al contador de cada página el bit $R$ en cada tic y entonces limpia $R$. Elige el contador más bajo. Una página popular hace mucho puede conservar un contador alto aunque ya casi no se use.
- **Aging** desplaza a la derecha el contador y coloca $R$ como bit más significativo. Después limpia $R$. La historia vieja pierde peso hasta que los bits salen por la derecha. El menor contador es la víctima, con la precisión limitada por los tics y el ancho del contador.

**Aplicación de Aging.** X pasa de `0110` a `0011` al desplazar y a **`1011`** al colocar $R=1$. Y pasa de `1010` a **`0101`** con $R=0$. Sale **Y** porque $5<11$.

![[slide_lru.png]]

![[slide_aging_nru.png]]

**Teoría de apoyo.** [RepasoISO, p. 6](zotero://open-pdf/library/items/CB3INZIW?page=6) · [Tanenbaum, Memoria Virtual, pp. 20–21 del extracto](zotero://open-pdf/library/items/WYHSS2K8?page=20)

---

## E14. Casos trampa de bits

[[01 Enunciados#E14. Casos trampa de bits|Volver al enunciado de E14]]

### A. Página de 5 KB

1. Convertí el tamaño: $5\cdot1024=5120$ B. Queda entre $2^{12}=4096$ y $2^{13}=8192$.
2. Un campo binario de 12 bits se queda corto. Uno de 13 admite 8192 valores y sus límites de página serían distintos de los del enunciado. Por eso la dirección no se puede separar en campos de bits fijos con 5120 B por página.
3. Cambiá a **4 KB** o **8 KB** si la traducción tiene que extraer el desplazamiento de los bits bajos. Con tamaños arbitrarios se podría calcular cociente y resto, otro esquema de traducción.

### B. Dirección virtual de 9 bits, páginas de 8 B, 2 GB físicos

1. $8=2^3$. Usá **3 bits de desplazamiento** y **$9-3=6$ bits de página**, que identifican **$2^6=64$ páginas**.
2. Hay $2^{31}/2^3=2^{28}$ **marcos físicos**. Sus 28 bits de índice, junto con 3 de desplazamiento, forman una dirección física de **31 bits**.
3. Un espacio virtual llega a **$2^9=512$ B**. Un proceso puede mapear hasta 64 marcos a la vez. Si la MMU y las entradas de tabla soportan 28 bits de marco, esas páginas pueden apuntar a marcos de cualquier región y el sistema puede aprovechar la RAM entre varios espacios de direcciones. Si el enunciado también limita las direcciones **físicas** a 9 bits, solo puede cubrir 512 B físicos.

### C. 52 bits con páginas de 2 KB

1. $2$ KB $=2^{11}$ B. Quedan **41 bits de página** y **$2^{41}$ páginas**.
2. La tabla lineal pesa $2^{41}\cdot4=2^{43}$ B (**8 TiB**) o $2^{41}\cdot8=2^{44}$ B (**16 TiB**), según la entrada. Una tabla completa por proceso resulta impracticable.
3. Una **multinivel** asigna subtablas solo para regiones virtuales utilizadas. Una **invertida** escala con la cantidad de marcos físicos. La TLB acelera la traducción y complementa cualquiera de las dos.

**Teoría de apoyo.** [[4.1.3 Cálculo de bits, páginas y marcos]] · [Final del 11/12/2024, incisos 3 y 5](zotero://select/library/items/I8XAC82P)

---

## E15. Traducción de dirección con tabla

[[01 Enunciados#E15. Traducción de dirección con tabla|Volver al enunciado de E15]]

### Teoría mínima

La división entera de la dirección virtual por el tamaño de página da la página virtual. El resto indica el byte dentro de esa página. La tabla convierte la página en un marco. Al formar la dirección física, el número de marco cambia la base y el resto se conserva.

### Traducción de 20 500

1. $4$ KB $=4096=2^{12}$ B. Separá **4 bits de página** y **12 de desplazamiento** en la dirección virtual de 16 bits.
2. Dividí $20\,500=5\cdot4096+20$. La página es **5**, el desplazamiento **20**. La comprobación es $0\le20<4096$ y la recomposición devuelve la dirección original.
3. Buscá **la fila de página 5**. En la tabla corresponde al bloque virtual desde 20 KB hasta antes de 24 KB. Está presente y va al **marco 3**.
4. Formá la dirección física con la base del marco: $3\cdot4096+20=12\,308$. Es el byte 20 del rango físico $[12\,288,16\,384)$.

| Campo | Decimal | Binario |
|---|---:|---|
| Dirección virtual | 20 500 | `0101 0000 0001 0100` |
| Página | 5 | `0101` |
| Desplazamiento | 20 | `0000 0001 0100` |
| Marco | 3 | `0011` |
| Dirección física | 12 308 | `0011 0000 0001 0100` |

Para cumplir el formato físico de 16 bits pedido en la hoja, escribí 4 bits en el campo alto, con cero de relleno cuando corresponda. Verificá que los 12 bits bajos coincidan en las dos direcciones. Si la fila mostrara un guion y la página fuera válida, seguiría el procedimiento de E7.

**Teoría de apoyo.** [Final del 27/11/2024, inciso 5](zotero://select/library/items/PNRWGK6Q) · [Práctico de Administración de Memoria Virtual, p. 1](zotero://open-pdf/library/items/NCWI7B5X?page=1)

---

## E16. Gantt con E/S del 60 % y 90 %

[[01 Enunciados#E16. Gantt con E/S del 60 % y 90 %|Volver al enunciado de E16]]

### Método

Usá la tasa media $(1-p^n)/n$ de E4. Restá CPU consumida a cada participante del tramo y volvé a calcular la tasa cuando haya un fin o una llegada. **2,32 min** significa $2+0{,}32$ minutos, es decir, 2 min y 19,2 s de CPU.

### A. Modelo Diciembre 2025, 60 % de espera

1. P1 avanza $5\cdot0{,}4=2$ min de CPU hasta 13:05. Cuando ingresa P2 le faltan 0,32.
2. Con dos activos, la tasa es $(1-0{,}6^2)/2=0{,}32$. P1 termina en exactamente 1 min y P2 queda con $2{,}32-0{,}32=2$ min.
3. P2 necesita $2/0{,}4=5$ min de reloj desde 13:06. Termina antes de la llegada de P3.
4. P3 corre sin competidores y necesita $4/0{,}4=10$ min de reloj.

| Reloj | 13:00–13:05 | 13:05–13:06 | 13:06–13:11 | 13:11–13:12 | 13:12–13:22 |
|---|---|---|---|---|---|
| P1 | ● | ● | | | |
| P2 | | ● | ● | | |
| P3 | | | | | ● |
| CPU por activo | 2 | 0,32 | 2 | — | 4 |

**Finales:** P1 **13:06**, P2 **13:11**, P3 **13:22**.

### B. Variante con 90 % de espera

1. De 15:00 a 15:10, A consume $10\cdot(1-0{,}9)=1$ min de CPU. Le faltan 0,38.
2. A las 15:10 llega B. Con ambos, $r=(1-0{,}9^2)/2=0{,}095$. A termina después de $0{,}38/0{,}095=4$ min. En ese tramo B consume 0,38 y queda con 1.
3. Desde 15:14 B avanza solo a 0,1 y tarda $1/0{,}1=10$ min de reloj.

| Reloj | 15:00–15:10 | 15:10–15:14 | 15:14–15:24 |
|---|---|---|---|
| A | ● | ● | |
| B | | ● | ● |
| CPU por activo | 1 | 0,38 | 1 |

**Finales:** A **15:14**, B **15:24**. Cada uno recibe 1,38 min de CPU en total.

**Teoría de apoyo.** [Modelo Diciembre 2025, inciso 2](zotero://select/library/items/DHSGSBS8) · [Resumen SAE, p. 6](zotero://open-pdf/library/items/LYV649K5?page=6)

---

## E17. LRU por hardware: costo de memoria

[[01 Enunciados#E17. LRU por hardware: costo de memoria|Volver al enunciado de E17]]

### Teoría mínima

LRU exacto necesita mantener ordenadas las referencias para decidir qué página residente se usó hace más tiempo. Una implementación de hardware descrita por Tanenbaum mantiene una matriz de $n\times n$ bits para $n$ marcos. Al acceder al marco $i$, pone unos en la fila $i$ y, después, ceros en su columna. La fila de menor valor binario identifica al menos reciente.

### Cálculo

1. Una página de 4 KB usa 12 bits de desplazamiento. Quedan $32-12=20$ bits de número de página y el espacio tiene **$2^{20}$ páginas virtuales**.
2. Si modelás una fila y una columna por cada una de esas páginas virtuales, obtenés $(2^{20})^2=2^{40}$ **bits**. Dividí por 8: $2^{37}$ B, **128 GiB**.
3. Para la matriz por marcos residentes, calculá $n=\lfloor\text{RAM}/4096\rfloor$ y luego $n^2$ bits. Sin el dato de RAM o la cantidad de marcos disponibles para el algoritmo, el costo real queda expresado en función de $n$.
4. **Alternativa:** Aging mantiene un contador pequeño por página residente y lo actualiza en cada tic a partir de $R$. Reduce la memoria de seguimiento y el trabajo por referencia a cambio de aproximar el orden. El procedimiento y un ejemplo están en E13.

**Comprobación de unidades.** La matriz completa requeriría $2^{40}$ bits. Su almacenamiento en bytes es $2^{40-3}$.

**Teoría de apoyo.** [Tanenbaum, Memoria Virtual, p. 20 del extracto](zotero://open-pdf/library/items/WYHSS2K8?page=20)

---

## E18. Segmentación con paginación: ¿cabe el proceso?

[[01 Enunciados#E18. Segmentación con paginación: ¿cabe el proceso?|Volver al enunciado de E18]]

### Teoría mínima

Cada segmento (código, datos, pila) tiene sus propias páginas. Para un segmento de $S$ bytes y una página de $T$ bytes, se necesitan $\lceil S/T\rceil$ páginas. Sumá **después** de redondear cada segmento y compará con el presupuesto de páginas. Esta cuenta supone la capacidad compartida o individual indicada en cada caso y excluye la sobrecarga de tablas.

### A. Un proceso, páginas de 1 KB

| Segmento | División en páginas de 1024 B | Páginas necesarias | Sobrante en la última página |
|---|---|---:|---:|
| Código | $30\,145=29\cdot1024+449$ | 30 | 575 B |
| Datos | $18\,834=18\cdot1024+402$ | 19 | 622 B |
| Pila | $14\,870=14\cdot1024+534$ | 15 | 490 B |
| **Total** | | **64** | **1687 B** |

El presupuesto es $2^{16}/1024=64$ páginas. **Cabe justo en 64 páginas.** Todavía hay sobrante dentro de la última página de cada segmento. Si crecer obliga a tomar una página adicional, se supera el presupuesto del modelo. Mover una página a disco por sí solo no amplía el espacio de direcciones.

### B. SO y programa, páginas de 2 KB y de 1 KB

Hacé la cuenta para cada tamaño. Por ejemplo, con 2 KB el código del SO ocupa $\lceil10\,648/2048\rceil=6$ páginas.

| Tamaño | SO (código + datos + pila) | Programa (código + datos + pila) | Páginas usadas | Disponibles | ¿Caben juntos? |
|---|---|---|---:|---:|---|
| 2 KB | $6+3+3=12$ | $6+11+5=22$ | 34 | $65\,536/2048=32$ | **No**, faltan 2 |
| 1 KB | $11+5+6=22$ | $11+21+10=42$ | 64 | $65\,536/1024=64$ | **Sí**, justo |

**Comprobación.** Los segmentos contienen 62 211 B en total. Sumar bytes y redondear una sola vez con 2 KB da 31 páginas, pero cada segmento tiene su propio sobrante y en realidad se requieren 34. En el modelo con páginas de 1 KB el sobrante total es $65\,536-62\,211=3325$ B.

**Teoría de apoyo.** [[4.6.2 Segmentación con paginación y su combinación]] · [Modelo de junio de 2026, inciso 2](zotero://select/library/items/RDPJIWEN)

---

## E19. Multinivel 2×14 bits, páginas 64 B, 32 GB

[[01 Enunciados#E19. Multinivel 2×14 bits, páginas 64 B, 32 GB|Volver al enunciado de E19]]

### Teoría mínima

Los índices multinivel determinan la cantidad de páginas virtuales. La entrada final de una subtabla contiene el número de marco, que pertenece a la memoria física. Puede tener un ancho distinto del número de página virtual.

1. Una página de 64 B contiene $2^6$ posiciones. El desplazamiento tiene **6 bits**.
2. La dirección se dibuja como `[nivel 1: 14 | nivel 2: 14 | desplazamiento: 6]`. Hay **28 bits de número de página** y **34 bits de dirección virtual**.
3. La capacidad virtual es **$2^{34}$ B = 16 GB**, repartidos en **$2^{28}$ páginas**. Hay una raíz con $2^{14}$ entradas y hasta $2^{14}$ subtablas con $2^{14}$ entradas cada una.
4. En $2^{35}$ B de RAM hay $2^{35}/2^6=2^{29}$ **marcos**. Una entrada final necesita **29 bits para el número de marco**, además de los flags que use la arquitectura.
5. Un solo espacio virtual puede tener hasta $2^{28}$ páginas mapeadas simultáneamente. Para cubrir toda la RAM del sistema, la dirección física necesita $29+6=35$ bits. Con esa traducción, distintos espacios virtuales pueden usar el resto de la RAM.

**Comprobación.** La capacidad virtual coincide con $2^{28}\cdot64=2^{34}$ B. La capacidad física coincide con $2^{29}\cdot64=2^{35}$ B.

**Teoría de apoyo.** [[4.2.2 Tablas multinivel e invertidas]] · [[Recu2025.txt|Recuperatorio 2025, OCR local]]

---

## E20. 64 bits, página 64 B, 32 GB física

[[01 Enunciados#E20. 64 bits, página 64 B, 32 GB física|Volver al enunciado de E20]]

### Resolución

1. 64 B $=2^6$ B → **6 bits de desplazamiento**.
2. Con 64 bits virtuales quedan **58 bits de página**. Se cubren **$2^{58}$ páginas** y **$2^{64}$ B virtuales**.
3. $32$ GB $=2^{35}$ B. Dividí por $2^6$ B: **$2^{29}$ marcos**. Esta cuenta física coincide con E19 porque conserva RAM y página.
4. Una tabla lineal completa tiene $2^{58}$ entradas. A 8 B por entrada ocupa $2^{58}\cdot2^3=2^{61}$ B, **2 EiB**.
5. Una tabla **multinivel** ahorra si pocas regiones virtuales necesitan hoja. Una **invertida** básica tiene $2^{29}$ entradas residentes, una por marco, y una búsqueda que se puede asistir con hash y TLB.

**Comprobación.** A diferencia de E19, el ancho virtual acá se da de entrada. Calculá los 58 bits de página a partir de esos 64 bits, conservando los 6 de desplazamiento.

**Teoría de apoyo.** [[4.1.3 Cálculo de bits, páginas y marcos]] · [[4.2.2 Tablas multinivel e invertidas]]

---

## E21. 12 bits, páginas 32 B, 256 B físicos

[[01 Enunciados#E21. 12 bits, páginas 32 B, 256 B físicos|Volver al enunciado de E21]]

### Resolución

1. $32=2^5$. El desplazamiento requiere **5 bits** en ambas direcciones.
2. Restá $12-5=7$ bits de página. Hay **$2^7=128$ páginas virtuales**, que cubren **$2^{12}=4096$ B virtuales**.
3. Dividí $256/32=8$ marcos. Para identificar 8 marcos hacen falta **3 bits**.
4. Dibujá virtual `[página: 7 | desplazamiento: 5]` y física `[marco: 3 | desplazamiento: 5]`. Sus anchos resultan 12 y 8 bits.

**Comprobación.** $128\cdot32=4096$ B virtuales y $8\cdot32=256$ B físicos. Solo hasta 8 marcos pueden contener páginas residentes a la vez.

**Teoría de apoyo.** [[4.1.3 Cálculo de bits, páginas y marcos]]

---

## E22. Tabla invertida 64 bits, 8 KB, 16 GB (factor 2)

[[01 Enunciados#E22. Tabla invertida 64 bits, 8 KB, 16 GB (factor 2)|Volver al enunciado de E22]]

### De la página al marco

1. Páginas de 8 KB implican **13 bits de desplazamiento**. La página virtual tiene **51 bits**; la tabla lineal completa tendría **$2^{51}$ entradas por proceso**.
2. La RAM contiene $2^{34}/2^{13}=2^{21}$ **marcos**. El número de marco requiere **21 bits** y se concatena con los 13 de desplazamiento para formar la dirección física.
3. El factor 2 del ejercicio pide una estructura con $2\cdot2^{21}=2^{22}$ **posiciones**. Si se numeran como un arreglo, hacen falta **22 bits de índice**. Si el enunciado pide cuántas *páginas de memoria ocupa la tabla*, haría falta conocer también los bytes por entrada.
4. En el dibujo, usá el par (proceso, página virtual) como clave. Si hay un índice hash, consultá las posiciones que correspondan y comprobá que coincidan tanto el identificador como la página. De la coincidencia obtenés el marco.

```text
(proceso, página virtual) → índice de búsqueda → verificar coincidencia → marco
   desplazamiento ────────────────────────────────────────────────────────┴─→ dirección física
```

**Comprobación.** Si duplicás solo la capacidad de búsqueda, la cantidad de marcos sigue siendo $2^{21}$ y todas las páginas residentes siguen dependiendo de ellos.

**Teoría de apoyo.** [Administración de Memoria Virtual, p. 17](zotero://open-pdf/library/items/D59ELJVN?page=17) · [Final del 03/07/2024, inciso 5](zotero://open-pdf/library/items/N2847VNN?page=1) · [Modelo de junio de 2026, inciso 4](zotero://select/library/items/RDPJIWEN)

---

## Preguntas de teoría que más se repiten (respuesta corta)

- **Programa vs. proceso**: el programa es el archivo ejecutable guardado en disco; el proceso es el programa en ejecución, con su PCB, registros, pila y memoria. El programa se guarda en disco; el proceso vive en memoria. Los datos entre procesos se pasan por **IPC** (memoria compartida, tuberías, mensajes).
- **Estados de un proceso**: nuevo, listo, ejecución, bloqueado y terminado; con swapping aparecen listo/suspendido y bloqueado/suspendido. Transiciones clave: listo→ejecución (planificador), ejecución→listo (quantum/interrupción), ejecución→bloqueado (E/S), bloqueado→listo (fin de E/S). Nunca bloqueado→ejecución directo.

  ![[fuente_estados_proceso.png]]
- **Multiprogramación**: tener varios procesos en memoria para usar la CPU mientras otro espera E/S. Aparece en la 3.ª generación junto con el **spooling**: los trabajos se guardan en disco para que la CPU no espere a los lectores de tarjetas.
- **Máquina virtual**: software que emula una computadora completa (o un proceso) sobre un sistema operativo anfitrión. Ejemplos: VMware, VirtualBox (hipervisor); JVM (máquina virtual de Java); CLR (.NET); emuladores de consolas.
- **Tablas multinivel**: para no tener una tabla de páginas gigante, que ocupa demasiada memoria si se mantiene completa.
- **Tabla invertida**: una entrada por marco físico, no por página virtual; útil con espacios de 64 bits.
- **Monolítico vs. microkernel**: monolítico = todo el SO en modo kernel (rápido, pero frágil). Microkernel = solo lo esencial en kernel (IPC, interrupciones, planificación básica); drivers y servicios en modo usuario (más robusto, pero más lento por paso de mensajes).
- **Creación/fin de procesos**: creación por arranque del sistema, `fork`, solicitud de usuario o trabajo batch; fin por salida normal, error voluntario, error fatal o terminado por otro proceso/SO.
- **Thrashing y conjunto de trabajo**: thrashing ocurre cuando el sistema pasa más tiempo paginando que ejecutando procesos, porque no hay marcos suficientes para los conjuntos de trabajo activos. El conjunto de trabajo (working set) es el conjunto de páginas que un proceso necesita en un intervalo reciente; el SO intenta mantenerlo en memoria.

  ![[slide_working_set_thrashing.png]]
