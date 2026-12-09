# Generación de datasets reconstruibles a partir de publicaciones de datos agregados

Tesina de grado de la Licenciatura en Ciencias de la Computación (LCC),
Facultad de Ciencias Exactas, Ingeniería y Agrimensura, Universidad Nacional
de Rosario.

- **Autor:** Bautista Marelli
- **Director:** Alejandro Russo

Documentos compilados: [Tesis.pdf](Tesis.pdf) (la tesina),
[slides.pdf](slides.pdf) (defensa) y [Proposal.pdf](Proposal.pdf) (plan de
tesina).

## De qué trata

Publicar estadísticas agregadas (conteos, sumas o promedios por grupo) suele
considerarse seguro, porque no se publica el dato de nadie en particular. Dinur
y Nissim mostraron que no es así: si se responden suficientes consultas
agregadas sobre una columna sensible, se pueden reconstruir casi todos sus
valores originales. Pero ese resultado es existencial: supone que la tabla y las
consultas ya existen, y no dice cómo construirlas para un caso concreto.

Esta tesina invierte la pregunta. Dado únicamente el *schema* de una tabla,
construye desde cero registros sintéticos y un conjunto de consultas agregadas
de aspecto habitual bajo los cuales el atributo sensible se reconstruye
**exactamente**. Así el riesgo teórico se vuelve un ejemplo concreto, sobre
datos que una organización reconoce como propios.

Las ideas principales son:

- **Reconstrucción como sistema lineal.** Cada consulta agregada es una ecuación
  sobre la columna sensible. Con programación lineal entera mixta (MILP) se
  generan tablas cuyas consultas son linealmente independientes, de modo que el
  sistema tiene solución única.
- **Invariantes y matrices de Hadamard.** Las condiciones sobre el tamaño de las
  consultas (*p*) y su solapamiento (*c*) que garantizan la reconstrucción
  conectan con las matrices de Hadamard. La construcción de Sylvester permite
  generar tablas grandes sin resolver el MILP.
- **Ejemplos más realistas.** La compresión de columnas categóricas reduce la
  cantidad de atributos necesarios. Los registros irrelevantes (señuelos)
  esconden los registros reconstruibles dentro de una tabla más grande,
  reconstruible solo en parte.
- **Una herramienta** que automatiza todo el proceso (ver
  [Experimentos y código](#experimentos-y-código)).

## El riesgo en la práctica

DPella cuenta cómo aparece este riesgo en el Espacio Europeo de Datos de Salud
(EHDS): [What you never published can still be
revealed](https://dpella.io/resources/ehds-privacy-risks). A partir de 2029, el
EHDS permitirá exportar resultados de investigación desde entornos seguros, y
cada exportación se revisará por separado. Dos exportaciones que pasan la
revisión (registros sin identificadores y, más tarde, promedios de HbA1c sobre
grupos grandes) revelan juntas la HbA1c de cada paciente. Las slides de la
defensa usan este ejemplo como motivación.

## Experimentos y código

El código no está en este repositorio. La herramienta y los experimentos están
en **[dpella/gen-reconstruction-attacks](https://github.com/dpella/gen-reconstruction-attacks)**:

- `main.py`: la interfaz de línea de comandos descrita en el Capítulo 7
  (Sección «Implementación»).
- `src/`: el generador: construcción guiada por MILP, invariantes, construcción
  de Hadamard/Sylvester, compresión de columnas y señuelos.
- `experiments/`: scripts y resultados para reproducir la evaluación del
  artículo, sobre nueve schemas de tres estándares de la industria (CDISC
  SDTM/ADaM, HR Open, SDMX).
- `examples/`: datasets de ejemplo, completa y parcialmente reconstruibles.

La instalación (incluye un Dev Container) y el uso de la CLI están explicados en
el README de ese repositorio. Los ejemplos del Capítulo 7 de la tesina
(aprobación de préstamos, costos de seguro médico, CGPA de estudiantes y
telemetría de red, con schemas inspirados en datasets de Kaggle) se generaron
con esa herramienta.

## Artículo

Este trabajo dio lugar a un artículo en NordSec 2026: *Schema-Driven Generation
of Reconstructable Datasets from Aggregate Releases*.

## Contenido del repositorio

| Archivo o carpeta     | Contenido                                            |
| --------------------- | ---------------------------------------------------- |
| `Tesis.tex`           | Documento principal de la tesina                     |
| `Capitulos/`          | Capítulos, resumen, agradecimientos y apéndice       |
| `slides.tex`, `Slides/` | Slides de la defensa                               |
| `Proposal.tex`        | Plan de tesina                                       |
| `carta.tex`           | Carta para solicitar la defensa                      |
| `citas.bib`           | Bibliografía (biblatex)                              |
| `settings.mem.tex`    | Paquetes y configuración compartida                  |
| `Imgs/`, `Tablas/`    | Figuras y tablas                                     |

Capítulos de la tesina:

1. Introducción
2. Estado del arte
3. Antecedentes teóricos
4. Generación de tablas vulnerables
5. Optimizaciones
6. Relación con las matrices de Hadamard
7. Resultados
8. Conclusiones

Apéndice: demostraciones matemáticas.

## Compilar

Hace falta TeX Live completo, `latexmk`, `biber` y Python con Pygments (para
`minted`). En `.devcontainer/` hay un Dev Container para VS Code con todo
instalado.

```bash
make              # Tesis.pdf
make slides       # slides.pdf
make proposal     # Proposal.pdf
make carta        # carta de solicitud de defensa
make clean        # borra los archivos intermedios

make lint         # chktex
make format       # latexindent
make spell-check  # corrector ortográfico (español)
make pre-commit   # instala los hooks de pre-commit (una sola vez)
```

## Créditos

El formato LaTeX parte del template de tesinas de la LCC de Fede Badaloni y
[@ZimmSebas](https://github.com/ZimmSebas).
