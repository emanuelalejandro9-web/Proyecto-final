[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=emanuelalejandro9-web/Proyecto-final)
# Proyecto Final — Modelado matemático mediante regresión simbólica de la fermentación láctica discontinua por *Lactobacillus plantarum*

Repositorio académico de la asignatura **Modelado Matemático**, correspondiente a la **Maestría en Ciencias de la Ingeniería** del Tecnológico Nacional de México / Instituto Tecnológico de Tijuana. El proyecto integra preprocesamiento de series temporales experimentales, descubrimiento estructural mediante regresión simbólica en **Eureqa**, estimación de parámetros por regresión no lineal en **MATLAB** (`fitnlm`), análisis cualitativo de sistemas dinámicos no lineales (equilibrios simbólicos, matriz Jacobiana y estabilidad local) y documentación científica en $\LaTeX$.

El caso de estudio modela un bioproceso de **fermentación láctica en cultivo discontinuo (*batch*)** mediado por la bacteria ácido-láctica facultativa ***Lactobacillus plantarum***, describiendo la dinámica acoplada entre la biomasa bacteriana $x(t)$, el sustrato limitante de carbono (glucosa) $y(t)$ y la acumulación extracelular de ácido láctico $z(t)$ en un horizonte temporal de $t \in [0, 26]\text{ días}$.

**Docente:** Dr. Paul Antonio Valle Trujillo

**Departamento:** Ingeniería Eléctrica y Electrónica

**Institución:** Tecnológico Nacional de México / Instituto Tecnológico de Tijuana

**Asignatura:** Modelado Matemático

**Programa:** Maestría en Ciencias de la Ingeniería

**Alumno:** Flores Gonzalez Emmanuel Alejandro. M26210085. m26210085@tectijuana.edu.mx

