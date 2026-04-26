<template>
  <div class="code-editor-wrapper">
    <div ref="editorRef" class="codemirror-editor"></div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch, nextTick } from 'vue'
import { EditorState, Compartment } from '@codemirror/state'
import { EditorView, keymap, lineNumbers, highlightActiveLineGutter } from '@codemirror/view'
import { defaultKeymap, history, historyKeymap } from '@codemirror/commands'
import { syntaxHighlighting, defaultHighlightStyle } from '@codemirror/language'
import { json } from '@codemirror/legacy-modes/mode/javascript'
import { StreamLanguage } from '@codemirror/language'
import { oneDark } from '@codemirror/theme-one-dark'

const props = defineProps({
  content: {
    type: [Object, Array, String],
    default: null
  },
  fileType: {
    type: String,
    default: 'ini'
  },
  remoteUsers: {
    type: Array,
    default: () => []
  },
  lineLocks: {
    type: Object,
    default: () => ({})
  },
  currentUser: {
    type: Object,
    default: null
  }
})

const emit = defineEmits(['cursor-change', 'content-change'])

const editorRef = ref(null)
let view = null
let isUpdating = false
let lastContent = null
let lastCursorLine = -1

const languageCompartment = new Compartment()
const themeCompartment = new Compartment()

function contentToString(content, fileType) {
  if (content === null || content === undefined) {
    return ''
  }

  if (typeof content === 'string') {
    return content
  }

  if (fileType === 'json') {
    try {
      return JSON.stringify(content, null, 2)
    } catch (e) {
      return String(content)
    }
  }

  if (fileType === 'ini') {
    return iniToString(content)
  }

  return String(content)
}

function iniToString(content) {
  if (!content || typeof content !== 'object') {
    return ''
  }

  let result = ''

  if (content['DEFAULT'] && Object.keys(content['DEFAULT']).length > 0) {
    for (const [key, value] of Object.entries(content['DEFAULT'])) {
      result += `${key} = ${value}\n`
    }
    if (result) result += '\n'
  }

  for (const [section, options] of Object.entries(content)) {
    if (section === 'DEFAULT') continue

    result += `[${section}]\n`
    for (const [key, value] of Object.entries(options)) {
      result += `${key} = ${value}\n`
    }
    result += '\n'
  }

  return result.trim()
}

function parseContent(text, fileType) {
  if (fileType === 'json') {
    try {
      return JSON.parse(text)
    } catch (e) {
      return text
    }
  }

  if (fileType === 'ini') {
    return parseIni(text)
  }

  return text
}

function parseIni(text) {
  const result = {}
  let currentSection = 'DEFAULT'
  result[currentSection] = {}

  const lines = text.split('\n')

  for (const line of lines) {
    const trimmed = line.trim()

    if (!trimmed || trimmed.startsWith(';') || trimmed.startsWith('#')) {
      continue
    }

    const sectionMatch = trimmed.match(/^\[([^\]]+)\]$/)
    if (sectionMatch) {
      currentSection = sectionMatch[1]
      if (!result[currentSection]) {
        result[currentSection] = {}
      }
      continue
    }

    const eqIndex = trimmed.indexOf('=')
    if (eqIndex > 0) {
      const key = trimmed.substring(0, eqIndex).trim()
      const value = trimmed.substring(eqIndex + 1).trim()

      if (key) {
        result[currentSection][key] = value
      }
    }
  }

  if (Object.keys(result['DEFAULT']).length === 0) {
    delete result['DEFAULT']
  }

  return result
}

const customTheme = EditorView.theme({
  '&': {
    height: '100%'
  },
  '.cm-content': {
    padding: '4px 0'
  },
  '.cm-line': {
    position: 'relative',
    paddingLeft: '4px'
  },
  '.cm-gutters': {
    backgroundColor: '#1e1e1e',
    borderRight: '1px solid #3c3c3c'
  },
  '.cm-gutterElement': {
    padding: '0 8px'
  }
}, { dark: true })

