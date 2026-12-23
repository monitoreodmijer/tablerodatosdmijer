# Indicadores sanitarios materno infanto juveniles – Entre Ríos

Tablero web estático con indicadores perinatales construidos a partir de las planillas del
Sistema Informático Perinatal (SIP) de 13 maternidades públicas de Entre Ríos (2019–2026).

## Contenido de esta carpeta

| Archivo | Qué es |
|---|---|
| `index.html` | El tablero (HTML + JavaScript, sin servidor). Usa Chart.js desde jsDelivr. |
| `data.enc.js` | Datos del tablero **cifrados con la contraseña**. Es el único archivo de datos que se publica. Se genera con `encriptar_datos.py`. |
| `data.js` | Datos sin cifrar (sólo en tu computadora). **No se sube a GitHub**: está excluido en `.gitignore`. |
| `geo.js` | Capas del mapa (regiones sanitarias, departamentos y hospitales CONE), simplificadas. Se regenera con `build_geo.py` sólo si cambian las capas de `capas sig`. |
| `logos/` | Logos de la Dirección Materno Infanto Juvenil y del SIP que muestra el encabezado. |
| `README.md` | Este archivo. |

## Publicarlo en GitHub Pages

1. Creá un repositorio y subí `index.html`, `data.enc.js`, `geo.js`, `.gitignore`, la carpeta `logos` y este `README.md` a la raíz. **No subas `data.js`.**
2. En **Settings → Pages**, elegí *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
3. En unos minutos el tablero queda en `https://<usuario>.github.io/<repositorio>/`.

Para verlo sin publicar, abrí `index.html` con doble clic (necesita conexión a internet para cargar Chart.js).

> **Visibilidad.** Un sitio de GitHub Pages es público aunque el repositorio sea privado
> (salvo en GitHub Enterprise con acceso restringido). Los datos publicados son agregados y
> tienen protección de casos pequeños, pero se recomienda que la Dirección valide qué nivel de
> detalle (hospital × mes) es aceptable difundir antes de compartir el enlace.

## Acceso con contraseña

El tablero pide una contraseña al entrar. Los datos van **cifrados** (AES-256-GCM, con una clave
derivada de la contraseña mediante PBKDF2-SHA256 de 600.000 iteraciones): sin la contraseña no se
pueden leer, aunque alguien descargue los archivos del repositorio. La contraseña no se guarda en
ningún archivo; el navegador la usa sólo para descifrar los datos. Con "Mantener la sesión abierta"
la clave queda en la pestaña hasta cerrarla; el botón **Cerrar sesión** la borra.

**Poner o cambiar la contraseña** (desde la carpeta `procesamiento`):

```
pip install cryptography      # una sola vez
python encriptar_datos.py     # pide la contraseña dos veces y genera tablero_web/data.enc.js
```

Después subí el `data.enc.js` nuevo. Hay que volver a correrlo cada vez que se actualicen los datos
(después de `build_data.py`). Para cambiar la contraseña, se corre con la nueva y se comunica a los usuarios.

**Recomendaciones**
- Usá una frase larga (por ejemplo, 4 o 5 palabras sin relación); con una contraseña corta, alguien que
  descargue el archivo podría probar millones de combinaciones.
- Compartila por un canal privado, nunca en el repositorio, en un correo masivo ni en un chat abierto.
- Es una misma contraseña para todos: no permite saber quién entró ni quitarle el acceso a una sola
  persona. Si alguien deja de tener permiso, cambiala.
- Si alguna vez subiste `data.js` sin cifrar a un repositorio público, queda en su historial aunque
  lo borres: creá un repositorio nuevo.
- La vista previa en un solo archivo (`Tablero SMIJ Entre Rios - vista previa.html`) **no tiene
  contraseña**: es sólo para uso interno y no debe compartirse ni publicarse.

## Actualizar los datos

1. Copiá las planillas nuevas o corregidas a la carpeta del año correspondiente (`2026/`, `2027/`, …),
   con el mismo nombre (`Parana2026.xlsx`, etc.).
2. Ejecutá, desde la carpeta `procesamiento`:

   ```
   pip install pandas openpyxl
   python build_data.py
   ```

3. Ejecutá `python encriptar_datos.py` (pide la contraseña) y subí el `tablero_web/data.enc.js` nuevo.

Si cambian las capas de la carpeta `capas sig`, ejecutá además `pip install geopandas` (una vez) y
`python build_geo.py`, y copiá `salida/tablero/geo.js`.

El mapa usa Leaflet con mapa base de OpenStreetMap (requiere internet). OpenStreetMap sólo entrega el mapa base cuando el tablero está publicado (GitHub Pages) o servido por http; abierto como archivo local (doble clic) el tablero muestra un aviso y el mapa funciona sin fondo. Para probarlo en la computadora: abrir una terminal en `tablero_web`, ejecutar `python -m http.server 8000` y entrar a http://localhost:8000.

Los totales de "partos informados" por año y región sanitaria (gráfico de la pestaña Resumen) se
leen automáticamente de la tabla `Año | Total Partos SIP | Región I…IV` (Hoja2) del informe
provincial más reciente (`informe Partos por mes efector y region AAAA.xlsx`).

## Embarazo adolescente (DEIS) e informes de áreas

**DEIS.** La pestaña *Embarazo adolescente: DEIS y SIP* lee el archivo
`deis_embarazo_adolescente_argentina_AAAA-AAAA.xlsx` de la carpeta principal (una hoja por año, con la
tabla de nacidos vivos de madres de 10 a 19 años por jurisdicción). Para sumar un año nuevo, agregá la
hoja al archivo (o reemplazalo por uno con el mismo formato de nombre) y volvé a correr
`python build_data.py` y `python encriptar_datos.py`. Si sólo cambió la DEIS o los informes, alcanza con
`python extras.py` (actualiza `data.js` sin reprocesar el SIP) seguido de `python encriptar_datos.py`.

**Informes de áreas.** Las pestañas del grupo *Informes de áreas 2026* se arman con
`procesamiento/informes_2026.json`, que contiene el contenido de las presentaciones de balance de la
carpeta `informes por area 2026` (cifras, tablas, gráficos y textos). Para corregir un dato, editá
`informes_2026_src.py` y ejecutá `python informes_2026_src.py` (regenera el JSON); después
`python extras.py` y `python encriptar_datos.py`. Como el contenido va dentro de los datos cifrados,
también queda protegido por la contraseña.

## Protección de datos

- Acceso con contraseña y datos cifrados (ver *Acceso con contraseña*).

- Se eliminan nombre, apellido, DNI, domicilio, fecha exacta y lugar de control prenatal.
- El tablero sólo contiene conteos agregados por año, mes, hospital y grupo de edad.
- Partos de niñas de 10–14 años: el conteo se publica por hospital y año (sin mes); los
  indicadores sólo por región y año, y no se muestran con menos de 20 casos o numeradores de 1 a 4.
- Abortos de 10–14 años: sólo el conteo.

## Indicadores y referencias

La pestaña **Metodología** del tablero lista la definición de cada indicador, el estándar de
comparación (nacional u OMS) y su fuente. Cuando no existe un estándar aplicable, el
indicador se muestra con fines descriptivos y se compara con la línea de base provincial SIP 2018.
