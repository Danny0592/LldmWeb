# Retirar una canción

Crea una [rama de trabajo](COMANDOS_RAPIDOS.md) desde la raíz del backend. El script elimina inmediatamente la **primera** coincidencia de ID exacto o título parcial sin distinguir mayúsculas. Incluso una búsqueda numérica puede coincidir con un título anterior.

Primero sustituye el ejemplo y consulta las coincidencias en orden, sin escribir datos.

```sh
termino='Título de ejemplo'
node -e 'const q=process.argv[1]; console.table(require("./database/songs.json").filter(c=>c.id===q || c.titulo.toLowerCase().includes(q.toLowerCase())))' "$termino"
```

Solo continúa si el término tiene contenido y la primera fila es la canción deseada. Si hay dudas, revisa el objeto directamente en el JSON antes de editarlo. Conserva los IDs restantes.

```sh
node remove-song.js "$termino"
git diff -- database/songs.json
```

El PDF permanece público. Si también debe retirarse, verifica que ninguna otra entrada use su URL y prepara la baja del archivo con `git rm -- public/Nombre_exacto.pdf`. El workflow requiere A_donde_ire.pdf como prueba. Coordina cualquier cambio de esa referencia antes de retirarla.

Ejecuta las [pruebas locales](COMANDOS_RAPIDOS.md) y confirma una entrada menos. Prepara el JSON con `git add -- database/songs.json`, revisa el diff y crea un commit de baja en la rama. Abre un Pull Request a main y espera **Validate backend**. Tras el despliegue verifica la ausencia en el [catálogo](https://lldmweb.onrender.com/canciones) y actualiza los clientes.
