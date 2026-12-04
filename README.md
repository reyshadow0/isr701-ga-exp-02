# GA-EXP-02 — Coevaluación de las exposiciones del primer corte

Aplicaciones Distribuidas (ISR-701) · Universidad Técnica Estatal de Quevedo · SPA 2026–2027

**Evaluador:** Castro Coello Mario Sebastián · paralelo B · equipo BCM

Informe de coevaluación de las exposiciones de EXP-1, con una evaluación por estudiante de cada equipo observado (todos menos BCM),
según la guía-rúbrica GA-EXP-02 y la plantilla `Plantilla_Coevaluacion_EXP` del docente.

## Contenido del repositorio

| Ruta | Descripción |
|---|---|
| `main.tex` | Archivo principal del informe |
| `main.pdf` | Informe compilado |
| `referencias.bib` | Referencias (BibLaTeX, estilo IEEE) |
| `hojas_campo/` | Por equipo: hoja de campo copiada a mano (`grupo-N.jpg`) y las notas en computadora de las que sale (`grupo-N-notas.pdf`) |

## Compilación del informe

- **Compilador:** `pdflatex`
- **Bibliografía:** `biber` (paquete `biblatex` con estilo `ieee`)
- **Archivo principal:** `main.tex`
- **Distribución usada:** MiKTeX 26.5 en Windows

Orden de comandos, ejecutados desde la raíz del repositorio:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El resultado es `main.pdf`.

### Dependencias

Paquetes de LaTeX: `fontenc`, `inputenc`, `babel` (idioma `spanish`), `lmodern`, `microtype`, `geometry`,
`amsmath`, `array`, `xltabular`, `xcolor` (opción `table`), `csquotes`, `biblatex` con `biblatex-ieee`, y
`hyperref`. Además se necesita el programa `biber`. MiKTeX instala automáticamente los paquetes que falten; en
TeX Live vienen incluidos en el esquema completo (`scheme-full`).
