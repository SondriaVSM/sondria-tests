# Tests de Sondria (Salpa 1)

Datos de los tests del barco autónomo Salpa 1 con la ecosonda Blue Robotics Ping2. Un test por carpeta.

## Formato de cada test
```
Test <lugar o tipo> DD-MM-AAAA/        p. ej. «Test Contreras 19-12-2026»
├── logs/          registros del barco: NAV_<fecha>.csv, LINK_<fecha>.csv y trials/ (ensayos)
├── bathymetry/    registros de la sonda: datagram_<fecha>.csv (directamente aquí o en bathymetry/logs/)
└── (opcional) misión .json y notas .txt en la raíz del test
```
- Nombre de la carpeta: **«Test», un nombre corto y la fecha del día con guiones (DD-MM-AAAA)**.
- Los archivos, tal como salen del barco: sin renombrar ni editar. Si algo hay que corregir, se añade un archivo aparte y se explica en una nota.
- Un test ya subido no se modifica.
- No se suben vídeos, imágenes, PDF ni `usv_control.log` (los ignora `.gitignore`; el `.log` lleva la contraseña del GNSS), ni contraseñas o claves.
