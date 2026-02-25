<script setup>
import { ref, computed, nextTick, onMounted, watch } from "vue";
import { useRoute, useRouter } from "vue-router";
import { marked } from "marked";
import html2canvas from "html2canvas";

import { paginateHtml } from "../lib/pagination";
import { imagePresets, resolvePreset, textColorPresets } from "../lib/presets";
import { buildPageStyle } from "../lib/style";
import { createDebounce } from "../lib/timing";
import { sampleMarkdown } from "../lib/sampleMarkdown";
import { uiText } from "../lib/uiText";
import { decodeMarkdownFromPath, encodeMarkdownToPath } from "../lib/url";
import MarkdownToolbar from "../components/MarkdownToolbar.vue";

const route = useRoute();
const router = useRouter();

// --- State ---
const presetKey = ref("x");
const backgroundColor = ref("#ffffff");
const textColor = ref(textColorPresets[0].value);
const fontSize = ref(22);
const lineHeight = ref(1.55);
const padding = ref(52);
const markdownInput = ref(sampleMarkdown);
const pagesHtml = ref([]); // HTML for each page.
const exporting = ref(false);
const isReady = ref(false);
const isFocused = ref(false);

// --- DOM Refs ---
const measureWrapRef = ref(null);
const measureContentRef = ref(null);
const pageCaptureRef = ref(null);
const markdownTextareaRef = ref(null);

// --- Computed ---
const fullHtml = computed(() => marked.parse(markdownInput.value));

const activePreset = computed(() => resolvePreset(imagePresets, presetKey.value, "x"));

const pageStyle = computed(() =>
  buildPageStyle({
    preset: activePreset.value.preset,
    backgroundColor: backgroundColor.value,
    textColor: textColor.value,
    fontSize: fontSize.value,
    lineHeight: lineHeight.value,
    padding: padding.value,
  })
);

// --- Methods ---

/**
 * Calculates how the HTML should be split into pages based on the container height.
 */
async function paginate() {
  await nextTick();
  const wrap = measureWrapRef.value;
  const content = measureContentRef.value;
  if (!wrap || !content) return;

  const maxHeight = activePreset.value.preset.height;

  const measure = (candidate) => {
    content.innerHTML = `<div class="md-body">${candidate}</div>`;
    return content.scrollHeight;
  };

  pagesHtml.value = paginateHtml({
    html: fullHtml.value,
    maxHeight,
    measure,
    doc: document,
  });
}

const schedulePaginate = createDebounce(() => paginate(), 120);

/**
 * Syncs the markdown input from the URL route parameters.
 */
const syncFromRoute = (encodedValue) => {
  const decoded = decodeMarkdownFromPath(encodedValue);
  if (decoded && decoded !== markdownInput.value) {
    markdownInput.value = decoded;
    // schedulePaginate will be triggered by the watch on markdownInput
  }
};

/**
 * Captures all pages as PNG images and either shares them or triggers downloads.
 */
async function exportAllPng() {
  if (exporting.value) return;
  exporting.value = true;
  try {
    if ("fonts" in document) await document.fonts.ready;

    const preset = activePreset.value.preset;
    const scale = 2;
    const captureNode = pageCaptureRef.value;
    if (!captureNode) return;

    const files = [];

    // Capture each page by swapping content in the capture node
    for (let i = 0; i < pagesHtml.value.length; i++) {
      await nextTick();
      captureNode.querySelector(".md-body").innerHTML = pagesHtml.value[i];

      const canvas = await html2canvas(captureNode, {
        backgroundColor: null,
        scale,
        useCORS: true,
      });

      const filename = `md_${activePreset.value.key}_${preset.width}x${preset.height}_p${String(i + 1).padStart(2, "0")}.png`;
      const blob = await new Promise((resolve) => {
        canvas.toBlob((result) => resolve(result), "image/png");
      });

      if (blob) {
        files.push({ blob, filename });
      }
    }

    if (files.length === 0) return;

    // Handle mobile sharing if available
    const isMobile =
      typeof navigator !== "undefined" &&
      /iPhone|iPad|iPod|Android/i.test(navigator.userAgent || "");
    if (isMobile && navigator.canShare && navigator.share) {
      const shareFiles = files.map(
        ({ blob, filename }) => new File([blob], filename, { type: "image/png" })
      );
      if (navigator.canShare({ files: shareFiles })) {
        try {
          await navigator.share({
            files: shareFiles,
            title: "Markdown to Image",
          });
          return;
        } catch (error) {
          // Fall back to download if share failed or was cancelled
        }
      }
    }

    // Standard download fallback
    const downloadBlob = (blob, filename) => {
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      a.click();
      URL.revokeObjectURL(url);
    };

    files.forEach(({ blob, filename }) => downloadBlob(blob, filename));
  } finally {
    exporting.value = false;
    await nextTick();
    if (pageCaptureRef.value) {
      pageCaptureRef.value.querySelector(".md-body").innerHTML =
        pagesHtml.value[0] || fullHtml.value;
    }
  }
}

