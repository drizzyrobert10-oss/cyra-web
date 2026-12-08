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
- No hay comando de compilación; la carpeta publicada es la raíz del repositorio.
- Trabajar siempre en una rama aparte y llevar los cambios a `main` mediante merge. Lo que entra en `main` se publica en la web real.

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
