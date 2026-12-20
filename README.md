# solcalendar

Agenda semanal para au pairs: turnos, horas trabajadas, días libres y recordatorios.
En español, inglés y alemán.

Es una web que se instala en la pantalla de inicio del móvil como si fuera una app.
Sin cuentas, sin servidor: todo se guarda en el teléfono de cada chica.

## Qué hace

- **Semana** — los turnos de cada día, por colores según el tipo (niños, colegio,
  babysitting, casa, clase de idioma, tiempo libre). Plantillas rápidas para no
  teclear siempre lo mismo.
- **Horas** — suma las horas de la semana contra el límite legal del país
  (Alemania 30 h, EE. UU. 45 h, Austria 20 h…) y avisa al acercarse.
  Los turnos que cruzan medianoche se calculan bien.
- **Días libres** — se marcan por día.
- **Recordatorios** — con día y hora.
- **Añadir a mi calendario** — genera un archivo `.ics` con la semana como eventos
  semanales recurrentes y avisos 15 min antes, para verlo en el widget de Calendario
  del móvil sin abrir la app.

## Cómo está hecho

Una sola página, sin compilación ni dependencias. Se abre `index.html` y ya funciona.

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la app: interfaz, lógica, traducciones y generador de `.ics` |
| `manifest.json` | Para que se instale en la pantalla de inicio |
| `apple-touch-icon.png`, `icon-*.png` | El icono del sol |

Los datos viven en `localStorage` bajo la clave `solcalendar.v1`. Como los móviles
borran el almacenamiento de las webs que no se abren en varios días, Ajustes incluye
copiar y restaurar los datos a mano.

## Desarrollo

```bash
python -m http.server 8000
```

Y abrir `http://localhost:8000`.