// --- Watchers ---

// Watch for changes in markdown or styles to trigger pagination.
watch(
  [markdownInput, presetKey, backgroundColor, textColor, fontSize, lineHeight, padding],
  () => {
    if (isReady.value) {
      schedulePaginate();
    }
  }
);

const debouncedReplace = createDebounce((path) => {
  router.replace({ path });
}, 500);

// Sync route when markdown input changes
watch(markdownInput, (value) => {
  if (!isReady.value) return;
  const targetPath = encodeMarkdownToPath(value);
  if (route.path !== targetPath) {
    debouncedReplace(targetPath);
  }
});

// Sync input when route changes (e.g., browser back/forward)
watch(
  () => route.params.encoded,
  (encodedValue) => {
    syncFromRoute(encodedValue);
  }
);

// --- Lifecycle ---
onMounted(() => {
  syncFromRoute(route.params.encoded);
  paginate();
  isReady.value = true;
});

// --- Expose for testing ---
defineExpose(
  import.meta.env.MODE === "test"
    ? {
        paginate,
        exportAllPng,
        setPageCaptureNode: (node) => {
          pageCaptureRef.value = node;
        },
        measureWrapRef,
        measureContentRef,
        pageCaptureRef,
        pagesHtml,
        fullHtml,
      }
    : {}
);
</script>

