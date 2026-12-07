<script setup>
/**
 * Expo Countdown – Slug page [...slug].vue
 * Handles: /year/lang/  e.g. /2025/ja/, /2027/en/
 * Optimized for SSG/SEO with useSeoMeta.
 */
import { ref, onMounted, onUnmounted, computed, watch } from "vue";
import { URL_SETTINGS } from "~/url-scheme.config.js";

// --- Composables ---
const route = useRoute();
const router = useRouter();

definePageMeta({
  validate: (route) => {
    const validYears = ["2025", "2027", "2030"];
    const pathParts = route.path.split("/").filter(Boolean);
    const hasLegacyHints = Boolean(
      route.query.year || route.query.lang ||
      route.query.createPath || route.query.createpath ||
      route.query.clearPath || route.query.clearpath,
    );
    if (hasLegacyHints) return true;
    if (pathParts.length === 0) return true;
    if (pathParts.length === 1) {
      return validYears.includes(pathParts[0]) || pathParts[0] === "ja" || pathParts[0] === "en";
    }
    if (pathParts.length === 2) {
      return validYears.includes(pathParts[0]) && (pathParts[1] === "ja" || pathParts[1] === "en");
    }
    return false;
  },
});

// --- Route Validation ---
function validateRouteOrThrow() {
  const pathParts = route.path.split("/").filter(Boolean);
  const validYears = ["2025", "2027", "2030"];
  const hasValidYear = pathParts.some((part) => validYears.includes(part));
  const isLangOnlyPath = pathParts.length === 1 && (pathParts[0] === "ja" || pathParts[0] === "en");
  const hasLegacyHints = Boolean(
    route.query.year || route.query.lang ||
    route.query.createPath || route.query.createpath ||
    route.query.clearPath || route.query.clearpath,
  );
  if (pathParts.length > 0 && !hasValidYear && !isLangOnlyPath && !hasLegacyHints) {
    throw createError({ statusCode: 404, statusMessage: "Page Not Found", fatal: true });
  }
}

validateRouteOrThrow();

// --- Static Data ---
const expoDates = {
  2025: {
    title: { ja: "2025大阪・関西万博", en: "Expo 2025 Osaka, Kansai, Japan" },
    city: { ja: "大阪", en: "Osaka" },
    keywords: { ja: "大阪万博, 関西万博, 夢洲, Expo 2025", en: "Osaka Expo, Kansai Expo, Yumeshima, Expo 2025" },
    start: "2025-04-13T10:00:00+09:00",
    end: "2025-10-13T20:00:00+09:00",
  },
  2027: {
    title: { ja: "2027年国際園芸博覧会<br>(横浜万博[花博])", en: "Horticultural Expo 2027<br>Yokohama (Flower Expo)" },
    city: { ja: "横浜", en: "Yokohama" },
    keywords: { ja: "横浜万博, 花博, 国際園芸博覧会, Expo 2027", en: "Yokohama Expo, Horticultural Expo, Expo 2027" },
    start: "2027-03-19T00:00:00+09:00",
    end: "2027-09-26T00:00:00+09:00",
  },
  2030: {
    title: { ja: "2030リヤド万博", en: "Expo 2030 Riyadh" },
    city: { ja: "リヤド", en: "Riyadh" },
    keywords: { ja: "リヤド万博, サウジアラビア, Expo 2030", en: "Riyadh Expo, Saudi Arabia, Expo 2030" },
    start: "2030-10-01T00:00:00+03:00",
    end: "2031-03-31T00:00:00+03:00",
  },
};

const texts = {
  ja: { subtitle: "開催からの経過日数カウント", notice: "※表示されているカウントダウンは目安であり、正確な開催時刻とは異なる場合があります。", loading: "読み込み中…" },
  en: { subtitle: "Days Since Opening", notice: "*The displayed countdown is approximate and may not reflect the exact event time.", loading: "Loading..." },
};

const CONFIG = { URL_SCHEME: URL_SETTINGS.urlScheme };

// --- Helpers ---
const getAllYears = () => Object.keys(expoDates).sort((a, b) => Number(a) - Number(b));

const findNearestFutureEvent = (now = Date.now()) =>
  getAllYears().find((yr) => new Date(expoDates[yr].end).getTime() > now) ||
  getAllYears().at(-1);

const parseCreatePath = (value) => {
  if (!value) return {};
  let decoded = value;
  try { decoded = decodeURIComponent(String(value)); } catch { decoded = String(value); }
  const parts = decoded.split("/").filter(Boolean);
  return {
    year: parts.find((p) => /^\d{4}$/.test(p)),
    lang: parts.find((p) => p === "ja" || p === "en"),
  };
};

