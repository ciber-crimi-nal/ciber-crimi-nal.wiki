## Guía de Ramas

### Convención para nombrar ramas

Usa el formato:

```
<propósito>/<tema>
```

Por ejemplo:  
`feature/dni-censorship`

---

### Tipos de ramas y sus propósitos

| Tipo de rama       | Propósito                                                                 |
|--------------------|---------------------------------------------------------------------------|
| `feature/`         | Para desarrollar nuevas funcionalidades                                   |
| `test/`            | Para pruebas, experimentos o tareas de control de calidad (QA)           |
| `production/`      | Para aplicar correcciones urgentes o cambios que afectan en producción      |
| `release/`         | Para preparar, gestionar y publicar versiones                         |

---

### Ejemplos

```
feature/dni-censorship
feature/dni-extraction
release/v1.2.0
production/security-patch
```

---

### Tips

- Usa guiones (`-`) para separar palabras en el nombre de la rama.
- Mantén los nombres cortos y descriptivos.
- Evita usar espacios o caracteres especiales.

---

---

## Guía de Commits

### Formato

```
<branch-name>: descripción breve del cambio
```

- **branch-name**: el nombre completo de la rama en la que estás trabajando, encerrado entre `< >`
- **description**: un resumen breve de lo que hace el commit

---

### Ejemplos

```
<feature/dni-censorship>: implementar algoritmo de censura de DNI
<test/dni-censorship>: añadir pruebas unitarias para la censura de DNI
<production/censorship>: aplicar corrección de homografía
<release/v1.2.0>: preparar notas de versión y publicar versión
```

---

### Tips

- Mantén las descripciones cortas y claras
- Usa el modo imperativo (por ejemplo: "añadir", "corregir", "actualizar")
- Agrupa los cambios relacionados bajo la misma rama

---

---

## SetUp `feature/dni-censorship`

### 1. Clonar el repositorio y cambiar de rama

```sh
git clone https://github.com/ciber-crimi-nal/ciber-crimi-nal.git
cd ciber-crimi-nal
git checkout feature/dni-censorship
```

### 2. Crear y activar el entorno virtual

```sh
python3 -m venv env
source env/bin/activate # En entornos Unix con bash
```

### 3. Instalar dependencias

```sh
pip install -r requirements.txt
```

### 4. Estructura de carpetas

- `images/`: Imágenes de entrada (ejemplo: `sintetico.png`, `real.jpeg`) # es necesario crearla o modificar main.py
- `output/`: Imágenes censuradas y PDFs generados
- `templates/`: Plantillas para la homografía
- `scripts/`: Código principal de censura y utilidades (utils,dni_detector, dni and model_prov.pt)

### 5. Ejecutar el pipeline de censura

El archivo principal es main.py. Para censurar una imagen y generar el PDF:

```sh
python main.py
```

Esto tomará las imágenes definidas en el script y generará las versiones censuradas en la carpeta `output/`.

### 6. Personalizar imágenes de entrada

Edita la variable `ruta` en main.py para procesar otras imágenes:

```python
ruta = ["images/sintetico.png", "images/sintetico_rever.png"]
```