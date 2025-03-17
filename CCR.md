A continuación, exploraremos una serie de notas que nos servirán como guía para comprender el cálculo de la cota de Cramér-Rao y su relación con las funciones de densidad o de probabilidad de distintas distribuciones.  

Este análisis nos permitirá evaluar la eficiencia de un estimador, una propiedad fundamental que determina qué tan preciso es al estimar un parámetro desconocido. Un estimador eficiente es aquel que logra la menor varianza posible dentro de un conjunto de estimadores insesgados, lo que significa que proporciona estimaciones más cercanas al valor real del parámetro.  

Desde un punto de vista práctico, la cota de Cramér-Rao puede no tener una aplicación directa en muchos problemas cotidianos. Sin embargo, en el ámbito académico, es un concepto fundamental que no puede pasarse por alto. Por esta razón, se incluye en los cursos de estadística inferencial, donde su cálculo se considera un requisito formal para demostrar un conocimiento riguroso en la disciplina.  

El cálculo de la cota de Cramér-Rao requiere un cierto nivel de desarrollo matemático, pero su comprensión es clave para entender por qué un estimador puede ser mejor que otro. En particular, si un estimador alcanza esta cota, se dice que tiene eficiencia absoluta, lo que lo convierte en la mejor opción dentro de los estimadores posibles.

### Introducción

La **Cota de Cramér-Rao (CCR)** es un concepto clave en la teoría de la estimación estadística. Proporciona una cota inferior para la varianza de cualquier estimador insesgado de un parámetro desconocido. Esta cota es útil para evaluar la eficiencia de los estimadores y se aplica en campos como la ingeniería, la economía y la biomedicina. En este texto, exploraremos cómo calcular la CCR, presentaremos ejemplos prácticos y discutiremos sus aplicaciones, así como los supuestos y limitaciones asociados.

---

### Cálculo de la Cota de Cramér-Rao

La CCR se basa en la **información de Fisher**, que mide la cantidad de información que una muestra aleatoria proporciona sobre un parámetro desconocido. La fórmula general de la CCR es:

\[
\mathrm{Var}(\hat{\theta}) \geq \frac{1}{I(\theta)},
\]

donde:
- \(\mathrm{Var}(\hat{\theta})\) es la varianza del estimador insesgado \(\hat{\theta}\),
- \(I(\theta)\) es la **información de Fisher**, definida como:

\[
I(\theta) = \mathbb{E}\left[\left(\frac{\partial \log L(\theta; X)}{\partial \theta}\right)^2\right].
\]

Aquí, \(L(\theta; X)\) es la función de verosimilitud del parámetro \(\theta\) dado el conjunto de datos \(X\).

---

### Ejemplo Práctico: Distribución Normal

Consideremos una muestra aleatoria \(X_1, X_2, \ldots, X_n\) de una distribución normal \(\mathcal{N}(\mu, \sigma^2)\), donde \(\mu\) es desconocido y \(\sigma^2\) es conocido. La función de verosimilitud es:

\[
L(\mu; X) = \prod_{i=1}^n \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(X_i - \mu)^2}{2\sigma^2}}.
\]

El logaritmo de la verosimilitud es:

\[
\log L(\mu; X) = -\frac{n}{2} \log(2\pi\sigma^2) - \frac{1}{2\sigma^2} \sum_{i=1}^n (X_i - \mu)^2.
\]

Derivando con respecto a \(\mu\):

\[
\frac{\partial \log L(\mu; X)}{\partial \mu} = \frac{1}{\sigma^2} \sum_{i=1}^n (X_i - \mu).
\]

La segunda derivada es:

\[
\frac{\partial^2 \log L(\mu; X)}{\partial \mu^2} = -\frac{n}{\sigma^2}.
\]

La información de Fisher se calcula como:

\[
I(\mu) = -\mathbb{E}\left[\frac{\partial^2 \log L(\mu; X)}{\partial \mu^2}\right] = \frac{n}{\sigma^2}.
\]

Por lo tanto, la CCR para la varianza de cualquier estimador insesgado \(\hat{\mu}\) es:

\[
\mathrm{Var}(\hat{\mu}) \geq \frac{\sigma^2}{n}.
\]

Este resultado coincide con la varianza de la media muestral \(\bar{X}\), que es un estimador eficiente de \(\mu\).

