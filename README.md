# MathSiCA · Sitio web

Sitio web del semillero de investigación **MathSiCA** (Matemáticas, Simulación Computacional y Aplicaciones) de la Universidad de Nariño, grupo de investigación ALTENUA.

## Ver el sitio

| Versión | Enlace |
|---|---|
| Versión 1 | <https://catalina-rua.github.io/mathsica-web/> |
| Versión 2 | <https://catalina-rua.github.io/mathsica-web/index-v2.html> |

El sitio se publica con GitHub Pages desde la rama `main`. Cada cambio que se sube a `main` se publica solo, en uno o dos minutos.

## Contenido del repositorio

```
.
├── index.html       # Versión 1 de la página
├── index-v2.html    # Versión 2 de la página
├── assets/
│   ├── logo.png     # Logo del semillero
│   └── icono.png    # Icono (favicon y barra de navegación)
├── LICENSE          # Licencia MIT
├── .nojekyll        # Le dice a GitHub Pages que sirva los archivos tal cual
└── README.md
```

Son páginas HTML estáticas: no hay que compilar ni instalar nada. El CSS y el JavaScript están dentro de cada archivo.

Dependencias externas, cargadas desde CDN:

- [KaTeX 0.16.11](https://katex.org/) para las fórmulas matemáticas. Se carga con Subresource Integrity (`integrity`), así el navegador rechaza el archivo si el CDN lo cambia.
- Google Fonts para la tipografía.

## Trabajar en local

Basta con abrir `index.html` en el navegador. Para probarlo como lo sirve GitHub Pages, levanta un servidor local en la carpeta del proyecto:

```bash
python -m http.server 8000
```

y abre <http://localhost:8000/>.

## Hacer cambios

1. Edita el HTML o cambia las imágenes en `assets/`.
2. Revisa el resultado en local.
3. Sube el cambio:

   ```bash
   git add .
   git commit -m "Describe el cambio"
   git push
   ```

Recomendaciones:

- Usa rutas relativas (`assets/logo.png`), no rutas absolutas del disco (`C:\...`), o las imágenes no cargarán en línea.
- Las imágenes nuevas deben llevar `alt` con una descripción; si son decorativas, `alt=""`.
- Optimiza las imágenes antes de subirlas (por ejemplo con [Squoosh](https://squoosh.app/)); fotos de menos de 300 KB cargan bien en celular.
- La versión 2 tiene un recuadro reservado para la foto del grupo: guárdala como `assets/grupo.jpg` y reemplaza el recuadro por la etiqueta `<img>` indicada en el propio HTML.

## Licencia

El código se publica con licencia [MIT](LICENSE). El logo y el nombre MathSiCA identifican al semillero: si reutilizas el código para otro proyecto, reemplázalos por los tuyos.

## Créditos

Semillero MathSiCA · Universidad de Nariño · Grupo de investigación ALTENUA.