<template>
  <div class="min-h-dvh bg-[var(--bg)] text-[var(--text)]">
    <header
      class="z-10 bg-[var(--bg)]/90 backdrop-blur border-b border-[var(--border)] transition-all lg:sticky lg:top-0"
      :class="isFocused ? 'hidden lg:block' : 'sticky top-0'"
    >
      <div class="max-w-6xl mx-auto px-3 py-4 flex flex-wrap gap-4 items-center">
        <h1 class="text-xl font-bold tracking-tight">md2img</h1>

        <div class="flex gap-2 flex-wrap">
          <button
            v-for="(preset, key) in imagePresets"
            :key="key"
            class="px-3 py-1.5 rounded-lg text-sm font-semibold border transition-all"
            :class="presetKey === key ? 'bg-[var(--primary)] text-white border-[var(--primary)] shadow-sm' : 'bg-[var(--surface-elevated)] border-[var(--border)] text-[var(--link)] hover:border-[var(--link)] hover:text-[var(--link-active)]'"
            @click="presetKey = key"
          >
            {{ preset.label }}
          </button>
        </div>

        <div class="flex items-center gap-3 ml-auto flex-wrap">
          <div class="flex items-center gap-2">
            <label class="text-xs text-[var(--muted)]">{{ uiText.backgroundLabel }}</label>
            <input
              type="color"
              v-model="backgroundColor"
              class="h-8 w-8 rounded border border-[var(--border)] cursor-pointer bg-transparent"
            />
          </div>

          <div class="flex items-center gap-2">
            <label class="text-xs text-[var(--muted)]">{{ uiText.textColorLabel }}</label>
            <div class="flex gap-1">
              <button
                v-for="option in textColorPresets"
                :key="option.value"
                class="h-8 px-2 rounded-lg text-xs font-semibold border flex items-center gap-2 transition-all"
                :class="textColor === option.value ? 'bg-[var(--primary)] text-white border-[var(--primary)]' : 'bg-[var(--surface-elevated)] border-[var(--border)] text-[var(--link)] hover:border-[var(--link)] hover:text-[var(--link-active)]'"
                @click="textColor = option.value"
              >
                <span class="inline-block h-3 w-3 rounded-full border border-white/20" :style="{ background: option.value }"></span>
                <span class="hidden sm:inline">{{ option.label }}</span>
              </button>
            </div>
          </div>

          <div class="flex items-center gap-2">
            <label class="text-xs text-[var(--muted)]">{{ uiText.textSizeLabel }}</label>
            <input type="range" min="16" max="30" step="1" v-model.number="fontSize" class="cursor-pointer accent-[var(--primary)]" />
            <span class="text-xs w-8 text-right font-mono text-[var(--muted)]">{{ fontSize }}px</span>
          </div>

          <div class="flex items-center gap-2">
            <label class="text-xs text-[var(--muted)]">{{ uiText.lineHeightLabel }}</label>
            <input type="range" min="1.2" max="1.9" step="0.05" v-model.number="lineHeight" class="cursor-pointer accent-[var(--primary)]" />
            <span class="text-xs w-10 text-right font-mono text-[var(--muted)]">{{ lineHeight.toFixed(2) }}</span>
          </div>

          <button
            class="ml-2 px-4 py-2 rounded-lg bg-[var(--primary)] text-white font-bold shadow-lg hover:brightness-110 active:scale-95 disabled:opacity-50 disabled:scale-100 disabled:cursor-not-allowed transition-all"
            :disabled="exporting"
            @click="exportAllPng"
          >
            {{ exporting ? uiText.savingLabel : `${uiText.savePngLabel} (${pagesHtml.length})` }}
          </button>
        </div>
      </div>
    </header>

    <main class="max-w-6xl mx-auto p-3 grid grid-cols-1 lg:grid-cols-2 gap-4 min-w-0">
      <!-- Editor -->
      <section class="bg-[var(--surface)] rounded-xl border border-[var(--border)] overflow-hidden min-w-0 shadow-sm">
        <div class="px-4 py-2 border-b border-[var(--border)] bg-[var(--surface-elevated)] text-sm font-semibold flex items-center justify-between">
          <span>{{ uiText.markdownLabel }}</span>
          <button
            class="text-xs px-2 py-1 rounded border border-[var(--border)] bg-[var(--surface)] text-[var(--link)] hover:text-[var(--link-active)] hover:border-[var(--link)] transition-colors"
            @click="markdownInput = ''"
          >
            {{ uiText.clearMarkdownLabel }}
          </button>
        </div>
        <textarea
          ref="markdownTextareaRef"
          v-model="markdownInput"
          @focus="isFocused = true"
          @blur="isFocused = false"
          class="w-full h-[45dvh] lg:h-[75dvh] p-4 font-mono text-sm outline-none resize-none bg-transparent transition-all caret-[var(--primary)]"
          :class="isFocused ? 'h-[80dvh] lg:h-[75dvh] pb-[40dvh] lg:pb-4' : ''"
        />
      </section>

      <!-- Preview -->
      <section class="bg-[var(--surface)] rounded-xl border border-[var(--border)] overflow-hidden min-w-0 shadow-sm">
        <div class="px-4 py-2 border-b border-[var(--border)] bg-[var(--surface-elevated)] text-sm font-semibold">
          {{ uiText.previewLabel }} / {{ uiText.pageCountLabel(pagesHtml.length) }}
        </div>

        <div class="p-3 overflow-auto h-[45dvh] lg:h-[75dvh]">
          <div class="flex justify-center min-h-full items-start">
            <div
              ref="pageCaptureRef"
              class="shadow-2xl rounded-sm overflow-hidden"
              :style="pageStyle"
            >
              <div class="md-body" v-html="pagesHtml[0] || fullHtml"></div>
            </div>
          </div>

          <p class="mt-4 text-xs text-[var(--muted)] text-center">
            {{ uiText.splitHint }}
          </p>
        </div>
      </section>
    </main>

    <!-- Hidden area for measuring height. -->
    <div class="fixed -left-[99999px] top-0 opacity-0 pointer-events-none" aria-hidden="true">
      <div ref="measureWrapRef" class="overflow-hidden" :style="pageStyle">
        <div ref="measureContentRef"></div>
      </div>
    </div>

    <MarkdownToolbar :target-ref="markdownTextareaRef" />

    <!-- Mobile save button at the bottom. -->
    <div class="lg:hidden fixed bottom-24 left-4 right-4 z-20" v-if="!isFocused">
      <button
        class="w-full py-4 rounded-xl bg-[var(--primary)] text-white font-bold shadow-2xl hover:brightness-110 active:scale-95 disabled:opacity-50 transition-all"
        :disabled="exporting"
        @click="exportAllPng"
      >
        {{ exporting ? uiText.savingLabel : `${uiText.savePngLabel} (${pagesHtml.length})` }}
      </button>
    </div>
    <div
      class="lg:hidden transition-all"
      :class="isFocused ? 'h-96' : 'h-40'"
    ></div>
  </div>
</template>