---

### Aplicaciones de la Cota de Cramér-Rao

1. **Ingeniería**: En el procesamiento de señales, la CCR se utiliza para evaluar la precisión de estimadores de parámetros de señales, como la frecuencia o la fase.
2. **Economía**: En econometría, la CCR ayuda a determinar la eficiencia de estimadores de parámetros en modelos económicos.
3. **Biomedicina**: En la estimación de parámetros de modelos de crecimiento tumoral, la CCR proporciona una medida de la precisión de los estimadores.

---

### Supuestos y Limitaciones

#### Supuestos:
1. **Estimadores insesgados**: La CCR solo es válida para estimadores insesgados.
2. **Regularidad**: Las derivadas de la función de verosimilitud deben existir y ser continuas.
3. **Independencia**: Las observaciones deben ser independientes e idénticamente distribuidas (i.i.d.).

#### Limitaciones:
1. **No aplica a estimadores sesgados**: La CCR no proporciona una cota para estimadores sesgados.
2. **No siempre es alcanzable**: Aunque algunos estimadores alcanzan la CCR (estimadores eficientes), no todos lo hacen.

---

### Lecturas Adicionales

Para profundizar en el tema, se recomiendan las siguientes lecturas:
1. **Bickel, P.J., & Doksum, K.A. (2015)**. *Mathematical Statistics: Basic Ideas and Selected Topics*. CRC Press.
2. **Kay, S.M. (1993)**. *Fundamentals of Statistical Signal Processing: Estimation Theory*. Prentice Hall.
3. **Lehmann, E.L., & Casella, G. (1998)**. *Theory of Point Estimation*. Springer.

---

### Conclusión

La **Cota de Cramér-Rao** es una herramienta esencial en la teoría de la estimación, ya que proporciona una cota inferior para la varianza de los estimadores insesgados. Su comprensión es crucial para evaluar la eficiencia de los estimadores en diversos campos. A través de ejemplos prácticos y lecturas adicionales, los estudiantes pueden profundizar en este tema y aplicarlo en problemas reales de estimación de parámetros.


### Ejemplo Práctico: Distribución Poisson

La **distribución Poisson** es ampliamente utilizada para modelar el número de eventos que ocurren en un intervalo de tiempo o espacio, dado un parámetro \(\lambda\) que representa la tasa de ocurrencia. A continuación, calcularemos la **Cota de Cramér-Rao (CCR)** para un estimador insesgado de \(\lambda\).

---

#### Función de Verosimilitud

Supongamos que tenemos una muestra aleatoria \(X_1, X_2, \ldots, X_n\) de una distribución Poisson con parámetro \(\lambda\). La función de probabilidad de Poisson para una observación \(X_i\) es:

\[
P(X_i = x_i; \lambda) = \frac{e^{-\lambda} \lambda^{x_i}}{x_i!}.
\]

La función de verosimilitud conjunta para la muestra es:

\[
L(\lambda; X) = \prod_{i=1}^n \frac{e^{-\lambda} \lambda^{X_i}}{X_i!}.
\]

---

#### Logaritmo de la Verosimilitud

El logaritmo de la verosimilitud es:

\[
\log L(\lambda; X) = \sum_{i=1}^n \left( -\lambda + X_i \log \lambda - \log(X_i!) \right).
\]

Simplificando:

\[
\log L(\lambda; X) = -n\lambda + \left( \sum_{i=1}^n X_i \right) \log \lambda - \sum_{i=1}^n \log(X_i!).
\]

---

#### Derivada del Logaritmo de la Verosimilitud

Derivamos \(\log L(\lambda; X)\) con respecto a \(\lambda\):

\[
\frac{\partial \log L(\lambda; X)}{\partial \lambda} = -n + \frac{\sum_{i=1}^n X_i}{\lambda}.
\]

---

#### Información de Fisher

La **información de Fisher** se define como:

\[
I(\lambda) = \mathbb{E}\left[\left( \frac{\partial \log L(\lambda; X)}{\partial \lambda} \right)^2 \right].
\]

Primero, calculamos la segunda derivada del logaritmo de la verosimilitud:

\[
\frac{\partial^2 \log L(\lambda; X)}{\partial \lambda^2} = -\frac{\sum_{i=1}^n X_i}{\lambda^2}.
\]

