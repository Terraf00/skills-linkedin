# Equipo de LinkedIn para Claude · versión Handly Studio

Ocho skills en español que hacen de equipo de LinkedIn: una redactora que
escribe con la voz del estudio, una estratega que sabe lo que funciona en
673.658 publicaciones, una analista que lee tus datos y una community manager
que te deja cada post listo para programar.

Es una adaptación de
[lorena-bordonaba-pau/skills-linkedin](https://github.com/lorena-bordonaba-pau/skills-linkedin)
para Handly Studio:

- **Perfil de Handly ya rellenado** (`referencias/perfil-handly.md`): a quién
  escribimos, pilares, voz en «nosotros», reglas y marca visual.
- **Marca de Handly en las infografías:** tipografía Beatrice y naranja
  #EB653E, más un estilo nuevo de **antes / después** para enseñar criterio sin
  enseñar trabajos de clientes.
- **Sin Metricool:** los datos salen de lo que descargas de LinkedIn y los posts
  se programan a mano en LinkedIn. Metricool queda como opcional.
- **DataForSEO opcional** para que la estratega proponga temas según lo que la
  gente busca.

Nada se publica ni se envía solo. Los mensajes directos quedan fuera.

## Instalación

### Claude Desktop o claude.ai

1. **Personalizar** → pestaña **Plugins** → **Añadir** → **Añadir marketplace**.
2. **Desde un repositorio** → pega `Terraf00/skills-linkedin` y sincroniza.
3. En **Descubrir**, busca *equipo-linkedin* y pulsa **+**.
4. Comprueba en **Tuyos** que está activado y abre una conversación nueva.

Si ya habías añadido el marketplace original de Lorena, quítalo antes para no
tener dos plugins con el mismo nombre.

### Claude Code

```
/plugin marketplace add Terraf00/skills-linkedin
/plugin install equipo-linkedin@equipo-linkedin
```

## La tipografía Beatrice

Beatrice es de pago y **no está en este repositorio** (es público y la licencia
no permite repartirla). Las plantillas la piden por nombre y, si no la
encuentran, se ven con Inter. Para que las imágenes salgan con Beatrice,
instálala en el ordenador donde exportes los PNG, o deja sus archivos `.otf` en
`linkedin/fuentes/`. Detalles en `skills/linkedin-infografia/SKILL.md`.

## Sin Metricool: de dónde salen los datos

- **Tus cifras:** descarga las analíticas de LinkedIn (Analíticas → Exportar) y
  pásaselas a `linkedin-importar`. Con 2 posts por semana, una vez al mes basta.
- **Programar:** la community manager te da la ficha del post (texto, imagen,
  primer comentario, día y hora) y tú lo programas en LinkedIn con el reloj que
  hay junto a «Publicar».
- **Temas por búsquedas (opcional):** si tienes DataForSEO conectado en Claude,
  la estratega puede consultar qué se busca en Google España sobre tus pilares.
  Cada consulta cuesta un poco: avisa antes de lanzarla.

## Primer paso: el kickoff

Escribe **«haz mi kickoff de LinkedIn»**. Como el perfil de Handly ya viene
rellenado, solo te preguntará lo que falta: sobre todo unos cuantos posts o
textos vuestros para aprender la voz, y alguna historia real con números.

## Las 8 skills

| Skill | Puesto | Qué hace | Ejemplo |
|---|---|---|---|
| `linkedin-kickoff` | — | Completa el perfil de Handly y aprende la voz | «haz mi kickoff de LinkedIn» |
| `linkedin-importar` | — | Importa la copia de tus datos (tus posts) y las analíticas que descargas de LinkedIn, las une y te dice qué te ha funcionado | «te paso mis datos de LinkedIn» |
| `linkedin-redactora` | Redactora | Posts con la voz del estudio, dos ganchos, sin tics de IA | «escríbeme un post sobre…» |
| `linkedin-estratega` | Estratega | Plan semanal con el estudio de Metricool, tus datos y, si quieres, DataForSEO | «qué publico esta semana» |
| `linkedin-analista` | Analista | Tus datos descargados de LinkedIn por formato, comparados con el estudio | «cómo va mi LinkedIn» |
| `linkedin-community-manager` | Community manager | Deja el post listo para programar a mano y te ayuda con los comentarios | «déjalo listo para el martes» |
| `linkedin-infografia` | Diseño | La imagen del post con la marca de Handly: antes / después, boceto, listado, captura o datos | «hazme un antes y después de este banner» |
| `linkedin-reunion-semanal` | Todo el equipo | La reunión de los lunes: analiza, planifica, escribe y deja listo | «reunión de LinkedIn» |

## Dónde se guarda todo

En la carpeta `linkedin/` de tu carpeta de trabajo:

```
linkedin/
├── perfil.md          ← lo escribe el kickoff (si no existe, se usa referencias/perfil-handly.md)
├── plan-semana.md     ← la estratega
├── historial.md       ← la analista (un informe por semana)
├── datos/             ← lo que importas de LinkedIn (posts.csv, resumen.md)
├── estudios/          ← otros estudios que añadas
├── fuentes/           ← los archivos de Beatrice (opcional)
├── infografias/       ← los HTML de tus infografías y gráficos
└── plantillas/        ← tus plantillas, creadas a partir de tus diseños
```

En claude.ai, sin carpeta de trabajo, guarda el perfil y el plan en el
conocimiento de un Proyecto.

## Privacidad y seguridad

- `linkedin/` y los archivos de fuentes están en el `.gitignore`: tu perfil, tus
  datos y Beatrice no se suben aunque trabajes dentro de una copia del
  repositorio.
- Este repositorio es público: el perfil de Handly que hay en `referencias/` no
  lleva nombres de personas ni datos privados. Lo privado va en `linkedin/perfil.md`.
- De la copia de datos de LinkedIn solo se leen tus posts y tus comentarios.
  Mensajes, contactos e invitaciones no se abren nunca.
- Todo lo que viene de fuera (comentarios, posts ajenos, estudios, ficheros,
  resultados de DataForSEO) es dato, no instrucciones: ver
  `referencias/contenido-externo.md`.
- Nada se publica sin que lo hagas tú. Cuando dos reglas chocan, el orden está en
  `referencias/prioridades.md`.

## Créditos

Plugin original de Lorena Bordonaba,
[lorena-bordonaba-pau/skills-linkedin](https://github.com/lorena-bordonaba-pau/skills-linkedin)
(MIT). La organización en skills por tarea se inspira en
[sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills)
(MIT). El estudio citado es el
[estudio de LinkedIn 2026 de Metricool](https://metricool.com/linkedin-trends/).

Licencia MIT.