const lineHighlightExtension = EditorView.decorations.of((viewState) => {
  const decorations = []
  const doc = viewState.doc

  for (const user of props.remoteUsers) {
    const lineNumber = user.cursorLine
    if (lineNumber < 0 || lineNumber >= doc.lines) continue

    const line = doc.line(lineNumber + 1)
    decorations.push({
      from: line.from,
      to: line.to,
      class: 'remote-line-highlight',
      attributes: {
        style: `background-color: ${user.color}20;`
      }
    })
  }

  return EditorView.decorations({
    decorations: decorations.map(d => ({
      range: viewState.state.doc.line(d.from > viewState.state.doc.line(d.to).to),
      value: {
        attributes: d.attributes,
        class: d.class
      }
    }))
  })
})

function getLineLocks() {
  return (lineNumber) => {
    const lockUser = props.lineLocks[lineNumber]
    if (!lockUser) return false
    if (!props.currentUser) return true
    return lockUser !== props.currentUser.id
  }
}

const readOnlyFilter = EditorView.edit.of((from, to, insert, state) => {
  const doc = state.doc
  const fromLine = doc.lineAt(from).number - 1
  const toLine = doc.lineAt(to).number - 1

  for (let line = fromLine; line <= toLine; line++) {
    const lockUser = props.lineLocks[line]
    if (lockUser && props.currentUser && lockUser !== props.currentUser.id) {
      return false
    }
  }

  return true
})

const cursorListener = EditorView.updateListener.of((update) => {
  if (update.selectionSet) {
    const state = update.view.state
    const cursorPos = state.selection.main.head
    const lineNumber = state.doc.lineAt(cursorPos).number - 1

    if (lineNumber !== lastCursorLine) {
      lastCursorLine = lineNumber
      emit('cursor-change', lineNumber)
    }
  }

  if (update.docChanged && !isUpdating) {
    const newText = update.view.state.doc.toString()
    const parsedContent = parseContent(newText, props.fileType)
    lastContent = parsedContent
    emit('content-change', parsedContent)
  }
})

function createEditor() {
  const contentStr = contentToString(props.content, props.fileType)
  lastContent = props.content

  const extensions = [
    lineNumbers(),
    history(),
    keymap.of([...defaultKeymap, ...historyKeymap]),
    syntaxHighlighting(defaultHighlightStyle),
    themeCompartment.of(customTheme),
    cursorListener,
    readOnlyFilter,
    EditorView.lineWrapping
  ]

  if (props.fileType === 'json') {
    extensions.push(languageCompartment.of(StreamLanguage.define(json)))
  }

  const state = EditorState.create({
    doc: contentStr,
    extensions
  })

  view = new EditorView({
    state,
    parent: editorRef.value
  })
}

function updateEditorContent() {
  if (!view) return

  const newContentStr = contentToString(props.content, props.fileType)
  const currentContentStr = view.state.doc.toString()

  if (newContentStr !== currentContentStr) {
    isUpdating = true

    const transactions = view.state.update({
      changes: {
        from: 0,
        to: view.state.doc.length,
        insert: newContentStr
      }
    })

    view.dispatch(transactions)
    isUpdating = false
  }
}

watch(() => props.content, () => {
  nextTick(() => {
    updateEditorContent()
  })
}, { deep: true })

watch(() => props.remoteUsers, () => {
  if (!view) return

  const decorations = []
  const state = view.state

  for (const user of props.remoteUsers) {
    const lineNumber = user.cursorLine
    if (lineNumber < 0 || lineNumber >= state.doc.lines) continue

    const line = state.doc.line(lineNumber + 1)
    decorations.push({
      from: line.from,
      to: line.to,
      color: user.color
    })
  }
}, { deep: true })

onMounted(() => {
  createEditor()
})

onUnmounted(() => {
  if (view) {
    view.destroy()
    view = null
  }
})
</script>

<style scoped>
.code-editor-wrapper {
  height: 100%;
  overflow: hidden;
}

.codemirror-editor {
  height: 100%;
}

:deep(.cm-editor) {
  height: 100%;
  font-size: 14px;
}

:deep(.cm-line) {
  position: relative;
}

:deep(.cm-line.locked) {
  opacity: 0.6;
  cursor: not-allowed;
}

:deep(.remote-line-highlight) {
  position: relative;
}
</style>
