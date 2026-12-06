# Instrucciones del proyecto

## Edición de videos en crudo: efectos de sonido

Cada vez que el usuario pase un video en crudo para editar:

- Usá siempre la skill `biblioteca-sonidos` (en `.claude/skills/biblioteca-sonidos/` de este repositorio o en `~/.claude/skills/biblioteca-sonidos/`) y seguí sus reglas de mezcla.
- Agregá los efectos de sonido del usuario en tres tipos de momento:
  - **Cortes:** transiciones entre tomas o secciones.
  - **Textos:** títulos, palabras clave y subtítulos destacados que aparecen en pantalla.
  - **Gráficos:** gráficos, tarjetas, capturas y animaciones.
- **Nunca tapes la voz del usuario.** Los efectos van siempre por debajo de la voz: la pista de efectos completa queda unos 10–12 dB por debajo. Si un efecto choca con una palabra importante, bajalo, movelo o sacalo.
- Antes de mezclar, mostrale al usuario la tabla «momento del video → efecto» para que la apruebe, como pide la skill.
