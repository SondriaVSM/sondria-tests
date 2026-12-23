# Tests de Sondria (Salpa 1)

Datos de los proyectos y tests del barco autónomo Salpa 1 con la ecosonda Blue Robotics Ping2. Un proyecto o test por carpeta.

## Nombre de cada proyecto
```
NNN - Lugar - Tipo o cliente - DD-MM-AAAA
```
p. ej. `001 - Cortes II - Test interno - 28-11-2026` o `003 - Albufera - Geocoast UCV`.

- **NNN**: número correlativo de tres cifras, en orden de creación (000, 001, 002…).
- **Lugar**: nombre corto del sitio.
- **Tipo o cliente**: «Test interno» para los tests propios, o el cliente/entidad (Geocoast UCV, IGIC UPV…) para los proyectos externos.
- **Fecha** (día de la salida, con guiones): se pone en los tests internos y se omite en los proyectos con cliente, que pueden abarcar varios días.
- `XXX - template` es la plantilla vacía: se copia y se renombra para crear un proyecto nuevo.

## Estructura de cada proyecto
Todos los proyectos tienen las mismas siete carpetas, aunque alguna esté vacía:
```
NNN - Lugar - Tipo o cliente - DD-MM-AAAA/
├── 00_used_software/   software usado en el proyecto (p. ej. ControlUSV)
├── 01_preparations/    preparación: mapas, cobertura, geoide, capturas previas…
├── 02_missions/        misiones del barco: .json
├── 03_data/            datos tal como salen del barco y de la sonda
│   ├── logs/           registros del barco: NAV_<fecha>.csv, LINK_<fecha>.csv y trials/ (ensayos)
│   └── bathymetry/     registros de la sonda: datagram_<fecha>.csv (directamente aquí o en bathymetry/logs/)
├── 04_multimedia/      fotos y vídeos (no se sube a git)
├── 05_processing/      procesado de los datos y sus resultados
└── 06_reports/         informes, verificaciones y notas
```
- Los números `00`–`06` siguen el orden de trabajo: software y preparación, misión, datos, multimedia, procesado e informes.
- Los datos originales van solo en `03_data/`; lo derivado de ellos (limpieza, mallas, gráficas) va en `05_processing/`.

## Reglas
- Los archivos de `03_data/` se suben tal como salen del barco.
- Se pueden corregir después: la versión anterior queda en el historial. El commit debe decir qué se cambió y por qué, porque los análisis y los resultados ya publicados dependen de estos archivos.
- No se suben vídeos, imágenes, PDF ni `usv_control.log` (los ignora `.gitignore`; el `.log` lleva la contraseña del GNSS), ni contraseñas o claves.
- Las carpetas `04_multimedia/` de todos los proyectos están ignoradas por git.
- Git no guarda carpetas vacías: las que no tengan archivos solo existen en el disco y en la sincronización.
