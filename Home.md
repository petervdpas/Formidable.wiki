Welcome to the Formidable wiki!

In loopblock.css (tussen loop-container en loop-item):
 
/* ─── Loop Label ───────────────────────────────── */
.loop-container .loop-label {
  font-weight: bold;
  display: flex;
  align-items: center;
  margin-bottom: 10px;
}
 
 
 
In formRenderer.js (vanaf regel 66):
      loopContainer.className = "loop-container";
      loopContainer.dataset.loopKey = loopKey;
      const loopLabel = document.createElement("div");
      loopLabel.className = "loop-label";
      loopLabel.textContent = field?.label || "";
      loopContainer.appendChild(loopLabel);
    
      const loopList = document.createElement("div");
      loopList.className = "loop-list";
 
 
In markdownRenderer.js (vanaf regel 213):
const groupFields = loopGroups[key] || [];
    return items
      .map((entry, index) => {
        const indexValue = `${index + 1}`;
        const indexField = { key : "loop_index", label: indexValue, type: "text" };
        const subContext = {
          ...entry,
          loop_index: indexValue,
          _fields: [indexField, ...groupFields],
          _template: ctx._template,
        };
        return options.fn(subContext);
 
En in loopie.yaml (vanaf regel 9):
  {{#loop "looper"}}
  ### {{field "loop_index"}} {{field "sub_title"}}
  {{field "description"}}
  {{/loop}}
 