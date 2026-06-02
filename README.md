# Gifs App

Buscador de GIFs hecho con **Angular 17** que consume la **API de Giphy**. Permite buscar por etiquetas, guarda el historial de búsquedas en `localStorage` y lo muestra en un panel lateral para repetir búsquedas con un clic.

Proyecto pensado para practicar arquitectura por módulos, servicios con inyección de dependencias, consumo de APIs con `HttpClient` y componentes reutilizables.

## Características

- 🔍 Búsqueda de GIFs por término contra la API de Giphy.
- 🕑 Historial de las últimas 10 búsquedas, persistido en `localStorage`.
- 🧩 Arquitectura por módulos (`gifs`, `shared`) con componentes reutilizables (card, card-list, search-box, sidebar).
- 🖼️ Carga diferida de imágenes (`lazy-image`).

## Stack

- Angular 17
- TypeScript
- RxJS
- API de Giphy

## Configuración

La app necesita una API key de Giphy (gratis). El archivo con la key real **no se versiona** por seguridad.

1. Conseguí tu key en [developers.giphy.com](https://developers.giphy.com/).
2. Copiá el archivo de ejemplo y pegá tu key:

```bash
cp src/environments/environment.example.ts src/environments/environment.ts
```

3. Editá `src/environments/environment.ts` y reemplazá `TU_API_KEY_DE_GIPHY` por tu key.

## Instalación y uso

```bash
npm install
npm start
```

La app queda disponible en `http://localhost:4200/`.

## Scripts

| Comando         | Descripción                          |
| --------------- | ------------------------------------ |
| `npm start`     | Levanta el servidor de desarrollo.   |
| `npm run build` | Compila el proyecto para producción. |
| `npm test`      | Corre los tests unitarios (Karma).   |

## Estructura

```
src/app/
├── gifs/
│   ├── components/   # card, card-list, search-box
│   ├── pages/        # home-page
│   ├── services/     # gifs.service.ts (consumo de la API)
│   └── interfaces/   # tipos de la respuesta de Giphy
└── shared/
    └── components/   # sidebar, lazy-image
```
