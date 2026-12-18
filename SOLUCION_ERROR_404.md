# Diagnosticar un PDF con error 404

Desde la raíz del backend compara una partitura conocida con la ruta afectada. Sustituye el nombre del ejemplo por el que devuelve el catálogo. Conserva mayúsculas, acentos y extensión. Usa la URL codificada para HTTP si hay espacios.

```sh
base=https://lldmweb.onrender.com
curl -fsS "$base/health"
curl -fsS "$base/canciones" | node -pe 'JSON.parse(require("fs").readFileSync(0)).filter(c=>c.url.endsWith("/A_donde_ire.pdf"))'
curl -sS -o /dev/null -w '%{http_code} %{content_type}\n' "$base/A_donde_ire.pdf"
git ls-files --error-unmatch -- public/A_donde_ire.pdf
git ls-tree -r --name-only HEAD -- public/A_donde_ire.pdf
```

- Si falla /health, revisa el estado y los logs del servicio en Render. Si responde, comprueba que baseUrl coincida con el dominio esperado.
- Si falta la entrada, revisa el JSON y los logs de lectura. El catálogo de respaldo puede ocultar errores del archivo. Una baja del catálogo no elimina el PDF.
- Si falla solo el PDF, compara la ruta con el nombre registrado en Git. La URL pública omite el directorio public. Un archivo local sin registrar no llega al despliegue.
- Si funciona en local pero falla en producción, compara el commit desplegado con el que contiene el PDF y verifica el directorio de arranque. Si funciona por HTTP, revisa la URL guardada por el cliente y sincroniza su catálogo.

Para corregir una ruta o recuperar un PDF, sigue el [flujo de trabajo](COMANDOS_RAPIDOS.md). Prueba en local, crea un commit en una rama y abre un Pull Request hacia main. Espera **Validate backend** y revisa el PDF concreto tras el despliegue. CI solo descarga el archivo de control.
