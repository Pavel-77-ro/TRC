<script setup>
import { onMounted, onUnmounted, ref, computed } from 'vue';
import KadenzaWidget from '@/components/KadenzaWidget.vue';
import { kadenza } from '@/data/kadenza';

const form = ref(null);
const races = ref([]);
const unavailable = ref(false);
const race = ref(null);
const products = ref(0);
const quotedTotal = ref(null);
const fee = computed(() => race.value?.pricing?.currentPrice ?? null);
const total = computed(
  () =>
    quotedTotal.value ??
    (race.value && fee.value == null ? null : (fee.value ?? 0) + products.value)
);
const currency = new Intl.NumberFormat('ro-RO', { maximumFractionDigits: 2 });
const money = (value) => (value == null ? '—' : currency.format(value) + ' RON');
const controller = new AbortController();
let timer;
let observer;

const tariff = computed(() => {
  const prices = race.value ? [race.value] : races.value;
  const tier = prices[0]?.pricing;
  if (
    !tier?.tierName ||
    !prices.every(
      (r) =>
        r.pricing?.tierName === tier.tierName &&
        r.pricing?.nextTierStartDate === tier.nextTierStartDate
    )
  )
    return '';
  const end = tier.nextTierStartDate?.slice(0, 10).split('-').reverse().join('.');
  return 'Tarife ' + tier.tierName + (end ? ', valabile până pe ' + end : '') + '.';
});

// Kadenza exposes an open shadow root but no event for individual selections.
// Read only the race cards and monetary rows, never participant form fields.
function syncSummary(root) {
  const cards = [...root.querySelectorAll('.text-lg')]
    .map((title) => ({
      race: races.value.find((r) => r.name === title.textContent.trim()),
      card: title.closest('.cursor-pointer, .cursor-not-allowed')
    }))
    .filter((item) => item.race && item.card);
  if (
    cards.length ||
    root.querySelector('[data-testid="auth-step"], [data-testid="racer-login-step"]')
  ) {
    const selected =
      cards.find(
        ({ card }) =>
          card.classList.contains('ring-primary/40') || card.querySelector('input:checked')
      )?.race ?? null;
    if (selected !== race.value) products.value = 0;
    race.value = selected;
    quotedTotal.value = null;
  }
  if (!race.value) return;
  for (const label of root.querySelectorAll('span:first-child')) {
    if (label.children.length || !label.nextElementSibling?.matches('span:last-child')) continue;
    const key = label.textContent.trim().toLowerCase();
    if (!/^(subtotal|total)/.test(key)) continue;
    const amount = label.nextElementSibling.textContent
      .trim()
      .replace(/\s/g, '')
      .replace(/,(?=\d{3}\.)/g, '')
      .match(/^(?:RON|lei)?(\d+(?:[.,]\d{1,2})?)(?:RON|lei)?$/i);
    if (!amount) continue;
    const value = Number(amount[1].replace(',', '.'));
    if (/^subtotal|^total produse/.test(key)) {
      products.value = value;
      quotedTotal.value = null;
    } else if (/^total(:| de plată)?$/.test(key)) quotedTotal.value = value;
  }
}

function connect() {
  const root = form.value?.querySelector('kadenza-registration')?.shadowRoot;
  if (!root) {
    if (!form.value?.querySelector('[role="alert"]')) timer = setTimeout(connect, 250);
    return;
  }
  observer = new MutationObserver(() => syncSummary(root));
  observer.observe(root, {
    subtree: true,
    childList: true,
    characterData: true,
    attributes: true,
    attributeFilter: ['class', 'checked']
  });
  syncSummary(root);
}
onMounted(async () => {
  try {
    const response = await fetch(`${kadenza.host}/api/competitions/by-id/${kadenza.competition}`, {
      signal: controller.signal
    });
    if (!response.ok) throw new Error('Tarife indisponibile');
    races.value = (await response.json()).races;
    if (!controller.signal.aborted) connect();
  } catch {
    unavailable.value = true;
  }
});
onUnmounted(() => {
  controller.abort();
  clearTimeout(timer);
  observer?.disconnect();
});
</script>

<template>
  <div class="trc-wrap registration">
    <h1 class="text-2xl font-semibold my-6 text-center">
      Formular de înscriere Turnu Roșu Challenge
    </h1>
    <div class="registration-layout">
      <div ref="form" class="registration-form"><KadenzaWidget /></div>
      <aside class="summary" aria-labelledby="summary-heading">
        <h2 id="summary-heading">Rezumat înscriere</h2>
        <p v-if="unavailable" role="status">
          Tarifele nu sunt disponibile momentan. Verifică totalul în formularul Kadenza înainte de
          plată.
        </p>
        <template v-else>
          <div class="selection">
            <strong>{{ race?.name ?? 'Nicio cursă selectată' }}</strong>
            <p>{{ race ? race.distance : 'Alege o cursă la pasul 2' }}</p>
          </div>
          <dl aria-live="polite" aria-atomic="true">
            <div>
              <dt>Taxă de participare</dt>
              <dd>{{ money(fee) }}</dd>
            </div>
            <div>
              <dt>Produse</dt>
              <dd>{{ money(products) }}</dd>
            </div>
            <div class="total">
              <dt>Total</dt>
              <dd>{{ money(total) }}</dd>
            </div>
          </dl>
          <p>{{ tariff }} Plata se face online, securizat, prin Netopia Payments.</p>
        </template>
      </aside>
    </div>
  </div>
</template>

<style scoped>
.registration-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 352px;
  align-items: start;
  gap: clamp(24px, 5vw, 64px);
}
.registration-form {
  min-width: 0;
}
.summary,
.summary dl {
  display: grid;
  gap: 16px;
}
.summary {
  position: sticky;
  top: 156px;
  background: white;
  padding: 32px;
  border-radius: 16px;
  color: var(--trc-ink);
  font-size: 16px;
  line-height: 24px;
}
.summary h2,
.total {
  font-size: 24px;
  line-height: 32px;
  font-weight: 700;
}
.summary p,
.selection {
  font-size: 12px;
  line-height: 16px;
}
.selection strong {
  display: block;
  font-weight: 500;
  margin-bottom: 4px;
}
.summary p,
.summary dt {
  color: #746864;
}
.summary dl,
.total {
  border-top: 1px solid #d9d9d9;
  padding-top: 16px;
}
.summary dl > div {
  display: flex;
  justify-content: space-between;
  gap: 8px;
}
.summary .total dt {
  color: inherit;
}
.total dd {
  color: var(--trc-accent);
}
@media (max-width: 1000px) {
  .registration-layout {
    grid-template-columns: minmax(0, 1fr);
  }
  .summary {
    position: static;
    padding: 24px;
  }
}
</style>
