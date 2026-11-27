<script setup lang="ts">
/**
 * 真实案例简化：示例管理页（列表查询 + FormModal 录入 + 行内筛选）。
 *
 * 三段 schema 全部来自原项目 composable 的简化：
 * - useGenericSearchForm：colspan=12 两列查询表单；
 * - useGenericFormModal：详情/编辑共用一套 formModel，用 disabled 切换只读；
 * - useGenericInlineEdit：inline 布局，colspan 不生效，操作按钮走 btnAfter 插槽。
 */
import { computed, h, reactive, ref } from 'vue'
import { ElInput } from 'element-plus'
import {
  SearchForm,
  FormModal,
  FormPage,
  Table,
  Tag,
} from 'x-widgets-element-plus'
import type {
  ColumnForFormItemType,
  FormModelBlock,
  FormItemSlotRenderContext,
  TableColumn,
} from 'x-widgets-element-plus'
import CodeBlock from './CodeBlock.vue'
import demoSource from './RealCaseDemo.vue?raw'
import 'element-plus/dist/index.css'

interface ProjectRow {
  id: number
  projectName: string
  department: string
  location: string
  category: string
  status: string
  spec: string
  enabled: string
  remark: string
}

const categoryOptions = [
  { label: '类型A', value: 'typeA' },
  { label: '类型B', value: 'typeB' },
  { label: '类型C', value: 'typeC' },
]
const statusOptions = [
  { label: '草稿', value: 'draft' },
  { label: '审核中', value: 'review' },
  { label: '已完成', value: 'done' },
]
const yesNoOptions = [
  { label: '是', value: 'yes' },
  { label: '否', value: 'no' },
]

const labelOf = (options: Array<{ label: string; value: string }>, value: string) =>
  options.find((o) => o.value === value)?.label || '—'

/* ---------- ① 列表查询（来自 useGenericSearchForm） ---------- */
const query = reactive({
  projectName: '', department: '', location: '',
  category: null as string | null, status: null as string | null,
})

const searchColumns: ColumnForFormItemType[] = [
  { el: 'input', label: '项目名称', name: 'projectName', colspan: 12,
    props: { placeholder: '请输入项目名称', clearable: true } },
  { el: 'input', label: '所属单位', name: 'department', colspan: 12,
    props: { placeholder: '请输入所属单位', clearable: true } },
  { el: 'input', label: '项目所在地', name: 'location', colspan: 12,
    props: { placeholder: '请输入所在地', clearable: true } },
  { el: 'select', label: '项目类型', name: 'category', colspan: 12,
    options: categoryOptions,
    props: { clearable: true, placeholder: '全部类型' } },
  { el: 'select', label: '状态', name: 'status', colspan: 12,
    options: statusOptions,
    props: { clearable: true, placeholder: '全部状态' } },
]

const rows = ref<ProjectRow[]>([
  { id: 1, projectName: '示例项目一', department: '示例单位甲', location: '示例地区一', category: 'typeA', status: 'draft', spec: '示例规格A', enabled: 'yes', remark: '' },
  { id: 2, projectName: '示例项目二', department: '示例单位乙', location: '示例地区二', category: 'typeB', status: 'review', spec: '—', enabled: 'no', remark: '' },
  { id: 3, projectName: '示例项目三', department: '示例单位丙', location: '示例地区三', category: 'typeC', status: 'done', spec: '示例规格B', enabled: 'yes', remark: '' },
])

const applied = reactive({ ...query })
const runCount = ref(0)

function applyQuery() {
  Object.assign(applied, query)
  runCount.value += 1
}
function resetQuery() {
  Object.assign(applied, { projectName: '', department: '', location: '', category: null, status: null })
  runCount.value += 1
}

const filteredRows = computed(() => rows.value.filter((row) => (
  (!applied.projectName || row.projectName.includes(applied.projectName)) &&
  (!applied.department || row.department.includes(applied.department)) &&
  (!applied.location || row.location.includes(applied.location)) &&
  (!applied.category || row.category === applied.category) &&
  (!applied.status || row.status === applied.status)
)))

const resultColumns: TableColumn[] = [
  { prop: 'projectName', label: '项目名称', width: 170 },
  { prop: 'department', label: '所属单位', width: 135 },
  { prop: 'location', label: '所在地', width: 75 },
  { label: '类型', width: 75, cellRenderer: ({ rowData }) => labelOf(categoryOptions, rowData.category) },
  { label: '状态', width: 75, cellRenderer: ({ rowData }) => labelOf(statusOptions, rowData.status) },
  { label: '操作', width: 86, cellRenderer: ({ rowData }) => h('div', { class: 'ops' }, [
    h('button', { type: 'button', onClick: () => openRow(rowData, 'detail') }, '详情'),
    h('button', { type: 'button', onClick: () => openRow(rowData, 'edit') }, '编辑'),
  ]) },
]

