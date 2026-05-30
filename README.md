# dploy-tutorial

Tutorial breve, en español, sobre cómo usar [DPLOY](https://leanmeanfightingmachine.github.io/dploy/) —
una herramienta de _deployment_ vía FTP/SFTP construida en [Node.js](https://nodejs.org/).

Es un sitio estático de una sola página (`index.html` + `style.css`), sin paso de build.

## Desarrollo

Requisitos: [Node.js](https://nodejs.org/) 20+ (solo para el tooling de calidad).

```bash
npm install        # instala las herramientas de desarrollo
npm run serve      # sirve el sitio en local
```

## Calidad de código

El proyecto usa Prettier (formato), Stylelint (CSS) y HTMLHint (HTML), verificados en CI.

```bash
npm run format     # formatea el código
npm run lint       # ejecuta todos los linters + chequeo de formato
```

## Estructura

| Archivo       | Descripción                        |
| ------------- | ---------------------------------- |
| `index.html`  | Contenido del tutorial             |
| `style.css`   | Estilos (responsive + modo oscuro) |
| `favicon.png` | Icono del sitio                    |

## Despliegue

Al ser un sitio estático puede publicarse en GitHub Pages, Netlify, Vercel o
cualquier hosting estático subiendo el contenido del repositorio.

## Licencia

MIT © [Joel Rodelo](https://joelrodelo.com/)
