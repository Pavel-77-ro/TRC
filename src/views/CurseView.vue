<script setup>
import { onMounted } from 'vue';
import InteriorPage from '@/components/InteriorPage.vue';

const foodStop = 'Punct alimentare';
const waterStop = 'Punct hidratare';
const races = [
  {
    title: 'Maraton',
    distance: '44,4',
    id: '3437752999460049836',
    gpx: 'Maraton-TRC-2027.gpx',
    stops: [
      ['9,3', foodStop],
      ['14,1', waterStop],
      ['23', foodStop],
      ['32', waterStop],
      ['39', foodStop]
    ]
  },
  {
    title: 'Semimaraton',
    distance: '21',
    id: '3461073468052483520',
    mapHash: '10.44/45.6106/24.3467',
    gpx: 'Semimaraton-TRC-2026.gpx',
    stops: [
      ['6', foodStop],
      ['14', waterStop],
      ['19', foodStop]
    ]
  },
  {
    title: 'Cros',
    distance: '11',
    id: '3251197710336262238',
    mapHash: '11.28/45.6197/24.3106',
    gpx: 'TRC-cros.gpx',
    stops: [
      ['4,6', waterStop],
      ['9,3', foodStop]
    ]
  }
];

function loadStravaScript() {
  return new Promise((resolve, reject) => {
    if (document.getElementById('strava-embed-script')) {
      return resolve(); // Script already loaded
    }
    const script = document.createElement('script');
    script.id = 'strava-embed-script';
    script.src = 'https://strava-embeds.com/embed.js';
    script.onload = resolve;
    script.onerror = reject;
    document.body.appendChild(script);
  });
}

onMounted(async () => {
  try {
    await loadStravaScript();
    if (window.StravaEmbed) {
      window.StravaEmbed.init();
    }
  } catch (error) {
    console.error('Failed to load Strava embed script', error);
  }
});
</script>

<template>
  <InteriorPage
    title="Curse"
    eyebrow="Turnu Roșu Challenge 2027 · 05.06.2027 · Turnu Roșu"
    description="Compară traseele, vezi unde găsești punctele de alimentare și descarcă fișierul GPX pentru cursa ta."
  >
    <div class="race-grid">
      <section v-for="race in races" :key="race.id" class="race-card">
        <div class="race-info">
          <h2>{{ race.title }} <span>{{ race.distance }} km</span></h2>
          <h3>Puncte pe traseu</h3>
          <ol>
            <li v-for="[km, service] in race.stops" :key="km">
              <strong>km {{ km }}</strong>{{ service }}
            </li>
          </ol>
        </div>
        <div class="race-map">
          <div
            class="strava-embed-placeholder"
            data-embed-type="route"
            :data-embed-id="race.id"
            data-units="metric"
            data-full-width="true"
            data-style="standard"
            data-terrain="3d"
            :data-map-hash="race.mapHash"
            data-club-id="1338252"
            data-from-embed="true"
          ></div>
        </div>
        <div class="race-actions">
          <a
            :href="'/strava/' + race.gpx"
            :aria-label="'Descarcă GPX pentru ' + race.title"
            download
            class="trc-button trc-button-dark"
          >
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor"
              stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M12 3v12m-5-5 5 5 5-5M4 16v5h16v-5" />
            </svg>
            Descarcă GPX
          </a>
          <a
            :href="'https://www.strava.com/routes/' + race.id"
            :aria-label="'Vezi pe Strava – ' + race.title"
            target="_blank"
            rel="noopener noreferrer"
          >Vezi pe Strava <span aria-hidden="true">↗</span></a>
        </div>
      </section>
    </div>
  </InteriorPage>
</template>

<style scoped>
.race-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}
.race-card {
  display: flex;
  flex-direction: column;
  background: white;
  border-radius: 16px;
  overflow: hidden;
}
.race-info {
  padding: 24px;
  flex: 1;
}
h2, .race-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}
h2 {
  font-size: 24px;
  line-height: 1.2;
  font-weight: 700;
  letter-spacing: -0.035em;
}
h2 span {
  color: #c90e32;
  font-size: 20px;
  letter-spacing: -0.02em;
}
h3 {
  margin: 20px 0 8px;
  padding-top: 16px;
  border-top: 1px solid var(--trc-paper);
  font-size: 12px;
  font-weight: 600;
  color: var(--trc-muted);
}
li {
  display: grid;
  grid-template-columns: 76px 1fr;
  position: relative;
  padding: 5px 0 5px 20px;
  font-size: 14px;
  line-height: 20px;
}
li::before, li:not(:last-child)::after {
  content: '';
  position: absolute;
  top: 15px;
  left: 4px;
  width: 2px;
  height: 100%;
  background: #ffd2da;
}
li::before {
  top: 11px;
  left: 1px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--trc-accent);
  z-index: 1;
}
.race-map {
  width: 100%;
}
.race-actions {
  padding: 18px 20px;
  font-size: 13px;
  font-weight: 600;
}
.race-actions .trc-button {
  width: auto;
  padding-inline: 16px;
  gap: 8px;
}
.race-actions a:last-child {
  padding-block: 10px;
}
.race-actions a:last-child:hover {
  text-decoration: underline;
}
@media (max-width: 1050px) {
  .race-grid {
    grid-template-columns: minmax(0, 600px);
    justify-content: center;
  }
}
@media (max-width: 400px) {
  .race-info, .race-actions {
    padding: 16px;
  }
  .race-actions {
    justify-content: center;
  }
}
</style>
