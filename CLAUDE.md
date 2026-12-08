# CLAUDE.md — Sitio web de CYRA Advisory

## Qué es este proyecto
Sitio web oficial de **CYRA Advisory** (cyra-advisory.com), consultora boutique de ciberseguridad.
Lema: **"Strategy. Security. Resilience."**

Es un sitio estático: toda la web está en `index.html` (estilos, contenido y JavaScript en un solo archivo). No hay frameworks, dependencias ni paso de compilación.

## Reglas obligatorias
1. **Nunca cambiar sin preguntar antes** al dueño del proyecto:
   - textos comerciales (titulares, descripciones de servicios, paquetes, promesas como "24 horas hábiles", aviso de privacidad);
   - precios, plazos o duraciones de los paquetes;
   - datos de contacto (correo, teléfono, WhatsApp, ubicación).
2. **Idioma:** todo el contenido visible del sitio va en **español**. Los nombres de servicios que ya están en inglés (p. ej. "Quick Assessment", "CISO-as-a-Service") se mantienen como están.
3. **Explicar siempre los cambios en lenguaje sencillo**, sin jerga técnica innecesaria: qué se cambió, por qué y cómo se ve o se nota en la web.
4. No cambiar el diseño (colores, tipografías, espaciados, animaciones) salvo que se pida expresamente.

## Identidad visual
| Uso | Color |
|---|---|
| Fondo general de la página | `#08080A` (variable `--black`) |
| Fondo de secciones intercaladas (p. ej. Servicios, Contacto) | `#0E0E10` (variable `--bg`) |
| Texto | `#FFFFFF` |
| Acento (marca) | `#FF6A00` |
| Detalles / líneas / bordes | `#2A2A2F` |

Estos colores están definidos como variables CSS en `:root` al inicio de `index.html` (`--bg`, `--text`, `--orange`, `--line`, entre otras). Usar siempre esas variables en lugar de escribir colores sueltos.

Tipografías: Inter (textos) y JetBrains Mono (etiquetas y detalles técnicos).

## Datos de contacto oficiales
- Correo: **contacto@cyra-advisory.com**
- WhatsApp / teléfono: **+58 422-2200205**, enlace `https://wa.me/584222200205`
- Ubicación: Caracas, Venezuela

## Publicación (Netlify)
- El sitio se publica en **Netlify automáticamente al hacer merge a la rama `main`**.
- La carpeta publicada es la raíz del repositorio. `netlify.toml` define un único "comando de compilación" (`rm -f CLAUDE.md README.md`) que solo quita esos archivos internos del sitio publicado, para que en la web devuelvan 404. No hay otro paso de compilación.
- Trabajar siempre en una rama aparte y llevar los cambios a `main` mediante merge. Lo que entra en `main` se publica en la web real.

## Cabeceras de seguridad (`_headers`)
- `_headers` define HSTS, Content-Security-Policy (CSP) y otras cabeceras que Netlify envía con cada página.
- La CSP solo permite el `<script>` de `index.html` por su huella `sha256`. **Si se modifica cualquier carácter de ese script, hay que recalcular la huella y reemplazarla en `_headers`**; si no, el navegador bloquea el JavaScript (menú, carrusel, formulario...). Para calcularla:
  `python3 -c "import re,hashlib,base64;s=open('index.html',encoding='utf-8').read();print(base64.b64encode(hashlib.sha256(re.findall(r'<script>(.*?)</script>',s,re.S)[0].encode()).digest()).decode())"`
- Si se añade un recurso externo nuevo (fuentes, scripts, imágenes de otro dominio, un iframe...), hay que autorizar su dominio en la CSP.
- En las vistas previas (Deploy Previews y despliegues de ramas), `netlify.toml` añade a la CSP `frame-src https://app.netlify.com` para que funcione la barra de comentarios de Netlify. La web real usa `_headers` tal cual.
- La web real pasa por Cloudflare, que oculta los correos y los muestra con su script `/cdn-cgi/...` (mismo dominio, ya permitido por la CSP). Si se activan otras funciones de Cloudflare que inserten código (Rocket Loader, Zaraz, analíticas...), revisar la CSP.

## Formulario de contacto (Netlify Forms)
El formulario `contacto` de `index.html` depende de Netlify Forms. Para que Netlify lo detecte **deben mantenerse**:
- en la etiqueta `<form>`: `name="contacto"`, `method="POST"`, `data-netlify="true"` y `netlify-honeypot="bot-field"`;
- el campo oculto `<input type="hidden" name="form-name" value="contacto">`;
- el campo trampa antispam `bot-field`.

El JavaScript envía el formulario sin recargar la página (POST a `/`). Si se agrega o renombra un campo, el atributo `name` del HTML es lo que verá Netlify en los envíos.

## Cómo probar cambios
- Abrir `index.html` en el navegador para revisar el diseño (en local, el envío del formulario solo se simula).
- Revisar en tres anchos: escritorio, tablet (≤1024 px) y celular (≤680 px).
- El envío real del formulario solo se puede probar en la web publicada en Netlify (o en un deploy de vista previa).
