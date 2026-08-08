# Pürphura — Design Tokens (Fase 1)

Fuente: diseño aprobado `PAGINA_WEB_purphura_2025` (PDF de 8 vistas).

## Marca
- **Nombre:** Pürphura
- **Descriptor:** Estudio creativo
- **Qué hace:** Branding, estrategia de marca, social media, audiovisual, packaging, diseño web y asesorías 1:1
- **A quién sirve:** Marcas con propósito en Venezuela y Latam
- **Objetivo del sitio:** Generar contactos / leads (“Trabajemos juntos”)
- **Teléfono:** +58 424-853-7568
- **Instagram:** [@Purphura](https://instagram.com/Purphura)

## Páginas y slugs planeados
| Archivo | Slug planeado | Keyword principal |
|---------|---------------|-------------------|
| `home.html` | `/` | estudio creativo Venezuela |
| `about.html` | `/nosotros` | equipo creativo Purphura |
| `services.html` | `/servicios` | branding y social media |
| `catalogo.html` | `/catalogo` | catálogo diseño de marca |
| `contact.html` | `/contacto` | contacto estudio creativo |

> **Nota Catálogo:** el PDF no incluye una vista dedicada de Catálogo (solo aparece en navegación). Se maquetó una página coherente con el sistema de diseño y los assets de servicios, lista para sustituir cuando llegue el diseño de Figma.

## Color
| Token | Hex | Uso |
|-------|-----|-----|
| `--purple-900` | `#5A2E7B` | fondos profundos, contrastes |
| `--purple-800` | `#6C3C90` | fondo principal |
| `--purple-700` | `#78499D` | hero / superficies |
| `--purple-600` | `#90549C` | gradientes / hover |
| `--lime-400` | `#E6E63E` | acento principal (nav, bordes, marca) |
| `--lime-450` | `#E4E43C` | variantes de acento |
| `--white` | `#FFFFFF` | texto sobre púrpura |
| `--ink` | `#2A1638` | texto sobre lima / formularios |

## Tipografía
- **Familia display / UI:** [Montserrat](https://fonts.google.com/specimen/Montserrat) (Bold / ExtraBold / Black)
- **Familia cuerpo:** Montserrat (Regular / Medium / SemiBold)
- **Estilos clave:**
  - Brand wordmark: ExtraBold/Black, lima, ~clamp(3.5rem, 8vw, 6.5rem)
  - Eyebrow “SOMOS”: tracking amplio, white, uppercase
  - Titulares de sección: Black uppercase
  - Cuerpo: 1rem–1.125rem, line-height 1.55

## Espaciado
- Contenedor max: `1120px`–`1280px`
- Gutter mobile: `1.25rem` / desktop: `2rem`–`3rem`
- Sección vertical: `4rem`–`6rem`
- Radio nav pill: `999px`
- Radio tarjetas de servicio (borde imagen): `0` (marco lima grueso ~6–8px)
- Radio formulario contacto: `1.25rem`–`1.5rem`

## Componentes recurrentes
1. **Nav pill** lima con links púrpura + wordmark a la derecha (páginas internas)
2. **Nav barra** lima con search + menú (home hero)
3. **Marquee de servicios** barra lima: `BRANDING - ESTRATEGIA DE MARCA - SOCIAL MEDIA - AUDIOVISUAL - PACKAGING - WEB DESING`
4. **Service tiles** imagen cuadrada + label blanco uppercase
5. **Service rows** bandas horizontales `TÍTULO = descripción` (púrpura / lima alternados)
6. **Dots** indicadores de slide (decorativos)
7. **Curvas orgánicas** SVG/CSS en fondos (hero, nosotros)

## Motion (mínimo intencional)
1. Entrada suave del hero (fade/slide del wordmark)
2. Hover en tiles de servicio (borde/scale ligero)
3. Transición del CTA / links de nav
