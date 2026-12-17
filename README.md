# Actualizados · Juegos del campamento

Juegos para el campamento "Actualizados · Mi identidad en Cristo". Es un sitio
estático (solo HTML, CSS y JavaScript): no necesita instalar nada.

| Lección | Tema | Juego | Archivo |
|---|---|---|---|
| 1 | Soy creado (Jeremías 1:4-10) | Misión Jeremías: ¡Sin Miedo! | `leccion1.html` |
| 2 | Soy guardado (Daniel 1:8-17) | Antivirus del corazón | `leccion2.html` |
| 3 | Soy amado (Lucas 15:11-24) | El camino de regreso a casa | `leccion3.html` |
| 4 | Soy libre (Hechos 12:1-11) | Código de libertad | `leccion4.html` |
| 5 | Soy transformado (Hechos 9:1-22) | ¡Actualízate rápido! | `leccion5.html` |

## Publicar en GitHub Pages

1. En GitHub, abre **Settings → Pages**.
2. En **Build and deployment → Source**, elige **GitHub Actions**.
3. Sube los cambios a la rama `main`. El flujo `.github/workflows/pages.yml`
   publica el sitio automáticamente.
4. El enlace queda en `https://<tu-usuario>.github.io/actualizados/`.

Cada lección también se puede compartir directamente:
`https://<tu-usuario>.github.io/actualizados/#leccion-3`

> Alternativa sin Actions: en **Source** elige **Deploy from a branch**,
> rama `main`, carpeta `/ (root)`.

## Probar en tu computador

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
python3 -m http.server 8000
```

y visita `http://localhost:8000`.

## Notas

- El ranking de cada juego y el nombre del jugador se guardan en el navegador
  (`localStorage`), por lo que cada dispositivo tiene su propio ranking.
- La tipografía Fredoka se carga desde Google Fonts; sin internet se usa la
  fuente del sistema.
