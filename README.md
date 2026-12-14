# training-theme

Store theme de la capacitación VTEX IO de Sirena: home, PDP, búsqueda, header con minicart, footer y páginas propias (`/cities` y `/session-5`).

- **Builders:** `store`, `styles`, `assets`
- **Vendor:** `experimentality`. Cámbialo por el nombre de la cuenta donde vas a linkear.
- **Depende de** `experimentality.store-components` (los bloques React propios).

```
training-theme/
├── manifest.json
├── assets/images/           Banner y logo
├── store/
│   ├── routes.json          Rutas propias: /cities y /session-5
│   └── blocks/
│       ├── header/          Logo, buscador y minicart (components/minicart.jsonc)
│       ├── footer/          Footer básico
│       ├── home/            store.home: banner, título, vitrina y enlaces a /cities
│       ├── product/         store.product (PDP)
│       ├── search/          store.search (búsqueda y categorías)
│       ├── cities/          store.custom#cities con city-list
│       ├── session5/        store.custom#session5: blockClass, query propia y agregar al carrito
│       └── shared/          Tarjeta de producto compartida
└── styles/css/              Una carpeta por página y un CSS por app ({vendor}.{app}.css)
```

## Cómo linkear

Siempre en un workspace de desarrollo, nunca en `master`. Primero linkea `store-components`; el theme no compila hasta que esa app esté linkeada o instalada.

```powershell
vtex use tunombre
```

```powershell
vtex link
```

Páginas: `/` (home), `/{producto}/p` (PDP), `/s?q=termino` (búsqueda), `/cities` y `/session-5` (ejemplos de la sesión 5).

## Si cambias el vendor

Reemplaza `experimentality` por el nombre de la cuenta en:

1. `manifest.json` de las dos apps (`vendor`).
2. La dependencia del theme: `{vendor}.store-components`.
3. Los archivos `styles/css/**/experimentality.store-components.css` → `{vendor}.store-components.css`.

## Workshop: barra de envío gratis

Este theme es el punto de partida del workshop. Header, footer, home y minicart ya están listos; en el workshop solo se inserta el bloque `free-shipping-bar`. Busca los comentarios `WORKSHOP` para saber dónde va cada cosa:

| Archivo | Qué se agrega |
| --- | --- |
| `store/blocks/header/components/minicart.jsonc` | La instancia `free-shipping-bar#minicart` y su posición dentro del minicart (Paso 2). |
| `styles/css/header/experimentality.store-components.css` | Los estilos de la barra con CSS handles (Paso 5). |

La guía paso a paso es `Sesion-04-Workshop-Barra-Envio-Gratis.pdf`.
