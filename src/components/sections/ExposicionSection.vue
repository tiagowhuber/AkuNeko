<template>
  <section id="exposicion" class="brutal-exposicion">
    <div class="expo-container">
      <div class="title-expo-section">
        <h2 class="brutal-title-expo">EXPOSICIONES</h2>
        <div class="accent-line"></div>
        <p class="intro-text">
          El Taller Aku Neko ha expuesto sus trabajos en varias exposiciones.
        </p>
      </div>

      <div class="featured-grid">
        <div class="featured-info">
          <div class="featured-year">{{ featured.year }}</div>
          <h3 class="featured-title">{{ featured.title }}</h3>
          <p class="featured-location">{{ featured.location }}</p>
        </div>
        <a
          v-for="photo in featured.photos"
          :key="photo.image"
          :href="photo.image"
          target="_blank"
          rel="noopener"
          :class="['photo-tile', photo.layout]"
        >
          <img :src="photo.image" :alt="photo.alt" loading="lazy" class="photo-img" />
          <span v-if="photo.caption" class="photo-caption">
            <strong>{{ photo.caption }}</strong>
            <span>{{ photo.artist }}</span>
          </span>
        </a>
      </div>

      <div class="exhibitions-brutal-grid">
        <div class="exhibition-item" v-for="exhibition in exhibitions" :key="exhibition.id">
          <div class="year-badge">{{ exhibition.year }}</div>
          <h3 class="exhibition-title">{{ exhibition.title }}</h3>
          <p class="exhibition-location">{{ exhibition.location }}</p>
        </div>
      </div>

      <div class="press-section">
        <h3 class="press-title">PRENSA</h3>
        <div class="press-grid">
          <div
            v-for="press in pressItems"
            :key="press.id"
            :class="['press-item', { 'press-item-reader': press.embed, 'press-item-page': press.image }]"
          >
            <div v-if="press.embed" class="press-reader">
              <iframe
                :src="press.embed"
                :title="`${press.publication}: ${press.title}`"
                loading="lazy"
                allow="fullscreen"
                allowfullscreen
              ></iframe>
              <a
                :href="press.link"
                target="_blank"
                rel="noopener"
                class="press-reader-tap"
                :aria-label="`Abrir ${press.publication}`"
              ></a>
            </div>
            <a
              v-else-if="press.image"
              :href="press.image"
              target="_blank"
              rel="noopener"
              class="press-page"
            >
              <img :src="press.image" :alt="`${press.publication}: ${press.title}`" loading="lazy" />
            </a>
            <div v-else class="press-icon-wrapper">
              <span class="press-icon">{{ press.icon }}</span>
            </div>
            <div class="press-content">
              <div class="press-pub">{{ press.publication }}</div>
              <p class="press-text">{{ press.title }}</p>
              <div class="press-date">{{ press.date }}</div>
              <a
                v-if="press.link"
                :href="press.link"
                target="_blank"
                rel="noopener"
                class="press-link"
              >
                {{ press.linkText }}
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
interface Exhibition {
  id: number
  title: string
  location: string
  year: string
}

interface Photo {
  image: string
  alt: string
  layout?: string
  caption?: string
  artist?: string
}

interface PressItem {
  id: number
  publication: string
  title: string
  date: string
  icon?: string
  image?: string
  embed?: string
  link?: string
  linkText?: string
}