Dado que \(\mathbb{E}[X_i] = \lambda\) para una distribución Poisson, tenemos:

\[
\mathbb{E}\left[ \frac{\partial^2 \log L(\lambda; X)}{\partial \lambda^2} \right] = -\frac{n\lambda}{\lambda^2} = -\frac{n}{\lambda}.
\]

Por lo tanto, la información de Fisher es:

\[
I(\lambda) = -\mathbb{E}\left[ \frac{\partial^2 \log L(\lambda; X)}{\partial \lambda^2} \right] = \frac{n}{\lambda}.
\]

---

#### Cota de Cramér-Rao

La **Cota de Cramér-Rao** para la varianza de cualquier estimador insesgado \(\hat{\lambda}\) es:

\[
\mathrm{Var}(\hat{\lambda}) \geq \frac{1}{I(\lambda)} = \frac{\lambda}{n}.
\]

---

#### Estimador Eficiente

El estimador de máxima verosimilitud (MLE) de \(\lambda\) es la media muestral:

\[
\hat{\lambda}_{\text{MLE}} = \frac{1}{n} \sum_{i=1}^n X_i.
\]

La varianza de este estimador es:

\[
\mathrm{Var}(\hat{\lambda}_{\text{MLE}}) = \frac{\lambda}{n}.
\]

Como \(\mathrm{Var}(\hat{\lambda}_{\text{MLE}})\) alcanza la CCR, concluimos que \(\hat{\lambda}_{\text{MLE}}\) es un **estimador eficiente**.

---

### Resumen

Para una distribución Poisson con parámetro \(\lambda\):
1. La **información de Fisher** es \(I(\lambda) = \frac{n}{\lambda}\).
2. La **Cota de Cramér-Rao** es \(\mathrm{Var}(\hat{\lambda}) \geq \frac{\lambda}{n}\).
3. El estimador de máxima verosimilitud \(\hat{\lambda}_{\text{MLE}} = \frac{1}{n} \sum_{i=1}^n X_i\) es eficiente, ya que alcanza la CCR.

Este ejemplo ilustra cómo la CCR se aplica a distribuciones discretas como la Poisson y cómo se puede utilizar para evaluar la eficiencia de los estimadores.


Vamos a aclarar la diferencia entre la **función de probabilidad** y la **función de verosimilitud**, y cuál se utiliza en el cálculo de la **Cota de Cramér-Rao (CCR)**.

---

### Función de Probabilidad vs. Función de Verosimilitud

#### 1. **Función de Probabilidad**
- La **función de probabilidad** (o función de masa de probabilidad, en el caso de distribuciones discretas como la Poisson) describe la probabilidad de que una variable aleatoria \(X\) tome un valor específico \(x\), dado un parámetro \(\theta\).
- Se denota como \(P(X = x; \theta)\).
- Es una función de \(x\) (el valor observado), con \(\theta\) fijo.
- **Ejemplo (Poisson)**: Para una distribución Poisson con parámetro \(\lambda\), la función de probabilidad es:
  \[
  P(X = x; \lambda) = \frac{e^{-\lambda} \lambda^x}{x!}.
  \]

#### 2. **Función de Verosimilitud**
- La **función de verosimilitud** describe la plausibilidad de un valor del parámetro \(\theta\), dado un conjunto de observaciones \(X = (X_1, X_2, \ldots, X_n)\).
- Se denota como \(L(\theta; X)\).
- Es una función de \(\theta\) (el parámetro), con \(X\) fijo (los datos observados).
- Para una muestra aleatoria \(X_1, X_2, \ldots, X_n\), la función de verosimilitud es el producto de las funciones de probabilidad de cada observación:
  \[
  L(\theta; X) = \prod_{i=1}^n P(X_i = x_i; \theta).
  \]
- **Ejemplo (Poisson)**: Para una muestra de tamaño \(n\) de una distribución Poisson con parámetro \(\lambda\), la función de verosimilitud es:
  \[
  L(\lambda; X) = \prod_{i=1}^n \frac{e^{-\lambda} \lambda^{X_i}}{X_i!}.
  \]

---

### ¿Cuál se usa en la Cota de Cramér-Rao?

