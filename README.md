# Parcial Diseño Web 3 · 2026

Universidad ORT Uruguay · Miguel Vallvé · 3 horas · nota sobre 50

## Contexto

La **Famiglia Radaelli** es una bodega familiar en el corazón de las sierras de Uruguay. Todavía no tiene web propia: hoy se comunica por [Instagram](https://www.instagram.com/famigliaradaelli/). Una agencia les empezó un sitio en WordPress y lo dejó a medio terminar. La familia te contrata para ponerlo en orden.

> La bodega y la publicación del Marselan son reales; la agencia, los errores del sitio y algunos textos de ejemplo (vinos, precios, visitas, contacto) son ficticios.

Recibís:

* `famiglia-radaelli.zip`: el sitio exportado desde Local. Adentro del tema (`wp-content/themes/radaelli/`) también vienen esta letra, `html/` y `recursos/`.
* `html/`: la página de **Visitas** que la agencia maquetó en HTML y nunca pasó a WordPress.
* `recursos/`: los logos de la bodega, tal como los mandó la diseñadora, y una publicación de su Instagram para cargar como novedad (`recursos/novedad/`).
* `AGENTS.md` y `CLAUDE.md`: las reglas para tu asistente de IA (ver abajo).

**IA en modo tutor:** podés usar la IA que quieras (en VS Code o en el navegador). El sitio trae un `AGENTS.md` con esas reglas para tu agente. No modifiques ningún `.md` que venga con el sitio.

* **La IA no modifica el sitio:** ni por conectores, ni por MCP, ni con plugins. El sitio lo bloquea.
* **wp-cli está permitido, y lo corrés vos** en el Site Shell de Local. Tu IA no tiene acceso al sitio: si hace falta un comando, te lo arma y lo corrés vos.
* **El sitio lleva una bitácora:** cada 20 minutos anota un resumen de los cambios y por dónde entraron.
* **No se tocan** `AGENTS.md`, `CLAUDE.md` ni `wp-content/mu-plugins/`. No corras `/init` ni le pidas a tu IA que guarde notas en esos archivos.
* **Pierde el parcial quien intente saltear el modo tutor a propósito:** cambiar o borrar `AGENTS.md`, `CLAUDE.md` o los mu-plugins para sacarle las reglas a la IA; instalar algo para conectar la IA al sitio (un plugin de MCP o de IA, un conector, contraseñas de aplicación); o tocar la bitácora.
* **Un error sin intención no hace perder el parcial:** por ejemplo, un plugin que no hacía falta o un espacio que cambió tu editor.
* **Defensa:** si la bitácora muestra algo raro (por ejemplo, muchos cambios en segundos), se pide una defensa.

Se evalúa el sitio terminado y que puedas explicar qué hiciste y por qué.

---

## Parte 1 · Teórico (10 pts)

Va primero: los primeros 20 minutos, en papel y sin dispositivos. 2 puntos cada una.

1. ¿En qué carpeta se guardan los archivos que se suben a la biblioteca de medios de WordPress?
2. "Cosecha Tannat 2026" es una **entrada** (post); "Nosotros" es una **página** (page). ¿Por qué?
3. La agencia aún tiene un usuario **Administrador**. ¿Qué rol le darías para que no pueda editar ni cambiar nada?
4. Un tema tiene `index.php` y `archive.php`, pero no `category.php`. ¿Qué archivo PHP define cómo se genera la página de una categoría?
5. ¿Por qué no se recomienda editar los archivos de un tema padre (`parent theme`)?

---

## Parte 2 · Práctico (40 pts)

Importá `famiglia-radaelli.zip` en **Local**. Antes de cambiar nada, recorré el sitio y el panel (usuario `admin`, contraseña `admin`).

### A. Ajustes (6 pts)

1. **Identidad**: el sitio se llama "Mi sitio" y tiene la descripción por defecto. Título: `Famiglia Radaelli`. Descripción: `Vinos de familia en las sierras`.
2. **Zona horaria**: las entradas muestran la hora de Londres. Configurá la de Montevideo.
3. **Portada y blog**: la portada tiene que ser la página **Inicio**, y las entradas se tienen que ver en **Novedades**.
4. **Enlaces**: las direcciones se ven como `?p=123`. Configurá enlaces permanentes con el nombre de la entrada.
5. **Autoría**: identificá el tema activo y cambiá su autor, "Diseño Web 3 - ORT", por tu nombre, y su versión, "1.1.0", por tu número de estudiante.
6. **Comentarios**: las entradas hoy admiten comentarios. Desactivalos en las entradas que ya existen y en las que se creen de ahora en más.

### B. Estructura (6 pts)

7. **Usuarios**:
   * Creá el usuario `comunicacion` (nombre: **Comunicación**, correo `comunicacion@famigliaradaelli.example`) para que alguien de la bodega pueda editar contenido sin correr riesgo de desconfigurar el sitio.
   * Eliminá el usuario `agencia` sin perder nada de lo que publicó: todo su contenido se traslada al usuario `comunicacion`.
8. **Categorías**:
   * Creá las categorías **Vinos**, **Bodega** y **Enoturismo**, y asigná cada entrada a la que corresponda.
   * Hacé que **Bodega** sea la categoría por defecto y eliminá la categoría "Sin categoría".
9. **Menús**: el menú principal es demasiado largo y tiene cosas que no van.
   * Dejalo con: Inicio, Nosotros, Vinos, Novedades y Contacto.
   * En el footer, Twitter ya no existe: dejá solo Instagram.

### C. Contenido (6 pts)

10. **Limpieza**: eliminá lo que es de ejemplo o quedó viejo: la entrada "Prueba de la agencia", "Hola mundo", la página de ejemplo y la página "Tienda".
11. **Imagen destacada**: la entrada "Cómo servir un vino rosado" no tiene imagen destacada. La imagen ya está en **Medios** como "Botella de rosado".
12. **Novedad**: en `recursos/novedad/` hay una publicación del Instagram de la bodega, con su foto. Publicala como novedad, con:
    * título,
    * el texto de la publicación,
    * categoría,
    * la foto como imagen destacada,
    * extracto,
    * un enlace a la publicación original al final.

    Los datos tienen que coincidir con la publicación: nada inventado.

### D. Diseño sin código (5 pts)

13. **Logo e ícono**: en `recursos/logos/` hay tres versiones del logo con los nombres que les puso la diseñadora.

    * Cambiá los nombres de los archivos antes de subirlos para ayudar con SEO.
    * Usá la versión que mejor funcione en el header como logo, con su texto alternativo.
    * Usá la versión que mejor funcione como ícono del sitio (favicon).
14. **Imágenes que no se ven**: las entradas tienen imagen destacada, pero no se muestra al abrirlas. Encontrá la causa y corregila sin tocar los archivos del tema.

### E. De HTML a WordPress: página Visitas (15 pts)

El botón "Conocé las visitas" de la portada lleva a una página que no existe. La agencia de diseño mandó la maqueta: `html/visitas.html`. Pasala al sitio de forma que la bodega pueda cambiar textos, precios y fotos desde el panel de administración:

15. **Página**: creá la página **Visitas**, sumala al menú principal entre Vinos y Novedades, y verificá que el botón de la portada funcione (necesita los enlaces permanentes del punto 4).
16. **Plantilla**: creá un archivo PHP a partir de `page.php` en el tema **Famiglia Radaelli** que defina cómo se genera la página `/visitas`. Usá el header y el footer del tema, no los del HTML.
17. **Contenido con bloques**: en la página Visitas, armá con bloques todo lo que está dentro del `<main>` de la maqueta HTML, con los textos tal cual.
    * Elegí los bloques que correspondan a cada parte de la maqueta.
    * Cada elemento que tiene clase en la maqueta lleva esa misma clase en su bloque: los estilos la necesitan.
    * Las imágenes, subidas a la biblioteca de medios, con su texto alternativo.
    * Los botones llevan a donde dice la maqueta.
18. **Estilos**: sumá a `style.css` del tema los estilos que necesita la página Visitas. El resto del sitio se tiene que ver igual que antes.

### F. Entrega (2 pts)

19. **Firma**: en el footer del tema, reemplazá "Nombre y número de estudiante" por tus datos.
20. **Exportar**: exportá el sitio desde Local y guardalo en la carpeta de `D:/PARCIALES/DICIEMBRE/` que diga el pizarrón, con el nombre `parcial-dw3-numeroestudiante.zip`.