/* ---------- ② 新增 / 编辑弹窗（来自 useGenericFormModal） ---------- */
type ModalMode = 'create' | 'edit' | 'detail'
const modalVisible = ref(false)
const modalMode = ref<ModalMode>('detail')
const savedMessage = ref('')
const modalTitle = computed(() => (
  modalMode.value === 'create' ? '新增项目' : modalMode.value === 'edit' ? '编辑项目' : '项目详情'
))
/** detail 模式复用同一套 schema，只把整张表单置为只读。 */
const modalDisabled = computed(() => modalMode.value === 'detail')

const emptyForm = () => ({
  projectName: '', department: '', location: '', spec: '',
  category: null as string | null, status: null as string | null,
  enabled: null as string | null, remark: '',
})
const formModel = reactive(emptyForm())

const modalSchema: FormModelBlock[] = [
  { title: '基本信息', column: [
    { label: '项目名称', type: 'input', name: 'projectName', required: true, colspan: 12,
      props: { placeholder: '请输入项目名称', clearable: true } },
    { label: '所属单位', type: 'input', name: 'department', required: true, colspan: 12,
      props: { placeholder: '请输入所属单位', clearable: true } },
    { label: '项目所在地', type: 'input', name: 'location', required: true, colspan: 12,
      props: { placeholder: '请输入项目所在地', clearable: true } },
    { label: '规格参数', type: 'input', name: 'spec', required: true, colspan: 12,
      props: { placeholder: '示例：示例规格A', clearable: true } },
    { label: '项目类型', type: 'select', name: 'category', required: true, colspan: 12,
      options: categoryOptions, props: { clearable: true, placeholder: '请选择项目类型' } },
    { label: '状态', type: 'select', name: 'status', required: true, colspan: 12,
      options: statusOptions, props: { clearable: true, placeholder: '请选择状态' } },
    { label: '是否启用', type: 'select', name: 'enabled', required: true, colspan: 12,
      options: yesNoOptions, props: { clearable: true, placeholder: '请选择是否启用' } },
    { label: '备注', type: 'textarea', name: 'remark', colspan: 24,
      props: { placeholder: '可选填写补充说明', rows: 3 } },
  ] },
]

function openCreate() {
  modalMode.value = 'create'
  Object.assign(formModel, emptyForm())
  modalVisible.value = true
}
function openRow(row: ProjectRow, mode: ModalMode) {
  modalMode.value = mode
  Object.assign(formModel, {
    projectName: row.projectName, department: row.department, location: row.location,
    spec: row.spec, category: row.category, status: row.status,
    enabled: row.enabled, remark: row.remark,
  })
  modalVisible.value = true
}
function onConfirm() {
  const payload = { ...formModel }
  if (modalMode.value === 'create') {
    rows.value.unshift({ id: Date.now(), ...payload })
  } else if (modalMode.value === 'edit') {
    const target = rows.value.find((r) => r.projectName === payload.projectName)
    if (target) Object.assign(target, payload)
  }
  modalVisible.value = false
  savedMessage.value = `${modalTitle.value}已提交：${payload.projectName}`
}

/* ---------- ③ 行内筛选条（来自 useGenericInlineEdit） ---------- */
const inlineFilter = reactive({ systemFilter: '', matchStatusFilter: '', basisFilter: '' })
/** inline 布局下 colspan 不生效，所以这里不写 colspan——与原项目注释一致。 */
const inlineColumns: ColumnForFormItemType[] = [
  { type: 'select', label: '系统', name: 'systemFilter',
    options: [
      { label: '示例系统A', value: 'sysA' }, { label: '示例系统B', value: 'sysB' }, { label: '示例系统C', value: 'sysC' },
    ],
    props: { placeholder: '请选择系统', clearable: true, style: { width: '160px' } } },
  { type: 'select', label: '匹配状态', name: 'matchStatusFilter',
    options: [
      { label: '已匹配', value: 'done' }, { label: '待核对', value: 'check' },
    ],
    props: { placeholder: '请选择匹配状态', clearable: true, style: { width: '160px' } } },
  { type: 'input', label: '参考依据', name: 'basisFilter',
    props: { placeholder: '请输入参考依据关键字', clearable: true, style: { width: '180px' } } },
]
/** 替代原页面的 ElInput 上传触发器：formSlot 渲染函数拿到 formData/disabled 上下文。 */
function uploadSlot({ formData: model, disabled }: FormItemSlotRenderContext) {
  return h(ElInput, {
    modelValue: model.uploadedFileName || '',
    placeholder: '点击选择示例附件（formSlot 渲染函数）',
    readonly: true,
    disabled,
    onClick: () => { if (!disabled) model.uploadedFileName = '示例清单.xlsx' },
  })
}
const inlineWithUpload: ColumnForFormItemType[] = [
  ...inlineColumns,
  { label: '示例附件', name: 'uploadedFileName', formSlot: uploadSlot },
]
const inlineForm = reactive({ uploadedFileName: '', ...inlineFilter })