En el cálculo de la **Cota de Cramér-Rao**, se utiliza la **función de verosimilitud** \(L(\theta; X)\), porque:
1. La CCR se basa en la **información de Fisher**, que se deriva del logaritmo de la función de verosimilitud.
2. La información de Fisher mide la cantidad de información que la muestra \(X\) proporciona sobre el parámetro \(\theta\), y esto se hace a través de la función de verosimilitud.

---

### Relación entre ambas

- La **función de probabilidad** es un componente de la **función de verosimilitud**. La verosimilitud es el producto de las funciones de probabilidad para todas las observaciones.
- En el contexto de la CCR, trabajamos con la **función de verosimilitud** porque estamos interesados en cómo los datos \(X\) informan sobre el parámetro \(\theta\).

---

### Resumen

- **Función de probabilidad**: Describe la probabilidad de un valor observado \(x\), dado un parámetro \(\theta\). Es una función de \(x\).
- **Función de verosimilitud**: Describe la plausibilidad de un valor del parámetro \(\theta\), dado un conjunto de datos \(X\). Es una función de \(\theta\).
- Para la **Cota de Cramér-Rao**, se utiliza la **función de verosimilitud**, ya que esta captura la información que los datos proporcionan sobre el parámetro.

En el ejemplo de la distribución Poisson, usamos la función de verosimilitud para derivar la información de Fisher y calcular la CCR. ¡Espero que esto aclare tus dudas! 😊


Vamos a explorar cómo se aplica la **Cota de Cramér-Rao (CCR)** en el caso de una distribución **normal**, que es una distribución **continua**. La idea es similar al caso discreto, pero con algunas diferencias clave debido a la naturaleza continua de la distribución.

---

### Distribución Normal: Función de Densidad y Verosimilitud

#### 1. **Función de Densidad de Probabilidad**
En una distribución continua, como la normal, no hablamos de una **función de probabilidad** (que es para distribuciones discretas), sino de una **función de densidad de probabilidad (PDF)**.

Para una distribución normal \(\mathcal{N}(\mu, \sigma^2)\), la función de densidad de probabilidad es:

\[
f(x; \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(x - \mu)^2}{2\sigma^2}},
\]

donde:
- \(\mu\) es la media,
- \(\sigma^2\) es la varianza.

---

#### 2. **Función de Verosimilitud**
La **función de verosimilitud** para una muestra aleatoria \(X_1, X_2, \ldots, X_n\) de una distribución normal es el producto de las funciones de densidad de cada observación:

\[
L(\mu, \sigma^2; X) = \prod_{i=1}^n f(X_i; \mu, \sigma^2).
\]

Sustituyendo la PDF de la normal:

\[
L(\mu, \sigma^2; X) = \prod_{i=1}^n \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(X_i - \mu)^2}{2\sigma^2}}.
\]

---

### Logaritmo de la Verosimilitud

El logaritmo de la verosimilitud (log-verosimilitud) es más fácil de manipular matemáticamente. Para la distribución normal, es:

\[
\log L(\mu, \sigma^2; X) = -\frac{n}{2} \log(2\pi\sigma^2) - \frac{1}{2\sigma^2} \sum_{i=1}^n (X_i - \mu)^2.
\]

---

### Derivadas del Logaritmo de la Verosimilitud

Para calcular la **información de Fisher**, necesitamos las derivadas del logaritmo de la verosimilitud con respecto a los parámetros \(\mu\) y \(\sigma^2\).

#### Derivada con respecto a \(\mu\):

\[
\frac{\partial \log L(\mu, \sigma^2; X)}{\partial \mu} = \frac{1}{\sigma^2} \sum_{i=1}^n (X_i - \mu).
\]

#### Derivada con respecto a \(\sigma^2\):

\[
\frac{\partial \log L(\mu, \sigma^2; X)}{\partial \sigma^2} = -\frac{n}{2\sigma^2} + \frac{1}{2\sigma^4} \sum_{i=1}^n (X_i - \mu)^2.
\]

---

### Información de Fisher

La **información de Fisher** se define como la esperanza de la segunda derivada del logaritmo de la verosimilitud (o la varianza de la primera derivada). Para la distribución normal, la información de Fisher se calcula para cada parámetro.

#### Información de Fisher para \(\mu\):

\[
I(\mu) = -\mathbb{E}\left[\frac{\partial^2 \log L(\mu, \sigma^2; X)}{\partial \mu^2}\right].
\]

