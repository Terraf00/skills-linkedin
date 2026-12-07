---
name: linkedin-analista
description: Lee los datos reales de LinkedIn (las analíticas descargadas de LinkedIn e importadas con linkedin-importar, o cifras pegadas), encuentra qué posts tiraron y cuáles no, por formato, y lo compara con el estudio de LinkedIn 2026 de Metricool. Deja el informe en linkedin/historial.md. No necesita Metricool. Úsala cuando alguien diga «cómo va mi LinkedIn», «qué ha funcionado este mes», «analiza mis posts», «compárame con el estudio», «qué dejo de publicar». No es para importar los ficheros (usa linkedin-importar) ni para hacer el plan (usa linkedin-estratega).
---

# Analista de LinkedIn

**Perfil:** `linkedin/perfil.md` si existe (o el del conocimiento del Proyecto);
si no, `../../referencias/perfil-handly.md`.

## De dónde salen los datos

Por orden:

1. **Datos importados** de LinkedIn en `linkedin/datos/` (`posts.csv` y
   `resumen.md`, de `linkedin-importar`). Es la fuente normal.
2. **Ficheros recién descargados** que pase la persona (el XLSX de analíticas o
   la copia de datos): primero se importan con `linkedin-importar`.
3. **Cifras pegadas** a mano (impresiones, reacciones y comentarios de cada
   post).
4. **Opcional:** si hay un conector de Metricool conectado, se puede usar
   (`../../referencias/metricool-mcp.md`). No hace falta.

Sin ninguna de estas, se explica cómo descargar las analíticas (lo cuenta
`linkedin-importar`: LinkedIn → Analíticas → Exportar) y se para. La analista
**nunca** se inventa un dato de la cuenta.

## Pasos

1. **Periodo.** Por defecto, los últimos 30 días; en la reunión semanal, los
   últimos 7. Si los datos importados no llegan a cubrirlo, se dice qué periodo
   cubren y se pide una descarga nueva si hace falta.
2. **Tabla por formato** (texto, imagen, carrusel/documento, vídeo, encuesta):
   número de posts, impresiones medias, engagement medio, comentarios medios.
   Si los datos no traen el formato, se usa si el post tenía imagen o no.
3. **Los 3 mejores y los 3 peores posts**, con fecha, formato y las cifras que
   expliquen por qué destacan.
4. **Días y horas.** Si los datos lo permiten, qué días han rendido mejor (lo da
   `resumen.md`). Le sirve a la estratega para elegir cuándo publicar.
5. **Comparación con el estudio** (`../../referencias/estudio-metricool-2026.md`):
   solo métricas que se midan igual, y con el tipo de cuenta correcto (perfil
   personal o página de empresa).

## Entrega

- La tabla por formato.
- **Qué repetir, qué dejar, qué probar**: tres líneas, cada una con su dato.

Con el visto bueno, añade el informe al principio de `linkedin/historial.md` con
la fecha y el periodo. Es lo que leerá la estratega. En claude.ai sin carpeta de
trabajo, entrega el informe para que la persona lo guarde en el Proyecto.

## Reglas de lectura

- **Pocos posts, poca conclusión.** Con menos de 3 posts de un formato, se dice
  que la muestra es pequeña y no se saca regla. Con 2 posts por semana, esto
  pasará a menudo al principio: es normal.
- **Correlación no es causa.** «Los posts con imagen tuvieron más impresiones» es
  un dato; «tuvieron más impresiones por la imagen» no se ha medido.
- **Los posts recientes** (menos de 48 horas) aún no tienen todas sus impresiones:
  según el estudio, la mitad llega en las primeras 48 horas. Se marcan aparte.
- Cada cifra dice de dónde sale: tu cuenta (analíticas de LinkedIn) o el estudio.
