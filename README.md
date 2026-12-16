<h1 align="center">Cake Cutting CLI</h1>

<p align="center">
  <a href="https://github.com/DerivadaDX/CakeCuttingCLI/releases/latest"><img src="https://img.shields.io/github/v/release/DerivadaDX/CakeCuttingCLI" alt="Release"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/github/license/DerivadaDX/CakeCuttingCLI" alt="Licencia AGPL-3.0"></a>
</p>

Cake Cutting CLI permite generar y resolver instancias de división justa de una torta discreta (_discrete cake-cutting_)
desde la terminal. La torta se representa como una secuencia de **átomos indivisibles**. Cada agente puede asignar
un valor distinto a cada átomo.

Se busca dividir la secuencia en porciones contiguas y asignar una a cada agente. La asignación es **libre de envidia**
si, según sus propias valoraciones, cada agente considera que su porción vale tanto como cualquier otra o más.

## Descarga y ejecución

En la sección **Assets** de la [última versión publicada](https://github.com/DerivadaDX/CakeCuttingCLI/releases/latest)
se descarga el archivo ZIP correspondiente al sistema operativo y la arquitectura del equipo.

### Linux (x64)

Se extrae el archivo terminado en `-linux-x64.zip` y se abre una terminal en la carpeta que contiene `cc-cli`.
Se concede permiso de ejecución y se comprueba la versión:

```bash
chmod +x cc-cli
./cc-cli --version
```

### Windows (PowerShell)

Se elige el archivo terminado en `-win-x64.zip` para Windows de 64 bits o en `-win-x86.zip` para Windows de 32 bits.
Se extrae el ZIP y se abre PowerShell en la carpeta que contiene el ejecutable `cc-cli`. Para comprobar la versión se ejecuta:

```powershell
.\cc-cli --version
```

## Ejemplo: 18 átomos y 3 agentes

Con `generar` se crea `instancia.dat` en la carpeta actual **y se sobrescribe si ya existe**. Con `resolver` se busca
una asignación para esa instancia. Se fija la semilla en ambos comandos para poder repetir la generación de los datos
y la búsqueda.

Al omitir `--tipo-individuo`, se usa el tipo predeterminado, `cortes-binarios`.

**Linux:**

```bash
./cc-cli generar --atomos 18 --agentes 3 --seed 5
./cc-cli resolver instancia.dat --seed 5
```

**Windows (PowerShell):**

```powershell
.\cc-cli generar --atomos 18 --agentes 3 --seed 5
.\cc-cli resolver instancia.dat --seed 5
```

En Linux x64 se obtuvo el siguiente resultado:

```text
Resultado encontrado después de 0 generaciones.
Resultado obtenido: Cortes=[0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0], Asignaciones=[3, 2, 1], Fitness=0.00.
```

<p align="center">
  <img src="docs/cake-cutting-cli.webp" alt="Generación de instancia.dat y resolución con cortes binarios y semilla 5 en la terminal">
</p>

### Cómo se interpreta el resultado

- **`Cortes`**: entre 18 átomos hay 17 lugares posibles para cortar. Un `1` indica un corte y un `0` indica que
  los dos átomos vecinos quedan juntos. Al contar desde 1, los dos `1` marcan cortes después de los átomos 7 y 14.
- **`Asignaciones`**: se indica qué agente recibe cada porción, de izquierda a derecha. Con `[3, 2, 1]`, el agente 3
  recibe los átomos 1 a 7, el agente 2 recibe los átomos 8 a 14 y el agente 1 recibe los átomos 15 a 18.
- **`Fitness`**: para cada agente se resta el valor de su propia porción del valor de la que más aprecia. Se suman
  esas diferencias para medir la envidia total. Un valor positivo indica que al menos un agente prefiere otra porción.

Para comprobar el reparto, se suman las valoraciones de los átomos de cada porción. En `instancia.dat`, después de
la primera línea, cada fila corresponde a un átomo y cada columna a un agente. En la tabla se destaca en negrita
el valor que cada agente asigna a su propia porción:

| Agente | Átomos 1–7 | Átomos 8–14 | Átomos 15–18 |
| ------ | ---------: | ----------: | -----------: |
| 1      |       2266 |        2169 |     **2787** |
| 2      |       3963 |    **4801** |         2016 |
| 3      |   **3221** |        2715 |         2578 |

En cada fila, el valor de la porción asignada es el mayor. Por ejemplo, el agente 1 prefiere los últimos cuatro
átomos a cualquiera de las dos porciones de siete. Por eso, aunque las porciones tienen tamaños distintos, no hay
envidia (`Fitness=0.00`).

El algoritmo genético parte de un conjunto de repartos candidatos. En este ejemplo ya se encontró uno libre de
envidia en la población inicial, de ahí el resultado de **0 generaciones**. En otros casos se combinan y modifican
los candidatos para buscar repartos con menor envidia.

Si se alcanza el límite de generaciones o de estancamiento, o se interrumpe la búsqueda con `Ctrl+C`, se informa
el mejor reparto encontrado hasta ese momento. **La búsqueda no garantiza encontrar una solución libre de envidia**:
un resultado con envidia no demuestra que sea imposible evitarla.

## Manual de la CLI

### Uso básico

En el resto del manual, `cc-cli` representa el ejecutable. Desde la carpeta de extracción se usa `./cc-cli`
en Linux o `.\cc-cli` en PowerShell.

```bash
cc-cli [comando] [argumentos] [opciones]
```

### Comandos disponibles

#### 1. Generar instancias

Se genera una matriz de valoraciones. Para `m` átomos y `n` agentes, el formato es:

```
[numero_de_atomos] [numero_de_agentes]
[valor_11] [valor_12] ... [valor_1n]
[valor_21] [valor_22] ... [valor_2n]
...
[valor_m1] [valor_m2] ... [valor_mn]
```

El archivo de salida se sobrescribe sin confirmación.

**Sintaxis**:

```bash
cc-cli generar [ruta-salida] [opciones]
```

**Argumentos y opciones**:

| Argumento / Opción | Descripción                              | Valores aceptados                  |
| ------------------ | ---------------------------------------- | ---------------------------------- |
| `ruta-salida`      | Ruta donde guardar la instancia generada | Un path (default: `instancia.dat`) |
| `--atomos`         | Cantidad de átomos                       | Entero positivo (**requerido**)    |
| `--agentes`        | Cantidad de agentes                      | Entero positivo (**requerido**)    |
| `--seed`           | Seed para el generador aleatorio         | Entero (default: aleatorio)        |
| `--valor-maximo`   | Valor máximo para cada valoración        | Entero positivo (default: 1000)    |
| `--disjuntas`      | Indica si las valoraciones son disjuntas | (flag, opcional)                   |

**Ejemplos**:

```bash
# Instancia básica
cc-cli generar --atomos 10 --agentes 3

# Especificando archivo de salida
cc-cli generar output/instancia.txt --atomos 8 --agentes 2

# Especificando seed
cc-cli generar --atomos 8 --agentes 2 --seed 42

# Especificando valor máximo
cc-cli generar --atomos 8 --agentes 2 --valor-maximo 100

# Con valoraciones disjuntas
cc-cli generar --atomos 15 --agentes 4 --disjuntas

# Ejemplo completo
cc-cli generar output/instancia.txt --atomos 5 --agentes 3 --seed 42 --valor-maximo 500 --disjuntas
```

#### 2. Resolver instancias

Se busca una asignación libre de envidia para la instancia indicada. Con `Ctrl+C` se detiene la búsqueda y se
muestra el mejor individuo encontrado hasta el momento.

**Sintaxis**:

```bash
cc-cli resolver [ruta-instancia] [opciones]
```

**Argumentos y opciones**:

| Argumento / Opción       | Descripción                                      | Valores aceptados                                                   |
| ------------------------ | ------------------------------------------------ | ------------------------------------------------------------------- |
| `ruta-instancia`         | Ruta de la instancia a resolver                  | Un path (**requerido**)                                             |
| `--limite-generaciones`  | Límite de generaciones a computar (0 = infinito) | Entero positivo (default: 0)                                        |
| `--cantidad-individuos`  | Cantidad de individuos por generación            | Entero positivo (default: 100)                                      |
| `--limite-estancamiento` | Límite de generaciones sin mejora (0 = infinito) | Entero positivo (default: 1000)                                     |
| `--seed`                 | Seed para el generador aleatorio                 | Entero (default: aleatorio)                                         |
| `--tipo-individuo`       | Tipo de individuo a utilizar                     | `intercambio`, `optimizacion` o `cortes-binarios` (predeterminado)  |

**Ejemplos**:

```bash
# Resolver una instancia
cc-cli resolver instancia.dat

# Especificando límite de generaciones
cc-cli resolver instancia.dat --limite-generaciones 1000

# Especificando cantidad de individuos
cc-cli resolver instancia.dat --cantidad-individuos 500

# Especificando límite de estancamiento
cc-cli resolver instancia.dat --limite-estancamiento 500

# Especificando tipo de individuo
cc-cli resolver instancia.dat --tipo-individuo optimizacion

# Especificando seed
cc-cli resolver instancia.dat --seed 42

# Ejemplo completo
cc-cli resolver instancia.dat --limite-generaciones 1000 --cantidad-individuos 500 --limite-estancamiento 500 --tipo-individuo intercambio --seed 42
```

#### 3. Otros comandos

**Mostrar versión:**

```bash
cc-cli --version
```

**Ayuda:**

```bash
cc-cli --help
cc-cli generar --help
cc-cli resolver --help
```

## Base teórica e implementación

- Marenco, J., & Tetzlaff, T. (2013). _Envy-free division of discrete cakes_. Discrete Applied Mathematics, 163(Part 2),
  233-244. [DOI: 10.1016/j.dam.2013.06.032](https://doi.org/10.1016/j.dam.2013.06.032)

## Publicaciones

Trabajos publicados a partir de este software:

- Fernández, I., Marenco, J., & Tetzlaff, T. (2026). _Cake-cutting applied to genomic fragments with repeated
  sequences_ [Poster]. XV Argentinian Conference in Bioinformatics and Computational Biology (XVCAB2C), Ciudad
  Autónoma de Buenos Aires, Argentina.
  [DOI: 10.5281/zenodo.25014552](https://doi.org/10.5281/zenodo.25014552) ·
  [Repositorio del póster](https://github.com/DerivadaDX/cake-cutting-genomic-fragments-a2b2c-2026)
- Fernández, I., Marenco, J., & Tetzlaff, T. (2025). _Técnicas evolutivas para división justa de tortas discretas_.
  JAIIO, Jornadas Argentinas de Informática, 11(14), 247-249.
  https://revistas.unlp.edu.ar/JAIIO/article/view/19486