const photos: Photo[] = [
  {
    image: '/Exposiciones/de-cabeza-al-barro/patas-arriba.jpg',
    alt: 'Escultura de una cabeza invertida sobre piernas de alambre y pies de cerámica',
    layout: 'tile-large',
    caption: 'Patas arriba',
    artist: 'Catherine Huber'
  },
  {
    image: '/Exposiciones/de-cabeza-al-barro/afiche.jpg',
    alt: 'Afiche de la exposición en la fachada del museo',
    layout: 'tile-tall'
  },
  {
    image: '/Exposiciones/de-cabeza-al-barro/angelica.jpg',
    alt: 'Escultura de una cabeza clara con flores azules y cuello de alambre',
    caption: 'Angélica',
    artist: 'Catherine Huber'
  },
  {
    image: '/Exposiciones/de-cabeza-al-barro/cabeza-flor-azul.jpg',
    alt: 'Escultura de una cabeza oscura con una flor azul y aros de metal',
    caption: 'Cabeza',
    artist: 'Sole Simeone'
  },
  {
    image: '/Exposiciones/de-cabeza-al-barro/dama-con-velo.jpg',
    alt: 'Escultura de una cabeza oscura cubierta con un velo de malla de alambre oxidado',
    layout: 'tile-portrait tile-portrait-left',
    caption: 'Dama con Velo',
    artist: 'Loreto Duhalde'
  },
  {
    image: '/Exposiciones/de-cabeza-al-barro/cabeza-catalina-mac-clure.jpg',
    alt: 'Escultura de un busto claro con gorro y cuello alto',
    layout: 'tile-portrait tile-portrait-right',
    caption: 'Cabeza',
    artist: 'Catalina Mac Clure'
  },
  {
    image: '/Exposiciones/de-cabeza-al-barro/el-senor-de-los-tornillos.jpg',
    alt: 'Escultura de una cabeza oscura con una cresta de tornillos oxidados',
    caption: 'El señor de los tornillos',
    artist: 'Catherine Huber'
  },
  {
    image: '/Exposiciones/de-cabeza-al-barro/la-lectora.jpg',
    alt: 'Escultura de una mujer de pelo crespo leyendo un libro, con la cara apoyada en la mano',
    layout: 'tile-lectora',
    caption: 'La lectora',
    artist: 'Loreto Devia'
  },
  {
    image: '/Exposiciones/de-cabeza-al-barro/texto-de-sala.jpg',
    alt: 'Texto de sala de la exposición, por Gisella Morety, Encargada de Colecciones del MOBAT',
    layout: 'tile-text'
  }
]

const featured = {
  title: 'Exposición "¡De cabeza al barro!"',
  location: 'Museo O\'Higginiano - Talca',
  year: '2024',
  photos
}

const exhibitions: Exhibition[] = [
  {
    id: 1,
    title: 'Exposición "Paisajesteka"',
    location: 'Hotel Noi - Santiago de Chile',
    year: '2013'
  },
  {
    id: 2,
    title: 'Exposición "Dialogo...con la cerámica"',
    location: 'Casa del Arte - Talca',
    year: '2015'
  },
  {
    id: 3,
    title: 'Exposición "Breve....encuentro con la cerámica"',
    location: 'Casa del Arte - Talca',
    year: '2016'
  },
  {
    id: 4,
    title: 'Exposición "Textura y forma....en la cerámica"',
    location: 'Casa del Arte - Talca',
    year: '2017'
  }
]

const pressItems: PressItem[] = [
  {
    id: 3,
    publication: 'Diario El Centro',
    title: 'Nuevas exposiciones renuevan la oferta cultural en Talca',
    date: '24 de Agosto 2016',
    image: '/prensa/el-centro-2016.jpg',
    link: '/prensa/el-centro-2016.jpg',
    linkText: 'VER LA PÁGINA'
  },
  {
    id: 1,
    publication: 'Diario El Centro',
    title: 'Exposición de cerámica gres se presenta en Galería Gabriel Pando',
    date: '28 de Octubre 2017',
    icon: '📰'
  },
  {
    id: 2,
    publication: 'Revista Gentes',
    title: 'Gracias a Luis Campos de la Revista Gentes por visitarnos y escribir un tan lindo recuento. Siempre feliz en compartir el arte de la cerámica gres',
    date: '2024',
    embed: 'https://publuu.com/flip-book/279873/1514935/page/32?embed=1',
    link: 'https://publuu.com/flip-book/279873/1514935/page/32',
    linkText: 'LEER LA ENTREVISTA'
  }
]
</script>

<style scoped>
.brutal-exposicion {
  background: var(--cream);
  min-height: 100vh;
  padding: 6rem 2rem 4rem;
  overflow-x: hidden;
}

@media (max-width: 640px) {
  .brutal-exposicion {
    padding: 4rem 1rem 3rem;
  }
}

.expo-container {
  max-width: 1400px;
  margin: 0 auto;
  overflow-x: hidden;
}

