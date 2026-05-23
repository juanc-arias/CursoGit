# Proyecto Práctica Git

Este es un proyecto web simple creado para practicar Git.

## Tecnologías usadas

- HTML
- CSS
- JavaScript

## Estructura del proyecto

```text
proyecto-practica-git/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── app.js
├── README.md
└── .gitignore
```

## Cómo ejecutar el proyecto

Solo debes abrir el archivo `index.html` en tu navegador.

También puedes usar la extensión **Live Server** en Visual Studio Code.

## Ejercicios recomendados para practicar Git

### 1. Inicializar el repositorio

```bash
git init
```

### 2. Ver el estado de los archivos

```bash
git status
```

### 3. Agregar los archivos al área de preparación

```bash
git add .
```

### 4. Crear el primer commit

```bash
git commit -m "Crear proyecto web inicial"
```

### 5. Crear una nueva rama

```bash
git checkout -b feature-cambiar-colores
```

### 6. Modificar el CSS

Cambia los colores del archivo `css/styles.css`.

Luego guarda los cambios y ejecuta:

```bash
git status
git add .
git commit -m "Cambiar colores principales"
```

### 7. Volver a la rama principal

```bash
git checkout main
```

Si tu rama principal se llama `master`, usa:

```bash
git checkout master
```

### 8. Fusionar la rama

```bash
git merge feature-cambiar-colores
```

## Ideas de cambios para practicar

- Cambiar el título de la página.
- Cambiar los colores del diseño.
- Agregar una nueva sección.
- Agregar validaciones en JavaScript.
- Agregar almacenamiento en `localStorage`.
- Crear una rama para cada funcionalidad.