Calculamos la segunda derivada con respecto a \(\mu\):

\[
\frac{\partial^2 \log L(\mu, \sigma^2; X)}{\partial \mu^2} = -\frac{n}{\sigma^2}.
\]

Por lo tanto:

\[
I(\mu) = \frac{n}{\sigma^2}.
\]

#### Información de Fisher para \(\sigma^2\):

\[
I(\sigma^2) = -\mathbb{E}\left[\frac{\partial^2 \log L(\mu, \sigma^2; X)}{\partial (\sigma^2)^2}\right].
\]

Calculamos la segunda derivada con respecto a \(\sigma^2\):

\[
\frac{\partial^2 \log L(\mu, \sigma^2; X)}{\partial (\sigma^2)^2} = \frac{n}{2\sigma^4} - \frac{1}{\sigma^6} \sum_{i=1}^n (X_i - \mu)^2.
\]

Tomando la esperanza:

\[
I(\sigma^2) = \frac{n}{2\sigma^4}.
\]

---

### Cota de Cramér-Rao

La **Cota de Cramér-Rao** para la varianza de cualquier estimador insesgado \(\hat{\theta}\) es:

\[
\mathrm{Var}(\hat{\theta}) \geq \frac{1}{I(\theta)}.
\]

#### Para \(\mu\):

\[
\mathrm{Var}(\hat{\mu}) \geq \frac{1}{I(\mu)} = \frac{\sigma^2}{n}.
\]

#### Para \(\sigma^2\):

\[
\mathrm{Var}(\hat{\sigma}^2) \geq \frac{1}{I(\sigma^2)} = \frac{2\sigma^4}{n}.
\]

---

### Estimadores Eficientes

1. **Para \(\mu\)**: La media muestral \(\hat{\mu} = \frac{1}{n} \sum_{i=1}^n X_i\) es un estimador insesgado de \(\mu\), y su varianza es \(\frac{\sigma^2}{n}\), que alcanza la CCR. Por lo tanto, \(\hat{\mu}\) es **eficiente**.
2. **Para \(\sigma^2\)**: El estimador de máxima verosimilitud de \(\sigma^2\) es \(\hat{\sigma}^2 = \frac{1}{n} \sum_{i=1}^n (X_i - \bar{X})^2\). Sin embargo, este estimador no alcanza la CCR porque es sesgado. Un estimador insesgado común es \(\hat{\sigma}^2_{\text{insesgado}} = \frac{1}{n-1} \sum_{i=1}^n (X_i - \bar{X})^2\), pero su varianza no alcanza la CCR.

---

### Resumen

- En una distribución **normal**, la **función de densidad de probabilidad (PDF)** reemplaza a la función de probabilidad usada en distribuciones discretas.
- La **función de verosimilitud** se construye como el producto de las PDFs de las observaciones.
- La **información de Fisher** se calcula a partir de las derivadas del logaritmo de la verosimilitud.
- La **Cota de Cramér-Rao** proporciona una cota inferior para la varianza de los estimadores insesgados. En el caso de la media \(\mu\), el estimador de máxima verosimilitud es eficiente, pero para \(\sigma^2\), no siempre se alcanza la CCR.

Las **Cotas de Cramér-Rao (CCR)** más fáciles de calcular son aquellas en las que la **función de verosimilitud** y la **información de Fisher** tienen formas matemáticas simples. Esto ocurre en distribuciones que cumplen ciertas propiedades de regularidad y cuyas derivadas son fáciles de calcular. A continuación, te presento algunos casos donde el cálculo de la CCR es particularmente sencillo:

---

### 1. **Distribución Normal (Media \(\mu\) con varianza \(\sigma^2\) conocida)**
- **Parámetro**: \(\mu\) (media).
- **Función de verosimilitud**:
  \[
  L(\mu; X) = \prod_{i=1}^n \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(X_i - \mu)^2}{2\sigma^2}}.
  \]
- **Log-verosimilitud**:
  \[
  \log L(\mu; X) = -\frac{n}{2} \log(2\pi\sigma^2) - \frac{1}{2\sigma^2} \sum_{i=1}^n (X_i - \mu)^2.
  \]
- **Derivada del logaritmo**:
  \[
  \frac{\partial \log L(\mu; X)}{\partial \mu} = \frac{1}{\sigma^2} \sum_{i=1}^n (X_i - \mu).
  \]