.title-expo-section {
  margin-bottom: 5rem;
  overflow-x: hidden;
}

.brutal-title-expo {
  font-family: "Elms Sans", sans-serif;
  font-weight: 900;
  font-size: clamp(3rem, 10vw, 9rem);
  line-height: 0.85;
  letter-spacing: -0.04em;
  text-transform: uppercase;
  color: var(--brutal-black);
  margin-bottom: 1rem;
  overflow-wrap: break-word;
  word-wrap: break-word;
}

@media (max-width: 640px) {
  .brutal-title-expo {
    font-size: clamp(2.2rem, 9vw, 4rem);
    line-height: 0.9;
  }
}

.intro-text {
  max-width: 500px;
  font-size: 1.1rem;
  line-height: 1.5;
  color: var(--brutal-black);
}

.featured-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 1fr;
  gap: 6px;
  background: var(--brutal-black);
  border: 6px solid var(--brutal-black);
  margin-bottom: 3rem;
}

/* Square on desktop: sets the height of every row */
.featured-info {
  grid-column: 4;
  grid-row: 1;
  aspect-ratio: 1;
  background: var(--terracotta);
  color: var(--brutal-black);
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
}

.featured-year {
  font-weight: 900;
  font-size: clamp(2.5rem, 5vw, 4.5rem);
  line-height: 1;
  margin-bottom: auto;
}

.featured-info .featured-title {
  color: var(--brutal-black);
  font-weight: 700;
  font-size: clamp(1.1rem, 1.8vw, 1.6rem);
  line-height: 1.2;
  margin: 1rem 0 0.5rem;
}

.featured-location {
  font-weight: 500;
  margin: 0;
}

.photo-tile {
  position: relative;
  display: block;
  overflow: hidden;
  background: var(--cream);
}

.tile-large {
  grid-column: 1 / span 2;
  grid-row: 1 / span 2;
}

.tile-tall {
  grid-column: 3;
  grid-row: 1 / span 2;
}

.tile-text {
  grid-column: 4;
  grid-row: 2;
}

.tile-portrait {
  grid-row: 3 / span 2;
}

.tile-portrait-left {
  grid-column: 1;
}

.tile-portrait-right {
  grid-column: 4;
}

.photo-img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: 35% 50%;
}

.tile-lectora .photo-img {
  object-position: 50% 38%;
}

.photo-tile:hover .photo-img {
  filter: contrast(1.2);
}

.photo-caption {
  position: absolute;
  left: 0;
  bottom: 0;
  background: var(--brutal-black);
  color: var(--cream);
  padding: 0.5rem 0.75rem;
  font-size: 0.85rem;
  line-height: 1.3;
}

.photo-caption strong,
.photo-caption span {
  display: block;
}

.exhibitions-brutal-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 6px;
  background: var(--brutal-black);
  border: 6px solid var(--brutal-black);
  margin-bottom: 6rem;
}

@media (max-width: 1023px) {
  .exhibitions-brutal-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 1023px) {
  .featured-grid {
    grid-template-columns: repeat(2, 1fr);
    grid-auto-rows: auto;
    gap: 4px;
    border-width: 4px;
  }

  .featured-info,
  .tile-large,
  .tile-tall,
  .tile-text,
  .tile-portrait {
    grid-column: auto;
    grid-row: auto;
  }

  .featured-info {
    grid-column: span 2;
    aspect-ratio: auto;
  }

  .photo-tile {
    aspect-ratio: 1;
  }

  .tile-large,
  .tile-text {
    grid-column: span 2;
  }

  .tile-tall {
    grid-row: span 2;
    aspect-ratio: auto;
  }

  .tile-portrait {
    aspect-ratio: 1 / 2;
  }

  .photo-caption {
    font-size: 0.75rem;
    padding: 0.4rem 0.5rem;
  }
}

@media (max-width: 640px) {
  .title-expo-section {
    margin-bottom: 3rem;
  }
  
  .exhibitions-brutal-grid {
    border: 4px solid var(--brutal-black);
    grid-template-columns: 1fr;
    gap: 4px;
    margin-bottom: 4rem;
  }
}

