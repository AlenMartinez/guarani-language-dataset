# guarani-language-dataset

## Descripción

Este proyecto contiene un dataset libre para el idioma guaraní, diseñado para ser utilizado en aplicaciones de IA, procesamiento de lenguaje natural (NLP) y otros fines educativos o de investigación.

## Estructura del Dataset

El dataset se encuentra en el archivo `data/dataset.jsonl`, que es un archivo JSON Lines donde cada línea es un objeto JSON con la siguiente estructura:

- `source`: La palabra o expresión en guaraní.
- `pos`: Parte del discurso (e.g., sustantivo, verbo, adjetivo).
- `description`: Descripción breve.
- `senses`: Lista de significados o acepciones.
- `target`: Traducción al español o null si no aplica.
- `example`: Ejemplo opcional.

## Licencia

Este dataset se distribuye bajo la licencia MIT. Eres libre de usarlo, modificarlo y distribuirlo para cualquier propósito, incluyendo comercial.

## Contribuciones

Si deseas contribuir con más entradas o mejoras, por favor abre un issue o envía un pull request en el repositorio.
