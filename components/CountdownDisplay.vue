<script setup>
import { computed, onMounted, onUnmounted, ref } from "vue";

const props = defineProps({
  mainText: String,
  subText: String,
  lang: {
    type: String,
    default: "ja"
  }
});

const currentTimeParts = ref([]);
const isTimeSynced = ref(false);
let timeOffsetMs = 0;
let clockIntervalId;
let syncIntervalId;
let syncTimeoutId;
let isActive = false;

const currentTimeLabel = computed(() => {
  if (!currentTimeParts.value.length) {
    return props.lang === "ja" ? "現在時刻を取得中..." : "Loading current time...";
  }

  const label = props.lang === "ja"
    ? `現在時刻${isTimeSynced.value ? "" : "（API未同期）"}`
    : `Current time${isTimeSynced.value ? "" : " (API not synced)"}`;

  return `${label}: `;
});

function updateCurrentTime() {
  const time = new Date(Date.now() + timeOffsetMs);
  currentTimeParts.value = new Intl.DateTimeFormat(
    props.lang === "ja" ? "ja-JP" : "en-GB",
    {
      timeZone: "Asia/Tokyo",
      year: "numeric",
      month: "2-digit",
      day: "2-digit",
      hour: "2-digit",
      minute: "2-digit",
      second: "2-digit",
      timeZoneName: "short",
      hourCycle: "h23"
    }
  ).formatToParts(time);
}

async function syncCurrentTime() {
  const hostname = window.location.hostname.toLowerCase();
  const apiHost = hostname === "hamuzon-jp.f5.si" ||
    hostname.endsWith(".hamuzon-jp.f5.si")
    ? "https://api-time.hamuzon-jp.f5.si"
    : "https://api-time.hamusata.f5.si";
  const requestStartedAt = Date.now();

  try {
    const response = await fetch(`${apiHost}/api/time`, { cache: "no-store" });
    if (!response.ok) {
      throw new Error(`Time API request failed with status ${response.status}`);
    }

    const data = await response.json();
    const responseReceivedAt = Date.now();
    if (typeof data.unix_ms !== "number" || !Number.isFinite(data.unix_ms)) {
      throw new Error("Time API response did not contain a valid unix_ms value");
    }

    timeOffsetMs =
      data.unix_ms - (requestStartedAt + responseReceivedAt) / 2;
    isTimeSynced.value = true;
    updateCurrentTime();
  } catch (error) {
    timeOffsetMs = 0;
    isTimeSynced.value = false;
    console.error("Failed to synchronize the current time.", error);
    updateCurrentTime();
  }
}

async function syncAtQuarterHourBoundaries() {
  await syncCurrentTime();
  if (!isActive) return;

  const intervalMs = 15 * 60 * 1000;
  const timeMs = Date.now() + timeOffsetMs;
  const delayMs = intervalMs - (timeMs % intervalMs);

  syncTimeoutId = setTimeout(() => {
    void syncCurrentTime();
    syncIntervalId = setInterval(() => void syncCurrentTime(), intervalMs);
  }, delayMs);
}

onMounted(() => {
  isActive = true;
  updateCurrentTime();
  clockIntervalId = setInterval(updateCurrentTime, 1000);
  void syncAtQuarterHourBoundaries();
});

onUnmounted(() => {
  isActive = false;
  clearInterval(clockIntervalId);
  clearInterval(syncIntervalId);
  clearTimeout(syncTimeoutId);
});
</script>

<template>
  <div class="countdown-box">
    <p id="dayDisplay">{{ mainText }}</p>
    <p id="remainDisplay" v-if="subText">{{ subText }}</p>
    <p class="current-time" aria-live="off">
      {{ currentTimeLabel }}
      <span
        v-for="(part, index) in currentTimeParts"
        :key="index"
        :class="{ 'blinking-colon': part.type === 'literal' && part.value.includes(':') }"
      >{{ part.value }}</span>
    </p>
  </div>
</template>

<style scoped>
#dayDisplay {
  font-size: 2.5rem;
  font-weight: 700;
  line-height: 1.35;
  min-height: 5.4em;
  display: flex;
  align-items: center;
  justify-content: center;
  white-space: pre-wrap;
  background: linear-gradient(90deg,#ffcc00,#ff6600,#ffcc00);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  text-shadow: 0 0 10px rgba(255,255,255,0.3);
  margin-bottom: 1.2rem;
}

#remainDisplay {
  font-size: 1.2rem;
  font-weight: 500;
  background: linear-gradient(90deg,#00ffff,#00aaff);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  margin-bottom: 3rem;
  letter-spacing: 0.05em;
}

.current-time {
  color: #80d8ff;
  font-size: 1rem;
  line-height: 1.4;
  margin: 1rem 0;
}

@keyframes colon-blink {
  50% { opacity: 0; }
}

.blinking-colon {
  animation: colon-blink 1s steps(2, start) infinite;
}

@media(max-width:480px){
  #dayDisplay{font-size:2rem;margin-bottom:1rem;}
  #remainDisplay{font-size:1rem;margin-bottom:1rem;}
  .current-time{font-size:0.9rem;}
}

@media (prefers-reduced-motion: reduce) {
  .blinking-colon { animation: none; }
}
</style>