.exhibition-item {
  background: var(--brutal-white);
  padding: 1.5rem;
}

.year-badge {
  font-family: "Elms Sans", sans-serif;
  font-weight: 900;
  font-size: 1.5rem;
  color: var(--terracotta);
  margin-bottom: 0.75rem;
}

.exhibition-title {
  font-family: "Elms Sans", sans-serif;
  font-weight: 700;
  font-size: 1.3rem;
  color: var(--brutal-black);
  margin-bottom: 0.75rem;
  line-height: 1.2;
}

.exhibition-location {
  color: var(--earth-brown);
  font-weight: 500;
  font-size: 1rem;
}

.press-section {
  border-top: 8px solid var(--brutal-black);
  padding-top: 4rem;
}

.press-title {
  font-family: "Elms Sans", sans-serif;
  font-weight: 900;
  font-size: clamp(3rem, 10vw, 6rem);
  line-height: 0.9;
  letter-spacing: -0.03em;
  text-transform: uppercase;
  color: var(--brutal-black);
  margin-bottom: 3rem;
  text-align: center;
}

.press-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  align-items: start;
  gap: 3rem;
}

@media (max-width: 768px) {
  .press-grid {
    grid-template-columns: 1fr;
  }
}

.press-reader {
  width: 100%;
  height: 56vw;
  max-height: 780px;
  background: var(--brutal-black);
  border-bottom: 4px solid var(--brutal-black);
  position: relative;
}

/* On touch screens a tap opens the magazine full size instead of the small viewer */
.press-reader-tap {
  display: none;
  position: absolute;
  inset: 0;
}

@media (hover: none) {
  .press-reader-tap {
    display: block;
  }
}

@media (max-width: 640px) {
  .press-section {
    padding-top: 3rem;
  }
  
  .press-grid {
    gap: 2rem;
  }
  
  .press-item {
    box-shadow: 6px 6px 0 var(--clay-warm);
    border: 3px solid var(--brutal-black);
  }
  
  .press-item:hover {
    box-shadow: 3px 3px 0 var(--clay-warm);
    transform: translate(3px, 3px);
  }
  
  .press-content {
    padding: 1.5rem;
  }
  
  .press-reader {
    height: 135vw;
    max-height: 80vh;
  }
}

.press-item {
  background: var(--brutal-white);
  border: 4px solid var(--brutal-black);
  padding: 0;
  box-shadow: 8px 8px 0 var(--clay-warm);
  transition: none;
}

.press-item:hover {
  box-shadow: 4px 4px 0 var(--clay-warm);
  transform: translate(4px, 4px);
}

.press-item-reader {
  grid-column: 1 / -1;
}

.press-page {
  display: block;
  background: var(--cream);
  border-bottom: 4px solid var(--brutal-black);
}

.press-page img {
  display: block;
  width: 100%;
  height: auto;
}

@media (min-width: 769px) {
  .press-item-page {
    grid-column: span 2;
  }
}

.press-item-reader:hover {
  box-shadow: 8px 8px 0 var(--clay-warm);
  transform: none;
}

.press-reader iframe {
  width: 100%;
  height: 100%;
  border: 0;
  display: block;
}

.press-link {
  display: inline-block;
  margin-top: 1.5rem;
  padding: 1rem 2rem;
  background: var(--brutal-black);
  color: var(--cream);
  font-weight: 900;
  letter-spacing: 0.1em;
  text-decoration: none;
}

.press-link:hover {
  background: var(--terracotta);
  color: var(--brutal-black);
}

.press-icon-wrapper {
  height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--cream);
  border-bottom: 4px solid var(--brutal-black);
}

.press-icon {
  font-size: 4rem;
}

.press-content {
  padding: 2rem;
}

.press-pub {
  font-family: "Elms Sans", sans-serif;
  font-weight: 900;
  font-size: 1.1rem;
  color: var(--brutal-black);
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.press-text {
  font-size: 0.95rem;
  color: var(--earth-brown);
  margin-bottom: 1rem;
  line-height: 1.5;
}

.press-date {
  font-family: "Elms Sans", sans-serif;
  font-weight: 700;
  color: var(--terracotta);
  font-size: 0.9rem;
}
</style>