## Contenido

 1. [Resumen](#resumen)

 2. [Objetivos](#objetivos)

 3. [Fuente, conjunto de datos asignados y preprocesamiento](#datos)

 4. [Modelo matemático](#modelo)

 5. [Análisis matemático y plausibilidad biológica](#analisis)

 6. [Estimación de parámetros](#estimacion)

 7. [Métodos numéricos y análisis de estabilidad](#metodos)

 8. [Flujo de trabajo computacional](#flujo)

 9. [Secciones del cuaderno MATLAB y reporte científico](#actividades)

10. [Funciones auxiliares](#funciones)

11. [Estructura del repositorio](#estructura)

12. [Requisitos](#requisitos)

13. [Reproducibilidad](#reproducibilidad)

14. [Referencias](#referencias)

## Resumen

Este proyecto aborda un problema inverso de modelado dinámico en bioprocesos a partir de series temporales experimentales preprocesadas (suavizadas y normalizadas en el dominio $[0, 1]$). En una primera etapa, la estructura algebraica de un sistema de tres ecuaciones diferenciales ordinarias (EDO) no lineales acopladas se descubre mediante **regresión simbólica evolutiva** en el software **Eureqa**, obteniendo un modelo parametrizado por diez coeficientes cinéticos ($\rho_1, \dots, \rho_{10}$).

En una segunda etapa, los valores iniciales descubiertos por Eureqa (`p0`) se refinan mediante **regresión no lineal por mínimos cuadrados** utilizando la función `fitnlm` de MATLAB (`par`), acoplada a la integración numérica del sistema mediante el **método de Heun**. Posteriormente, se analiza el comportamiento asintótico con **Runge–Kutta de cuarto orden**, se calculan los **puntos de equilibrio** (simbólicos y numéricos), se construye la **matriz Jacobiana** y se determina la estabilidad local a partir de sus eigenvalores. Finalmente, el análisis matemático y biológico riguroso se documenta en un artículo académico en $\LaTeX$ (`main.tex` / `analisis_fermentacion_lactica.pdf`).

**Palabras clave:** ácido láctico; ecuaciones diferenciales ordinarias; estabilidad local; estimación de parámetros; Eureqa; *Lactobacillus plantarum*; MATLAB; matriz Jacobiana; regresión no lineal; regresión simbólica.

[Volver al contenido](#contenido)

## Objetivos

### Objetivo general

Identificar, parametrizar, simular y analizar crítica y matemáticamente un sistema de ecuaciones diferenciales ordinarias no lineales para describir la dinámica acoplada de biomasa, sustrato y producto en una fermentación láctica discontinua mediada por *Lactobacillus plantarum*.

### Objetivos específicos

* Organizar y preprocesar las series temporales experimentales asignadas ($14$ registros muestreados cada $2\text{ días}$ en $t \in [0, 26]\text{ d}$) mediante suavizado y normalización en el dominio $[0, 1]$.

* Formular el sistema de tres EDO no lineales obtenido mediante regresión simbólica en Eureqa.

* Refinar los diez parámetros del modelo ($\rho_1, \dots, \rho_{10}$) mediante regresión no lineal con `fitnlm` y calcular sus estadísticos (`SE`, `MoE`, `CI95`, valor $p$) y criterios de bondad de ajuste ($R^2$ ajustada, `RSS` y `AICc`).

* Realizar el análisis dimensional y demostrar la invarianza positiva (no negatividad) del sistema en el primer octante $\mathbb{R}_{+,0}^3$.

* Calcular los puntos de equilibrio simbólicos y numéricos, obtener la matriz Jacobiana y clasificar la estabilidad local del sistema.

* Contrastar cualitativamente las trayectorias simuladas frente a los datos suavizados y normalizados (`modelo1_fit_norm.pdf`).

* Clasificar los términos y parámetros en mecanísticos, fenomenológicos e hipotéticos en un reporte científico redactado en $\LaTeX$.

[Volver al contenido](#contenido)

## Fuente, conjunto de datos asignados y preprocesamiento

### 1. Datos experimentales originales asignados (`data.xlsx`)

El conjunto de datos experimentales asignado para el desarrollo del proyecto consta de $N = 14$ registros temporales muestreados cada $2\text{ días}$ en el horizonte $t \in [0, 26]\text{ días}$ para las tres variables macroscópicas del cultivo discontinuo (*batch*).

| Muestra | Tiempo $t$ ($\text{d}$) | Biomasa cruda $x_{\text{raw}}$ ($\text{g}\cdot\text{L}^{-1}$) | Glucosa cruda $y_{\text{raw}}$ ($\text{g}\cdot\text{L}^{-1}$) | Ácido láctico crudo $z_{\text{raw}}$ ($\text{g}\cdot\text{L}^{-1}$) |
|:---:|:---:|:---:|:---:|:---:|
| $1$ | $0$ | $0.420533$ | $20.069390$ | $0.037886$ |
| $2$ | $2$ | $0.583203$ | $16.915160$ | $1.738690$ |
| $3$ | $4$ | $0.673575$ | $15.575510$ | $1.947185$ |
| $4$ | $6$ | $0.926618$ | $15.959070$ | $1.655022$ |
| $5$ | $8$ | $1.511025$ | $14.222200$ | $3.140568$ |
| $6$ | $10$ | $1.944813$ | $7.611990$ | $2.070272$ |
| $7$ | $12$ | $3.059405$ | $1.271005$ | $7.102734$ |
| $8$ | $14$ | $3.517291$ | $2.107941$ | $9.425736$ |
| $9$ | $16$ | $3.896855$ | $0.455835$ | $9.792099$ |
| $10$ | $18$ | $4.023376$ | $0.274348$ | $7.972073$ |
| $11$ | $20$ | $4.107724$ | $0.238796$ | $7.769549$ |
| $12$ | $22$ | $4.053500$ | $0.199843$ | $7.258574$ |
| $13$ | $24$ | $3.975178$ | $0.299857$ | $7.444364$ |
| $14$ | $26$ | $4.077600$ | $0.257473$ | $8.472672$ |

### 2. Configuraciones evaluadas y conjunto seleccionado para el modelado

A partir de los registros originales en `data.xlsx`, el cuaderno computacional genera cuatro variantes del conjunto de datos exportables hacia Eureqa:

| Configuración | Suavizado | Normalización | Archivo generado | Selección para el modelo |
|---|:---:|:---:|---|:---:|
| Datos crudos | No | No | `eureqa_crudos.csv` | Exploratorio |
| Datos suavizados | Sí | No | `eureqa_suavizados.csv` | Exploratorio |
| Datos normalizados | No | Sí | `eureqa_normalizados.csv` | Exploratorio |
| **Datos suavizados y normalizados** | **Sí** | **Sí** | **`eureqa_suavnorm.csv`** | **Seleccionado (Principal)** |

**Criterio de selección:** Se seleccionó la serie **suavizada y normalizada (`eureqa_suavnorm.csv`)** tanto para el descubrimiento de ecuaciones en Eureqa como para el refinamiento de parámetros con `fitnlm` en MATLAB. Esta transformación atenúa el ruido experimental de muestreo mediante `smoothdata` y escala las tres variables al dominio adimensional $[0, 1]$ dividiendo cada serie suavizada entre su valor máximo observado ($x_{\max} = 4.0789$, $y_{\max} = 17.3095$, $z_{\max} = 8.4979$):

```matlab
xs = smoothdata(x);
ys = smoothdata(y);
zs = smoothdata(z);

xsn = xs ./ max(xs);
ysn = ys ./ max(ys);
zsn = zs ./ max(zs);
```

### 3. Tabla de datos seleccionados (suavizados y normalizados en $[0, 1]$)

A continuación se presentan los $14$ registros preprocesados (`eureqa_suavnorm.csv`) empleados directamente en el ajuste del **Modelo 1**:

| Muestra | Tiempo $t$ ($\text{d}$) | Biomasa $x_{sn}(t)$ (adim.) | Glucosa $y_{sn}(t)$ (adim.) | Ácido láctico $z_{sn}(t)$ (adim.) |
|:---:|:---:|:---:|:---:|:---:|
| $1$ | $0$ | $0.1606$ | $1.0000$ | $0.1520$ |
| $2$ | $2$ | $0.2007$ | $0.9163$ | $0.1714$ |
| $3$ | $4$ | $0.2899$ | $0.8805$ | $0.2414$ |
| $4$ | $6$ | $0.4357$ | $0.7647$ | $0.2683$ |
| $5$ | $8$ | $0.6075$ | $0.5469$ | $0.4408$ |
| $6$ | $10$ | $0.7495$ | $0.2995$ | $0.6423$ |
| $7$ | $12$ | $0.8706$ | $0.1329$ | $0.8342$ |
| $8$ | $14$ | $0.9462$ | $0.0680$ | $0.9644$ |
| $9$ | $16$ | $0.9852$ | $0.0329$ | $1.0000$ |
| $10$ | $18$ | $0.9963$ | $0.0156$ | $0.9675$ |
| $11$ | $20$ | $0.9951$ | $0.0144$ | $0.9125$ |
| $12$ | $22$ | $0.9935$ | $0.0146$ | $0.8920$ |
| $13$ | $24$ | $0.9923$ | $0.0147$ | $0.9036$ |
| $14$ | $26$ | $1.0000$ | $0.0149$ | $0.9366$ |

### Variables de estado y condiciones iniciales

| Variable | Significado biológico | Escala original | Escala del modelo | Condición inicial ($t=0$) |
|---|---|---|:---:|:---:|
| $x(t)$ | Densidad de biomasa bacteriana (*Lactobacillus plantarum*) | $\text{g}\cdot\text{L}^{-1}$ | Adimensional $[0, 1]$ | $x(0) = 0.1606$ |
| $y(t)$ | Concentración de sustrato limitante de carbono (glucosa) | $\text{g}\cdot\text{L}^{-1}$ | Adimensional $[0, 1]$ | $y(0) = 1.0000$ |
| $z(t)$ | Concentración de metabolito extracelular (ácido láctico) | $\text{g}\cdot\text{L}^{-1}$ | Adimensional $[0, 1]$ | $z(0) = 0.1520$ |

**Figura 1.** Comparación entre las series temporales suavizadas y normalizadas ($x_{sn}(t)$, $y_{sn}(t)$, $z_{sn}(t)$) y las trayectorias continuas integradas del modelo ajustado en el intervalo $t \in [0, 26]\text{ días}$ (`modelo1_fit_norm.pdf`).

[Volver al contenido](#contenido)

## Modelo matemático

El sistema de ecuaciones diferenciales ordinarias no lineales identificado mediante regresión simbólica en Eureqa y parametrizado en MATLAB se formula como:

$$
\frac{dx}{dt} = \rho_{1}x - \rho_{2}x^{2} - \rho_{3}xyz - \rho_{4}xy^{2},
$$

$$
\frac{dy}{dt} = \rho_{5}y + \rho_{6}xy - xy^{2} - \rho_{7}xyz^{3},
$$

$$
\frac{dz}{dt} = \rho_{8}xyz - \rho_{9}z - \rho_{10}yz^{2},
$$

sujeto a las condiciones iniciales normalizadas en $t = 0\text{ d}$:

$$
x(0) = 0.1606, \qquad y(0) = 1.0000, \qquad z(0) = 0.1520.
$$

En forma vectorial compacta:

$$
\dot{\mathbf{X}} = \mathbf{F}(\mathbf{X}; \boldsymbol{\rho}), \qquad \mathbf{X} = \begin{bmatrix} x & y & z \end{bmatrix}^{T}, \qquad \boldsymbol{\rho} = \begin{bmatrix} \rho_1 & \rho_2 & \dots & \rho_{10} \end{bmatrix}^{T}.
$$

[Volver al contenido](#contenido)

## Análisis matemático y plausibilidad biológica

### 1. Consistencia dimensional

Dado que las variables de estado $x(t)$, $y(t)$ y $z(t)$ están normalizadas (adimensionales) y el tiempo $t$ se mide en días ($\text{d}$), todo monomio $[x^a y^b z^c]$ es adimensional. Para garantizar homogeneidad dimensional con las derivadas temporales $\left[\frac{dx}{dt}\right] = \left[\frac{dy}{dt}\right] = \left[\frac{dz}{dt}\right] = \text{d}^{-1}$, los diez parámetros $\rho_1, \dots, \rho_{10}$ (así como el coeficiente unitario fijado estructuralmente en $-xy^2$) poseen unidades de $\text{d}^{-1}$.

### 2. Positividad e invarianza del primer octante

Cada ecuación diferencial es factorizable respecto a su propia variable de estado:

$$
\left.\dot{x}\right|_{x=0} = 0, \qquad \left.\dot{y}\right|_{y=0} = 0, \qquad \left.\dot{z}\right|_{z=0} = 0.
$$

En consecuencia, los planos coordenados $x=0$, $y=0$ y $z=0$ constituyen variedades invariantes del campo vectorial polinómico, garantizando que el dominio

```math
\mathbb{R}_{+,0}^{3}
=
\left\{
(x,y,z)\in\mathbb{R}^{3}
\mid
x\geq 0,\; y\geq 0,\; z\geq 0
\right\}
```

sea positivamente invariante y que toda trayectoria iniciada con $x(0), y(0), z(0) > 0$ permanezca estrictamente positiva.

### 3. Clasificación estructural y limitaciones fisiológicas

* **Ecuación de biomasa ($\frac{dx}{dt}$):** Combina un crecimiento logístico clásico ($+\rho_1 x - \rho_2 x^2$) con términos cruzados de frenado ($-\rho_3 xyz$ asociado a la inhibición por acidificación debida al producto y $-\rho_4 xy^2$ como artefacto fenomenológico que modula la curvatura inicial).

* **Ecuación de glucosa ($\frac{dy}{dt}$):** Los términos $-xy^2$ y $-\rho_7 xyz^3$ capturan el agotamiento acelerado de sustrato durante la fase activa; en contraste, los términos positivos $+\rho_5 y$ y $+\rho_6 xy$ representan artefactos empíricos de compensación numérica sin sustento mecanístico, pues en un reactor *batch* cerrado no existe generación espontánea de glucosa.

* **Ecuación de ácido láctico ($\frac{dz}{dt}$):** El término $+\rho_8 xyz$ acopla la síntesis del metabolito a la biomasa activa y disponibilidad de sustrato, mientras que $-\rho_9 z$ y $-\rho_{10} yz^2$ describen la saturación y una posible reasimilación oxidativa lenta tras el agotamiento de la glucosa ($t > 18\text{ d}$). Por su estructura factorizada en $z$, el modelo requiere $z(0) > 0$ para iniciar la fermentación.

[Volver al contenido](#contenido)

## Estimación de parámetros

Los diez parámetros del sistema se estiman mediante **regresión no lineal por mínimos cuadrados** con `fitnlm` en MATLAB, partiendo del vector inicial identificado en Eureqa (`p0`) y apilando las series temporales suavizadas y normalizadas de las tres variables de estado:

```matlab
p0 = [0.4437; 0.4409; 0.1274; 0.2455; 0.1485; 0.038; 0.5616; 1.4668; 0.0290; 0.7642];
mdl = fitmodel(t, xsn, ysn, zsn, p0, true);
par = table2array(mdl.Coefficients(:,1));
```

### Tabla de parámetros estimados y clasificación técnica

| Parámetro | Valor Eureqa (`p0`) | Valor MATLAB (`par`) | Unidades | Clasificación | Interpretación biológica / matemática |
|:---:|:---:|:---:|:---:|---|---|
| $\rho_{1}$ | $0.4437$ | $1.4111$ | $\text{d}^{-1}$ | Mecanística | Tasa específica intrínseca de crecimiento celular de *L. plantarum* |
| $\rho_{2}$ | $0.4409$ | $1.4159$ | $\text{d}^{-1}$ | Mecanística | Coeficiente de auto-inhibición intraespecífica (capacidad de carga) |
| $\rho_{3}$ | $0.1274$ | $1.1039$ | $\text{d}^{-1}$ | Hipotética / Fenomenológica | Inhibición del crecimiento asociada a la acumulación de ácido láctico |
| $\rho_{4}$ | $0.2455$ | $0.9517$ | $\text{d}^{-1}$ | Fenomenológica (artefacto) | Modulación empírica de la curvatura inicial de la biomasa |
| $\rho_{5}$ | $0.1485$ | $0.1239$ | $\text{d}^{-1}$ | Fenomenológica (artefacto) | Compensación lineal empírica sin sustento físico en reactor cerrado |
| $\rho_{6}$ | $0.0380$ | $0.1287$ | $\text{d}^{-1}$ | Fenomenológica (artefacto) | Ajuste bilineal de pendiente en el consumo de sustrato |
| $\rho_{7}$ | $0.5616$ | $0.7130$ | $\text{d}^{-1}$ | Fenomenológica | Consumo acelerado de glucosa durante la fase exponencial tardía |
| $\rho_{8}$ | $1.4668$ | $1.1143$ | $\text{d}^{-1}$ | Fenomenológica / Mecanística | Tasa cinética de síntesis de ácido láctico acoplada a biomasa y sustrato |
| $\rho_{9}$ | $0.0290$ | $0.0228$ | $\text{d}^{-1}$ | Hipotética | Decaimiento o reasimilación oxidativa basal del ácido láctico |
| $\rho_{10}$ | $0.7642$ | $0.4675$ | $\text{d}^{-1}$ | Fenomenológica / Hipotética | Retroalimentación negativa y saturación de producto |

*(Nota: El término* $-xy^{2}$ *en* $\frac{dy}{dt}$ *posee un coeficiente unitario fijo igual a* $1\text{ d}^{-1}$ *identificado estructuralmente por Eureqa).*

[Volver al contenido](#contenido)

## Métodos numéricos y análisis de estabilidad

### Integración numérica (Heun y Runge–Kutta de 4.º orden)

Durante la optimización en `fitnlm`, el sistema de tres EDO se integra con paso fijo `dt = 1e-2` mediante el **método de Heun** (predictor–corrector). Para el estudio asintótico en $t \in [0, 500]\text{ d}$ (`Runge-Kutta_equilibrium.pdf`), se implementa **Runge–Kutta clásico de cuarto orden (RK4)** con paso `dt = 1e-3`:

```matlab
[t_eq, x_eq, y_eq, z_eq] = odesolver_M1('Runge-Kutta', f0, par, 500, 1e-3);
plotEDOs(t_eq, x_eq, y_eq, z_eq);
```

### Equilibrios simbólicos, matriz Jacobiana y estabilidad local

Utilizando Symbolic Math Toolbox (`syms`, `solve` y `jacobian`), se determinan las variedades de equilibrio de frontera ($E_1 = (0,0,0)$, $E_2 = (\rho_1/\rho_2, 0, 0)$ y equilibrios sobre $z=0$) así como los equilibrios interiores no negativos en $\mathbb{R}_{+,0}^3$, evaluando la matriz Jacobiana $J(x^*, y^*, z^*)$ y sus valores propios $(\lambda_1, \lambda_2, \lambda_3)$ mediante `equilibria_M1(par)` y `plotCCI`:

```matlab
J = jacobian([f1, f2, f3], [x, y, z]);
[E, lambda] = equilibria_M1(par);
plotCCI(t_eq, x_eq, y_eq, z_eq, E);
```

[Volver al contenido](#contenido)

## Flujo de trabajo computacional

```mermaid
flowchart LR
    A[Datos experimentales data.xlsx] --> B[Preprocesamiento en MATLAB]
    B --> C1[eureqa_crudos.csv]
    B --> C2[eureqa_suavizados.csv]
    B --> C3[eureqa_normalizados.csv]
    B --> C4[eureqa_suavnorm.csv]
    C4 --> D[Regresión simbólica en Eureqa]
    D --> E[Sistema de 3 EDO y parámetros iniciales p0]
    E --> F[fitnlm: estimación de parámetros par]
    F --> G[Integración numérica Heun y RK4]
    G --> H[modelo1_fit_norm.pdf]
    F --> I[Equilibrios simbólicos, Jacobiana y estabilidad]
    I --> J[Equilibria_Modelo1.pdf]
    F --> K[Análisis matemático y biológico en LaTeX]
    K --> L[analisis_fermentacion_lactica.pdf]
```

[Volver al contenido](#contenido)

## Secciones del cuaderno MATLAB y reporte científico

### A. Cuaderno computacional en MATLAB (`Flores_M26210085_Proyecto.mlx`)

1. **Datos experimentales:** Lectura de `data.xlsx` y generación de gráficas y archivos CSV para datos crudos, suavizados, normalizados y suavizados–normalizados.

2. **Estimación de parámetros (`fitnlm`):** Ajuste no lineal del Modelo 1, cálculo de estadísticos (`Estimate`, `SE`, `MoE`, `CI95`, `Pvalue`), criterios de bondad de ajuste ($R^2_{\text{adj}}$, `RSS`, `AICc`) y exportación de `modelo1_fit_norm.pdf`.

3. **Punto de equilibrio:** Simulación asintótica en $\mathbb{R}^3$ mediante Runge–Kutta (`Runge-Kutta_equilibrium.pdf`).

4. **Cálculo de equilibrios y matriz Jacobiana:** Obtención simbólica de equilibrios y de la matriz $J(x, y, z)$.

5. **Equilibrios numéricos y estabilidad local:** Evaluación de eigenvalores $(\lambda_1, \lambda_2, \lambda_3)$, clasificación (`stable`, `unstable`, `unidentified`) y representación en el espacio de estados (`Equilibria_Modelo1.pdf`).

### B. Reporte académico en $\LaTeX$ (`main.tex` / `analisis_fermentacion_lactica.pdf`)

1. Descripción del sistema biológico y variables de estado.

2. Formulación matemática del modelo.

3. Interpretación matemática y biológica de las ecuaciones.

4. Identificación, denominación e interpretación de parámetros.

5. Análisis de consistencia matemática y plausibilidad biológica.

6. Relación cualitativa entre el modelo y los datos.

7. Limitaciones y conclusiones.

8. Referencias bibliográficas en formato APA.

[Volver al contenido](#contenido)

## Funciones auxiliares

| Función | Propósito |
|---|---|
| `fitmodel` | Resuelve el problema inverso con `fitnlm`, integra el sistema de 3 EDO mediante Heun y calcula los estadísticos del ajuste |
| `Modelo1ODE` | Integra el sistema ajustado en $t \in [0, 26]\text{ d}$ a partir de las condiciones iniciales normalizadas |
| `plotfitting3D` | Compara gráficamente las series suavizadas y normalizadas con las soluciones del modelo y exporta `modelo1_fit_norm.pdf` |
| `odesolver_M1` | Implementa los métodos numéricos de Euler, Heun y Runge–Kutta de 4.º orden para el sistema de 3 variables |
| `plotEDOs` | Grafica las series temporales $x(t)$, $y(t)$, $z(t)$ y la trayectoria tridimensional en $\mathbb{R}^3$ |
| `equilibria_M1` | Calcula los equilibrios numéricos en $\mathbb{R}_{+,0}^3$, evalúa la matriz Jacobiana, obtiene $\lambda_1, \lambda_2, \lambda_3$ y clasifica su estabilidad |
| `plotCCI` | Representa conjuntamente las trayectorias en $\mathbb{R}^3$, las condiciones iniciales y los puntos de equilibrio (`Equilibria_Modelo1.pdf`) |

[Volver al contenido](#contenido)

## Estructura del repositorio

```text
.
├── README.md                          # Documentación técnica general del repositorio
├── Flores_M26210085_Proyecto.mlx      # Cuaderno computacional principal en MATLAB
├── data.xlsx                          # Datos experimentales originales (14 muestras, t = 0..26 d)
├── eureqa_crudos.csv                  # Series temporales sin procesar para Eureqa
├── eureqa_suavizados.csv              # Series suavizadas exportadas para Eureqa
├── eureqa_normalizados.csv            # Series normalizadas exportadas para Eureqa
├── eureqa_suavnorm.csv                # Series suavizadas y normalizadas (entrada principal)
├── modelo1_fit_norm.pdf               # Gráfica vectorial del ajuste normalizado (x, y, z)
├── Runge-Kutta_equilibrium.pdf        # Simulación asintótica mediante RK4 y retrato fase en R^3
├── Equilibria_Modelo1.pdf             # Puntos de equilibrio y trayectorias en el espacio de estados
├── main.tex                           # Código fuente LaTeX del reporte académico (8 secciones)
└── analisis_fermentacion_lactica.pdf  # Documento académico compilado en formato PDF
```

[Volver al contenido](#contenido)

## Requisitos

* **MATLAB** (R2022b o superior recomendado).

  * Statistics and Machine Learning Toolbox (`fitnlm`, `coefCI`, `tinv`).

  * Symbolic Math Toolbox (`syms`, `solve`, `jacobian`, `simplify`).

* **Eureqa** (software de regresión simbólica utilizado para el descubrimiento estructural de las ecuaciones).

* **Distribución** $\LaTeX$ **o Overleaf** (con soporte para `babel[spanish, es-tabla]`, `amsmath`, `amssymb`, `booktabs`, `tabularx`, `xcolor` y `hyperref`).

[Volver al contenido](#contenido)

## Reproducibilidad

1. Colocar `data.xlsx` y `Flores_M26210085_Proyecto.mlx` en el mismo directorio de trabajo (*Current Folder*) de MATLAB.

2. Ejecutar la **Sección 1 (Datos experimentales)** para generar las figuras de preprocesamiento y los cuatro archivos `.csv` destinados a Eureqa.

3. Ejecutar la **Sección 2 (Estimación de parámetros)** para obtener los estimados refinados `par`, la tabla de estadísticos y la figura `modelo1_fit_norm.pdf`.

4. Ejecutar las **Secciones 3, 4 y 5** para obtener los equilibrios simbólicos, la matriz Jacobiana, el análisis de estabilidad local y las figuras `Runge-Kutta_equilibrium.pdf` y `Equilibria_Modelo1.pdf`.

5. Compilar `main.tex` en Overleaf (o localmente con `pdflatex`) para generar `analisis_fermentacion_lactica.pdf`.

[Volver al contenido](#contenido)

## Referencias

[1] P. A. Valle, *Syllabus para Biología de Sistemas y Gemelos Digitales*, Tecnológico Nacional de México / Instituto Tecnológico de Tijuana, Tijuana, B.C., México, 2026. Disponible en: https://biomath.xyz/course/

[2] M. Schmidt y H. Lipson, "Distilling free-form natural laws from experimental data", *Science*, vol. 324, no. 5923, pp. 81–85, 2009. https://doi.org/10.1126/science.1165893

[3] P. M. Doran, *Bioprocess Engineering Principles*, 2nd ed. Academic Press, 2013. https://doi.org/10.1016/C2009-0-22348-8

[4] C. Åkerberg, K. Hofvendahl, G. Zacchi y B. Hahn-Hägerdal, "Modelling the influence of pH, temperature, glucose and lactic acid concentrations on the kinetics of lactic acid production by *Lactococcus lactis* ssp. *lactis* ATCC 19435 in whole-wheat flour", *Applied Microbiology and Biotechnology*, vol. 49, no. 6, pp. 682–690, 1998. https://doi.org/10.1007/s002530051232

## Uso académico

Este repositorio se desarrolla con fines académicos para la asignatura **Modelado Matemático** de la **Maestría en Ciencias de la Ingeniería** (TecNM / Instituto Tecnológico de Tijuana). La implementación computacional se complementa con el análisis matemático y biológico desarrollado en `analisis_fermentacion_lactica.pdf`.
