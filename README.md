# Lista de canales de TV Libre

La app TV Libre descarga este archivo `canales.json` cada vez que se abre, así que cualquier cambio aquí llega a todos los usuarios sin instalar nada nuevo. La app solo muestra estos canales. Para agregar uno:

1. La señal debe estar publicada **por el propio canal** (en su web oficial o en un dominio/CDN suyo),
   o el canal debe dar permiso por escrito.
2. Nunca copiar señales de Pluto TV, Tubi, Samsung TV Plus, cableoperadores ni listas IPTV de terceros
   que retransmiten canales de pago. Listas como iptv-org sirven solo para **descubrir** canales.
3. Guardar en el campo `fuente` de dónde sale el permiso (por ejemplo, la página oficial del en vivo).
4. Para transmisiones oficiales de YouTube, usar `"tipo": "youtube"` y poner el **id del video** en `url`.

Formato de cada canal:

```json
{
  "id": "dw-es",
  "nombre": "DW Español",
  "pais": "DE",
  "paisNombre": "Alemania",
  "idioma": "Español",
  "categoria": "Noticias",
  "tipo": "hls",
  "url": "https://.../master.m3u8",
  "web": "https://www.dw.com/es/",
  "fuente": "Señal en vivo publicada por el propio canal en su dominio oficial"
}
```

## Pendiente

- Confirmar por escrito con cada canal (o en sus términos) que permite verlo desde apps de terceros.
- Si un canal pide retirarse, se borra de la lista y se publica una versión nueva.

## Contenido de YouTube (contenido.json)

Listas y canales OFICIALES de YouTube que se ven dentro de la app (películas, series y anime en español). Solo distribuidoras o estudios dueños del contenido. `tipo` = `canal` (id que empieza con UC) o `lista` (id de lista de reproducción). `destino` = `peliculas`, `series` o `anime`.
