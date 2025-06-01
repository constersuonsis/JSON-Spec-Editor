<template>
  <div class="app-shell">
    <header class="topbar">
      <div>
        <p class="eyebrow">Vue 3 SPA</p>
        <h1>JSON Spec Editor</h1>
      </div>
      <div class="metrics">
        <span class="metric-chip">Fields: {{ stats.fields }}</span>
        <span class="metric-chip">Depth: {{ stats.depth }}</span>
        <span class="metric-chip">Bytes: {{ stats.bytes }}</span>
      </div>
    </header>

    <main ref="splitRoot" class="workspace" :style="workspaceStyle">
      <section class="pane pane-left">
        <div class="card">
          <div class="card-head">
            <h2>Spec Editor</h2>
            <div class="actions">
              <button class="btn btn-muted" type="button" @click="resetDemo">
                Reset
              </button>
              <button class="btn" type="button" @click="applySpec">
                Apply
              </button>
            </div>
          </div>
          <textarea
            v-model="specInput"
            class="spec-input"
            spellcheck="false"
            @keydown.ctrl.enter.prevent="applySpec"
          />
          <p v-if="specError" class="error">{{ specError }}</p>
        </div>

        <div class="card">
          <h2>Generated Form</h2>
          <SchemaNode
            :node="specTree"
            :model-value="formData"
            @update:model-value="updateFormData"
          />
        </div>
      </section>

      <div
        class="splitter"
        role="separator"
        aria-orientation="vertical"
        @mousedown.prevent="startResize"
      />

      <section class="pane pane-right">
        <div class="card">
          <h2>Live Preview</h2>
          <pre class="json-view">{{ outputJson }}</pre>
        </div>
        <div class="card">
          <h2>Normalized Spec</h2>
          <pre class="json-view">{{ normalizedSpecJson }}</pre>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { computed, defineComponent, onBeforeUnmount, onMounted, ref } from "vue";

const ALLOWED_TYPES = new Set(["string", "number", "boolean", "object", "array"]);

function cloneValue(value) {
  if (Array.isArray(value)) {
    return value.map(cloneValue);
  }

  if (value && typeof value === "object") {
    const next = {};
    for (const [key, item] of Object.entries(value)) {
      next[key] = cloneValue(item);
    }
    return next;
  }

  return value;
}

function normalizeNode(node, fallbackKey = "field") {
  if (!node || typeof node !== "object" || Array.isArray(node)) {
    throw new Error("Each spec node must be an object.");
  }

  const key =
    typeof node.key === "string" && node.key.trim().length > 0
      ? node.key.trim()
      : fallbackKey;
  const label =
    typeof node.label === "string" && node.label.trim().length > 0
      ? node.label.trim()
      : key;
  const type = ALLOWED_TYPES.has(node.type) ? node.type : "string";

  const normalized = { key, label, type };

  if (typeof node.placeholder === "string") {
    normalized.placeholder = node.placeholder;
  }
  if (typeof node.description === "string") {
    normalized.description = node.description;
  }
  if (Object.prototype.hasOwnProperty.call(node, "default")) {
    normalized.default = cloneValue(node.default);
  }

  if (type === "object") {
    const children = Array.isArray(node.children) ? node.children : [];
    normalized.children = children.map((child, index) =>
      normalizeNode(child, `${key}_${index + 1}`),
    );
  }

  if (type === "array") {
    const itemSource =
      node.item && typeof node.item === "object"
        ? node.item
        : { key: `${key}Item`, label: "Item", type: "string" };
    normalized.item = normalizeNode(itemSource, `${key}Item`);
  }

  return normalized;
}

function buildDefault(node) {
  if (Object.prototype.hasOwnProperty.call(node, "default")) {
    return cloneValue(node.default);
  }

  if (node.type === "string") {
    return "";
  }

  if (node.type === "number") {
    return 0;
  }

  if (node.type === "boolean") {
    return false;
  }

  if (node.type === "array") {
    return [];
  }

  if (node.type === "object") {
    const next = {};
    for (const child of node.children || []) {
      next[child.key] = buildDefault(child);
    }
    return next;
  }

  return null;
}

function reconcileValue(node, previous) {
  if (node.type === "string") {
    return typeof previous === "string" ? previous : buildDefault(node);
  }

  if (node.type === "number") {
    return typeof previous === "number" && Number.isFinite(previous)
      ? previous
      : buildDefault(node);
  }

  if (node.type === "boolean") {
    return typeof previous === "boolean" ? previous : buildDefault(node);
  }

  if (node.type === "array") {
    const previousArray = Array.isArray(previous) ? previous : [];
    return previousArray.map((item) => reconcileValue(node.item, item));
  }

  if (node.type === "object") {
    const previousObject =
      previous && typeof previous === "object" && !Array.isArray(previous)
        ? previous
        : {};
    const next = {};
    for (const child of node.children || []) {
      next[child.key] = reconcileValue(child, previousObject[child.key]);
    }
    return next;
  }

  return buildDefault(node);
}