- **Información de Fisher**:
  \[
  I(\mu) = \frac{n}{\sigma^2}.
  \]
- **Cota de Cramér-Rao**:
  \[
  \mathrm{Var}(\hat{\mu}) \geq \frac{\sigma^2}{n}.
  \]

**Razón de simplicidad**: La función de verosimilitud y sus derivadas son fáciles de calcular, y la información de Fisher tiene una forma cerrada y sencilla.

---

### 2. **Distribución Poisson (\(\lambda\))**
- **Parámetro**: \(\lambda\) (tasa de ocurrencia).
- **Función de verosimilitud**:
  \[
  L(\lambda; X) = \prod_{i=1}^n \frac{e^{-\lambda} \lambda^{X_i}}{X_i!}.
  \]
- **Log-verosimilitud**:
  \[
  \log L(\lambda; X) = -n\lambda + \left( \sum_{i=1}^n X_i \right) \log \lambda - \sum_{i=1}^n \log(X_i!).
  \]
- **Derivada del logaritmo**:
  \[
  \frac{\partial \log L(\lambda; X)}{\partial \lambda} = -n + \frac{\sum_{i=1}^n X_i}{\lambda}.
  \]
- **Información de Fisher**:
  \[
  I(\lambda) = \frac{n}{\lambda}.
  \]
- **Cota de Cramér-Rao**:
  \[
  \mathrm{Var}(\hat{\lambda}) \geq \frac{\lambda}{n}.
  \]

**Razón de simplicidad**: La función de verosimilitud y sus derivadas son simples, y la información de Fisher tiene una forma cerrada.

---

### 3. **Distribución Exponencial (\(\lambda\))**
- **Parámetro**: \(\lambda\) (tasa de decaimiento).
- **Función de verosimilitud**:
  \[
  L(\lambda; X) = \prod_{i=1}^n \lambda e^{-\lambda X_i}.
  \]
- **Log-verosimilitud**:
  \[
  \log L(\lambda; X) = n \log \lambda - \lambda \sum_{i=1}^n X_i.
  \]
- **Derivada del logaritmo**:
  \[
  \frac{\partial \log L(\lambda; X)}{\partial \lambda} = \frac{n}{\lambda} - \sum_{i=1}^n X_i.
  \]
- **Información de Fisher**:
  \[
  I(\lambda) = \frac{n}{\lambda^2}.
  \]
- **Cota de Cramér-Rao**:
  \[
  \mathrm{Var}(\hat{\lambda}) \geq \frac{\lambda^2}{n}.
  \]

**Razón de simplicidad**: La función de verosimilitud y sus derivadas son muy simples, y la información de Fisher tiene una forma cerrada.

---

### 4. **Distribución Bernoulli (\(p\))**
- **Parámetro**: \(p\) (probabilidad de éxito).
- **Función de verosimilitud**:
  \[
  L(p; X) = \prod_{i=1}^n p^{X_i} (1-p)^{1-X_i}.
  \]
- **Log-verosimilitud**:
  \[
  \log L(p; X) = \left( \sum_{i=1}^n X_i \right) \log p + \left( n - \sum_{i=1}^n X_i \right) \log(1-p).
  \]
- **Derivada del logaritmo**:
  \[
  \frac{\partial \log L(p; X)}{\partial p} = \frac{\sum_{i=1}^n X_i}{p} - \frac{n - \sum_{i=1}^n X_i}{1-p}.
  \]
- **Información de Fisher**:
  \[
  I(p) = \frac{n}{p(1-p)}.
  \]
- **Cota de Cramér-Rao**:
  \[
  \mathrm{Var}(\hat{p}) \geq \frac{p(1-p)}{n}.
  \]

**Razón de simplicidad**: La función de verosimilitud y sus derivadas son sencillas, y la información de Fisher tiene una forma cerrada.

---

### 5. **Distribución Uniforme (\(U(0, \theta)\))**
- **Parámetro**: \(\theta\) (límite superior).
- **Función de verosimilitud**:
  \[
  L(\theta; X) = \prod_{i=1}^n \frac{1}{\theta} \mathbb{I}(0 \leq X_i \leq \theta).
  \]
