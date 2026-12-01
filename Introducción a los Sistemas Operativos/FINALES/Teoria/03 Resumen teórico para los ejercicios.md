---
tipo: teoria
---

# Resumen teórico para los ejercicios del final

Si estás trabado en un ejercicio, buscá su número en la tabla y leé ese bloque antes de volver a intentarlo. Cada bloque explica de dónde sale el método y qué supuesto tenés que justificar en el escrito. Los ejemplos de esta nota usan datos propios para que puedas practicar los modelos por tu cuenta. [[01 Enunciados|Enunciados]] · [[02 Resoluciones detalladas|Resoluciones]] · [[01 Preguntas de teoria|Preguntas del final escrito]]

## Qué leer según el ejercicio

| Ejercicios | Bloque de teoría | Pregunta que tenés que poder responder |
|---|---|---|
| E12 | [[#Unidad 1 — Introducción al sistema operativo]] y [[#Multiprogramación y spooling]] | ¿Cómo se aprovecha la CPU mientras un dispositivo atiende una cola de trabajos? |
| E3 | [[#Modelo probabilístico de multiprogramación]] | ¿Cuándo está ociosa la CPU y cómo se reparte el tiempo útil? |
| E4, E16 | [[#Gantt por llegadas y finalizaciones]] | ¿Qué evento viene primero y cuánta CPU queda pendiente? |
| E9 | [[#Políticas de asignación contigua]] | ¿Qué hueco se elige y qué pasa con el sobrante? |
| E10 | [[#Particiones, fragmentación y compactación]] | ¿Dónde está el espacio desaprovechado? |
| E11 | [[#Mapa de bits y listas enlazadas]] | ¿Cómo se registra, busca y fusiona un hueco? |
| E1, E14, E15, E21 | [[#Paginación y traducción de direcciones]] | ¿Qué bits pertenecen a cada campo y cómo obtengo la dirección física? |
| E2 | [[#Tamaño óptimo de página]] | ¿Qué costos se equilibran al elegir una página? |
| E5, E22 | [[#Tabla invertida]] y [[#TLB]] | ¿La estructura crece con las páginas virtuales o con los marcos? |
| E6, E19 | [[#Tabla multinivel]] | ¿Cuántas entradas tiene cada tabla y cuántas tablas se crean? |
| E20 | [[#Tabla lineal]] y [[#Tabla invertida]] | ¿Cuánto ocupa la tabla completa y cuándo conviene otra estructura? |
| E7 | [[#Fallo de página]] | ¿Qué hace el SO si la página falta y todos los marcos están ocupados? |
| E8, E13, E17 | [[#Políticas de reemplazo]] | ¿Qué información guarda cada algoritmo y cómo elige la víctima? |
| E18 | [[#Segmentación y segmentación paginada]] | ¿Por qué se redondea cada segmento por separado? |

## Unidad 1 — Introducción al sistema operativo

### Kernel, modo usuario y llamadas al sistema

El sistema operativo ofrece **abstracciones** como procesos, archivos y espacios de direcciones. También **administra recursos**: decide quién usa la CPU, qué memoria se asigna y cómo se accede a los dispositivos. El **kernel** es la parte privilegiada que aplica esas reglas. El **shell** interpreta comandos y lanza programas desde espacio de usuario.

La CPU distingue el **modo usuario**, con permisos restringidos, del **modo kernel**, que puede ejecutar instrucciones privilegiadas y configurar mecanismos como la MMU. Cuando un programa pide un servicio del kernel, prepara los argumentos y entra por un punto controlado mediante una instrucción de llamada al sistema. El kernel valida los argumentos y permisos, realiza el trabajo o bloquea al proceso si debe esperar, y devuelve el resultado. En ese recorrido puede haber un cambio de modo dentro del mismo proceso. Si el SO decide ejecutar otro, además hay un cambio de contexto.

| Evento | Origen | Ejemplo |
|---|---|---|
| Llamada al sistema | Solicitud deliberada del programa en ejecución | Pedir leer de un descriptor de archivo |
| Excepción síncrona | La instrucción en ejecución provoca una condición que la CPU debe atender | Referencia a una página ausente |
| Interrupción de hardware | Evento asíncrono respecto de la instrucción del programa | Un dispositivo completa una operación de E/S o vence el temporizador |

`time` es un comando o una construcción del shell, según el entorno. Para medir y mostrar tiempos puede usar servicios del SO. En una respuesta de examen, usá **abrir, leer y escribir archivos** como servicios y `open`, `read`, `write` como interfaces POSIX habituales. La tabla de la cátedra da equivalentes de la API Win32, como `CreateFile` y `ReadFile`. Una función de biblioteca o API puede envolver una llamada al sistema o ejecutar parte del trabajo en usuario.

Un **kernel monolítico** ejecuta gran parte de los servicios y muchos controladores en modo kernel. Esto permite llamadas internas directas y amplía el impacto potencial de una falla en un componente privilegiado. Un **microkernel** mantiene funciones esenciales como planificación básica, comunicación y manejo elemental de memoria. Otros servicios pueden ejecutarse como procesos separados y comunicarse por mensajes, con mayor aislamiento y un costo de comunicación que depende de la implementación.

Una **máquina virtual de sistema** expone hardware virtual para ejecutar un sistema operativo invitado. El **hipervisor** administra esa ejecución y reparte recursos entre invitados. Una **máquina virtual de proceso**, como la JVM, ofrece un entorno de ejecución para programas de una plataforma. Así, un invitado puede ejecutar su propio kernel en una VM de sistema, mientras un programa Java usa la JVM para ejecutar su código intermedio.

**Fuentes.** [Cátedra, Introducción, pp. 3–6 y 25–41](zotero://open-pdf/library/items/FEFNYTE6?page=25) · [Tanenbaum, Introducción, extracto, pp. 49–71](zotero://open-pdf/library/items/MJ5QYPUB?page=49)

### Entrada y salida, DMA y archivos

Un archivo permite nombrar y acceder a datos persistentes. Una aplicación que lee un archivo usa la interfaz de E/S del SO. Si se necesita acceder a un dispositivo, el controlador traduce la operación a órdenes para el hardware.

| Mecanismo | Trabajo de la CPU |
|---|---|
| E/S programada | Consulta al dispositivo y transfiere datos bajo control directo. La espera activa consume tiempo de CPU. |
| E/S por interrupciones | La CPU inicia la operación y puede hacer otro trabajo. Cuando el dispositivo interrumpe, el manejador atiende la operación, según el diseño. |
| DMA | La CPU configura el origen, destino y longitud de la transferencia. El controlador DMA mueve el bloque entre el dispositivo y la RAM y normalmente señala su fin mediante una interrupción. |

Las interrupciones permiten reaccionar a un evento. DMA reduce el trabajo de la CPU por unidad transferida. Ambos mecanismos pueden colaborar en una operación. También se puede multiprogramar sin DMA, aunque la CPU tendrá que dedicar más trabajo a atender la E/S si las transferencias dependen de ella.

**Fuentes.** [Cátedra, Introducción, pp. 15 y 25](zotero://open-pdf/library/items/FEFNYTE6?page=15) · [Tanenbaum, cap. 5, §§5.2.2–5.2.4, pp. 374–377 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=374)

### Multiprogramación y spooling

En los sistemas por lotes, los dispositivos lentos podían dejar inactiva a la CPU. En la **tercera generación**, la cátedra sitúa la incorporación de la multiprogramación y del *spooling*. La **multiprogramación** mantiene varios trabajos disponibles para que el planificador elija otro si el que estaba ejecutando queda bloqueado. Incluso una sola CPU puede alternar entre varios trabajos.

El **spooling** almacena trabajos o datos pendientes en una cola, generalmente respaldada por disco. En el esquema histórico, las tarjetas se leían hacia disco y desde ahí se elegían trabajos. Para imprimir, la aplicación entrega el documento al servicio de impresión, el servicio lo encola y lo envía cuando el dispositivo puede atenderlo. Mientras el primer documento se imprime, el siguiente espera en la cola y la CPU puede atender otros procesos.

En E12, identificá qué trabajo **espera al periférico** y qué proceso **puede usar la CPU**. La misma distinción permite explicar por qué el mecanismo sigue siendo útil en una PC actual. [[01 Enunciados#E12. Multiprogramación y spooling|Practicar E12]]

**Fuentes.** [Cátedra, Introducción, pp. 7–12](zotero://open-pdf/library/items/FEFNYTE6?page=7) · [Cátedra, Procesos y Memoria, pp. 19–21](zotero://open-pdf/library/items/573Y98YV?page=19) · [Tanenbaum, Introducción, tercera generación, pp. 10–14 del extracto](zotero://open-pdf/library/items/MJ5QYPUB?page=10)

## Unidad 2 — Procesos y planificación

### Proceso, hilo y estados

Un **programa** es código y datos preparados para ejecutar. Un **proceso** es una instancia de ejecución con espacio virtual, recursos asociados y un contexto que el SO puede guardar y restaurar. Dos procesos pueden ejecutar el mismo programa y usar espacios de direcciones distintos. El **PCB** o bloque de control de proceso registra identidad, estado, información de planificación, referencias a memoria y recursos, y el contexto necesario para retomar la ejecución. El **hilo** es un flujo de ejecución con sus propios registros, contador de programa y pila. Los hilos de un mismo proceso comparten recursos como código, datos y archivos abiertos.

| Cambio de estado | Causa típica |
|---|---|
| Listo → ejecución | El planificador despacha el proceso. |
| Ejecución → listo | Vence el quantum o hay desalojo. El proceso todavía puede avanzar. |
| Ejecución → bloqueado | Solicita E/S u otro evento necesario para continuar. |
| Bloqueado → listo | Ocurre el evento esperado. El proceso vuelve a competir por la CPU. |

> [!tip] Cómo leer el diagrama
> Listo significa que puede ejecutar si le dan CPU. Bloqueado significa que todavía le falta un evento. Al terminar la E/S, primero recupera la condición de listo. El planificador puede seleccionarlo inmediatamente después.

![[slide_estados_proceso.png]]

La creación puede deberse al arranque, a una solicitud del usuario, a un trabajo por lotes o a una petición de otro proceso. La terminación puede ser normal, por error voluntario, por una excepción fatal o por decisión de otro proceso autorizado o del SO. Si el esquema contempla **intercambio** hacia disco, puede modelar estados suspendidos. Una tarea suspendida que completa su E/S pasa de bloqueada-suspendida a lista-suspendida y aún debe volver a memoria para competir por la CPU.

**Fuentes.** [Cátedra, Procesos y Memoria, pp. 3–14](zotero://open-pdf/library/items/573Y98YV?page=3) · [Tanenbaum, cap. 2, §§2.1 y 2.2, pp. 114–123 y 129–140 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=114)

### Planificación de CPU y sincronización

La planificación **de corto plazo** selecciona entre los listos. La **de mediano plazo** puede suspender o reincorporar procesos. La **de largo plazo** regula qué trabajos se admiten. En un diagrama de un planificador, anotá el estado de la cola en cada llegada, bloqueo, finalización y vencimiento del quantum, según las reglas del algoritmo.

| Política | Cómo elige | Qué hacer ante una llegada |
|---|---|---|
| FCFS o FIFO | Orden de entrada a la cola de listos. Sin desalojo. | Encolar. El que ejecuta sigue hasta bloquearse o terminar. |
| SJF | Menor ráfaga de CPU entre los listos. Sin desalojo. | Encolar y usar la duración al elegir el siguiente. |
| SRTF | Menor tiempo restante de CPU. Con desalojo. | Comparar el tiempo restante del actual con el del que llega. |
| Round Robin | Cola de listos y quantum. Si se agota y queda CPU pendiente, vuelve al final. | Encolar y aplicar la regla de desempate si coincide con el fin de un quantum. |

Con un quantum corto, Round Robin suele mejorar la capacidad de respuesta y aumentar la frecuencia de cambios de contexto. Un quantum muy largo se acerca a FCFS. El **retorno** de un proceso es $	ext{fin}-	ext{llegada}$. La **respuesta** es $	ext{primera ejecución}-	ext{llegada}$. La **espera** suma solo el tiempo en la cola de listos. Si el modelo incluye bloqueos, para deducirla del retorno hay que descontar también el tiempo bloqueado.

Dos procesos pueden intercambiar datos mediante tuberías, mensajes o memoria compartida. Una **condición de carrera** aparece si el resultado depende del orden de accesos concurrentes a un estado compartido. Por ejemplo, si dos hilos leen el mismo contador, suman 1 por separado y guardan ambos el resultado, se pierde un incremento. La **sección crítica** abarca los accesos que deben coordinarse. Un **mutex** controla el acceso exclusivo. Un **semáforo** permite coordinar permisos o eventos con operaciones atómicas de espera y señalización. En un buffer acotado, un semáforo puede contar espacios libres y otro elementos disponibles, además de la exclusión para actualizar el buffer.

**TSL** permite tomar un candado con una operación atómica de lectura y modificación. Un candado de espera activa puede consumir CPU mientras la sección crítica está ocupada. **Peterson** es una solución didáctica de exclusión mutua para dos participantes bajo sus supuestos de orden de memoria. Usa una señal de intención por participante y una variable de turno para resolver la competencia.

**Fuentes.** [Tanenbaum, cap. 2, sincronización, pp. 151–164 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=151) · [Tanenbaum, cap. 2, planificación, pp. 175–190 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=175)

### Modelo probabilístico de multiprogramación

En E3 se estima la **fracción de tiempo de reloj** durante la cual una sola CPU está ocupada. Si hay $n$ procesos y cada uno tiene fracción de espera de E/S $p$, la CPU queda sin trabajo cuando **todos** esperan simultáneamente. Si las esperas son independientes, la probabilidad conjunta es $p^n$. Por complemento,

$$
U=1-p^n.
$$

Si cada proceso tiene su propio $p_i$, se usa $U=1-\prod_{i=1}^{n}p_i$, todavía con independencia. El modelo aproxima las esperas por una probabilidad constante y omite la sobrecarga de planificación. Con un solo proceso, $U=1-p$. Si $p=1$, agregar procesos idénticos no aporta trabajo de CPU. Si $0<p<1$, el uso total aumenta con $n$ y cada incremento aporta menos que el anterior.

Cuando todos tienen la misma espera y el reparto es equitativo, la cuota media individual es $U/n$. Ejemplo: con $p=0{,}6$, un proceso solo obtiene el 40 %. Con dos, la utilización global sube a $1-0{,}6^2=64\%$ y la cuota individual pasa al 32 %. Para procesos con esperas distintas, calculá los estados de disponibilidad y aplicá la regla de reparto que indique el ejercicio. El producto de los $p_i$ da solo la ociosidad total.

Para hallar el menor grado que alcanza un objetivo $U_0$, convertí el objetivo en tolerancia de ociosidad. Si $0<p<1$ y $0<U_0<1$,

$$
p^n\le 1-U_0
\quad\Longrightarrow\quad
n\ge \frac{\log(1-U_0)}{\log p}.
$$

El signo cambia al dividir por $\log p<0$. Tomá el techo del cociente y comprobá el entero anterior. Si esperás que un redondeo del porcentaje pueda cambiar la decisión, compará directamente $p^n$ con $1-U_0$.

**Fuentes.** [Cátedra, Procesos y Memoria, pp. 19–23](zotero://open-pdf/library/items/573Y98YV?page=19) · [Tanenbaum, cap. 2, §2.1.7, p. 123 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=123)

### Gantt por llegadas y finalizaciones

El Gantt de E4 y E16 usa la **tasa media por proceso** del modelo de cátedra. Si $n$ procesos siguen activos en el tramo, cada uno recibe $r=(1-p^n)/n$ minutos de CPU por minuto de reloj. La barra señala desde que el proceso llega hasta que termina. En un solapamiento, una sola CPU distribuye el tiempo útil en promedio.

1. Cargá los procesos que ya llegaron y anotá sus minutos de CPU pendientes $C_i$.
2. Calculá $r$. Mientras siga fija, el primer fin ocurriría en $\min_i(C_i)/r$ minutos de reloj.
3. Comparalo con el tiempo que falta hasta la próxima llegada. Avanzá hasta el primero de los dos eventos y restá $r\Delta t$ de CPU a cada activo durante ese tramo.
4. Retirá los que llegaron a cero, recibí los que llegan y recalculá $r$. Si coinciden una llegada y un fin, actualizá ambos antes de abrir el próximo tramo. Si quedan cero procesos, avanzá a la siguiente llegada con CPU ociosa.
5. Comprobá que los consumos de cada proceso suman su CPU requerida. Un tiempo de 2,5 minutos significa 2 minutos y 30 segundos.

> [!example] Una llegada cambia la hora de fin
> A llega en $t=0$ con 2 min de CPU y B en $t=2$ con 1,5 min. Ambos tienen $p=0{,}5$. A solas, A consume $2\cdot0{,}5=1$ min antes de que llegue B. Con dos activos cada uno avanza a $3/8$ min de CPU por minuto de reloj. A termina tras otros $1/(3/8)=8/3$ min, en $t=14/3$. B también consumió 1 min en ese tramo. Le quedan 0,5 min de CPU y termina un minuto de reloj después, en $t=17/3$. Los fines son **4 min 40 s** y **5 min 40 s** desde el inicio.

**Fuentes.** [Cátedra, Procesos y Memoria, pp. 21–23](zotero://open-pdf/library/items/573Y98YV?page=21) · [Resumen SAE, p. 6, convención de reparto equitativo](zotero://open-pdf/library/items/LYV649K5?page=6) · [Final del 11/12/2024, inciso 1](zotero://select/library/items/I8XAC82P)

## Unidad 3 — Administración de memoria contigua

### Espacios de direcciones, relocación y protección

Una dirección **virtual o lógica** se interpreta en el espacio del proceso. Una dirección **física** identifica una ubicación en RAM. La **relocación** permite que un proceso ejecute aunque su región se coloque en una posición física distinta. La **protección** controla qué direcciones y operaciones se permiten.

En el modelo contiguo de **base y límite**, la base $B$ marca el inicio físico y el límite $L$ expresa la longitud de la región. Si el proceso genera una dirección lógica $a$, primero se verifica $0\le a<L$. Si pasa la verificación, la dirección física es $B+a$. Si un proceso se mueve, el SO actualiza la base y las direcciones lógicas conservan su significado. Con $B=2000$ y $L=500$, la dirección lógica 499 llega a 2499 y la lógica 500 queda fuera. Si un ejercicio define el límite como última dirección válida en vez de longitud, ajustá la desigualdad a esa definición.

**Swapping** o intercambio mueve un proceso fuera de la RAM y luego lo reincorpora. La posición al regresar puede ser distinta. En la memoria virtual paginada, la unidad usual de transferencia y seguimiento es la página.

**Fuentes.** [Cátedra, Procesos y Memoria, pp. 24–32](zotero://open-pdf/library/items/573Y98YV?page=24) · [Tanenbaum, cap. 3, §§3.2.1–3.2.2, pp. 209–214 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=209)

### Particiones, fragmentación y compactación

| Esquema | Qué se asigna | Qué desperdicio puede aparecer |
|---|---|---|
| Particiones fijas | Toda una partición disponible que admite el proceso. | **Interna**. La diferencia entre capacidad de la partición y tamaño del proceso queda dentro de un bloque ocupado. |
| Particiones variables contiguas | Un bloque del tamaño solicitado. El resto del hueco vuelve a la memoria libre. | **Externa**. Puede haber muchos bytes libres repartidos entre huecos, sin uno que alcance para el pedido contiguo. |
| Paginación | Marcos del mismo tamaño para las páginas del proceso. Pueden estar separados. | **Interna** en la última página de una región. Los marcos libres pueden usarse por separado para esa región. |

Para detectar fragmentación externa, compará el pedido con la **suma** de los huecos y con el **mayor** de ellos. Si el pedido es mayor que la suma, falta capacidad. Si es menor o igual a la suma pero mayor que cada hueco, el problema es la contigüidad. La **fusión** une tramos libres ya adyacentes. La **compactación** mueve bloques ocupados para reunir huecos separados. Requiere que los bloques sean reubicables y consume tiempo al copiar datos y actualizar la información de ubicación.

> [!example] La ubicación del sobrante cambia el diagnóstico
> Un bloque fijo de 128 KiB asignado a 96 KiB deja 32 KiB internos. En cambio, dos huecos separados de 72 y 56 KiB suman 128 KiB libres, pero ninguno puede alojar un pedido contiguo de 96 KiB.

**Fuentes.** [Cátedra, Procesos y Memoria, pp. 24–32](zotero://open-pdf/library/items/573Y98YV?page=24) · [Tanenbaum, cap. 3, intercambio y zonas libres, pp. 211–217 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=211)

### Mapa de bits y listas enlazadas

Un **bitmap** define una unidad de asignación de $a$ bytes y guarda un bit por unidad, por ejemplo 0 para libre y 1 para ocupada. Si se representan $N$ unidades, el bitmap ocupa $N$ bits o $\lceil N/8\rceil$ bytes. Un pedido de $S$ bytes requiere $\lceil S/a\rceil$ unidades y, si debe ser contiguo, una racha de esa longitud. Las unidades más chicas reducen el sobrante por redondeo y agrandan el bitmap.

Una **lista ordenada por dirección** agrupa tramos contiguos. Cada nodo guarda si es proceso o hueco, el inicio, la longitud y el enlace al siguiente. Para asignar, se comparan longitudes de los huecos. Al liberar, se fusiona con cada vecino libre contiguo. Si un nodo anterior termina en la dirección donde empieza el bloque liberado, son contiguos. Una lista doble facilita acceder al anterior.

El bitmap ocupa un tamaño previsible para una capacidad y granularidad dadas. La lista puede ser más compacta si hay pocos tramos y crecer si el espacio queda muy dividido. Para pedidos contiguos, la longitud ya almacenada en cada nodo evita contar unidades una a una, aunque un bitmap también permite buscar por palabras de máquina.

**Ejemplo.** El bitmap `10011000` representa un ocupado en 0, un hueco en 1–2, un ocupado en 3–4 y un hueco en 5–7. Un pedido de tres unidades entra en 5–7. Si desde el estado inicial se libera 3–4, el espacio libre abarca de 1 a 7.

![[slide_bitmap_vs_listas.png]]

**Fuentes.** [Cátedra, Procesos y Memoria, pp. 33–36](zotero://open-pdf/library/items/573Y98YV?page=33) · [Tanenbaum, cap. 3, §3.2.3, pp. 214–216 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=214)

### Políticas de asignación contigua

| Política | Regla de selección | Qué revisar al simular |
|---|---|---|
| First fit | Primer hueco suficiente desde el inicio. | Detener el recorrido en cuanto alcance. |
| Next fit | Primer hueco suficiente desde el punto donde quedó la búsqueda. | Usar la convención del puntero y volver al inicio si llega al final. |
| Best fit | Menor hueco que alcanza. | Comparar los candidatos suficientes. Puede dejar remanentes chicos en particiones variables. |
| Worst fit | Mayor hueco disponible que alcance. | Actualizar el tamaño de los candidatos después de cada asignación. |

Para E9, reiniciá el estado al cambiar de política. Numerá los huecos para distinguirlos aunque tengan el mismo tamaño. Leé si el modelo pide **particiones fijas** o **huecos divisibles**. Con particiones fijas, se retira la partición entera y se anota lo que sobra dentro. Con huecos divisibles, se reemplaza el hueco por el remanente libre. Un hueco de 12 KiB para un pedido de 8 KiB deja 4 KiB internos en el primer modelo y un hueco libre de 4 KiB en el segundo. El tiempo de búsqueda depende de cómo se organiza y recorre la estructura.

**Quick Fit** mantiene listas para tamaños frecuentes. Asigna rápido en esos tamaños y necesita información adicional para encontrar y fusionar vecinos por dirección. **Buddy System** divide un bloque de potencia de dos en dos mitades hasta llegar a una clase suficiente. Cuando ambos hermanos de una división quedan libres, pueden volver a unirse. Pedir 9 KiB puede consumir un bloque de 16 KiB y dejar 7 KiB internos.

**Fuentes.** [Cátedra, Procesos y Memoria, pp. 37–39](zotero://open-pdf/library/items/573Y98YV?page=37) · [Tanenbaum, cap. 3, §3.2.3, pp. 216–217 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=216) · [TP2, ejercicio 4, particiones fijas](zotero://open-pdf/library/items/JH35H4S5?page=2)

## Unidad 4 — Memoria virtual

### Paginación y traducción de direcciones

La **memoria virtual** da a cada proceso un espacio de direcciones. En la **paginación**, ese espacio se divide en páginas de tamaño fijo y la RAM en **marcos** del mismo tamaño. La tabla registra cómo se asocian las páginas a los marcos y qué accesos se permiten. Con **paginación por demanda**, el SO incorpora páginas a RAM cuando se necesitan. La **MMU** traduce cada acceso con la información configurada por el SO.

Para los ejercicios se direcciona **por byte**. Los modelos usan KB, MB y GB como potencias de dos. En esta explicación, KiB, MiB y GiB escriben explícitamente $2^{10}$, $2^{20}$ y $2^{30}$ bytes.

| Dato | Símbolo | Uso |
|---|---|---|
| Ancho de la dirección virtual | $V$ bits | El espacio virtual abarca $2^V$ bytes. |
| Tamaño de página y marco | $S=2^d$ bytes | $d$ bits de desplazamiento permiten seleccionar un byte. |
| Número de página virtual | $V-d$ bits | Hay $2^{V-d}$ páginas virtuales. |
| RAM disponible en el modelo | $F$ bytes | Hay $M=\lfloor F/S\rfloor$ marcos completos. |
| Número de marco | $\lceil\log_2 M\rceil$ bits para $M\ge1$ | Es el ancho mínimo para numerar esos marcos. |

La dirección virtual $A$ encierra dos datos. El cociente entero $\lfloor A/S\rfloor$ da el número de página y el resto $A\bmod S$ da el desplazamiento. Cuando $S=2^d$, el cociente corresponde a los bits altos y el resto a los $d$ bits bajos. Si la entrada está presente y permite el acceso, buscás el marco $m$ y calculás:

$$
\text{dirección física}=mS+(A\bmod S).
$$

```text
Dirección virtual    [página virtual | desplazamiento]
                            │                 │
                       tabla de páginas       │ se copia
                            ↓                 ↓
Dirección física     [marco físico   | desplazamiento]
```

> [!example] Traducción en decimal y en binario
> Con dirección virtual de 10 bits y páginas de 64 B, usás 4 bits de página y 6 de desplazamiento. Para $A=198$, $198=3\cdot64+6$. Si la tabla ubica la página 3 en el marco 5, la dirección física es $5\cdot64+6=326$. Los seis bits bajos son `000110` en ambas direcciones. El ancho del campo alto físico depende de cuántos marcos puede identificar la arquitectura.

**Tres comprobaciones para E1, E14, E15 y E21.**

1. Multiplicá la cantidad de páginas virtuales por los bytes por página para comprobar $2^V$. Los marcos por bytes por marco dan la capacidad física representada. Si el dato de partida es una tabla completa con $2^k$ filas, hay $k$ bits de página. Para contar los marcos ocupados, usá los números de marco de las filas con presencia 1 y contá cada marco distinto una vez.
2. Si la página mide 5 KiB, los límites de página caen cada 5120 B. Un campo fijo de $d$ bits corta la dirección cada $2^d$ B, así que ningún $d$ reproduce esos límites. Se puede calcular cociente y resto, pero se pierde la separación directa en campos binarios.
3. El tamaño del espacio virtual limita cuánto puede mapear **un proceso** a la vez. Para decidir si el **sistema** alcanza toda su RAM, revisá el ancho de dirección física y la capacidad de las entradas para nombrar marcos. Es posible que varios espacios virtuales chicos usen regiones físicas diferentes.

**Fuentes.** [Cátedra, Administración de Memoria Virtual, pp. 4–11](zotero://open-pdf/library/items/D59ELJVN?page=4) · [Tanenbaum, cap. 3, §§3.3.1–3.3.2, pp. 219–223 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=219) · [Final del 27/11/2024, inciso 5](zotero://select/library/items/PNRWGK6Q)

### Tabla lineal

En una tabla lineal, la página virtual es el **índice** de la entrada. Una entrada o PTE (*page-table entry*) puede contener el número de marco, el bit de presencia, permisos y bits de referencia ($R$) y modificación ($M$), según el diseño. Si cada entrada ocupa $E$ bytes, una tabla **completa por proceso** ocupa $2^{V-d}E$ bytes, incluidas las entradas correspondientes a páginas que el proceso no usa.

Con $V=30$, páginas de 1 KiB y entradas de 4 B, hay $2^{30-10}=2^{20}$ entradas. La tabla completa ocupa **4 MiB**. Si te piden cuántas páginas de RAM consume la propia tabla, dividí ese tamaño por el tamaño de página y redondeá hacia arriba. Son dos cantidades distintas: entradas que describen páginas virtuales y páginas físicas que alojan la tabla.

**Fuentes.** [Cátedra, Administración de Memoria Virtual, pp. 11–13](zotero://open-pdf/library/items/D59ELJVN?page=11) · [Tanenbaum, cap. 3, §3.3.2, pp. 223–224 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=223)

### TLB

La **TLB** es una caché de traducciones. Para encontrar una traducción reciente, compara la etiqueta de página virtual y, si el diseño lo requiere, el identificador del espacio de direcciones. Un acierto aporta el marco y la información de protección necesaria para el acceso. Una posición de la TLB puede reutilizarse para distintas páginas. Por eso guarda la identidad de la página. En la tabla lineal convencional, el índice ya aporta esa identidad.

Un **TLB miss** obliga a buscar en las tablas. Si ahí aparece una traducción válida y presente, se puede cargar en la TLB y continuar. Si falta una página válida, se atiende el **fallo de página**. Cuando el SO retira o modifica una traducción, debe invalidar la copia de la TLB que pudiera quedar desactualizada.

![[slide_tlb.png]]

**Fuentes.** [Cátedra, Administración de Memoria Virtual, pp. 14–16](zotero://open-pdf/library/items/D59ELJVN?page=14) · [Tanenbaum, cap. 3, §3.3.3, pp. 224–227 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=224) · [Final del 11/12/2024, pregunta sobre TLB](zotero://select/library/items/I8XAC82P)

### Tabla multinivel

Se divide el número de página virtual en índices. La tabla raíz deja de almacenar directamente un marco por cada página posible. Sus entradas apuntan a **subtablas** y una entrada de la última tabla describe el marco. Si falta una rama completa del espacio virtual, sus subtablas pueden quedar sin asignar. A cambio, al recorrer una traducción sin TLB puede haber varias consultas a memoria.

Si usás $k$ niveles con índices de $b_1,\ldots,b_k$ bits, sus anchos suman $V-d$. Cada tabla del nivel $i$ tiene $2^{b_i}$ posiciones. Para cobertura completa, la raíz cuenta como **una tabla**. El máximo de tablas del nivel $i>1$ es $2^{b_1+\cdots+b_{i-1}}$, porque cada índice de los niveles anteriores puede conducir a una tabla. Las tablas se **suman** para contar el total y las entradas de la última capa se **multiplican** para contar páginas.

> [!example] Tres índices distintos
> Para una dirección de 20 bits con página de 256 B e índices 3, 4 y 5, la raíz tiene 8 entradas. Puede apuntar a 8 tablas de segundo nivel, cada una con 16 entradas. Eso da hasta $8\cdot16=128$ tablas hoja, con 32 entradas cada una. Hay hasta $1+8+128=137$ tablas y $128\cdot32=4096$ páginas virtuales. Si el proceso solo usa una página, alcanza una tabla por nivel en la única rama que usa.

Si piden contar subtablas, excluí la raíz. Si piden el total **real**, necesitás saber qué regiones están mapeadas. Si piden cuántos bits debe guardar la entrada final para nombrar un marco, deducilos de los marcos físicos. Los bits de índice virtual pueden ser más o menos que ese ancho.

**Fuentes.** [Cátedra, Administración de Memoria Virtual, pp. 12–13](zotero://open-pdf/library/items/D59ELJVN?page=12) · [Tanenbaum, cap. 3, §3.3.4, pp. 228–229 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=228) · [Final del 12/02/2025, inciso 5](zotero://open-pdf/library/items/TC5FMVWD?page=1)

### Tabla invertida

La tabla invertida básica tiene **un registro por marco físico** de todo el sistema. El registro permite saber qué página virtual de qué proceso ocupa ese marco. En la traducción, la búsqueda parte del par **(identificador del proceso o espacio, página virtual)**. Un hash puede indicar dónde buscar candidatos y comparar la clave completa resuelve las colisiones. La TLB puede evitar muchas búsquedas repetidas.

| Estructura | Qué fija su tamaño | Qué ocurre al traducir |
|---|---|---|
| Lineal | Cantidad de páginas virtuales por proceso | El número de página indexa la entrada. |
| Multinivel | Cantidad de regiones virtuales con tablas asignadas | Los índices recorren la raíz y las subtablas. |
| Invertida básica | Cantidad de marcos físicos del sistema | Se busca la página del proceso y se obtiene el marco. |

En E5 y E22, si la consigna pide **factor 2**, se dimensionan $2M$ posiciones para la estructura indicada. Siguen existiendo $M$ marcos físicos. Por ejemplo, con 1024 marcos, hacen falta 10 bits para identificar un marco y 11 bits para numerar las 2048 posiciones si el índice está implementado como un arreglo. Para expresar el tamaño de una estructura en bytes se necesita el formato de sus registros y del índice, además de la cantidad de posiciones.

**Fuentes.** [Cátedra, Administración de Memoria Virtual, p. 17](zotero://open-pdf/library/items/D59ELJVN?page=17) · [Tanenbaum, cap. 3, §3.3.4, pp. 230–231 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=230) · [Final del 03/07/2024, inciso 5](zotero://open-pdf/library/items/N2847VNN?page=1)

### Fallo de página

Una referencia a una página válida que todavía no está en RAM produce una excepción síncrona. El SO debe distinguir una **página válida ausente**, que se puede incorporar, de un acceso que viola el rango o los permisos del proceso.

1. **Detectar y validar.** La MMU genera la excepción. El kernel guarda el contexto necesario, identifica la página y verifica que el acceso esté permitido.
2. **Conseguir un marco.** Usa uno libre si existe. Cuando todos están ocupados, el algoritmo de reemplazo elige una página víctima.
3. **Retirar a la víctima.** El SO marca la traducción anterior como no presente e invalida la entrada de TLB si existe. Si la víctima tiene $M=1$, preserva sus cambios en el almacenamiento de respaldo antes de reutilizar el marco. Si $M=0$ y el respaldo está al día, puede descartar la copia de RAM.
4. **Incorporar la página pedida.** La lee de su respaldo o la inicializa según corresponda. El proceso que espera la E/S puede quedar bloqueado y ceder la CPU.
5. **Publicar la traducción.** Una vez disponible el contenido, el SO asocia la página pedida al marco y la marca presente. Cuando el proceso retoma la CPU, se reintenta la instrucción que produjo el fallo.

El dibujo de E7 tiene que mostrar qué pasa con **dos páginas** y **un marco reutilizado**. La víctima pierde la asociación. La página pedida la adquiere después de quedar lista. El bit $R$ ayuda a elegir una víctima y el bit $M$ indica si se debe preservar una modificación.

**Fuentes.** [Cátedra, Administración de Memoria Virtual, pp. 37–39](zotero://open-pdf/library/items/D59ELJVN?page=37) · [Tanenbaum, cap. 3, §§3.6.2–3.6.3, pp. 258–259 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=258) · [Modelo de junio de 2026, inciso 3](zotero://select/library/items/RDPJIWEN)

### Políticas de reemplazo

En una simulación, cada número de la cadena representa una **referencia a una página**. Si está residente, hay acierto. Si falta, hay fallo, incluso durante la carga inicial en un marco libre. Solo se elige víctima cuando hay un fallo y hace falta liberar un marco. Anotá en cada paso la referencia, el estado de los marcos o de la cola, el bit de acierto/fallo y cómo se actualiza la información de la política.

| Política | Qué guarda o consulta | Regla para elegir |
|---|---|---|
| Óptimo (OPT) | La secuencia futura de referencias. | Retira la página cuyo próximo uso está más lejos en el futuro. Sirve como referencia para comparar. |
| FIFO | Orden de ingreso a RAM. | Retira la que entró primero. Un acierto deja el orden igual. |
| Segunda oportunidad | Cola FIFO y bit $R$. | Si la cabeza tiene $R=0$, sale. Si tiene $R=1$, se limpia y va al final. |
| Reloj | Marcos en círculo, un puntero y $R$. | Busca un $R=0$. Si encuentra un $R=1$, lo limpia y avanza. Tras reemplazar, deja el puntero en el siguiente marco. |
| NRU | Bits $R$ y $M$. | Elige una página de la clase más baja que tenga candidatos. La clase es $2R+M$. |
| LRU exacto | Orden de la última referencia a cada residente. | Retira la página cuya última referencia es la más antigua. Todo acierto actualiza el orden. |
| NFU | Contador acumulado a partir de $R$. | Suma $R$ por tic y favorece el menor contador. |
| Aging | Contador de ancho fijo con historia reciente. | Desplaza, inserta $R$ a la izquierda y favorece el menor contador. |

**FIFO, reloj y Belady (E8).** FIFO usa antigüedad de **carga**, así que puede retirar una página recién usada. Segunda oportunidad le permite seguir residente si $R=1$. Reloj hace esa selección con un puntero, sin reorganizar físicamente la cola. Si todos los bits valen 1, el puntero puede dar una vuelta limpiándolos antes de encontrar una víctima. En la **anomalía de Belady**, la misma secuencia produce más fallos al aumentar la cantidad de marcos. Puede ocurrir con FIFO. En políticas de pila como LRU y OPT, el conjunto residente con $m$ marcos está incluido en el que corresponde a $m+1$ bajo la misma secuencia. Por eso una referencia que acierta con $m$ también acierta con $m+1$.

> [!example] El mismo acierto modifica LRU y conserva el orden FIFO
> Con dos marcos vacíos y referencias `1, 2, 1, 3`, los primeros dos accesos cargan 1 y 2. El siguiente acceso a 1 es un acierto. Al llegar 3, FIFO retira 1 porque fue la primera en cargarse. LRU retira 2 porque 1 se acaba de usar.

**NRU (E13).** $R=1$ indica una referencia desde la última limpieza de ese bit. $M=1$ indica que hay cambios pendientes de guardar. El orden de preferencia para reemplazar es $(0,0)$, $(0,1)$, $(1,0)$ y $(1,1)$. Una página puede tener $(0,1)$ si el reloj limpió $R$ tras una escritura. Dentro de una clase, NRU pierde el orden de las referencias. Si el ejercicio pide una víctima única y hay empate, indicá qué candidatos permite el método o aplicá el desempate dado.

**LRU exacto (E17).** Una lista puede poner al principio lo último que se usó, pero hay que mantenerla al ritmo de accesos. Otra opción guarda marcas de tiempo y busca la menor al reemplazar. En la **matriz de hardware** con $n$ marcos, cada acceso a $i$ pone unos en la fila $i$ y después ceros en la columna $i$. La fila con menor valor **como número binario** identifica el marco menos reciente. La matriz requiere $n^2$ bits, es decir, $\lceil n^2/8\rceil$ bytes. Por ejemplo, 2048 marcos requieren $2^{22}$ bits, equivalentes a 512 KiB. Si el ejercicio solo da bits virtuales y tamaño de página, podés modelar el costo hipotético sobre todas las páginas virtuales. Para el costo de la matriz por marcos residentes hace falta el número de marcos que administra.

**NFU y Aging (E13).** En ambos se lee $R$ al tic y se limpia después. Con **NFU** el valor viejo se acumula, por lo que una página muy popular hace tiempo puede mantener un contador alto. Con **Aging**, el valor viejo se desplaza hacia la derecha y $R$ entra en el bit más significativo. La historia más reciente pesa más. Con 4 bits, si el contador anterior es `1010` y $R=1$, el desplazamiento produce `0101` y el resultado queda `1101`. Dos accesos ocurridos en el mismo intervalo se representan con el mismo $R=1$, así que se pierde su orden exacto.

**Fuentes.** [Cátedra, Administración de Memoria Virtual, pp. 18–30](zotero://open-pdf/library/items/D59ELJVN?page=18) · [Tanenbaum, cap. 3, §§3.4.1–3.4.7, pp. 232–238 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=232) · [Final del 11/12/2024, inciso 4](zotero://select/library/items/I8XAC82P)

### Conjunto de trabajo y thrashing

La **localidad temporal** hace probable que una página usada recientemente vuelva a usarse. La **localidad espacial** favorece referencias a direcciones cercanas. El **conjunto de trabajo** aproxima las páginas activas contando las **distintas** que aparecen en una ventana reciente de referencias o de tiempo de ejecución del proceso. Si en una ventana hay `3, 8, 3, 5, 8`, el conjunto es $\{3,5,8\}$ y requiere tres marcos para estar completo.

Si los procesos reciben menos marcos que los necesarios para mantener sus conjuntos activos, pueden desalojar páginas que vuelven a pedir enseguida. El resultado puede ser **thrashing**, con fallos repetidos y mucha actividad de paginación. Una respuesta posible es reducir la carga de procesos activos o reasignar marcos según la presión de memoria. Con reemplazo **local**, el proceso elige víctimas entre sus marcos. Con reemplazo **global**, puede obtener marcos usados por otros procesos y afectarles la tasa de fallos.

**Fuentes.** [Cátedra, Administración de Memoria Virtual, pp. 31–33](zotero://open-pdf/library/items/D59ELJVN?page=31) · [Tanenbaum, cap. 3, §§3.4.8 y 3.5.1–3.5.2, pp. 239–242 y 246–249 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=239)

### Tamaño óptimo de página

Si la página es grande, suele haber menos entradas para describir la misma región y la TLB cubre más bytes con la misma cantidad de traducciones. A la vez, puede crecer el sobrante en la última página y se pueden traer datos que el proceso apenas usa. En E2 se minimiza un modelo de **sobrecarga de memoria** con dos términos:

| Símbolo | Significado | Unidad |
|---|---|---|
| $P$ | Tamaño promedio del proceso | bytes |
| $E$ | Tamaño de una entrada de tabla | bytes por entrada |
| $s$ | Tamaño de página a elegir | bytes |
| $PE/s$ | Aproximación de $P/s$ entradas de $E$ bytes | bytes |
| $s/2$ | Desperdicio promedio en la última página cuando las terminaciones se distribuyen aproximadamente de forma uniforme | bytes |

1. Armá el costo $C(s)=PE/s+s/2$, para $s>0$.
2. Derivá respecto de $s$. Como $PE$ es constante, $C'(s)=-PE/s^2+1/2$.
3. Igualá a cero. $PE/s^2=1/2$ y entonces $s^2=2PE$.
4. La raíz positiva da $s=\sqrt{2PE}$. Además, $C''(s)=2PE/s^3>0$, así que da el mínimo. En ese punto, $PE/s=s/2$ y ambas contribuciones se equilibran.
5. Si solo se admiten ciertos tamaños, compará el costo de los tamaños permitidos que rodean el óptimo continuo. El costo incorpora supuestos sobre la tabla y el desperdicio. La arquitectura puede sumar costos de TLB y E/S a su decisión.

> [!example] De un mínimo teórico a un tamaño permitido
> Con $P=32$ KiB y $E=8$ B, el óptimo continuo es $\sqrt{2\cdot32768\cdot8}\approx724$ B. Con 512 B, la tabla cuesta 512 B y el desperdicio medio 256 B. Con 1024 B, la tabla cuesta 256 B y el desperdicio medio 512 B. En este modelo los dos tamaños cuestan 768 B; otros factores pueden desempatar.

**Notación.** En la cátedra y el libro, $s$ representa el tamaño del proceso promedio, $p$ el tamaño de página y $e$ el tamaño de entrada. El ejercicio E2 usa $P$, $s$ y $E$, respectivamente. [[01 Enunciados#E2. Tamaño óptimo de página|Practicar E2]]

**Fuentes.** [Cátedra, Administración de Memoria Virtual, pp. 34–36](zotero://open-pdf/library/items/D59ELJVN?page=34) · [Tanenbaum, cap. 3, §3.5.3, pp. 249–250 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=249)

### Segmentación y segmentación paginada

La **segmentación** separa regiones lógicas de longitud variable, como código, datos y pila. Una dirección identifica el segmento y un desplazamiento. El SO puede asignar límites y permisos por segmento. En segmentación pura, se valida el desplazamiento y se suma a la base del segmento, que ocupa una región física contigua. En **segmentación paginada**, el descriptor identifica las páginas del segmento. Se divide el desplazamiento dentro del segmento en número de página y offset. La tabla de ese segmento lleva al marco correspondiente.

| Esquema | Unidad y dirección | Consecuencia |
|---|---|---|
| Paginación pura | Página fija y desplazamiento. | Los marcos de una región pueden estar separados. Una página puede contener bytes de distintas estructuras lógicas. |
| Segmentación pura | Segmento variable y desplazamiento. | Los límites y permisos siguen regiones lógicas. Una región contigua puede quedar sin lugar por fragmentación externa. |
| Segmentación paginada | Segmento, página interna y desplazamiento. | Se conservan las regiones lógicas y sus páginas pueden usar marcos separados. Puede sobrar espacio en la última página de cada segmento. |

Para E18, si el segmento $i$ ocupa $L_i$ bytes y la página tiene $S$ bytes, calculá para cada segmento:

$$
N_i=\left\lceil\frac{L_i}{S}\right\rceil,
\qquad N_{\text{total}}=\sum_i N_i.
$$

Compará con los marcos asignables o con el **presupuesto total** que indique la consigna. Con páginas de 1024 B, dos segmentos de 1300 B y 600 B necesitan $2+1=3$ páginas. Redondear su suma de 1900 B daría 2, pero el sobrante del último bloque de un segmento no se puede usar para el otro. Si el ejercicio agrega al SO y requiere que todo esté alojado simultáneamente, sumá también sus segmentos redondeados por separado. Un ancho de dirección virtual por sí solo no fija cuánta RAM física hay ni exige que todo un proceso esté residente bajo paginación por demanda.

**Fuentes.** [Cátedra, Administración de Memoria Virtual, pp. 50–61](zotero://open-pdf/library/items/D59ELJVN?page=50) · [Tanenbaum, cap. 3, §§3.7.1–3.7.2, pp. 267–271 del PDF](zotero://open-pdf/library/items/V6G2M3JX?page=267) · [Modelo de junio de 2026, inciso 2](zotero://select/library/items/RDPJIWEN)

## Antes de entregar el ejercicio

- **CPU.** Escribí si los datos son minutos de CPU o tiempo de reloj. Revisá que la suma de cuotas coincida con la utilización y que en el Gantt cada proceso acumule la CPU que pide.
- **Direcciones.** Rotulá espacio virtual, RAM, página, marco y tamaño de entrada. Verificá que páginas por tamaño de página reproduzca el espacio virtual y que el desplazamiento sea el mismo al traducir.
- **Tablas.** Distinguí entradas, tablas, bytes y páginas de memoria ocupadas por la estructura. Si hay varios niveles, indicá si contás máximos o tablas efectivamente asignadas.
- **Fallo y reemplazo.** Separá la detección, la elección de víctima y el manejo de la escritura. En la simulación, contá también los fallos que llenan marcos vacíos.
- **Segmentación paginada.** Redondeá cada segmento por separado y justificá qué presupuesto usás para compararlo.

[[01 Enunciados|Volver a los ejercicios]] · [[02 Resoluciones detalladas|Corregir un intento escrito]] · [[00 Índice de la materia|Consultar la teoría de la unidad]]
