# Purphura — Design Tokens (Fase 1)

## Colores

| Token | Hex | Uso |
|-------|-----|-----|
| `--color-purple` | `#7B2D8E` | Fondo principal, texto sobre lime |
| `--color-purple-dark` | `#5A1F6B` | Gradientes, sombras |
| `--color-purple-light` | `#9B4DB0` | Acentos, watermark |
| `--color-lime` | `#D4E600` | Header, bordes, CTA, fondos alternos |
| `--color-lime-dark` | `#B8CC00` | Hover states |
| `--color-white` | `#FFFFFF` | Texto sobre purple, fondos de tarjetas |
| `--color-black` | `#1A1A1A` | Texto secundario |

## Tipografía

| Token | Valor | Uso |
|-------|-------|-----|
| `--font-display` | `'Fredoka', sans-serif` | Logo, títulos grandes, H1 |
| `--font-body` | `'Nunito Sans', sans-serif` | Cuerpo, navegación, formularios |
| `--font-size-h1` | `clamp(2.5rem, 6vw, 5rem)` | Hero principal |
| `--font-size-h2` | `clamp(2rem, 4vw, 3.5rem)` | Secciones |
| `--font-size-h3` | `clamp(1.25rem, 2.5vw, 1.75rem)` | Subsecciones |
| `--font-size-body` | `1rem` | Párrafos |
| `--font-size-small` | `0.875rem` | Footer, etiquetas |
| `--letter-spacing-wide` | `0.35em` | "SOMOS", etiquetas decorativas |

## Espaciados

| Token | Valor |
|-------|-------|
| `--space-xs` | `0.5rem` |
| `--space-sm` | `1rem` |
| `--space-md` | `2rem` |
| `--space-lg` | `4rem` |
| `--space-xl` | `6rem` |
| `--container-max` | `1200px` |
| `--header-height` | `72px` |

## Bordes y radios

| Token | Valor |
|-------|-------|
| `--radius-pill` | `9999px` |
| `--radius-lg` | `24px` |
| `--radius-md` | `12px` |
| `--border-thick` | `6px solid var(--color-lime)` |

## Componentes

- **Header nav**: barra lime con bordes redondeados (pill), links purple
- **Service cards**: imagen con borde lime grueso, label blanco debajo
- **Service rows**: franjas horizontales alternando purple/lime
- **Wave divider**: forma orgánica SVG entre secciones
- **Footer bar**: franja lime con logo, Instagram y teléfono
- **Form inputs**: estilo underline, labels purple sobre fondo blanco

## URLs planeadas (slugs)

| Página | Archivo | Slug |
|--------|---------|------|
| Inicio | `home.html` | `/` |
| Nosotros | `about.html` | `/nosotros` |
| Servicios | `services.html` | `/servicios` |
| Catálogo | `catalog.html` | `/catalogo` |
| Contacto | `contact.html` | `/contacto` |