const normalizeParam = (value) => {
  const raw = Array.isArray(value) ? value[0] : value;
  return typeof raw === "string" ? raw.trim() : "";
};

const hasQueryParam = (value) => {
  if (Array.isArray(value) && value.length > 0) return true;
  return typeof value === "string" && value.trim() !== "";
};

const parseSlugParts = (slugValue) => {
  const slugParts = Array.isArray(slugValue) ? slugValue.map((p) => normalizeParam(p)) : [];
  const year = slugParts.find((p) => /^\d{4}$/.test(p)) || "";
  const langValue = slugParts.find((p) => p === "ja" || p === "en") || "";
  return { year, lang: langValue };
};

// --- Initial State ---
const getInitialState = () => {
  const slug = route.params.slug || [];
  const parsedSlug = parseSlugParts(slug);
  const q = route.query;
  const createPathValue = q.createPath || q.createpath || q.clearPath || q.clearpath;
  const fromCreatePath = parseCreatePath(createPathValue);

  // Check if query params explicitly specify year/lang
  const hasQueryYear = hasQueryParam(q.year);
  const hasQueryLang = hasQueryParam(q.lang);
  
  const queryYear = normalizeParam(q.year);
  const queryLang = normalizeParam(q.lang);
  
  // Priority: 1. URL query params (highest), 2. fromCreatePath, 3. slug, 4. localStorage
  let resYear, resLang;

  if (hasQueryYear) {
    // Query param explicitly set – must use it
    resYear = queryYear && expoDates[queryYear] ? queryYear : findNearestFutureEvent();
  } else {
    resYear = fromCreatePath.year || parsedSlug.year;
    if (!resYear && process.client) {
      const reset = /^(1|on|true)$/i.test(String(q.reset || q.reboot || q.restart));
      if (!reset) {
        const sYear = localStorage.getItem("expoCountdownYear");
        if (sYear && expoDates[sYear]) resYear = sYear;
      }
    }
    if (!resYear) resYear = findNearestFutureEvent();
  }

  if (hasQueryLang) {
    // Query param explicitly set – must use it
    resLang = queryLang === "en" || queryLang === "ja" ? queryLang : "en";
  } else {
    resLang = fromCreatePath.lang || parsedSlug.lang;
    if (!resLang && process.client) {
      const reset = /^(1|on|true)$/i.test(String(q.reset || q.reboot || q.restart));
      if (!reset) {
        const storedLang = localStorage.getItem("expoCountdownLang");
        resLang = storedLang === "jp" ? "ja" : storedLang;
      }
    }
  }

  if (resLang !== "en" && resLang !== "ja") {
    resLang = process.client && navigator.language?.toLowerCase().startsWith("ja")
      ? "ja"
      : "en";
  }

  // Save resolved state to localStorage immediately
  // But only if not explicitly set via query params
  if (process.client) {
    if (!hasQueryLang) localStorage.setItem("expoCountdownLang", resLang);
    if (!hasQueryYear) localStorage.setItem("expoCountdownYear", resYear);
  }

  return { lang: resLang, year: resYear };
};

const initialState = getInitialState();

// --- Reactive State ---
const lang = ref(initialState.lang);
const currentYearKey = ref(initialState.year);
const showDay = ref(true);
const isOngoing = ref(false);

// --- Display Data ---
const mainText = ref(texts[initialState.lang].loading);
const subText = ref("");
let timerId = null;

// --- Calendar Diff ---
function formatYMDHMS(ms) {
  let sec = Math.floor(ms / 1000);
  const y = Math.floor(sec / (365 * 24 * 3600)); sec -= y * 365 * 24 * 3600;
  const mo = Math.floor(sec / (30 * 24 * 3600)); sec -= mo * 30 * 24 * 3600;
  const d = Math.floor(sec / (24 * 3600)); sec -= d * 24 * 3600;
  const h = Math.floor(sec / 3600); sec -= h * 3600;
  const m = Math.floor(sec / 60); sec -= m * 60;
  const isJa = lang.value === "ja";
  const dateParts = [];
  if (y > 0) dateParts.push(`${y}${isJa ? "年" : "y"}`);
  if (mo > 0) dateParts.push(`${mo}${isJa ? "ヶ月" : "mo"}`);
  if (d > 0 || dateParts.length === 0) dateParts.push(`${d}${isJa ? "日" : "d"}`);
  const hourText = `${h}${isJa ? "時間" : "h"}`;
  const minuteSecondText = `${m}${isJa ? "分" : "m"} ${sec}${isJa ? "秒" : "s"}`;
  return `${dateParts.join(" ")}\n${hourText}\n${minuteSecondText}`;
}

