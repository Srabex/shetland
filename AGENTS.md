# AGENTS.md · Shetland (veterinariashetland.com)

- Página de entrada de **Shetland · Clínica veterinaria** (dueña Fabiola), solo perros y gatos, Av. Paseos de Bachíniva 14301 AA, Col. Paseos de Chihuahua. Ficha del cliente: `claude/clientes/shetland.md` en el proyecto Asesor Sebas.
- Repo Srabex/shetland. Sitio estático (modelo Luigi's Clean): HTML/CSS/JS en `public/`, `wrangler.jsonc` con `assets`, sin npm ni compilación. Cloudflare Worker `veterinariashetland`: Import a repository, build command vacío, deploy `npx wrangler deploy`. Dominio `veterinariashetland.com` (comprado en Cloudflare el 18 dic 2026, a nombre de la clienta) + `www` como Custom domains del Worker.
- Marca: ícono media cara sheltie + gato (`icono.svg`, `favicon.svg`), café #452A1D, arena #B98D62 / #D3AC85, crema #F6EFE5; Fraunces 600 (títulos, `fraunces-600.woff2`) y DM Sans (`dmsans.woff2`, subset latín). Manual de identidad en la carpeta de la Mac.
- WhatsApp de citas: 656 554 9602 (`wa.me/526565549602`); cada botón lleva `data-msg` y el script arma "Hola, vengo de su página. <mensaje>" (con `?utm_source=` dice "vi su anuncio y vengo de su página").
- Teléfono: 614 264 6941. Horario L–V 9–20, S–D 9–16. Datos estructurados `VeterinaryCare` en el `<head>`.
- Imagen para compartir `og.jpg` (1200×630). Si cambia, usar nombre nuevo o `?v=2` y pasar la liga por el Depurador de Facebook.
- La sección "Muy pronto: su expediente en tu celular" adelanta la plataforma de Alonso (Railway, PWA); cuando exista, el botón "Acceso" o "Mi mascota" va a esa app.
- Pendiente: fotos reales del consultorio, píxel de Meta (`Lead` al tocar WhatsApp) cuando arranque la pauta.
