# Estructuras algebraicas

> Guía conceptual: qué son, cómo se componen, cómo se ordenan y por qué existen.

**Cómo leer este documento.** Ningún término se usa antes de haber sido definido. Cada definición aparece con su enunciado formal, su traducción en palabras, un ejemplo que la cumple y —cuando aclara algo— un contraejemplo que no. Las referencias entre secciones se indican con §. El [glosario](#18-glosario) final remite a la sección donde cada término fue definido.

---

## Índice

**Parte I · Qué es una estructura algebraica**

1. [El cambio de pregunta](#1-el-cambio-de-pregunta)
2. [Los tres ingredientes](#2-los-tres-ingredientes)
3. [Qué retiene el álgebra y qué descarta](#3-qué-retiene-el-álgebra-y-qué-descarta)
4. [Catálogo de axiomas](#4-catálogo-de-axiomas)
5. [Los tres ejes de clasificación](#5-los-tres-ejes-de-clasificación)
6. [Comparar estructuras: morfismos](#6-comparar-estructuras-morfismos)
7. [Trabajar adentro: subestructuras y cocientes](#7-trabajar-adentro-subestructuras-y-cocientes)
8. [La razón de ser](#8-la-razón-de-ser)

**Parte II · El catálogo de estructuras**

9. [Una operación: de magma a grupo](#9-una-operación-de-magma-a-grupo)
10. [Dos operaciones: de anillo a cuerpo](#10-dos-operaciones-de-anillo-a-cuerpo)
11. [Dos conjuntos: módulos, espacios vectoriales, álgebras](#11-dos-conjuntos-módulos-espacios-vectoriales-álgebras)

**Parte III · Capas no algebraicas**

12. [El álgebra no sabe medir](#12-el-álgebra-no-sabe-medir)
13. [Banach y Hilbert](#13-banach-y-hilbert)

**Parte IV · Dos ramas laterales**

14. [Retículos](#14-retículos)
15. [Álgebras de Lie](#15-álgebras-de-lie)

**Cierre**

16. [Mapa de síntesis](#16-mapa-de-síntesis)
17. [Cinco preguntas para una estructura nueva](#17-cinco-preguntas-para-una-estructura-nueva)
18. [Glosario](#18-glosario)
19. [Cuadro comparativo](#19-cuadro-comparativo)

---

# Parte I · Qué es una estructura algebraica

> Los ingredientes, el vocabulario y los ejes que ordenan todo lo demás.

## 1. El cambio de pregunta

Conviene llegar a la abstracción por necesidad y no por decreto. Observemos tres situaciones que parecen no tener nada en común.

### Situación A — Los enteros con la suma

El conjunto $\mathbb{Z} = \lbrace \dots, -2, -1, 0, 1, 2, \dots \rbrace$ con la operación de sumar. Sumar dos enteros da un entero. El $0$ no altera nada. Todo entero tiene un opuesto que lo cancela. Y $(2+3)+7$ da lo mismo que $2+(3+7)$.

### Situación B — Las simetrías de un triángulo equilátero

Las seis maneras de mover un triángulo equilátero dejándolo ocupando el mismo lugar: tres rotaciones (0°, 120°, 240°) y tres reflexiones respecto de sus ejes. La operación es *hacer un movimiento y después otro*. Componer dos simetrías da otra simetría. "No moverlo" no altera nada. Todo movimiento se puede deshacer. Y componer tres no depende de cómo se agrupen.

### Situación C — Las matrices 2×2 invertibles

Las matrices de 2×2 con determinante distinto de cero, con la operación de multiplicarlas. El producto de dos invertibles es invertible. La matriz identidad no altera nada. Toda matriz de este conjunto tiene inversa. Y el producto es asociativo.

### Lo que las tres comparten

Los objetos son incomparables: números, movimientos del espacio, tablas de números. Pero las cuatro afirmaciones que se hicieron en cada caso son **exactamente las mismas**:

1. Combinar dos elementos produce otro elemento del mismo conjunto.
2. Existe un elemento que no altera nada al combinarse.
3. Todo elemento se puede deshacer.
4. Combinar tres elementos no depende de cómo se agrupen.

Eso —y nada más que eso— es lo que se llamará un *grupo* ([§9](#9-una-operación-de-magma-a-grupo)). La consecuencia práctica es inmediata: cualquier propiedad que se demuestre usando solo esas cuatro afirmaciones **vale simultáneamente en los tres casos**, y en cualquier otro que las cumpla. No hay que demostrarla tres veces.

Hay también una diferencia interesante entre ellos. En A, sumar 2 y 3 da lo mismo que sumar 3 y 2. En B y C no: rotar y después reflejar no equivale a reflejar y después rotar. Esa diferencia también será un axioma con nombre propio ([§4](#4-catálogo-de-axiomas)), y separará dos familias de estructuras.

> [!TIP]
> El álgebra abstracta nace de notar que *el comportamiento* puede coincidir aunque los objetos no tengan nada que ver entre sí.

---

## 2. Los tres ingredientes

Para especificar una estructura algebraica hacen falta tres cosas. Las definimos una por una.

### 2.1 El conjunto soporte

> **Conjunto soporte**
>
> El conjunto cuyos elementos van a ser combinados. También se lo llama *conjunto subyacente*. Se lo suele notar $S$, $G$, $A$, $V$ según la estructura de que se trate.
>
> ✅ **Ejemplos:** $\mathbb{Z}$ en la situación A; el conjunto de seis simetrías en la B; el conjunto de matrices 2×2 con determinante no nulo en la C.

Se lo llama "soporte" porque cumple el papel de andamiaje: es imprescindible para *construir* la estructura —no se puede operar sobre la nada— pero, como veremos en [§3](#3-qué-retiene-el-álgebra-y-qué-descarta), el álgebra casi no habla de él.

### 2.2 Las operaciones

> **Operación binaria interna**
>
> $$\ast : S \times S \to S$$
>
> Una regla que a cada *par ordenado* de elementos de $S$ le asigna un único elemento de $S$. Se escribe $a \ast b$ en lugar de $\ast(a, b)$.
>
> Se llama *binaria* porque toma dos argumentos —ese número se llama **aridad**— e *interna* porque tanto los argumentos como el resultado viven en el mismo conjunto $S$.
>
> ✅ **Cumple:** la suma en $\mathbb{Z}$; la composición de simetrías; el producto de matrices.
>
> ❌ **No cumple:** la resta en $\mathbb{N} = \lbrace 0,1,2,\dots \rbrace$, porque $5 - 7 = -2$ no pertenece a $\mathbb{N}$. La división en $\mathbb{R}$, porque $a \div 0$ no está definido: no le asigna un resultado a *todos* los pares.

> [!IMPORTANT]
> **El cierre ya está en la definición.** Al escribir que el codominio de $\ast$ es $S$, se está exigiendo que el resultado nunca se salga de $S$. Por eso muchos textos no listan el "axioma de cierre" por separado: viene incorporado en la palabra *operación*. Otros lo enuncian aparte por claridad; ambas convenciones son equivalentes y en [§4](#4-catálogo-de-axiomas) lo trataremos explícitamente.

> **Operación externa**
>
> $$\cdot : K \times V \to V$$
>
> Los dos argumentos provienen de conjuntos *distintos*: uno de un conjunto auxiliar $K$ llamado de **escalares**, y otro del conjunto principal $V$. El resultado vive en $V$.
>
> ✅ **Ejemplo:** multiplicar un vector de $\mathbb{R}^3$ por un número real: $3 \cdot (1, 0, 2) = (3, 0, 6)$. El 3 no es un vector; pertenece a otro conjunto.

La distinción interna/externa es uno de los tres ejes que ordenan el mapa completo ([§5](#5-los-tres-ejes-de-clasificación)).

### 2.3 Los axiomas

> **Axioma**
>
> Una condición que se *exige* que las operaciones cumplan. No es una afirmación que se demuestre ni que se verifique: es parte de la definición de la estructura.

Este punto genera confusión y conviene fijarlo. **Los axiomas no son verdaderos ni falsos.** No describen el mundo; establecen un requisito. La pregunta "¿es verdadero el axioma de conmutatividad?" no significa nada. Las preguntas con sentido son otras dos: *"¿este conjunto con esta operación cumple el axioma?"* —que sí tiene respuesta y se verifica— y *"¿qué se puede demostrar si lo exijo?"*.

| Término | Qué hace | Ejemplo |
|---|---|---|
| **Definición** | Nombra un concepto. | "Un grupo es un conjunto con una operación que cumple…" |
| **Axioma** | Exige una condición. Se elige. | "Existe un elemento neutro." |
| **Teorema** | Se deduce de los axiomas. No se elige. | "El elemento neutro es único." *(No hace falta pedirlo: se demuestra.)* |

Ese ejemplo de teorema es instructivo. Los axiomas de grupo piden que *exista* un neutro, no que sea único. La unicidad se demuestra en dos renglones: si $e$ y $e'$ son ambos neutros, entonces $e = e \ast e' = e'$. Pedir la unicidad como axioma sería redundante, y la buena práctica axiomática es no pedir nunca lo que se puede deducir.

### 2.4 La estructura

> **Estructura algebraica**
>
> $$(S, \ast_1, \ast_2, \dots) \quad \text{sujeto a una lista de axiomas}$$
>
> Un conjunto soporte junto con una o más operaciones definidas sobre él, que satisfacen una lista determinada de axiomas.
>
> La notación agrupa el conjunto y sus operaciones entre paréntesis, porque *ninguno de los dos por separado es la estructura*.

| Notación | Se lee |
|---|---|
| $(\mathbb{Z}, +)$ | Los enteros con la suma. Es un grupo abeliano. |
| $(\mathbb{Z}, \cdot)$ | Los enteros con el producto. *Mismo conjunto, otra estructura*: es solo un monoide. |
| $(\mathbb{R}, +, \cdot)$ | Los reales con suma y producto. Es un cuerpo. |
| $V$ sobre $K$ | Un espacio vectorial: dos conjuntos, uno de vectores y otro de escalares. |

Las dos primeras filas son la razón de que la notación incluya las operaciones: **un mismo conjunto soporta estructuras distintas según con qué se lo equipe**. Hablar de "la estructura de $\mathbb{Z}$" sin decir cuál operación es ambiguo.

> [!TIP]
> **Conjunto soporte + operaciones + axiomas = estructura algebraica**

---

## 3. Qué retiene el álgebra y qué descarta

Los tres ingredientes de §2 son necesarios para *construir* una estructura. Pero no todos sobreviven al pasar del planteo a los resultados. Conviene distinguir dos niveles.

| Nivel | Pregunta | Respuesta |
|---|---|---|
| **Constitutivo** | ¿Qué hace falta para especificar una estructura? | Conjunto, operaciones y axiomas. El conjunto es imprescindible. |
| **Epistémico** | ¿Sobre qué habla realmente el álgebra? | Solo sobre el comportamiento operacional. La naturaleza de los objetos se descarta. |

La formulación breve:

> [!TIP]
> El conjunto aparece en el enunciado y desaparece en la demostración.

Abrir cualquier demostración de teoría de grupos lo confirma: empieza con "sea $G$ un grupo y sean $a, b \in G$", y de ahí en adelante solo se invocan los axiomas. En ningún renglón se usa que los elementos sean números, matrices o simetrías. Si esa información hiciera falta, el resultado no sería un teorema *de grupos* sino un teorema sobre ese ejemplo particular.

### Los elementos toman su identidad de las operaciones

No es solo que el álgebra ignore de qué están hechos los objetos: es que dentro de una estructura, los elementos se identifican por *cómo se comportan*, no por lo que son.

Preguntar "¿cuál es el elemento neutro?" no se responde describiendo un objeto sino un comportamiento: es aquel que cumple $e \ast a = a$ para todo $a$. Lo mismo con los inversos, los generadores o los divisores de cero. En $\mathbb{Z}/6\mathbb{Z}$ ([§7](#7-trabajar-adentro-subestructuras-y-cocientes)), el elemento llamado "3" no es el número tres: es *el único elemento no nulo que sumado a sí mismo da cero*. El nombre "3" es una etiqueta heredada, no un dato algebraico.

### Lo único que sobrevive del conjunto: su cardinalidad

> **Cardinalidad**
>
> La cantidad de elementos de un conjunto. Formalmente, dos conjuntos tienen la misma cardinalidad si existe una *biyección* entre ellos —una correspondencia uno a uno sin sobrantes—, lo que permite comparar también conjuntos infinitos.
>
> ✅ **Ejemplo:** el grupo de simetrías del triángulo (§1, situación B) tiene cardinalidad 6. El grupo $(\mathbb{Z}, +)$ tiene cardinalidad infinita.

La cardinalidad sí es información algebraicamente relevante: un grupo de 6 elementos y uno de 7 no pueden tener la misma estructura, y la clasificación de grupos finitos empieza siempre por su cantidad de elementos, llamada *orden* del grupo. Pero es **lo único** que se conserva del conjunto: qué son los objetos, qué significan y de qué están hechos se descarta por completo.

La comprobación de esto es el concepto de isomorfismo, que se define en [§6](#6-comparar-estructuras-morfismos): dos estructuras con conjuntos soporte totalmente distintos pueden resultar indistinguibles para el álgebra. Cuando eso ocurre, la identidad de los objetos queda demostradamente fuera de lo que la teoría ve.

> [!NOTE]
> **Analogía.** El ajedrez necesita piezas: no se puede jugar sin objetos que ocupen las casillas. Pero el ajedrez no es el estudio de la madera ni del plástico, sino de las reglas. Una partida jugada con piezas de mármol y otra con tapitas, con las mismas jugadas, son *la misma partida*. El conjunto soporte es el material; las operaciones y los axiomas son las reglas.

---

## 4. Catálogo de axiomas

Esta sección es la referencia del documento: define de una vez todos los axiomas que aparecerán después. A partir de aquí, cada estructura se presentará como una *combinación* de estos axiomas, no como una definición nueva que haya que memorizar.

En lo que sigue, $S$ es un conjunto soporte y $\ast$ una operación binaria interna sobre $S$.

### 4.1 Cierre

> **Cierre**
>
> $$\forall\, a, b \in S : \quad a \ast b \in S$$
>
> Para todos los elementos $a$ y $b$ de $S$, el resultado de combinarlos también pertenece a $S$. La operación no permite escapar del conjunto.
>
> ✅ **Cumple:** la suma en los números pares: par + par = par.
>
> ❌ **No cumple:** la suma en los impares: $3 + 5 = 8$ ya no es impar. Tampoco la resta en $\mathbb{N}$: $5 - 7$ se sale del conjunto.

### 4.2 Asociatividad

> **Asociatividad**
>
> $$\forall\, a, b, c \in S : \quad (a \ast b) \ast c = a \ast (b \ast c)$$
>
> Al combinar tres elementos, el resultado no depende de cómo se agrupen. Su consecuencia práctica es que se puede escribir $a \ast b \ast c$ *sin paréntesis*, porque no hay ambigüedad.
>
> ✅ **Cumple:** la suma y el producto de números; la composición de funciones; el producto de matrices.
>
> ❌ **No cumple:** la resta: $(10-4)-3 = 3$ pero $10-(4-3) = 9$. Tampoco la potenciación: $(2^2)^3 = 64$ pero $2^{(2^3)} = 256$. Tampoco el producto vectorial en $\mathbb{R}^3$.

Sin asociatividad, una expresión de $n$ términos tiene tantas lecturas distintas como maneras de colocar paréntesis, y prácticamente ninguna manipulación algebraica es posible. Es el axioma más básico después del cierre, y por eso casi todas las estructuras lo incluyen —con la excepción notable de las álgebras de Lie ([§15](#15-álgebras-de-lie)).

### 4.3 Conmutatividad

> **Conmutatividad**
>
> $$\forall\, a, b \in S : \quad a \ast b = b \ast a$$
>
> El orden de los operandos no altera el resultado.
>
> ✅ **Cumple:** la suma y el producto de números reales; la unión e intersección de conjuntos.
>
> ❌ **No cumple:** el producto de matrices ($AB \neq BA$ en general); la composición de simetrías del triángulo; la composición de funciones; la resta.

> [!WARNING]
> **La no conmutatividad no es un defecto.** Que rotar y luego reflejar difiera de reflejar y luego rotar es un hecho geométrico verdadero: el orden de las acciones importa en el mundo. Una teoría que exigiera conmutatividad no podría describir simetrías del espacio, ni rotaciones, ni la mecánica cuántica. Buena parte del álgebra moderna consiste precisamente en *medir* cuánto falla la conmutatividad ([§15](#15-álgebras-de-lie)).

### 4.4 Elemento neutro

> **Elemento neutro (o identidad)**
>
> $$\exists\, e \in S \ \text{ tal que } \ \forall\, a \in S : \quad e \ast a = a \ast e = a$$
>
> Existe un elemento —el mismo para todos— que combinado con cualquier otro lo deja igual. Es la formalización de "no hacer nada".
>
> ✅ **Ejemplos:** el $0$ para la suma; el $1$ para el producto; la matriz identidad para el producto de matrices; la rotación de 0° para las simetrías; el conjunto vacío para la unión.
>
> ❌ **No lo tiene:** $(\mathbb{N}_{>0}, +)$, los naturales positivos con la suma: falta el 0, y ningún otro elemento deja igual a los demás.

> [!WARNING]
> **El orden de los cuantificadores es esencial.** El axioma dice $\exists e\ \forall a$: *existe un elemento que sirve para todos*. Si se escribiera $\forall a\ \exists e$ —"para cada $a$ existe algún $e$ que lo deja igual"— sería una condición mucho más débil y distinta. Leer con atención el orden de $\exists$ y $\forall$ es una de las destrezas que más rinde al estudiar álgebra.

### 4.5 Elemento inverso

> **Elemento inverso (o simétrico)**
>
> $$\forall\, a \in S \ \ \exists\, a' \in S \ \text{ tal que } \quad a \ast a' = a' \ast a = e$$
>
> Cada elemento tiene un compañero que lo cancela, devolviendo el neutro. Es la formalización de "toda acción se puede deshacer". Requiere que ya exista el neutro $e$ (§4.4).
>
> ✅ **Ejemplos:** $-5$ es el inverso de $5$ para la suma; $1/5$ lo es para el producto; la rotación de −120° deshace la de 120°.
>
> ❌ **No cumple:** $(\mathbb{N}, +)$: ningún natural sumado a 3 da 0. $(\mathbb{Z}, \cdot)$: ningún entero multiplicado por 2 da 1. Las matrices con determinante 0: no tienen inversa.

Acá el orden de cuantificadores es el opuesto al del neutro: $\forall a\ \exists a'$. El inverso *depende* de $a$ —el de 5 es −5 y el de 7 es −7—, mientras que el neutro es único y común a todos.

El inverso falla exactamente cuando la operación **destruye información**: sumar naturales solo crece; una función que aplasta dos puntos en uno no se puede deshacer; una matriz de determinante nulo colapsa dimensiones. Visto así, el axioma de inverso es la exigencia de que nada se pierda.

### 4.6 Distributividad

Los axiomas anteriores hablan de una sola operación. Cuando hay dos —llamémoslas $+$ y $\cdot$— hace falta un axioma que las vincule; de lo contrario serían dos operaciones ajenas puestas sobre el mismo conjunto.

> **Distributividad**
>
> $$a\cdot(b + c) = a\cdot b + a\cdot c \qquad\text{y}\qquad (a + b)\cdot c = a\cdot c + b\cdot c$$
>
> El producto se reparte sobre la suma. Es el único axioma que hace que las dos operaciones se "hablen" entre sí.
>
> ✅ **Cumple:** suma y producto en $\mathbb{Z}$, $\mathbb{R}$, $\mathbb{C}$; suma y producto de matrices; unión e intersección de conjuntos.
>
> ❌ **No cumple:** el retículo de subespacios de un espacio vectorial con suma e intersección ([§14](#14-retículos)), hecho del que depende toda la lógica cuántica.

Se enuncian las dos versiones —por izquierda y por derecha— porque si el producto no es conmutativo no se deducen una de la otra.

### 4.7 Ausencia de divisores de cero

> **Divisor de cero**
>
> $$a \neq 0,\ b \neq 0 \quad \text{pero} \quad a\cdot b = 0$$
>
> Un elemento no nulo que, multiplicado por otro también no nulo, da cero. Exigir que *no existan* divisores de cero es un axioma adicional: no se deduce de los anteriores.
>
> ✅ **No los tiene:** $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$. Si un producto de reales es cero, alguno de los factores lo es.
>
> ❌ **Sí los tiene:** en $\mathbb{Z}/6\mathbb{Z}$ (§7) vale $2 \cdot 3 = 0$ sin que ni 2 ni 3 sean cero. También las matrices: dos matrices no nulas pueden multiplicarse dando la matriz nula.

Su relevancia es que devuelve la **cancelación**: si no hay divisores de cero, de $a\cdot c = b\cdot c$ con $c \neq 0$ se deduce $a = b$. Con divisores de cero eso falla —en $\mathbb{Z}/6\mathbb{Z}$, $2\cdot 3 = 2\cdot 0$ pero $3 \neq 0$— y no se puede "simplificar".

### 4.8 Resumen del catálogo

| Axioma | Enunciado | Qué habilita |
|---|---|---|
| **Cierre** | $a \ast b \in S$ | Que la operación no escape del conjunto. |
| **Asociatividad** | $(a\ast b)\ast c = a\ast(b\ast c)$ | Escribir sin paréntesis; toda manipulación algebraica. |
| **Conmutatividad** | $a \ast b = b \ast a$ | Reordenar libremente los términos. |
| **Neutro** | $\exists e\ \forall a: e\ast a = a$ | Un punto de referencia; la noción de "no hacer nada". |
| **Inverso** | $\forall a\ \exists a': a\ast a' = e$ | Deshacer; despejar; cancelar. |
| **Distributividad** | $a(b+c) = ab + ac$ | Que dos operaciones formen un sistema y no dos sistemas. |
| **Sin divisores de 0** | $ab = 0 \Rightarrow a = 0 \lor b = 0$ | Cancelación en el producto. |

Otros dos axiomas —*idempotencia* ($a \ast a = a$) y *absorción*— aparecen únicamente en los retículos y se definen allí ([§14](#14-retículos)).

---

## 5. Los tres ejes de clasificación

Con el catálogo de §4 disponible, la multiplicidad de estructuras se vuelve manejable: casi todas se obtienen variando solo tres parámetros.

| Eje | Pregunta | Qué produce al variarlo |
|---|---|---|
| **1 · Cuántas operaciones** | ¿Una o dos leyes internas? | Una: grupo. Dos: anillo, cuerpo. |
| **2 · Cuánta invertibilidad** | ¿Se puede deshacer la operación? | Monoide → grupo; anillo → cuerpo. |
| **3 · Cuántos conjuntos** | ¿Los coeficientes viven fuera? | Operación externa: espacio vectorial, módulo. |

### 5.1 Primer eje: número de operaciones internas

Con **una** operación interna se recorre la escala magma → semigrupo → monoide → grupo → grupo abeliano ([§9](#9-una-operación-de-magma-a-grupo)), agregando de a un axioma del catálogo. Con **dos** operaciones ligadas por distributividad se entra en la familia de los anillos y los cuerpos ([§10](#10-dos-operaciones-de-anillo-a-cuerpo)).

### 5.2 Segundo eje: grado de invertibilidad

Es el eje decisivo, porque es el que más cambia el carácter de una teoría. Conviene aclarar primero la notación de las flechas.

> [!IMPORTANT]
> Las flechas *monoide → grupo* y *anillo → cuerpo* no son funciones ni implicaciones: **nombran el escalón**. Significan "el paso de uno a otro consiste en agregar inversos". Es el mismo axioma (§4.5) pidiéndose dos veces: una sobre la operación principal, otra sobre la segunda.

El inverso puede fallar totalmente, parcialmente o no fallar. Los casos intermedios tienen nombre.

> **Unidad**
>
> Un elemento de una estructura que sí tiene inverso, aunque otros no lo tengan. El conjunto de todas las unidades de un monoide forma por sí solo un *grupo*, llamado **grupo de unidades**.
>
> ✅ **Ejemplos:** dentro de todas las matrices $n \times n$ (que forman un monoide con el producto), las invertibles forman el grupo $GL(n)$. Dentro de todas las funciones de $X$ en $X$, las biyecciones forman el grupo simétrico. En $(\mathbb{Z}, \cdot)$ las unidades son apenas $\lbrace +1, -1 \rbrace$.

Esto da una lectura recíproca del escalón: *todo monoide contiene un grupo escondido adentro*, y pasar de uno a otro es quedarse con la parte reversible. En la línea de los anillos, además, la cantidad de unidades mide cuán cerca está un anillo de ser un cuerpo: en $\mathbb{Z}$ son dos; en $\mathbb{Z}/6\mathbb{Z}$ son $\lbrace 1, 5 \rbrace$; en $\mathbb{Q}$, $\mathbb{R}$ o $\mathbb{C}$ son *todos* los elementos no nulos, y por eso son cuerpos.

Conviene entonces pensar la invertibilidad como un dial y no como un interruptor:

```
ningún inverso  →  algunas unidades  →  se puede fabricar  →  todo invertible
   (ℕ, +)             (ℤ, ·)              (ℤ ↪ ℚ)              (cuerpo)
```

A veces la invertibilidad *se construye*: $\mathbb{Q}$ se obtiene de $\mathbb{Z}$ inventando los inversos que faltaban, procedimiento llamado *cuerpo de fracciones*. Su versión general —invertir selectivamente ciertos elementos— se llama **localización** y es una técnica central del álgebra conmutativa. Pero no está siempre disponible: requiere que el anillo no tenga divisores de cero, y en el caso no conmutativo una condición adicional que puede fallar.

> [!WARNING]
> **Más invertibilidad no es "mejor".** En un cuerpo todo elemento no nulo divide a todo otro, de modo que la teoría de la divisibilidad se derrumba: no hay primos, ni factorización única, ni máximo común divisor. *Toda la teoría de números existe porque $\mathbb{Z}$ no es un cuerpo.* Del mismo modo, los módulos son más ricos que los espacios vectoriales porque sus escalares no se invierten ([§11](#11-dos-conjuntos-módulos-espacios-vectoriales-álgebras)), y en autómatas y lenguajes formales la irreversibilidad *es* el objeto de estudio.

La formulación precisa, entonces, no es que la invertibilidad haga potente a una teoría sino que la vuelve **rígida**: menos objetos, más uniformes, más fáciles de clasificar. Su ausencia hace lo contrario —más objetos, más variados, más difíciles y por eso más ricos en contenido. Es el trade-off general de [§8](#8-la-razón-de-ser) aplicado a este eje.

**Sobre "poder despejar".** En un grupo, de $a \ast x = b$ se sigue $x = a' \ast b$, y lo valioso no es tanto poder despejar como que la solución sea *única*. Pero esa lectura no siempre aplica: si el grupo es el de las rotaciones de un cubo, el inverso significa *deshacer un giro*, no despejar una incógnita. Y si la operación no es conmutativa, $a' \ast b$ y $b \ast a'$ difieren: hay que elegir de qué lado se despeja.

### 5.3 Tercer eje: número de conjuntos

Las estructuras vistas hasta acá usan un solo conjunto: todos los elementos que intervienen son del mismo tipo. El tercer eje introduce un segundo conjunto mediante una operación externa (§2.2).

> **Escalar**
>
> Un elemento del conjunto auxiliar $K$ que actúa *sobre* los elementos del conjunto principal $V$, sin pertenecer a él. $K$ debe tener su propia estructura: será un cuerpo (espacio vectorial) o un anillo (módulo).
>
> ✅ **Ejemplo:** en $\mathbb{R}^3$ sobre $\mathbb{R}$, los vectores son ternas y los escalares son números reales. Son objetos de naturaleza distinta: no tiene sentido "sumar" un escalar y un vector.

Esta bifurcación —según $K$ sea cuerpo o anillo— produce la diferencia entre espacio vectorial y módulo, desarrollada en [§11](#11-dos-conjuntos-módulos-espacios-vectoriales-álgebras).

---

## 6. Comparar estructuras: morfismos

Definir los objetos es solo la mitad del trabajo. Cada estructura trae consigo la clase de aplicaciones que la respetan, y sin ellas no hay manera de comparar dos ejemplares ni de decir que "son la misma".

> **Homomorfismo**
>
> $$f : S \to T \quad \text{tal que} \quad f(a \ast b) = f(a) \ast' f(b)$$
>
> Una función entre dos estructuras del mismo tipo que *preserva las operaciones*: operar primero y después aplicar $f$ da lo mismo que aplicar $f$ primero y después operar.
>
> ✅ **Ejemplos:** para grupos, $f(a\ast b) = f(a)\ast f(b)$. Para espacios vectoriales es la *transformación lineal*: $f(u+v) = f(u)+f(v)$ y $f(\lambda v) = \lambda f(v)$. Para anillos hay que preservar las dos operaciones.

Un ejemplo que vale la pena mirar de cerca: la función exponencial

$$\exp : (\mathbb{R}, +) \to (\mathbb{R}_{>0}, \cdot) \qquad \text{con} \qquad e^{a+b} = e^a \cdot e^b$$

Es un homomorfismo que convierte *sumas en productos*. Las dos estructuras tienen operaciones distintas y sin embargo son algebraicamente idénticas. Ese hecho es exactamente el principio de la regla de cálculo y de las tablas de logaritmos: se transportaba un problema de multiplicación a uno de suma, se resolvía allí, y se volvía.

> **Isomorfismo**
>
> Un homomorfismo *biyectivo*: preserva las operaciones y además es una correspondencia uno a uno sin sobrantes. Se escribe $S \cong T$.
>
> Dos estructuras isomorfas son **indistinguibles desde el álgebra**: toda propiedad expresable en términos de las operaciones vale en una si y solo si vale en la otra.
>
> ✅ **Ejemplo:** $\mathbb{R}^3$ y $P_2$, el espacio de polinomios de grado $\leq 2$. La correspondencia $(a,b,c) \leftrightarrow a + bx + cx^2$ preserva suma y producto por escalares. Como espacios vectoriales reales son el mismo objeto con dos disfraces.

Este es el concepto que da sentido preciso a "tener la misma estructura", y el que confirma lo anticipado en §3: si dos conjuntos soporte tan distintos como las ternas de números y los polinomios resultan indistinguibles, entonces la naturaleza de los objetos no forma parte de lo que el álgebra ve.

> **Núcleo e imagen**
>
> $$\ker(f) = \lbrace a \in S : f(a) = e \rbrace \qquad \operatorname{im}(f) = \lbrace f(a) : a \in S \rbrace$$
>
> El *núcleo* es el conjunto de elementos que $f$ manda al neutro: mide cuánta información aplasta la función. La *imagen* es el conjunto de valores efectivamente alcanzados: mide cuánto del destino se cubre.
>
> ✅ **Ejemplo:** para una transformación lineal, el núcleo es el conjunto de vectores que van al vector nulo, y la imagen es el subespacio generado por las columnas de su matriz.

Un homomorfismo es inyectivo si y solo si su núcleo se reduce al neutro. Es decir: el núcleo es la medida exacta de cuánto deja de ser un isomorfismo.

---

## 7. Trabajar adentro: subestructuras y cocientes

Un segundo patrón se repite idéntico en todos los niveles del álgebra, y consta de dos movimientos opuestos.

### 7.1 Subestructuras

> **Subestructura**
>
> Un subconjunto del conjunto soporte que, con las operaciones heredadas, vuelve a ser una estructura del mismo tipo. La condición esencial es de *cierre*: operando dentro del subconjunto no se sale de él.
>
> ✅ **Ejemplos:** los números pares son un subgrupo de $(\mathbb{Z}, +)$. Una recta por el origen es un subespacio de $\mathbb{R}^2$. Los enteros son un subanillo de $\mathbb{Q}$.
>
> ❌ **No lo es:** los números impares dentro de $(\mathbb{Z}, +)$: $3 + 5 = 8$ se sale. Una recta que no pasa por el origen dentro de $\mathbb{R}^2$: no contiene al vector nulo.

### 7.2 Cocientes

El movimiento inverso, y el más potente: **declarar irrelevante** una parte de la estructura y quedarse con lo demás.

> **Cociente**
>
> $$G/N \qquad A/I \qquad V/W$$
>
> La barra no indica división numérica. $G/N$ se lee "$G$ módulo $N$" y significa: *quedarse con $G$ tratando a todos los elementos de $N$ como si fueran cero*. Formalmente, se agrupan los elementos que difieren en algo de $N$ y cada grupo pasa a contar como un único elemento nuevo.

### 7.3 Ejemplo trabajado: $\mathbb{Z}/6\mathbb{Z}$

Conviene desarrollarlo completo porque condensa casi todos los conceptos anteriores.

- $\mathbb{Z}$ son los enteros; $6\mathbb{Z}$ son los múltiplos de 6: $\lbrace \dots, -6, 0, 6, 12, \dots \rbrace$.
- $\mathbb{Z}/6\mathbb{Z}$ son los enteros habiendo declarado que 6 vale 0. Es el reloj de seis horas.

El resultado tiene exactamente seis elementos, $\mathbb{Z}/6\mathbb{Z} = \lbrace 0, 1, 2, 3, 4, 5 \rbrace$: cada entero cae en el casillero de su resto al dividir por 6. Así, 7 es el 1, y 13 también; el −1 es el 5. Y $4 + 5 = 9$, que deja resto 3, de modo que en $\mathbb{Z}/6\mathbb{Z}$ vale $4 + 5 = 3$ —igual que sumar cinco horas a las cuatro en un reloj de seis.

Su tabla de multiplicar revela lo interesante:

| × | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **1** | 1 | 2 | 3 | 4 | 5 |
| **2** | 2 | 4 | **0** | 2 | 4 |
| **3** | 3 | **0** | 3 | **0** | 3 |
| **4** | 4 | 2 | **0** | 4 | 2 |
| **5** | 5 | 4 | 3 | 2 | **1** |

Aparece $2 \times 3 = 0$ con ambos factores no nulos: son divisores de cero (§4.7), imposibles en $\mathbb{Z}$ o en $\mathbb{R}$. Y las unidades (§5.2) son solo $\lbrace 1, 5 \rbrace$, porque son los únicos cuyas filas contienen un 1.

Compárese con $\mathbb{Z}/5\mathbb{Z} = \lbrace 0,1,2,3,4 \rbrace$, donde $2 \times 3 = 6 = 1$ y $4 \times 4 = 16 = 1$: allí *todos* los elementos no nulos son unidades y no hay divisores de cero. La diferencia es que 5 es primo y 6 no, lo cual da un teorema con nombre:

> [!TIP]
> $\mathbb{Z}/n\mathbb{Z}$ es un cuerpo si y solo si $n$ es primo.

Con $n$ compuesto, $n = a\cdot b$, los factores sobreviven como divisores de cero —en el 6, el 2 y el 3. La factorización aritmética del número reaparece como un defecto algebraico del anillo. Los $\mathbb{Z}/p\mathbb{Z}$ con $p$ primo son los *cuerpos finitos* más simples y la base de la criptografía de clave pública y los códigos correctores.

### 7.4 No cualquier parte sirve para cocientar

Si se elige mal el subconjunto, las operaciones dejan de estar bien definidas en el resultado. Cada estructura tiene su clase específica de partes cocientables, y ese es el sentido de decir que *los ideales son a los anillos lo que los subespacios a los espacios vectoriales*.

| Estructura | Parte por la que se puede cocientar |
|---|---|
| **Grupo** | Subgrupo **normal**: aquel que cumple $a\ast N = N\ast a$ para todo $a$. No cualquier subgrupo. |
| **Anillo** | **Ideal**: subconjunto que absorbe el producto (si $a \in I$, entonces $r\cdot a \in I$ para todo $r$ del anillo). No cualquier subanillo. |
| **Espacio vectorial** | **Cualquier** subespacio. El caso fácil. |

Que en espacios vectoriales sirva cualquier subespacio, y en anillos haga falta la condición extra de ideal, es otra manifestación de la rigidez que aporta el cuerpo ([§11](#11-dos-conjuntos-módulos-espacios-vectoriales-álgebras)).

### 7.5 Lo que vuelve productivos a los axiomas

Núcleo, imagen, cociente e isomorfismo son la maquinaria que convierte axiomas en teoremas; sin ella las definiciones serían inertes. Su ensamblaje central es el **teorema de isomorfismo**:

$$S / \ker(f) \;\cong\; \operatorname{im}(f)$$

En palabras: si a la estructura de partida se le declara irrelevante exactamente lo que la función aplasta, lo que queda es idéntico a lo que la función alcanza. En espacios vectoriales, esto *es* el teorema de la dimensión ya conocido:

$$\dim V = \dim \ker(f) + \dim \operatorname{im}(f)$$

El mismo enunciado, palabra por palabra, vale para grupos, anillos y módulos. Se demuestra una vez y se usa en todas partes: es el ejemplo modelo de lo que se afirma a continuación.

---

## 8. La razón de ser

Queda por responder para qué sirve todo este aparato.

### 8.1 Economía de demostración

Si una prueba usa únicamente los axiomas de grupo, vale de una vez y para siempre en todo grupo: en los enteros, en las simetrías del triángulo, en las matrices invertibles, en las permutaciones y en las curvas elípticas. Se demuestra una vez y se reutiliza indefinidamente. Es exactamente lo que anticipaba §1 con las tres situaciones, y el teorema de isomorfismo de §7.5 es el caso ejemplar.

### 8.2 Elegir axiomas es elegir qué ignorar

Hay algo más profundo que la economía. Cada estructura es un recorte deliberado: al olvidar la naturaleza concreta de los objetos quedan a la vista analogías invisibles de otro modo, y la pregunta se desplaza de "qué es este objeto" a **"qué propiedades dependen de su estructura y no de su apariencia"**. Los teoremas que sobreviven a ese olvido son los estructuralmente verdaderos.

### 8.3 El costo simétrico

El recorte se paga. Cuanto más débiles los axiomas, más objetos los cumplen y menos se puede decir de ellos; cuanto más fuertes, menos ejemplos y más teoremas.

| Axiomas | Ejemplos que los cumplen | Teoremas disponibles |
|---|---|---|
| **Débiles** (semigrupo) | Muchísimos | Pocos y genéricos |
| **Fuertes** (cuerpo) | Pocos | Muchos y potentes |

Grupo, anillo, cuerpo y espacio vectorial son puntos de equilibrio históricamente estables entre generalidad y contenido: suficientemente débiles como para tener muchos ejemplos importantes, suficientemente fuertes como para demostrar cosas sustanciales. Por eso quedaron estos y no otros.

> [!TIP]
> Una estructura es un contrato: cumplidos los axiomas, todos sus teoremas quedan disponibles.

---

# Parte II · El catálogo de estructuras

> Cada estructura como una combinación de los axiomas de §4. Nada nuevo que memorizar: solo recombinaciones.

## 9. Una operación: de magma a grupo

Se parte de un conjunto $S$ con una operación binaria interna $\ast$ y se agregan exigencias de a una.

| Estructura | Axiomas que exige | Ejemplo |
|---|---|---|
| **Magma** | Cierre | $(\mathbb{Z}, -)$: la resta cierra pero no es asociativa. |
| **Semigrupo** | + Asociatividad | Cadenas de texto con la concatenación. |
| **Monoide** | + Neutro | $(\mathbb{N}, +)$ con el 0; matrices $n\times n$ con el producto y la identidad. |
| **Grupo** | + Inverso | Simetrías del triángulo; matrices invertibles $GL(n)$. |
| **Grupo abeliano** | + Conmutatividad | $(\mathbb{Z}, +)$; $(\mathbb{R}_{>0}, \cdot)$; vectores de $\mathbb{R}^3$ con la suma. |

```
Magma → Semigrupo → Monoide → Grupo → Grupo abeliano
```

El salto conceptual está en el inverso: un **grupo** es la formalización de la idea de *acción reversible*, y por eso es el lenguaje natural de las simetrías. Las tres situaciones de §1 eran grupos, y ahora se puede decir con precisión en qué difieren: $(\mathbb{Z},+)$ es abeliano, los otros dos no.

> **Orden de un grupo**
>
> La cardinalidad (§3) de su conjunto soporte. El grupo de simetrías del triángulo tiene orden 6; $(\mathbb{Z}, +)$ tiene orden infinito.

---

## 10. Dos operaciones: de anillo a cuerpo

Cuando conviven una suma y una multiplicación, ligadas por distributividad (§4.6), se entra en la segunda familia.

> **Anillo** — $(A, +, \cdot)$
>
> Respecto de la suma, $A$ es un grupo abeliano. La multiplicación es asociativa. Y ambas se vinculan por las dos leyes distributivas.
>
> ✅ **Ejemplos:** $\mathbb{Z}$ con suma y producto; las matrices $n\times n$; los polinomios con coeficientes reales, $\mathbb{R}[x]$.

Sobre convenciones: algunos textos exigen además que exista un neutro multiplicativo 1 ("anillo unitario") y otros no. Aquí se supondrá que sí, como es lo más habitual en los cursos actuales.

Desde el anillo se avanza restringiendo la multiplicación, agregando axiomas ya definidos:

> **Anillo conmutativo**
>
> Un anillo cuya multiplicación cumple además conmutatividad (§4.3).
>
> ✅ **Sí:** $\mathbb{Z}$, $\mathbb{R}[x]$. ❌ **No:** las matrices $n\times n$, donde $AB \neq BA$ en general.

> **Dominio de integridad**
>
> Un anillo conmutativo con $1 \neq 0$ y sin divisores de cero (§4.7). Su ventaja es que restituye la cancelación.
>
> ✅ **Sí:** $\mathbb{Z}$, $\mathbb{R}[x]$. ❌ **No:** $\mathbb{Z}/6\mathbb{Z}$, donde $2 \cdot 3 = 0$.

> **Cuerpo**
>
> Un anillo conmutativo en el que *todo* elemento no nulo tiene inverso multiplicativo (§4.5). Es decir: se puede dividir por cualquier cosa salvo por cero.
>
> ✅ **Ejemplos:** $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$, y los cuerpos finitos $\mathbb{Z}/p\mathbb{Z}$ con $p$ primo (§7.3).
>
> ❌ **No lo es:** $\mathbb{Z}$, porque 2 no tiene inverso entero.

$$\text{cuerpos} \subset \text{dominios de integridad} \subset \text{anillos conmutativos} \subset \text{anillos}$$

Cada clase satisface los axiomas de las que la contienen; el recíproco falla, y los contraejemplos de arriba lo prueban. Conceptualmente, el cuerpo es el punto donde la aritmética se vuelve *fácil*: la ecuación $ax = b$ tiene solución única para todo $a \neq 0$.

---

## 11. Dos conjuntos: módulos, espacios vectoriales, álgebras

El tercer eje (§5.3) introduce una operación externa y con ella un segundo conjunto.

> **Espacio vectorial** — $V$ sobre $K$
>
> Suma: $V \times V \to V$. Producto externo: $K \times V \to V$.
>
> Un conjunto $V$ de *vectores* que forma un grupo abeliano con la suma, junto con un *cuerpo* $K$ de escalares que actúan sobre él de manera compatible (asociatividad mixta, distributividades y $1\cdot v = v$).
>
> ✅ **Ejemplos:** $\mathbb{R}^3$ sobre $\mathbb{R}$; los polinomios de grado $\leq 2$; las matrices $m\times n$; las funciones continuas en un intervalo; las soluciones de una ecuación diferencial lineal homogénea.

> **Módulo**
>
> Igual que un espacio vectorial, pero los escalares forman solamente un *anillo*, no un cuerpo. Todo espacio vectorial es un módulo; no vale el recíproco.
>
> ✅ **Ejemplo:** todo grupo abeliano es un módulo sobre $\mathbb{Z}$, tomando $n\cdot v = v + v + \dots + v$ ($n$ veces).

La diferencia parece técnica y es enorme. Sin división por escalares **se pierden las bases**.

> **Base y dimensión**
>
> Una *base* es un conjunto de vectores linealmente independientes que genera todo el espacio; la *dimensión* es su cantidad de elementos. Todo espacio vectorial tiene base, y todas sus bases tienen el mismo tamaño —de ahí que la dimensión esté bien definida.
>
> ❌ **Un módulo puede no tener base:** como $\mathbb{Z}$-módulo, $\mathbb{Z}/2\mathbb{Z}$ no admite ninguna, porque dos veces cualquier elemento da cero y por lo tanto ningún elemento es linealmente independiente.

Ese fenómeno tiene nombre: **torsión**, elementos no nulos anulados por un escalar no nulo. Es imposible en un espacio vectorial y es exactamente donde vive la información en la teoría de módulos —el teorema de clasificación de grupos abelianos finitamente generados, $\mathbb{Z}^r \oplus (\text{parte de torsión})$, es una descripción de ella.

> [!TIP]
> Espacio vectorial = módulo cuyos escalares forman un cuerpo.

La rigidez del espacio vectorial no proviene de los vectores sino del cuerpo que los coordina. Es la misma rigidez que en §7.4 hacía que cualquier subespacio sirviera para cocientar.

> **Álgebra**
>
> Un espacio vectorial cuyos vectores, además, se multiplican entre sí de manera *bilineal*: el producto es compatible con la suma y con los escalares en cada argumento.
>
> ✅ **Ejemplos:** las matrices $M_n(\mathbb{R})$, que se suman, se escalan y se multiplican entre sí; los polinomios $\mathbb{R}[x]$; las funciones continuas con el producto punto a punto.

Un álgebra es la superposición de las dos líneas anteriores: la de los anillos (multiplicar) y la de los espacios vectoriales (escalar). Según qué axiomas cumpla ese producto se obtienen familias distintas —si es asociativo, un álgebra asociativa; si es antisimétrico y cumple Jacobi, un álgebra de Lie ([§15](#15-álgebras-de-lie)).

---

# Parte III · Capas no algebraicas

> Dónde termina el álgebra y empiezan la geometría y el análisis.

## 12. El álgebra no sabe medir

Los axiomas de espacio vectorial permiten sumar y escalar, y con eso construir bases y dimensión. Conviene fijarse en lo que *no* permiten: no hay manera de preguntar cuánto mide un vector, qué ángulo forman dos, ni si una sucesión se acerca a algo. Esas preguntas no son difíciles dentro del álgebra: son **informulables**, porque los axiomas no contienen el dato necesario.

Por eso se agregan capas. Cada una es un dato adicional apoyado sobre la estructura algebraica. No son álgebra: son geometría, análisis y topología montados sobre ella.

> **Norma** — $\lVert \cdot \rVert : V \to \mathbb{R}_{\geq 0}$
>
> Una función que asigna a cada vector un número no negativo —su "longitud"— cumpliendo: $\lVert v \rVert = 0$ solo si $v = 0$; $\lVert \lambda v \rVert = |\lambda| \cdot \lVert v \rVert$; y la desigualdad triangular $\lVert u+v \rVert \leq \lVert u \rVert + \lVert v \rVert$.
>
> Da inmediatamente una noción de distancia: $d(u,v) = \lVert u - v \rVert$.
>
> ✅ **Ejemplos:** en $\mathbb{R}^n$, la norma euclídea. En el espacio de funciones continuas sobre $[a,b]$, $\lVert f \rVert = \max |f(x)|$.

> **Producto interno** — $\langle \cdot,\cdot \rangle : V \times V \to K$
>
> Una función bilineal, simétrica y definida positiva ($\langle v,v \rangle > 0$ si $v \neq 0$). Permite hablar de ángulos y de ortogonalidad: $u$ y $v$ son *ortogonales* cuando $\langle u,v \rangle = 0$.
>
> ✅ **Ejemplo:** el producto escalar usual en $\mathbb{R}^n$.

**Jerarquía:** el producto interno es más fuerte que la norma, porque todo producto interno induce una norma vía $\lVert v \rVert = \sqrt{\langle v,v \rangle}$. El recíproco no vale: hay normas que no provienen de ningún producto interno.

> **Completitud**
>
> Una sucesión es *de Cauchy* cuando sus términos se amontonan: pasado cierto punto, todos distan entre sí menos que cualquier $\varepsilon$ prefijado. Un espacio es **completo** si toda sucesión de Cauchy converge a un punto *del espacio*.
>
> ❌ **No es completo:** $\mathbb{Q}$. La sucesión 3; 3,1; 3,14; 3,141; … es de Cauchy pero apunta a $\pi$, que no es racional: desde adentro de $\mathbb{Q}$ apunta a un *agujero*. $\mathbb{R}$ es exactamente $\mathbb{Q}$ con esos agujeros rellenados.

Sin completitud no se puede garantizar que un límite, una serie infinita o la solución de una ecuación diferencial *existan*. Es la licencia para pasar al límite sin caerse del espacio, y por eso toda técnica de aproximaciones sucesivas la necesita.

| Capa | Dato que agrega | Pregunta que habilita |
|---|---|---|
| **Espacio vectorial** | — | ¿Es combinación lineal de estos? (Álgebra pura.) |
| **+ norma** | Cuánto mide cada vector. | ¿Cuán lejos están $u$ y $v$? |
| **+ producto interno** | Cómo se proyecta uno sobre otro. | ¿Qué ángulo forman? ¿Son ortogonales? |
| **+ completitud** | Que no haya agujeros. | ¿Existe este límite dentro del espacio? |

---

## 13. Banach y Hilbert

> **Espacio de Banach**
>
> Un espacio vectorial *normado* y *completo*. Se puede sumar, escalar, medir distancias, y los límites nunca se escapan.
>
> ✅ **Ejemplos:** $\mathbb{R}^n$ con la norma euclídea; $C[a,b]$, las funciones continuas sobre un intervalo con $\lVert f \rVert = \max|f|$; los espacios $L^p$.

En los dos últimos ejemplos, un "vector" es una *función entera*. Que $C[a,b]$ sea completo significa, traducido, que el límite uniforme de funciones continuas es continuo: un teorema clásico que en este lenguaje se vuelve casi una definición. El cambio de perspectiva es lo importante: tratar funciones como puntos de un espacio geométrico convierte una ecuación diferencial en *un operador actuando sobre un punto*. Eso es el análisis funcional.

Lo que a Banach le falta: hay longitudes pero *no ángulos*. Se puede decir cuán lejos están dos funciones, no si son perpendiculares —y sin ortogonalidad no hay proyecciones ni descomposición en componentes independientes.

> **Espacio de Hilbert**
>
> Un espacio vectorial con *producto interno* y *completo*. Como el producto interno induce una norma, todo Hilbert es Banach; el recíproco es falso ($C[a,b]$ con la norma del máximo es Banach y no Hilbert).
>
> ✅ **Ejemplos:** $\mathbb{R}^n$ con el producto escalar; $L^2$, las funciones de cuadrado integrable.

Hilbert recupera la geometría euclídea completa —ángulos, ortogonalidad, proyecciones, Pitágoras— en dimensión posiblemente infinita. Es el espacio donde la intuición geométrica de $\mathbb{R}^3$ sigue funcionando aunque los vectores sean funciones.

### 13.1 Bases ortonormales

Aquí reaparece la noción de base (§11) con una vuelta de tuerca. En dimensión infinita la base algebraica —combinaciones lineales *finitas*— resulta inútil. Se usa otra cosa: una familia ortonormal $\lbrace e_1, e_2, \dots \rbrace$ tal que todo vector se escriba como *serie infinita*

$$v = \sum_{n} \langle v, e_n \rangle \, e_n$$

y esa serie converge gracias a la completitud. Los coeficientes $\langle v, e_n \rangle$ son proyecciones, igual que las coordenadas de un vector en $\mathbb{R}^3$. Es una base en sentido *topológico*, no algebraico: la definición cambió porque cambió el ambiente.

| Resultado | Qué dice |
|---|---|
| **Desigualdad de Bessel** | $\sum \lvert\langle v,e_n\rangle\rvert^2 \leq \lVert v \rVert^2$. Proyectar nunca agranda. |
| **Identidad de Parseval** | $\sum \lvert\langle v,e_n\rangle\rvert^2 = \lVert v \rVert^2$. Si la familia es completa, al descomponer no se pierde nada: Pitágoras con infinitos términos. |

El caso concreto son las series de Fourier: descomponer una señal en senos y cosenos *es* expresar un vector en una base ortonormal de un Hilbert, y Parseval dice allí que la energía de la señal iguala la suma de las energías de sus armónicos.

### 13.2 Mecánica cuántica

El formalismo es literalmente esta estructura: un estado físico es un vector unitario de un espacio de Hilbert; los observables son operadores autoadjuntos; estados ortogonales son mutuamente excluyentes; y $\lvert\langle \psi,\varphi \rangle\rvert^2$ es la probabilidad de medir $\varphi$ estando en $\psi$. La regla de Born no es un axioma pegado aparte: es una proyección, con Parseval garantizando que las probabilidades sumen 1.

---

# Parte IV · Dos ramas laterales

> Estructuras que no se obtienen recorriendo los tres ejes, y que muestran otras maneras de construir álgebra.

## 14. Retículos

Un retículo no proviene de la aritmética sino del **orden**, y por eso queda fuera de la clasificación por ejes.

> **Conjunto parcialmente ordenado**
>
> Un conjunto con una relación $\leq$ reflexiva, antisimétrica y transitiva. Se dice *parcialmente* porque no se exige que todo par de elementos sea comparable.
>
> ✅ **Ejemplo:** los subconjuntos de $\lbrace a,b,c \rbrace$ ordenados por inclusión. $\lbrace a \rbrace$ y $\lbrace b \rbrace$ no son comparables: ninguno contiene al otro.

> **Retículo**
>
> Un conjunto parcialmente ordenado en el que todo par de elementos tiene *supremo* (la menor cota superior, notada $a \vee b$, *join*) e *ínfimo* (la mayor cota inferior, $a \wedge b$, *meet*).

El puente con el álgebra es que $\vee$ y $\wedge$ *son operaciones binarias internas*, y cumplen: conmutatividad, asociatividad, **idempotencia** ($a \vee a = a$) y las **leyes de absorción** $a \vee (a \wedge b) = a$. Un retículo admite así dos definiciones equivalentes —como orden o como conjunto con dos operaciones—, y esa doble cara es lo interesante: el orden y el álgebra resultan ser lo mismo visto de dos lados.

| Conjunto | $\vee$ (supremo) | $\wedge$ (ínfimo) |
|---|---|---|
| Subconjuntos de $X$ | unión $\cup$ | intersección $\cap$ |
| Divisores de $n$ | mcm | mcd |
| Proposiciones lógicas | "o" | "y" |
| Subespacios de $V$ | suma $W_1+W_2$ | intersección $W_1\cap W_2$ |

> **Álgebra de Boole**
>
> Un retículo distributivo con complemento: para cada $a$ existe $\neg a$ con $a \vee \neg a = $ máximo y $a \wedge \neg a = $ mínimo.
>
> ✅ **Ejemplos:** los subconjuntos de un conjunto; la lógica proposicional clásica; los circuitos digitales.

Y un detalle que conecta con §13: *el retículo de subespacios de un espacio vectorial no es distributivo*. Ese fallo es el punto de partida de la lógica cuántica —la observación de que las proposiciones sobre un sistema cuántico no forman un álgebra de Boole y por lo tanto no obedecen la lógica clásica.

> [!WARNING]
> **Ambigüedad de vocabulario.** "Retículo" traduce *lattice* en dos sentidos distintos. El otro es el de *retículo en $\mathbb{R}^n$*: un subgrupo discreto como $\mathbb{Z}^n$, la grilla de puntos de un cristal —cristalografía, geometría de números, criptografía post-cuántica. Aquí se usa el sentido de orden.

---

## 15. Álgebras de Lie

> **Álgebra de Lie**
>
> $$[x,y] \ \text{bilineal, con}\quad [x,y] = -[y,x] \quad\text{y}\quad [x,[y,z]] + [y,[z,x]] + [z,[x,y]] = 0$$
>
> Un espacio vectorial con un producto bilineal llamado *corchete* o *conmutador*, que es antisimétrico (y por lo tanto $[x,x] = 0$) y cumple la identidad de Jacobi. Notablemente, **no es asociativo**: Jacobi es lo que reemplaza a la asociatividad.
>
> ✅ **Ejemplos:** las matrices $n\times n$ con $[A,B] = AB - BA$; $\mathbb{R}^3$ con el producto vectorial, donde efectivamente $u \times v = -v \times u$.

De dónde sale el corchete: $[A,B] = AB - BA$ mide exactamente **cuánto fallan $A$ y $B$ en conmutar**, y vale cero si conmutan. Es decir, toda álgebra asociativa produce un álgebra de Lie al quedarse solo con su falla de conmutatividad —la idea anticipada en §4.3.

Pero la razón de ser está en los **grupos de Lie**: grupos cuyos elementos forman además una variedad suave, es decir grupos de simetrías *continuas* —rotaciones $SO(3)$, transformaciones de Lorentz, las simetrías internas del modelo estándar. Son objetos curvos y difíciles de manipular. El álgebra de Lie asociada es el *espacio tangente al grupo en la identidad*: las direcciones en que uno puede moverse a partir de "no hacer nada", los generadores infinitesimales. Y eso es un espacio vectorial plano.

> [!TIP]
> Un problema curvo y no lineal (el grupo) se convierte en álgebra lineal (su álgebra de Lie).

La ida y vuelta la da la exponencial: $X$ en el álgebra genera $\exp(X)$ en el grupo, y el corchete $[X,Y]$ captura la no conmutatividad del grupo a primer orden. Casi toda la clasificación de los grupos de Lie se hizo clasificando sus álgebras, mucho más manejables.

En física esto es omnipresente. Los operadores de momento angular cumplen $[L_x, L_y] = i\hbar L_z$, un álgebra de Lie, y de esas solas relaciones de conmutación —sin resolver ninguna ecuación diferencial— se deduce todo el espectro del momento angular y la existencia del espín. Análogamente $[x,p] = i\hbar$ genera el principio de incertidumbre. La no conmutatividad no es allí un accidente: *es el contenido físico*.

### 15.1 Tres maneras de construir estructura

Las Partes III y IV ilustran movimientos distintos, y vale la pena contrastarlos.

| Movimiento | Ejemplo | Resultado |
|---|---|---|
| **Agregar capas** | Hilbert = espacio vectorial + producto interno + completitud | Más estructura, ambiente más rico. |
| **Quitar un axioma** | Álgebra de Lie = álgebra sin asociatividad | Menos exigencia, otros objetos, otra teoría. |
| **Cambiar de origen** | Retículo = orden formalizado como operaciones | "Estructura algebraica" sin partir de la aritmética. |

Por otras ramas aparecen además espacios afines, anillos de polinomios, espacios topológicos, grupos de Lie, álgebras booleanas y muchas otras estructuras, todas construibles con alguno de estos tres movimientos.

---

# Cierre

## 16. Mapa de síntesis

| Estructura | Idea en una línea | Habilita preguntar por |
|---|---|---|
| **Magma** | Una operación que no escapa del conjunto. | Poco: es el punto de partida. |
| **Semigrupo** | + asociatividad: se puede escribir sin paréntesis. | Procesos secuenciales, concatenación. |
| **Monoide** | + neutro: existe el "no hacer nada". | Autómatas, procesos irreversibles. |
| **Grupo** | + inverso: toda acción se deshace. | Simetrías, órbitas, composición. |
| **Grupo abeliano** | + conmutatividad: el orden no importa. | Suma de vectores, clasificación por torsión. |
| **Anillo** | Suma y producto ligados por distributividad. | Divisibilidad, ideales, factorización. |
| **Dominio de integridad** | Anillo conmutativo sin divisores de cero. | Cancelación, aritmética con primos. |
| **Cuerpo** | Anillo conmutativo donde se puede dividir. | Ecuaciones, raíces, extensiones. |
| **Módulo** | Escalares de un anillo sobre un grupo abeliano. | Torsión, estructura fina sin bases garantizadas. |
| **Espacio vectorial** | Ídem, con escalares de un cuerpo. | Bases, dimensión, linealidad. |
| **Álgebra** | Espacio vectorial cuyos vectores se multiplican entre sí. | Operadores, matrices, corchetes. |
| **Espacio normado** | Espacio vectorial con longitudes. | Distancia, acotación. |
| **Banach** | Normado y completo. | Convergencia, operadores, análisis funcional. |
| **Hilbert** | Banach cuya norma viene de un producto interno. | Ortogonalidad, Fourier, mecánica cuántica. |
| **Retículo** | Orden parcial con supremos e ínfimos. | Lógica, jerarquías, clasificaciones. |
| **Álgebra de Lie** | Producto antisimétrico que mide no conmutatividad. | Simetrías continuas, generadores infinitesimales. |

---

## 17. Cinco preguntas para una estructura nueva

Todo lo anterior se puede usar como método de lectura. Frente a una estructura desconocida —un anillo de valuación, un grupoide, un haz— casi siempre alcanza con responder estas cinco preguntas, en este orden, para tener el mapa.

1. **¿Qué operaciones tiene, y son internas o externas?** Ubica la estructura en los tres ejes de [§5](#5-los-tres-ejes-de-clasificación).
2. **¿Qué axiomas cumple, y cuáles deliberadamente no?** Lo ausente informa tanto como lo presente: un álgebra de Lie se define por no ser asociativa. La pregunta útil es *qué ejemplo se habría perdido si pedía una condición más*.
3. **¿Cuáles son sus morfismos?** Sin ellos no hay noción de "el mismo objeto" ni forma de comparar dos ejemplares ([§6](#6-comparar-estructuras-morfismos)).
4. **¿Cuáles son sus subestructuras y por cuáles se puede cocientar?** Ahí está la maquinaria que produce teoremas ([§7](#7-trabajar-adentro-subestructuras-y-cocientes)).
5. **¿Cuáles son los ejemplos vivos, y cuál es el contraejemplo?** Una definición sin al menos un ejemplo que la cumpla y uno que casi la cumpla no se entendió todavía. El contraejemplo, además, demuestra que el axioma no era redundante.

Estas cinco preguntas son, en el fondo, el índice de este documento: lo que se hizo aquí fue responderlas para las estructuras clásicas.

---

## 18. Glosario

Entre paréntesis, la sección donde el término se define.

| Término | Definición | § |
|---|---|---|
| **Álgebra** | Espacio vectorial cuyos vectores se multiplican entre sí de forma bilineal. | §11 |
| **Álgebra de Boole** | Retículo distributivo con complemento. | §14 |
| **Álgebra de Lie** | Álgebra con producto antisimétrico que cumple Jacobi y no es asociativo. | §15 |
| **Anillo** | Grupo abeliano con la suma, más un producto asociativo y distributivo. | §10 |
| **Aridad** | Cantidad de argumentos que toma una operación. | §2.2 |
| **Asociatividad** | $(a\ast b)\ast c = a\ast(b\ast c)$. Permite escribir sin paréntesis. | §4.2 |
| **Axioma** | Condición exigida a las operaciones; no es verdadera ni falsa, se elige. | §2.3 |
| **Banach** | Espacio vectorial normado y completo. | §13 |
| **Base** | Familia independiente que genera todo el espacio. | §11 |
| **Bilineal** | Lineal en cada argumento por separado. | §11 |
| **Cardinalidad** | Cantidad de elementos de un conjunto. | §3 |
| **Cierre** | El resultado de la operación permanece en el conjunto. | §4.1 |
| **Cociente** | Estructura obtenida al declarar irrelevante una parte. | §7.2 |
| **Completitud** | Toda sucesión de Cauchy converge dentro del espacio. | §12 |
| **Conjunto soporte** | Conjunto cuyos elementos se combinan. | §2.1 |
| **Conmutatividad** | $a\ast b = b\ast a$. El orden no altera el resultado. | §4.3 |
| **Cuerpo** | Anillo conmutativo donde todo elemento no nulo es invertible. | §10 |
| **Cuerpo finito** | $\mathbb{Z}/p\mathbb{Z}$ con $p$ primo, y sus extensiones. | §7.3 |
| **Dimensión** | Cantidad de elementos de una base. | §11 |
| **Distributividad** | $a(b+c) = ab+ac$. Vincula las dos operaciones. | §4.6 |
| **Divisor de cero** | Elemento no nulo cuyo producto con otro no nulo da cero. | §4.7 |
| **Dominio de integridad** | Anillo conmutativo, con $1\neq 0$ y sin divisores de cero. | §10 |
| **Escalar** | Elemento del conjunto auxiliar que actúa sobre los vectores. | §5.3 |
| **Espacio vectorial** | Grupo abeliano con escalares de un cuerpo. | §11 |
| **Estructura algebraica** | Conjunto soporte + operaciones + axiomas. | §2.4 |
| **Grupo** | Monoide en el que todo elemento tiene inverso. | §9 |
| **Grupo abeliano** | Grupo cuya operación es conmutativa. | §9 |
| **Grupo de Lie** | Grupo que además es una variedad suave: simetrías continuas. | §15 |
| **Grupo de unidades** | Grupo formado por los elementos invertibles de un monoide. | §5.2 |
| **Hilbert** | Espacio con producto interno, completo. | §13 |
| **Homomorfismo** | Función que preserva las operaciones. | §6 |
| **Ideal** | Parte de un anillo que absorbe el producto; permite cocientar. | §7.4 |
| **Idempotencia** | $a\ast a = a$. Axioma propio de los retículos. | §14 |
| **Imagen** | Conjunto de valores alcanzados por un morfismo. | §6 |
| **Inverso** | Elemento que cancela a otro devolviendo el neutro. | §4.5 |
| **Isomorfismo** | Homomorfismo biyectivo; identidad algebraica de dos objetos. | §6 |
| **Localización** | Procedimiento para invertir selectivamente ciertos elementos. | §5.2 |
| **Magma** | Conjunto con una operación interna, sin más exigencias. | §9 |
| **Módulo** | Como un espacio vectorial, pero con escalares de un anillo. | §11 |
| **Monoide** | Semigrupo con elemento neutro. | §9 |
| **Neutro** | Elemento que no altera a ningún otro al operar. | §4.4 |
| **Norma** | Función que asigna una longitud a cada vector. | §12 |
| **Núcleo** | Elementos que un morfismo envía al neutro. | §6 |
| **Operación externa** | $K \times V \to V$: los argumentos vienen de conjuntos distintos. | §2.2 |
| **Operación interna** | $S \times S \to S$: argumentos y resultado en el mismo conjunto. | §2.2 |
| **Orden de un grupo** | Cardinalidad de su conjunto soporte. | §9 |
| **Ortogonalidad** | $\langle u,v\rangle = 0$: perpendicularidad generalizada. | §12 |
| **Producto interno** | Función bilineal que da ángulos y proyecciones. | §12 |
| **Retículo** | Orden parcial donde todo par tiene supremo e ínfimo. | §14 |
| **Semigrupo** | Magma asociativo. | §9 |
| **Subestructura** | Subconjunto cerrado que reproduce la misma estructura. | §7.1 |
| **Subgrupo normal** | Subgrupo por el que se puede cocientar. | §7.4 |
| **Teorema de isomorfismo** | $S/\ker(f) \cong \operatorname{im}(f)$. | §7.5 |
| **Torsión** | Elementos no nulos anulados por un escalar no nulo. | §11 |
| **Unidad** | Elemento invertible dentro de una estructura donde no todos lo son. | §5.2 |

---

## 19. Cuadro comparativo

Estructuras en filas, exigencias en columnas.
**✓** lo exige · **✗** falla por definición (se pide lo contrario) · **–** no lo exige o no aplica.

| Estructura | Cierre | Asoc. | Neutro | Inverso | Conm. | 2ª op. | Distrib. | 2ª asoc. | 2ª conm. | Sin div. 0 | Inverso ÷ | Escalares | Norma | ⟨u,v⟩ | Compl. |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **Magma** | ✓ | – | – | – | – | – | – | – | – | – | – | – | – | – | – |
| **Semigrupo** | ✓ | ✓ | – | – | – | – | – | – | – | – | – | – | – | – | – |
| **Monoide** | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | – | – | – | – | – |
| **Grupo** | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | – | – | – | – |
| **Grupo abeliano** | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | – | – | – | – |
| **Anillo** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | – |
| **Anillo conmutativo** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – |
| **Dominio de integridad** ¹ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – |
| **Cuerpo** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – |
| **Módulo** | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | *anillo* | – | – | – |
| **Espacio vectorial** | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | *cuerpo* | – | – | – |
| **Álgebra (asociativa)** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | *cuerpo* | – | – | – |
| **Álgebra de Lie** ² | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | – | – | *cuerpo* | – | – | – |
| **Espacio normado** | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | *cuerpo* | ✓ | – | – |
| **Espacio de Banach** | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | *cuerpo* | ✓ | – | ✓ |
| **Espacio de Hilbert** ³ | ✓ | ✓ | ✓ | ✓ | ✓ | – | – | – | – | – | – | *cuerpo* | ✓ | ✓ | ✓ |

**Notas**

1. El dominio de integridad exige además $1 \neq 0$. La columna "sin divisores de cero" es lo que devuelve la cancelación.
2. En un álgebra de Lie el corchete $[x,y]$ es bilineal pero *antisimétrico* ($[x,y] = -[y,x]$) y *no asociativo*: la identidad de Jacobi reemplaza a la asociatividad. Los dos ✗ marcan exigencias invertidas, no ausencias.
3. Todo Hilbert es Banach, porque el producto interno induce la norma $\lVert v \rVert = \sqrt{\langle v,v\rangle}$. La recíproca es falsa.

**Fuera del cuadro:** los *retículos* no entran en esta grilla porque sus dos operaciones ($\vee$, $\wedge$) son idempotentes y están ligadas por leyes de absorción en lugar de distributividad, sin exigir neutros ni inversos. Provienen del orden, no de la aritmética.

**Cómo leerlo:** las columnas se agrupan en cuatro franjas que son los tres ejes de §5 más las capas de la Parte III. Los bloques de ✓ idénticos en las columnas de la izquierda muestran que, de Anillo para abajo, todo sigue siendo un grupo abeliano respecto de la suma: eso nunca cambia.

---

*Documento de estudio. Las tres primeras columnas del cuadro comparativo y todas las definiciones remiten al [catálogo de axiomas](#4-catálogo-de-axiomas).*
