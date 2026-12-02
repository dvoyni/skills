---
name: vscode-add-pace-display
description: "Patch the Claude Code VS Code extension: every usage bar gets a second bar showing how much of its window has elapsed, and a context bar sits above the chat input."
disable-model-invocation: true
---

Claude Code's VS Code extension shows rate-limit usage bars (Session 5hr, Weekly 7 day, per-model weekly limits) with no sense of _pace_, and shows context usage only past a threshold. This skill patches the extension's minified webview bundle twice:

- **Pace bar:** each usage bar gets a thin grey **time bar** under it: the share of that window already elapsed. Usage bar shorter than time bar means under pace.
- **Context bar:** a thin bar above the chat input box, always visible, filled with the session's context usage.

The bundle is closed source and minified; identifiers change every release, so each step finds its target by stable strings, never by the names below. Mods (`plugin-authoring`) cannot draw into these panels; the patch is the only route.

## Steps

1. **Locate the bundle.** The newest of `~/.vscode/extensions/anthropic.claude-code-*/webview/index.js` (also check `~/.vscode-insiders/extensions/` and `~/.cursor/extensions/` if the person uses those); `extensions.json` in the same folder names the active version. Done when you hold one path and its version.

2. **Check for prior patches.** `grep -c __tp index.js` marks the pace bar, `grep -c __CtxBar index.js` the context bar. Skip each patch whose marker is present; if both are, report that and stop.

3. **Back up.** `cp -n index.js index.js.orig`. Done when `index.js.orig` exists beside it.

4. **Pace bar: find the bar component.** Grep for `usageTrack` near `utilization`: the function whose props include `{label, utilization, resetText}` and whose body renders a track div (`className:<css>.usageTrack`) holding a fill div styled `width:\`${<pct>}%\``. Note its name, its CSS-module object, and its element factories (`d(...)` for one child, `g(...)` for several, in 2.1.334).

5. **Pace bar: find every caller.** Grep `<factory>(<bar>,{`. Each caller with a time window builds a list from labels like `"Session (5hr)"` and `"Weekly (7 day)"`, then maps it to bar elements. 2.1.334 has two: the account popup and the **Account & Usage** panel; patch them all, or the panel the person looks at stays unchanged. A caller with no reset time (the credits row) stays as it is. Done when every windowed call site is listed with where its reset time comes from and in what unit.

6. **Pace bar: plan the edits.**
   - **Bar:** add props `resetsAt` and `windowMs`; compute `__tp`, the elapsed percent, clamped 0–100:
     `let __tp=__ra&&__wm?Math.min(100,Math.max(0,100*(1-(new Date(__ra).getTime()-Date.now())/__wm))):null;`
     Right after the usage track element, insert a second track:
     `__tp!==null&&d("div",{className:<css>.usageTrack,title:\`${Math.round(__tp)}% of time passed\`,style:{marginTop:"3px"},children:d("div",{className:<css>.usageFill,style:{width:\`${__tp}%\`,background:"var(--vscode-descriptionForeground)",opacity:.6}})}),`
   - **Each caller:** pass `resetsAt` as a value `new Date()` reads correctly (milliseconds or ISO string; multiply unix **seconds** by 1000) and `windowMs`: `18e6` (5 h) for the `five_hour` window, `6048e5` (7 d) for every other window. Pass `undefined` for `resetsAt` where the caller already treats the window as reset.

7. **Context bar: find the data and the hook.** Grep `usedTokens`: the built-in context pie is called with `usedTokens:<session>.usageData.value.totalTokens,contextWindow:<session>.contextGaugeFull.value`; those two signals are the bar's numerator and denominator (`contextGaugeFull` is the autocompact point or the window, whichever is lower). Find the signals hook: the bare call at the top of a component that reads `.value`, e.g. `he();let t=xc.value` in 2.1.334, defined as a thin wrapper around a function that holds `typeof window>"u"`. The bar must call it, or it never re-renders.