// --- SEO ---
const requestUrl = useRequestURL();
const seoData = computed(() => {
  const event = expoDates[currentYearKey.value];
  if (!event) return null;

  const isJa = lang.value === "ja";
  const rawTitle = event.title?.[lang.value] || "";
  const eventTitle = rawTitle.replace(/<br\s*\/?>/gi, " ");
  const title = isJa
    ? `${eventTitle} カウントダウン`
    : `${eventTitle} – Countdown`;
  const description = isJa
    ? `${eventTitle}の開催まで、開催期間中、終了後の経過時間をリアルタイムで表示するカウントダウンタイマーです。`
    : `Real-time countdown timer for ${eventTitle}. Displays time before, during, and after the event.`;
  const eventKeywords = event.keywords?.[lang.value] || "";

  const resolveBaseUrl = (host) => {
    const hostname = (host || "").replace(/:\d+$/, "");
    if (hostname === "hamuzon.github.io") {
      return "https://hamuzon.github.io/expo-countdown";
    }
    if (hostname.startsWith("expo-countdown.")) {
      return `https://${hostname}`;
    }
    if (hostname === "hamusata.f5.si" || hostname.includes("hamuzon-jp.f5.si")) {
      return `https://expo-countdown.${hostname}`;
    }
    return `https://${hostname}`; // Fallback for other domains
  };

  const host = requestUrl.host;
  const baseUrl = resolveBaseUrl(host);
  const prettyUrl = `${baseUrl}/${currentYearKey.value}/${lang.value}/`;

  return { title, description, url: prettyUrl, locale: isJa ? "ja_JP" : "en_US", keywords: eventKeywords };
});

useSeoMeta({
  title: () => seoData.value?.title,
  ogTitle: () => seoData.value?.title,
  description: () => seoData.value?.description,
  ogDescription: () => seoData.value?.description,
  ogUrl: () => seoData.value?.url,
  ogLocale: () => seoData.value?.locale,
  twitterTitle: () => seoData.value?.title,
  twitterDescription: () => seoData.value?.description,
  twitterCard: "summary",
  meta: [{ name: 'keywords', content: () => seoData.value?.keywords }],
});

// Canonical link removed as requested
// --- Actions ---
function toggleLang() {
  lang.value = lang.value === "ja" ? "en" : "ja";
  if (process.client) {
    localStorage.setItem("expoCountdownLang", lang.value);
  }
  updateRoute();
  updateCountdown();
}

function changeYear(y) {
  currentYearKey.value = y;
  if (process.client) {
    localStorage.setItem("expoCountdownYear", y);
  }
  updateRoute();
  updateCountdown();
}

function toggleView() {
  showDay.value = !showDay.value;
  updateCountdown();
}

function buildCanonicalPath(year, language) {
  return `/${year}/${language}/`;
}

function updateRoute() {
  if (!process.client) return;
  const targetYear = String(currentYearKey.value);
  const targetLang = lang.value;

  if (CONFIG.URL_SCHEME === "path") {
    const targetPath = buildCanonicalPath(targetYear, targetLang);
    const q = { ...route.query };
    
    // Check if query params year/lang are present (need normalization)
    const hasYearOrLangQuery = route.query.year || route.query.lang;
    
    // Always remove year/lang/legacy params from query for clean URL
    delete q.year; delete q.lang;
    delete q.createPath; delete q.createpath;
    delete q.clearPath; delete q.clearpath;
    
    // If path is already correct and no year/lang query params, no need to redirect
    if (route.path === targetPath && !hasYearOrLangQuery) return;
    
    router.replace({ path: targetPath, query: q, hash: route.hash });
    return;
  }
  router.replace({ query: { year: targetYear, lang: targetLang }, hash: route.hash });
}

// --- Countdown ---
function updateCountdown() {
  if (!currentYearKey.value) return;
  const event = expoDates[currentYearKey.value];
  if (!event) return;

  const nowMs = Date.now();
  const startMs = new Date(event.start).getTime();
  const endMs = new Date(event.end).getTime();

  if (nowMs >= startMs && nowMs <= endMs) {
    isOngoing.value = true;
    const diffMsStart = nowMs - startMs;
    const diffMsEnd = endMs - nowMs;
    
    if (showDay.value) {
      const diffDays = Math.floor(diffMsStart / (1000 * 60 * 60 * 24)) + 1;
      mainText.value = lang.value === "ja"
        ? `今日は万博の\n${diffDays} 日目`
        : `Today is day\n${diffDays} of the Expo`;
    } else {
      mainText.value = lang.value === "ja"
        ? `開催から:\n${formatYMDHMS(diffMsStart)}`
        : `Since opening:\n${formatYMDHMS(diffMsStart)}`;
    }
    subText.value = lang.value === "ja"
      ? `残り:\n${formatYMDHMS(diffMsEnd)}`
      : `Remaining:\n${formatYMDHMS(diffMsEnd)}`;
  } else {
    isOngoing.value = false;
    subText.value = "";
    if (nowMs < startMs) {
      mainText.value = lang.value === "ja"
        ? `開催まで:\n${formatYMDHMS(startMs - nowMs)}`
        : `Starts in:\n${formatYMDHMS(startMs - nowMs)}`;
    } else {
      mainText.value = lang.value === "ja"
        ? `終了から:\n${formatYMDHMS(nowMs - endMs)}`
        : `Since closing:\n${formatYMDHMS(nowMs - endMs)}`;
    }
  }
}

