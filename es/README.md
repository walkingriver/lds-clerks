# Capacitación para secretarios de barrio y de estaca

Materiales de capacitación para los **secretarios de barrio** y los **secretarios de estaca** que los capacitan.

**Sitio en vivo:** <https://walkingriver.github.io/lds-clerks/es/>

**English:** [Ward and Stake Clerk Training](../) (<https://walkingriver.github.io/lds-clerks/>)

## Guías

- [Guía de preparación](readiness-guide.md): entregar cuando un secretario acaba de recibir el llamamiento
- [Seguimiento de la capacitación](training-follow-up.md): entregar después de algunas semanas de servicio
- [Recursos oficiales, clasificados](official-resources.md): capítulos actuales del Manual General y artículos del Centro de ayuda para secretarios de barrio y de estaca, en ocho categorías, verificados el 17 de diciembre de 2026

## Autoridad

No es una publicación oficial de La Iglesia de Jesucristo de los Santos de los Últimos Días. Siga primero el [Manual General](https://www.churchofjesuschrist.org/study/manual/general-handbook?lang=spa). Donde el manual no diga nada, o donde los líderes de la estaca, del área o de la Iglesia digan otra cosa, siga eso.

Algunas secciones describen lo que hace **Citrus Ridge Florida Stake** como un ejemplo. Su estaca puede hacer las cosas de manera diferente. Pregunte a su secretario de estaca.

Nota: se anunció que TechWiki y el Tech Forum se desactivarían el 15 de diciembre de 2026; el contenido de TechWiki se trasladó al Centro de ayuda y no se anunció ninguna vía de migración para las conversaciones del Tech Forum, así que no espere encontrar allí los temas antiguos del foro. Los enlaces principales del wiki y del foro en tech.churchofjesuschrist.org ahora redirigen a una página de capacitación, pero el sitio espejo techa.churchofjesuschrist.org todavía servía el wiki y el foro cuando se verificó el 17 de diciembre de 2026. Las guías enlazan primero al Centro de ayuda y en segundo lugar al sitio espejo techa, identificado como no oficial, porque puede desaparecer en cualquier momento.

## Desarrollo local

Requiere Ruby y Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Luego abra [http://localhost:4000/lds-clerks/](http://localhost:4000/lds-clerks/).

## Publicación

Envíe los cambios a GitHub:

```bash
git push -u origin main
```

Luego, en el repositorio: **Settings, Pages, Deploy from branch, `main` / `/ (root)`**.

El sitio estará en vivo en <https://walkingriver.github.io/lds-clerks/es/> en uno o dos minutos.
