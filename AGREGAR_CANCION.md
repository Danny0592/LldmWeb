# Agregar una canción

Desde la raíz, crea una [rama de trabajo](COMANDOS_RAPIDOS.md) y comprueba que el título y la ruta sean nuevos. Copia el PDF autorizado en `public/Nuevo_canto.pdf`. Usa un nombre sencillo con extensión .pdf en minúsculas.

```sh
file public/Nuevo_canto.pdf
node add-song.js "Nuevo canto" "Nuevo_canto.pdf"
git diff -- database/songs.json
git status --short
```

El script reescribe el JSON, recorta el título, añade la extensión si falta y asegura una barra inicial. Pasa solo el nombre del archivo. No copia el PDF, comprueba duplicados ni asigna categoría. Calcula el ID como el máximo numérico actual más uno y lo guarda como texto. Comprueba que no se reutilice un identificador retirado. Si corresponde, añade el campo `categoria` manualmente.

Ejecuta las [pruebas locales](COMANDOS_RAPIDOS.md), confirma una entrada adicional en /canciones y abre el PDF en el visor.

```sh
curl -fsS http://localhost:3000/Nuevo_canto.pdf -o /dev/null
```

Incluye JSON y PDF en el mismo commit de la rama. Abre un Pull Request a main y exige **Validate backend** en verde. Tras el despliegue comprueba la URL de la nueva entrada en el [catálogo compartido](https://lldmweb.onrender.com/canciones).
