# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **verify**: desbordes, contratos validados antes de los provers y contraejemplos (Ola 23) (`f9eb682`)
- **acsl**: verificar contratos exportados desde docblocks @pre/@post de corbel con Frama-C WP (`e0a0172`)
- **contratos**: esqueletos ACSL desde los docblocks y metas de Frama-C explicadas (QoL #101) (`99bd102`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`68f0fac`)

### Corregido

- **verify**: descartar los provers que demuestran metas falsas (`be02dca`)
- **mensajes**: marcar loop variant como palabra clave de ACSL (`e3f6016`)
- **verify**: juzgar cada contrato por sus metas y no repetir explicaciones (`f8a89a5`)
- **plugin**: informar a ripley la versión real de callahan (`2f1ada2`)

### Documentación

- **readme**: actualizar información de contacto (`1fd8c9d`)
- **changelog**: una meta Failure salía sin explicación, no como demostrada (`04094be`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`7f4fa59`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`3e973b2`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`38f1380`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`a92c538`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`a93bd69`)
- **deps**: apuntar yutani a INGCOM-UNRN (`d973df7`)
- **gitignore**: ignorar directorio de caché .frama-c y aislar cwd temporal (`2228ba2`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`2c00716`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`e6e8c99`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`8217f91`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`2852f0a`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`7fc08c8`)
- **cli**: probar doctor sin depender de que la máquina tenga Frama-C (`6df578c`)

## [Sin publicar]

### Agregado

- **verify**: demostrar también la ausencia de errores en tiempo de ejecución (`-wp-rte`: desbordes, accesos fuera de rango, divisiones por cero), con `--sin-rte` para desactivarlo y `--timeout` por meta (10 s; el de Frama-C es 2).
- **verify**: contraejemplos con valores concretos para las metas no demostradas («si el parámetro n recibe un valor negativo (ej: n = -1)»), confirmados con WP; `--sin-contraejemplos`.
- **check**: validar los contratos ACSL sin provers, con todos los errores explicados en español; `verify` lo hace antes de demostrar.
- **ejemplos**: algoritmos clásicos anotados que se demuestran completos (máximo, búsquedas lineal y binaria, promedio sin desborde, ordenamiento por inserción).
- **doctor**: avisar que Alt-Ergo < 2.5 sin z3 falla en las metas sobre memoria modificada.

### Corregido

- **verify**: no usar un prover que demuestra metas falsas (Z3 4.16 con Frama-C 33 daba por probado cualquier contrato, incluso uno que no se cumple). Se detecta con una meta canario, se avisa en `verify` y en `doctor`, y el JSON lo informa en `provers_descartados`; sin ningún prover confiable, `verify` sale con 2 (no se pudo verificar).
- **verify**: una meta en estado `Failure` (falla del prover) no se reconocía: el contrato salía «no probado» sin explicación, como si el problema fuera suyo.
- **verify**: la caché de WP (`.frama-c/`) ya no se crea en la carpeta del alumno.

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`7e3fb4d`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`fa1b2fb`)
- incorporar manual de uso integral y referencia tecnica (callahan) (`0c24558`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`eea9e9d`)