8. **Context bar: find the input box.** Grep `fieldset",{className:<css>.inputContainer`: the input component wraps that fieldset in `d("form",{onSubmit:…`. Note the session variable in that component (the one read as `<session>.permissionMode.value` on the fieldset) and a top-level `function <name>(` nearby to insert the new component before.

9. **Context bar: plan the edits.**
   - **Component:** before that top-level function, define
     `function __CtxBar({session:e}){<hook>();let u=e.usageData.value.totalTokens,f=e.contextGaugeFull.value;if(!f)return null;let p=Math.min(100,u/f*100);return d("div",{"data-ctx-bar":"",title:\`Context ${Math.round(p)}% · ${Math.round(u/1e3)}k / ${Math.round(f/1e3)}k tokens\`,style:{height:"4px",margin:"0 1px 5px",borderRadius:"2px",overflow:"hidden",background:"color-mix(in srgb, var(--vscode-descriptionForeground) 25%, transparent)"},children:d("div",{style:{width:\`${p}%\`,height:"100%",borderRadius:"2px",background:p>=80?"var(--vscode-editorWarning-foreground)":"var(--vscode-descriptionForeground)"}})})}`
   - **Call:** insert `d(__CtxBar,{session:<session>}),` right before the `d("form",{onSubmit:…` that holds the fieldset.

10. **Patch.** Script every planned edit as exact `str.replace` pairs in one Python run, checking that each anchor matches exactly once and aborting on any other count before writing, so a mismatch fails loudly instead of half-patching.

11. **Verify.** `node --check index.js` passes; `grep -o "<factory>(<bar>,{[^}]*}" index.js` shows `resetsAt` and `windowMs` on every windowed call site; `grep -o __CtxBar index.js | wc -l` is 2: the definition and the call.

12. **Hand over.** Tell the person to run **Developer: Reload Window**, then reopen the usage panel. Say the context bar starts empty after a reload or a session switch and fills on Claude's next reply, since the extension takes token usage from each live reply. Give the undo command, `cp <dir>/index.js.orig <dir>/index.js`, which removes both patches, and say that an extension update replaces the bundle, so the skill must be rerun after each update.

## Reference: the 2.1.334 patch

The anchors and replacements that worked on `anthropic.claude-code-2.1.334-darwin-arm64`. Use them as a template for the shape of each edit, re-deriving the names and anchors from the current bundle.

| Target | Anchor | Replacement |
| --- | --- | --- |
| Bar signature | `function HE({label:e,utilization:t,resetText:n,timeLeft:o,children:r}){` | the same with `,resetsAt:__ra,windowMs:__wm` added to the props, then `let __tp=…;` |
| Bar body | `` style:{width:`${a}%`}})}),n&&g("span",{className:_i.resetText `` | the same with the time-track element inserted before `n&&g("span"` |
| Popup caller list (`Jqe`, `resets_at` ISO) | `showDay:l!==o.five_hour}]` | `showDay:l!==o.five_hour,windowMs:l===o.five_hour?18e6:6048e5}]` |
| Popup caller call | `resetText:s.resetsAt?lYt(s.resetsAt,t,s.showDay):void 0,` | the same plus `resetsAt:s.resetsAt,windowMs:s.windowMs,` |
| Panel caller list (`mle`, `resetsAt` unix seconds, `i` is "not five_hour", `s` is "already reset") | `resetText:s\|\|a.resetsAt===void 0?void 0:yu(a.resetsAt,n,i),` | the same plus `resetsAt:s\|\|a.resetsAt===void 0?void 0:a.resetsAt*1000,windowMs:i?6048e5:18e6,` |
| Panel caller call | `resetText:r.resetText,...{timeLeft:r.timeLeft}}` | `resetText:r.resetText,resetsAt:r.resetsAt,windowMs:r.windowMs,...{timeLeft:r.timeLeft}}` |
| Context bar component (hook `he`) | `function oie(` | the `__CtxBar` definition, then `function oie(` |
| Context bar call (session `t`) | `d("form",{onSubmit:To,children:g("fieldset",{className:fn.inputContainer,` | `d(__CtxBar,{session:t}),` then the anchor |
