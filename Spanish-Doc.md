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