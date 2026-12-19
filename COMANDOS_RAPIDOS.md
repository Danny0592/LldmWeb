# Desarrollo y revisión del backend

Trabaja desde la raíz de lldmcantos-backend. Comprueba el remoto y el estado antes de cambiar de rama. Si hay trabajo pendiente, consérvalo y continúa en su rama cuando corresponda.

```sh
git remote -v
git status -sb
git diff
git diff --cached
```

## Crear una rama

Para una tarea nueva con el árbol limpio, adapta el nombre al cambio.

```sh
git fetch origin
git switch -c feature/agregar-canto origin/main
```

## Pruebas locales

Con Node.js 22 ejecuta estos comandos.

```sh
npm ci
npm audit --audit-level=moderate
node --check index.js
npm start
```

En otra terminal verifica el estado, el número esperado de entradas y la partitura de control. El punto de partida es 618 canciones. Ajusta la expectativa según las altas y bajas.

```sh
curl -fsS http://localhost:3000/health
curl -fsS http://localhost:3000/canciones | node -pe "JSON.parse(require('fs').readFileSync(0)).length"
curl -fsS http://localhost:3000/A_donde_ire.pdf -o /dev/null -w '%{http_code}\n'
git diff HEAD --check
git status --short
```

Detén el servidor con Ctrl+C.

## Publicar la rama para revisión

Prepara solo los archivos de la tarea. Este ejemplo corresponde al [alta](AGREGAR_CANCION.md).

```sh
git add -- database/songs.json public/Nuevo_canto.pdf
git diff --cached --stat
git diff --cached --check
git diff --cached -- database/songs.json
git commit -m "feat: agregar Nuevo canto"
git push -u origin HEAD
```

Abre un Pull Request hacia main, describe las pruebas y revisa el diff completo. Espera a que pase **Validate backend** antes de integrar. Si falla, corrige en la misma rama con otro commit. Tras el despliegue comprueba [salud](https://lldmweb.onrender.com/health), [catálogo](https://lldmweb.onrender.com/canciones) y el PDF afectado.
