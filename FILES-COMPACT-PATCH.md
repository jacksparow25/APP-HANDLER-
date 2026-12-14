# Patch v2: compact list view, Files tab only (for your current v4 index.html)
Only CSS. No JS, no ids, no saved data touched.

FILE: index.html
FIND (exact, must occur once - it is the last CSS line before the style end):
.ntr.nw b{color:var(--acc)}
</style>
REPLACE WITH:
.ntr.nw b{color:var(--acc)}
/* compact file list */
#files .f{gap:8px;padding:6px 0}
#files .f input{width:18px;height:18px}
#files .n{display:grid;grid-template-columns:36px 1fr;column-gap:10px;align-items:center}
#files .n::before{content:"📄";grid-row:1/3;width:36px;height:36px;border-radius:9px;background:var(--chip);border:1px solid var(--line);display:flex;align-items:center;justify-content:center;font-size:18px}
#files .n[data-v$=".html" i]::before,#files .n[data-v$=".htm" i]::before{content:"🌐"}
#files .n[data-v$=".json" i]::before{content:"{ }";font-size:13px;font-weight:700}
#files .n[data-v$=".js" i]::before{content:"JS";font-size:13px;font-weight:700}
#files .n[data-v$=".md" i]::before,#files .n[data-v$=".txt" i]::before{content:"📝"}
#files .n[data-v$=".png" i]::before,#files .n[data-v$=".jpg" i]::before,#files .n[data-v$=".jpeg" i]::before,#files .n[data-v$=".webp" i]::before{content:"🖼"}
#files .n[data-v$=".yml" i]::before,#files .n[data-v$=".yaml" i]::before{content:"⚙️"}
#files .n[data-v$=".zip" i]::before{content:"📦"}
#files .n b{font-size:15px;overflow-wrap:anywhere;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
#files .n b .tagn,#files .n b .tagu{font-size:10px;padding:1px 6px;margin-left:4px;vertical-align:middle}
#files .n small{display:block;font-size:12px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
#files .f>button[data-v]{display:none}
#files .f button{min-height:32px;padding:2px 8px;font-size:15px;background:transparent;border:0}
</style>

Notes: tap the row to open the file (View button hidden). Edit and delete icons stay.