// --- Computed ---
const availableYears = computed(() =>
  getAllYears().map((y) => ({
    value: y,
    label: y
  }))
);

const eventTitle = computed(() => {
  const event = expoDates[currentYearKey.value];
  if (!event) return "Loading...";
  return event.title[lang.value];
});

const subtitleText = computed(() => texts[lang.value].subtitle);
const noticeText = computed(() => texts[lang.value].notice);

// --- Lifecycle ---
onMounted(() => {
  if (process.client) {
    updateRoute();
  }
  updateCountdown();
  timerId = setInterval(updateCountdown, 1000);
});

// Watch for route changes and update state accordingly
watch(
  () => ({ path: route.path, query: route.query, slug: route.params.slug }),
  () => {
    // Re-initialize state when route or query params change
    const newState = getInitialState();
    lang.value = newState.lang;
    currentYearKey.value = newState.year;
    updateCountdown();
    if (process.client) {
      updateRoute();
    }
  },
  { deep: true }
);

onUnmounted(() => {
  if (timerId) clearInterval(timerId);
});
</script>

<template>
  <div class="container">
    <div class="year-links">
      <button
        v-for="y in availableYears"
        :key="y.value"
        class="year-link"
        :class="{ active: currentYearKey === y.value }"
        @click="changeYear(y.value)"
      >
        {{ y.label }}
      </button>
      <button class="lang-toggle" @click="toggleLang" aria-label="Toggle Language">
        {{ lang === "ja" ? "EN" : "JP" }}
      </button>
    </div>

    <button v-show="isOngoing" class="view-toggle" @click="toggleView">
      {{ lang === "ja" ? "日目／年月日切替" : "Day / YMD Toggle" }}
    </button>

    <h1 id="title" v-html="eventTitle"></h1>
    <h2 id="subtitle">{{ subtitleText }}</h2>

    <CountdownDisplay
      :mainText="mainText"
      :subText="subText"
      :lang="lang"
    />

    <p class="notice" aria-live="polite">{{ noticeText }}</p>

    <AppFooter />
  </div>
</template>

<style scoped>
.container {
  background: rgba(255,255,255,0.07);
  border-radius: 24px;
  padding: 3rem 4rem;
  max-width: 420px;
  width: 100%;
  box-shadow: 0 0 40px rgba(0,229,255,0.5);
  text-align: center;
  position: relative;
}

h1 {
  font-family: 'Orbitron', sans-serif;
  font-size: 2.8rem;
  background: linear-gradient(90deg,#ff0000,#ffcc00,#0066ff);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  text-shadow: 0 0 8px rgba(255,255,255,0.3), 0 0 20px rgba(255,255,255,0.2);
  margin-bottom: 0.3rem;
  word-break: auto-phrase;
  line-height: 1.3;
}

h2 {
  font-family: 'Orbitron', sans-serif;
  font-size: 1.1rem;
  background: linear-gradient(90deg,#00aaff,#00ffdd);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  letter-spacing: 0.15em;
  margin-bottom: 2rem;
}

.year-links { margin-bottom: 1rem; }

.lang-toggle, .year-link, .view-toggle {
  background: rgba(0,229,255,0.15);
  border: none;
  border-radius: 20px;
  color: #00e5ff;
  font-weight: 600;
  padding: 6px 14px;
  cursor: pointer;
  font-family: 'Roboto', sans-serif;
  transition: 0.3s;
  margin: 0 4px;
}

.lang-toggle:hover, .year-link:hover, .view-toggle:hover {
  background: rgba(0,229,255,0.3);
}

.year-link.active {
  background: #00e5ff;
  color: #000;
  box-shadow: 0 0 15px rgba(0,229,255,0.4);
}

.notice {
  font-size: 0.85rem;
  color: #4dd0e1;
  opacity: 0.8;
  margin-top: 1rem;
  letter-spacing: 0.05em;
  line-height: 1.4;
}

@media(max-width:480px){
  .container{padding:2rem 2rem; max-width:320px;}
  h1{font-size:1.6rem;}
  h2{font-size:1rem;margin-bottom:1.5rem;}
}
</style>