- **Log-verosimilitud**:
  \[
  \log L(\theta; X) = -n \log \theta \quad \text{(si } 0 \leq X_i \leq \theta \text{ para todo } i\text{)}.
  \]
- **Derivada del logaritmo**:
  \[
  \frac{\partial \log L(\theta; X)}{\partial \theta} = -\frac{n}{\theta}.
  \]
- **Información de Fisher**:
  \[
  I(\theta) = \frac{n}{\theta^2}.
  \]
- **Cota de Cramér-Rao**:
  \[
  \mathrm{Var}(\hat{\theta}) \geq \frac{\theta^2}{n}.
  \]

**Razón de simplicidad**: La función de verosimilitud y sus derivadas son muy simples, y la información de Fisher tiene una forma cerrada.

---

### Resumen

Las **Cotas de Cramér-Rao** más fáciles de calcular son aquellas en las que:
1. La **función de verosimilitud** tiene una forma matemática simple.
2. Las **derivadas del logaritmo de la verosimilitud** son fáciles de calcular.
3. La **información de Fisher** tiene una expresión cerrada y sencilla.

Los ejemplos más simples incluyen distribuciones como la **normal** (para \(\mu\)), **Poisson**, **exponencial**, **Bernoulli** y **uniforme**. Estas distribuciones son ideales para entender y aplicar la CCR debido a su simplicidad matemática. 

Aquí tienes una lista de las **funciones de probabilidad** (para distribuciones discretas) y **funciones de densidad de probabilidad** (para distribuciones continuas) de algunas de las distribuciones más conocidas. Estas funciones son la base para construir las **funciones de verosimilitud** en problemas de estimación estadística.

---

### 1. **Distribución Normal (Gaussiana)**
- **Tipo**: Continua.
- **Parámetros**: Media \(\mu\), varianza \(\sigma^2\).
- **Función de densidad de probabilidad (PDF)**:
  \[
  f(x; \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(x - \mu)^2}{2\sigma^2}}.
  \]

---

### 2. **Distribución Poisson**
- **Tipo**: Discreta.
- **Parámetro**: Tasa de ocurrencia \(\lambda\).
- **Función de probabilidad**:
  \[
  P(X = x; \lambda) = \frac{e^{-\lambda} \lambda^x}{x!}, \quad x = 0, 1, 2, \ldots.
  \]

---

### 3. **Distribución Binomial**
- **Tipo**: Discreta.
- **Parámetros**: Número de ensayos \(n\), probabilidad de éxito \(p\).
- **Función de probabilidad**:
  \[
  P(X = x; n, p) = \binom{n}{x} p^x (1-p)^{n-x}, \quad x = 0, 1, 2, \ldots, n.
  \]

---

### 4. **Distribución Bernoulli**
- **Tipo**: Discreta.
- **Parámetro**: Probabilidad de éxito \(p\).
- **Función de probabilidad**:
  \[
  P(X = x; p) = p^x (1-p)^{1-x}, \quad x = 0, 1.
  \]

---

### 5. **Distribución Exponencial**
- **Tipo**: Continua.
- **Parámetro**: Tasa de decaimiento \(\lambda\).
- **Función de densidad de probabilidad (PDF)**:
  \[
  f(x; \lambda) = \lambda e^{-\lambda x}, \quad x \geq 0.
  \]

---

### 6. **Distribución Uniforme Continua**
- **Tipo**: Continua.
- **Parámetros**: Límites \(a\) y \(b\).
- **Función de densidad de probabilidad (PDF)**:
  \[
  f(x; a, b) = \frac{1}{b - a}, \quad a \leq x \leq b.
  \]

---

### 7. **Distribución Gamma**
- **Tipo**: Continua.
- **Parámetros**: Forma \(k\), escala \(\theta\).
- **Función de densidad de probabilidad (PDF)**:
  \[
  f(x; k, \theta) = \frac{x^{k-1} e^{-x/\theta}}{\theta^k \Gamma(k)}, \quad x > 0.
  \]
  Donde \(\Gamma(k)\) es la función gamma.

---

### 8. **Distribución Beta**
- **Tipo**: Continua.
- **Parámetros**: Formas \(\alpha\) y \(\beta\).
- **Función de densidad de probabilidad (PDF)**:
  \[
  f(x; \alpha, \beta) = \frac{x^{\alpha-1} (1-x)^{\beta-1}}{B(\alpha, \beta)}, \quad 0 \leq x \leq 1.
  \]
  Donde \(B(\alpha, \beta)\) es la función beta.