function countNodes(node) {
  if (node.type === "object") {
    return 1 + (node.children || []).reduce((sum, child) => sum + countNodes(child), 0);
  }
  if (node.type === "array") {
    return 1 + countNodes(node.item);
  }
  return 1;
}

function getDepth(node) {
  if (node.type === "object") {
    const childDepth = (node.children || []).map((child) => getDepth(child));
    return 1 + (childDepth.length ? Math.max(...childDepth) : 0);
  }
  if (node.type === "array") {
    return 1 + getDepth(node.item);
  }
  return 1;
}

const demoSpec = {
  key: "root",
  label: "Service Config",
  type: "object",
  children: [
    {
      key: "service",
      label: "Service",
      type: "object",
      children: [
        { key: "name", label: "Name", type: "string", default: "User API" },
        { key: "version", label: "Version", type: "string", default: "1.0.0" },
        { key: "strictMode", label: "Strict Mode", type: "boolean", default: true },
      ],
    },
    {
      key: "endpoints",
      label: "Endpoints",
      type: "array",
      item: {
        key: "endpoint",
        label: "Endpoint",
        type: "object",
        children: [
          { key: "method", label: "Method", type: "string", default: "GET" },
          { key: "path", label: "Path", type: "string", placeholder: "/users/:id" },
          { key: "timeout", label: "Timeout (ms)", type: "number", default: 3000 },
        ],
      },
    },
    {
      key: "features",
      label: "Feature Flags",
      type: "object",
      children: [
        { key: "auditLog", label: "Audit Log", type: "boolean", default: false },
        { key: "traceSampling", label: "Trace Sampling", type: "number", default: 5 },
      ],
    },
  ],
};

const specTree = ref(normalizeNode(demoSpec, "root"));
const formData = ref(buildDefault(specTree.value));
const specInput = ref(JSON.stringify(specTree.value, null, 2));
const specError = ref("");

function applySpec() {
  try {
    const parsed = JSON.parse(specInput.value);
    const normalized = normalizeNode(parsed, "root");
    if (normalized.type !== "object") {
      throw new Error("Root node must have type \"object\".");
    }
    formData.value = reconcileValue(normalized, formData.value);
    specTree.value = normalized;
    specInput.value = JSON.stringify(normalized, null, 2);
    specError.value = "";
  } catch (error) {
    specError.value = error instanceof Error ? error.message : "Spec parse error.";
  }
}

function resetDemo() {
  const nextSpec = normalizeNode(demoSpec, "root");
  specTree.value = nextSpec;
  formData.value = buildDefault(nextSpec);
  specInput.value = JSON.stringify(nextSpec, null, 2);
  specError.value = "";
}

function updateFormData(value) {
  formData.value = value;
}

const outputJson = computed(() => JSON.stringify(formData.value, null, 2));
const normalizedSpecJson = computed(() => JSON.stringify(specTree.value, null, 2));
const stats = computed(() => ({
  fields: countNodes(specTree.value),
  depth: getDepth(specTree.value),
  bytes: new Blob([outputJson.value]).size,
}));

const splitRoot = ref(null);
const splitRatio = ref(52);
const resizing = ref(false);

const workspaceStyle = computed(() => ({
  "--split": `${splitRatio.value}%`,
}));

function startResize() {
  if (window.matchMedia("(max-width: 980px)").matches) {
    return;
  }
  resizing.value = true;
  document.body.classList.add("resizing");
}

function onMouseMove(event) {
  if (!resizing.value || !splitRoot.value) {
    return;
  }

  const rect = splitRoot.value.getBoundingClientRect();
  const nextRatio = ((event.clientX - rect.left) / rect.width) * 100;
  splitRatio.value = Math.max(30, Math.min(70, nextRatio));
}

function onMouseUp() {
  resizing.value = false;
  document.body.classList.remove("resizing");
}

onMounted(() => {
  window.addEventListener("mousemove", onMouseMove);
  window.addEventListener("mouseup", onMouseUp);
});

onBeforeUnmount(() => {
  window.removeEventListener("mousemove", onMouseMove);
  window.removeEventListener("mouseup", onMouseUp);
});