/** 用 FormPage 直接演示 inline 布局 + formSlot（原页面用 SearchForm 关掉查询按钮）。 */
const inlineDemoModel: FormModelBlock[] = [{ column: inlineWithUpload }]
</script>

<template>
  <div class="real-case" data-ui>
    <div class="real-case__head">
      <div>
        <span class="tag">真实案例简化</span>
        <p>下面三段交互分别简化自原项目三个页面的真实 composable；<b>字段只写一次 schema</b>，由 <code>SearchForm</code> / <code>FormPage</code> / <code>FormModal</code> 桥接渲染。</p>
      </div>
    </div>

    <!-- ① 列表查询 -->
    <section class="case-block">
      <h4>① 示例管理 · 列表查询 <small>useGenericSearchForm</small></h4>
      <p class="case-hint">colspan=12 两列；填写后点「查询」，下方表格实时按同一份 formData 过滤。</p>
      <SearchForm :column="searchColumns" :form-data="query" layout="horizontal"
        label-width="90px" :enabled-expand="false"
        @search="applyQuery" @reset="resetQuery" />
      <div class="result-bar">
        <span>{{ filteredRows.length }} 条 · 第 {{ runCount }} 次查询</span>
        <Tag text="schema 驱动" type="success" />
      </div>
      <Table :columns="resultColumns" :data="filteredRows" :pagination="false" />
    </section>

    <!-- ② 弹窗表单 -->
    <section class="case-block">
      <h4>② 新增 / 编辑弹窗 <small>useGenericFormModal</small></h4>
      <p class="case-hint">详情、编辑、新增共用同一套 formModel；detail 模式只切换 disabled，不另写只读组件。</p>
      <div class="ops"><button type="button" class="primary" @click="openCreate">+ 新增项目</button></div>
      <p v-if="savedMessage" class="saved">{{ savedMessage }}</p>
      <FormModal v-model:show="modalVisible" :modal-title="modalTitle"
        :form-model="modalSchema" :form-data="formModel" :disabled="modalDisabled"
        layout="horizontal" label-width="96px" modal-width="680px"
        @confirm="onConfirm" />
    </section>

    <!-- ③ 行内筛选条 -->
    <section class="case-block">
      <h4>③ 工作台 · 行内入参 <small>useGenericInlineEdit</small></h4>
      <p class="case-hint">inline 布局下 colspan 不生效，因此 schema 不写 colspan；「示例附件」用 formSlot 渲染函数做成点击上传框。</p>
      <FormPage :key="'inline'" :form-model="inlineDemoModel" :form-data="inlineForm"
        layout="inline" label-width="92px" />
      <p class="x-note">当前入参：{{ JSON.stringify(inlineForm) }}</p>
    </section>

    <CodeBlock :code="demoSource" />
  </div>
</template>

<style scoped>
.real-case { border: 1px solid var(--vp-c-divider); border-radius: 10px; padding: 18px; background: var(--vp-c-bg-soft); display: flex; flex-direction: column; gap: 16px; }
.real-case__head { display: flex; align-items: flex-start; gap: 12px; }
.tag { flex: none; font-size: 12px; font-weight: 600; color: var(--vp-c-brand-1); background: var(--vp-c-bg); border-radius: 6px; padding: 4px 8px; }
.real-case__head p { margin: 0; font-size: 13px; color: var(--vp-c-text-2); line-height: 1.5; }
.real-case__head b, .real-case__head code { color: var(--vp-c-text-1); }
.case-block { background: var(--vp-c-bg); border-radius: 8px; padding: 14px; }
.case-block h4 { margin: 0 0 4px; font-size: 14px; color: var(--vp-c-text-1); }
.case-block h4 small { font-weight: 400; font-size: 11px; color: var(--vp-c-text-3); margin-left: 6px; }
.case-hint { margin: 0 0 10px; font-size: 12px; color: var(--vp-c-text-2); line-height: 1.5; }
.result-bar { display: flex; align-items: center; justify-content: space-between; margin: 10px 0 8px; font-size: 12px; color: var(--vp-c-text-2); }
:deep(.XTable) { width: 100%; }
:deep(.ops) { display: flex; gap: 6px; }
:deep(.ops button) { font: inherit; font-size: 12px; padding: 4px 9px; border: 1px solid var(--vp-c-brand-1); border-radius: 5px; background: transparent; color: var(--vp-c-brand-1); cursor: pointer; }
.saved { font-size: 12px; color: var(--vp-c-brand-1); margin: 8px 0 0; }
.x-note { font-size: 12px; color: var(--vp-c-text-2); margin: 10px 0 0; }
:deep(.x-pick) { cursor: pointer; }
</style>