---

### 9. **Distribución Geométrica**
- **Tipo**: Discreta.
- **Parámetro**: Probabilidad de éxito \(p\).
- **Función de probabilidad**:
  \[
  P(X = x; p) = (1-p)^{x-1} p, \quad x = 1, 2, 3, \ldots.
  \]

---

### 10. **Distribución Uniforme Discreta**
- **Tipo**: Discreta.
- **Parámetros**: Límites \(a\) y \(b\) (enteros).
- **Función de probabilidad**:
  \[
  P(X = x; a, b) = \frac{1}{b - a + 1}, \quad x = a, a+1, \ldots, b.
  \]

---

### 11. **Distribución Chi-Cuadrado (\(\chi^2\))**
- **Tipo**: Continua.
- **Parámetro**: Grados de libertad \(k\).
- **Función de densidad de probabilidad (PDF)**:
  \[
  f(x; k) = \frac{x^{k/2-1} e^{-x/2}}{2^{k/2} \Gamma(k/2)}, \quad x > 0.
  \]

---

### 12. **Distribución t de Student**
- **Tipo**: Continua.
- **Parámetro**: Grados de libertad \(\nu\).
- **Función de densidad de probabilidad (PDF)**:
  \[
  f(x; \nu) = \frac{\Gamma\left(\frac{\nu+1}{2}\right)}{\sqrt{\nu\pi} \Gamma\left(\frac{\nu}{2}\right)} \left(1 + \frac{x^2}{\nu}\right)^{-\frac{\nu+1}{2}}.
  \]

---

### 13. **Distribución Weibull**
- **Tipo**: Continua.
- **Parámetros**: Escala \(\lambda\), forma \(k\).
- **Función de densidad de probabilidad (PDF)**:
  \[
  f(x; \lambda, k) = \frac{k}{\lambda} \left(\frac{x}{\lambda}\right)^{k-1} e^{-(x/\lambda)^k}, \quad x \geq 0.
  \]

---

### 14. **Distribución Log-Normal**
- **Tipo**: Continua.
- **Parámetros**: Media \(\mu\), varianza \(\sigma^2\) (en escala logarítmica).
- **Función de densidad de probabilidad (PDF)**:
  \[
  f(x; \mu, \sigma^2) = \frac{1}{x \sqrt{2\pi\sigma^2}} e^{-\frac{(\ln x - \mu)^2}{2\sigma^2}}, \quad x > 0.
  \]

---

### 15. **Distribución Multinomial**
- **Tipo**: Discreta (generalización de la binomial).
- **Parámetros**: Número de ensayos \(n\), probabilidades \(p_1, p_2, \ldots, p_k\).
- **Función de probabilidad**:
  \[
  P(X_1 = x_1, X_2 = x_2, \ldots, X_k = x_k; n, p_1, p_2, \ldots, p_k) = \frac{n!}{x_1! x_2! \cdots x_k!} p_1^{x_1} p_2^{x_2} \cdots p_k^{x_k}.
  \]

---

### ¿Cómo se construye la función de verosimilitud?

La **función de verosimilitud** se construye como el producto de las funciones de probabilidad (o densidad) para cada observación en una muestra aleatoria \(X_1, X_2, \ldots, X_n\):

\[
L(\theta; X) = \prod_{i=1}^n f(X_i; \theta),
\]

donde \(\theta\) es el parámetro (o vector de parámetros) a estimar.

---

### Ejemplo: Verosimilitud para una distribución Normal

Para una muestra \(X_1, X_2, \ldots, X_n\) de una distribución normal \(\mathcal{N}(\mu, \sigma^2)\), la función de verosimilitud es:

\[
L(\mu, \sigma^2; X) = \prod_{i=1}^n \frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(X_i - \mu)^2}{2\sigma^2}}.
\]

---

### Conclusión

Esta lista cubre las distribuciones más comunes y sus funciones de probabilidad o densidad. Con estas funciones, puedes construir las **funciones de verosimilitud** necesarias para estimar parámetros usando métodos como la **máxima verosimilitud** o calcular la **Cota de Cramér-Rao**.