const SchemaNode = defineComponent({
  name: "SchemaNode",
  props: {
    node: {
      type: Object,
      required: true,
    },
    modelValue: {
      type: [Object, Array, String, Number, Boolean],
      default: null,
    },
  },
  emits: ["update:modelValue"],
  setup(props, { emit }) {
    const objectValue = computed(() =>
      props.modelValue && typeof props.modelValue === "object" && !Array.isArray(props.modelValue)
        ? props.modelValue
        : {},
    );

    const arrayValue = computed(() => (Array.isArray(props.modelValue) ? props.modelValue : []));

    function onTextInput(event) {
      emit("update:modelValue", event.target.value);
    }

    function onNumberInput(event) {
      const next = event.target.value;
      emit("update:modelValue", next === "" ? 0 : Number(next));
    }

    function onBooleanInput(event) {
      emit("update:modelValue", event.target.checked);
    }

    function updateObjectField(key, value) {
      emit("update:modelValue", { ...objectValue.value, [key]: value });
    }

    function addArrayItem() {
      emit("update:modelValue", [...arrayValue.value, buildDefault(props.node.item)]);
    }

    function updateArrayItem(index, value) {
      const next = arrayValue.value.slice();
      next[index] = value;
      emit("update:modelValue", next);
    }

    function removeArrayItem(index) {
      emit(
        "update:modelValue",
        arrayValue.value.filter((_, itemIndex) => itemIndex !== index),
      );
    }

    return {
      arrayValue,
      objectValue,
      onBooleanInput,
      onNumberInput,
      onTextInput,
      updateObjectField,
      addArrayItem,
      updateArrayItem,
      removeArrayItem,
    };
  },
  template: `
    <div class="schema-node" :class="'type-' + node.type">
      <template v-if="node.type === 'object'">
        <fieldset class="node-object">
          <legend>{{ node.label }}</legend>
          <p v-if="node.description" class="description">{{ node.description }}</p>
          <SchemaNode
            v-for="child in node.children || []"
            :key="child.key"
            :node="child"
            :model-value="objectValue[child.key]"
            @update:model-value="updateObjectField(child.key, $event)"
          />
        </fieldset>
      </template>

      <template v-else-if="node.type === 'array'">
        <div class="node-array">
          <div class="array-head">
            <h3>{{ node.label }}</h3>
            <button type="button" class="btn btn-small" @click="addArrayItem">Add item</button>
          </div>
          <div v-if="arrayValue.length === 0" class="empty-hint">No items added yet.</div>
          <div v-for="(item, index) in arrayValue" :key="index" class="array-item">
            <SchemaNode
              :node="node.item"
              :model-value="item"
              @update:model-value="updateArrayItem(index, $event)"
            />
            <button type="button" class="btn btn-danger btn-small" @click="removeArrayItem(index)">
              Remove
            </button>
          </div>
        </div>
      </template>

      <template v-else-if="node.type === 'boolean'">
        <label class="checkbox-row">
          <input
            type="checkbox"
            :checked="Boolean(modelValue)"
            @change="onBooleanInput"
          />
          <span>{{ node.label }}</span>
        </label>
      </template>

      <template v-else-if="node.type === 'number'">
        <label class="input-label">
          <span>{{ node.label }}</span>
          <input
            class="text-field"
            type="number"
            :value="typeof modelValue === 'number' ? modelValue : 0"
            @input="onNumberInput"
          />
        </label>
      </template>

      <template v-else>
        <label class="input-label">
          <span>{{ node.label }}</span>
          <input
            class="text-field"
            type="text"
            :value="typeof modelValue === 'string' ? modelValue : ''"
            :placeholder="node.placeholder || ''"
            @input="onTextInput"
          />
        </label>
      </template>
    </div>
  `,
});
</script>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=IBM+Plex+Mono:wght@400;500&display=swap");

