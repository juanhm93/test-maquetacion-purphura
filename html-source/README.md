# html-source — Pürphura (Skill 1)

Set HTML/CSS semántico listo para **Skill 2 (exportación a WordPress)**.

## Archivos
| Archivo | Página | Slug planeado |
|---------|--------|---------------|
| `home.html` | Inicio | `/` |
| `about.html` | Nosotros | `/nosotros` |
| `services.html` | Servicios | `/servicios` |
| `catalogo.html` | Catálogo | `/catalogo` |
| `contact.html` | Contacto | `/contacto` |
| `styles.css` | Estilos compartidos | — |
| `design-tokens.md` | Tokens Fase 1 | — |
| `assets/` | Imágenes extraídas del diseño | — |

## Cómo revisar
Abrir `home.html` en el navegador (o servir la carpeta con un static server).

```bash
cd html-source && python3 -m http.server 8080
```

## Estado
- Maquetación basada en el PDF de diseño aprobado (8 vistas).
- SEO on-page aplicado (title, meta, H1, OG/Twitter, JSON-LD, canonical, alts, semántica).
- Comentarios de sección (`<!-- HERO -->`, etc.) listos para trocear en Skill 2.
- **Catálogo:** no había vista dedicada en el PDF; página puente con el sistema de diseño.