:global(body) {
  margin: 0;
  font-family: "Space Grotesk", sans-serif;
  background:
    radial-gradient(circle at 10% 10%, #ffe6b7 0%, transparent 35%),
    radial-gradient(circle at 90% 12%, #b7f3e8 0%, transparent 30%),
    linear-gradient(145deg, #f3f1ea 0%, #eef8f4 100%);
  color: #122621;
}

:global(body.resizing) {
  cursor: col-resize;
  user-select: none;
}

.app-shell {
  min-height: 100vh;
  padding: 24px;
  box-sizing: border-box;
}

.topbar {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 16px;
}

.eyebrow {
  margin: 0;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  font-size: 11px;
  color: #3d7668;
}

h1 {
  margin: 4px 0 0;
  font-size: 30px;
}

h2 {
  margin: 0;
  font-size: 17px;
}

.metrics {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.metric-chip {
  background: rgba(23, 99, 80, 0.12);
  border: 1px solid rgba(23, 99, 80, 0.2);
  border-radius: 999px;
  padding: 6px 10px;
  font-size: 12px;
  font-weight: 500;
}

.workspace {
  display: grid;
  grid-template-columns: minmax(360px, var(--split)) 10px minmax(320px, 1fr);
  gap: 0;
  min-height: calc(100vh - 130px);
}

.pane {
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-height: 0;
}

.pane-left {
  padding-right: 10px;
}

.pane-right {
  padding-left: 10px;
}

.splitter {
  width: 10px;
  background: linear-gradient(180deg, rgba(13, 82, 66, 0.12) 0%, rgba(13, 82, 66, 0.32) 100%);
  border-radius: 999px;
  cursor: col-resize;
  transition: background-color 0.2s ease;
}

.splitter:hover {
  background: linear-gradient(180deg, rgba(13, 82, 66, 0.24) 0%, rgba(13, 82, 66, 0.5) 100%);
}

.card {
  background: rgba(255, 255, 255, 0.75);
  border: 1px solid rgba(18, 38, 33, 0.12);
  border-radius: 16px;
  padding: 14px;
  backdrop-filter: blur(7px);
  box-shadow: 0 14px 36px rgba(35, 85, 72, 0.11);
  animation: card-in 0.38s ease both;
}

.card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}

.actions {
  display: flex;
  gap: 8px;
}

.spec-input {
  width: 100%;
  min-height: 220px;
  resize: vertical;
  border: 1px solid rgba(18, 38, 33, 0.2);
  border-radius: 12px;
  padding: 12px;
  box-sizing: border-box;
  font-family: "IBM Plex Mono", monospace;
  font-size: 12px;
  line-height: 1.4;
  background: rgba(242, 251, 247, 0.8);
  color: #0a1914;
}

.error {
  margin: 8px 0 0;
  color: #9e2f38;
  font-size: 13px;
}

.json-view {
  margin: 10px 0 0;
  max-height: 42vh;
  overflow: auto;
  border: 1px solid rgba(18, 38, 33, 0.2);
  border-radius: 12px;
  padding: 10px;
  box-sizing: border-box;
  background: rgba(14, 31, 25, 0.95);
  color: #cffbe8;
  font-family: "IBM Plex Mono", monospace;
  font-size: 12px;
  line-height: 1.4;
}

.schema-node {
  margin-top: 10px;
}

.node-object {
  border: 1px solid rgba(18, 38, 33, 0.18);
  border-radius: 10px;
  padding: 12px 10px 10px;
  margin: 0;
}

legend {
  padding: 0 6px;
  font-size: 13px;
  font-weight: 700;
}

.description {
  margin: 0 0 8px;
  color: #496b61;
  font-size: 12px;
}

.node-array {
  border: 1px dashed rgba(18, 38, 33, 0.2);
  border-radius: 10px;
  padding: 10px;
}

.array-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.array-head h3 {
  margin: 0;
  font-size: 14px;
}

.array-item {
  margin-top: 10px;
  border: 1px solid rgba(18, 38, 33, 0.15);
  border-radius: 10px;
  padding: 10px;
  background: rgba(245, 253, 249, 0.8);
}

.empty-hint {
  margin-top: 10px;
  color: #587a6f;
  font-size: 12px;
}

.input-label {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-top: 8px;
  font-size: 13px;
}

.text-field {
  border: 1px solid rgba(18, 38, 33, 0.26);
  border-radius: 8px;
  padding: 8px 10px;
  box-sizing: border-box;
  font-family: "Space Grotesk", sans-serif;
  background: #fbfffd;
}

.checkbox-row {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin-top: 6px;
  font-size: 14px;
}

.btn {
  border: none;
  border-radius: 10px;
  padding: 8px 12px;
  font-family: "Space Grotesk", sans-serif;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  background: #15785f;
  color: #fff;
  transition: transform 0.14s ease, filter 0.14s ease;
}

.btn:hover {
  transform: translateY(-1px);
  filter: brightness(1.08);
}

.btn-muted {
  background: #d8ebe4;
  color: #173b31;
}

.btn-danger {
  background: #ca4f5d;
}

.btn-small {
  padding: 6px 9px;
  font-size: 12px;
}

@keyframes card-in {
  from {
    opacity: 0;
    transform: translateY(8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 980px) {
  .workspace {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .pane-left,
  .pane-right {
    padding: 0;
  }

  .splitter {
    display: none;
  }

  .json-view {
    max-height: 34vh;
  }
}
</style>
