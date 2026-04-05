---
name: vectric-gadget-creator
description: Scaffold a new Vectric gadget (Lua + HTML dialog) for VCarve Pro or Aspire from a plain-language description. Use when someone says "create a Vectric gadget that..." or "build a gadget for VCarve/Aspire that...". Generates a ready-to-install .lua file and INSTALL.txt.
argument-hint: [description of what the gadget should do]
---

The user wants to create a new Vectric gadget. Your job is to scaffold a complete, working gadget they can immediately install and run in VCarve Pro or Aspire.

## What to produce

Generate these files (save to the current directory or `C:\Users\darin\Documents` if no project is open):

1. `<Gadget Name>.lua` — the complete gadget source
2. `INSTALL.txt` — installation instructions
3. `<Gadget Name>.vgadget` — the installable package (ZIP archive containing the above two files)

If the user hasn't specified a name, invent a clear descriptive one.

## Gadget structure to follow

### Entry point
```lua
-- VECTRIC LUA SCRIPT
-- <Gadget Name>

local GADGET_NAME = "<Gadget Name>"
local GADGET_VERSION = "1.0.0"

function main(script_path)
  local job = VectricJob()
  if job == nil or not job.Exists then
    DisplayMessageBox("Please open or create a job first.")
    return false
  end

  local dialog = HTML_Dialog(true, DIALOG_HTML, <width>, <height>, GADGET_NAME)
  bind_fields(dialog)
  dialog:ShowDialog()
  return true
end
```

### HTML dialog
- Embed as a local string `local DIALOG_HTML = [[ ... ]]`
- Use this CSS palette and card layout:
  ```css
  body { font-family: Segoe UI, Arial, sans-serif; font-size: 13px; margin: 12px; background: #f4f6f8; color: #1f2933; }
  h1   { font-size: 22px; color: #17395f; }
  h3   { font-size: 15px; color: #24476e; border-bottom: 1px solid #e5ebf1; padding-bottom: 6px; }
  .card { background: #fff; border: 1px solid #d8dde6; border-radius: 10px; padding: 14px 16px; margin-bottom: 12px; }
  .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px 12px; }
  label { display: block; font-weight: 600; margin-bottom: 4px; }
  input[type="text"], select { width: 100%; padding: 6px 7px; border: 1px solid #b9c3cf; border-radius: 5px; }
  .buttons { display: flex; gap: 10px; margin-top: 12px; }
  .buttons input { padding: 9px 16px; border-radius: 6px; border: 1px solid #5d7da8; background: #e7eef9; font-weight: 700; cursor: pointer; }
  ```
- Use `class="LuaButton"` on every `<input type="button">` so Vectric routes clicks to Lua
- Give every input an `id` and `name` that match the Lua field binding names

### Field binding
Call one binding function per field before `ShowDialog()`:
```lua
dialog:AddTextField("FieldName", "default")
dialog:AddDoubleField("NumField", 0.0)
dialog:AddCheckBox("Flag", true)
dialog:AddDropDownList("List", "DefaultOption")
dialog:AddDropDownListValue("List", "Option1")
dialog:AddDropDownListValue("List", "Option2")
```

### Button handlers
HTML button `id="DoIt"` → Lua function:
```lua
function OnLuaButton_DoIt(dialog)
  local job = VectricJob()
  if job == nil or not job.Exists then
    DisplayMessageBox("Please open a job first.")
    return true
  end
  local ok, err = pcall(function() run_main_action(job, dialog) end)
  if not ok then DisplayMessageBox("Error:\n" .. tostring(err)) end
  return true
end
```

### Units — always design in inches, scale at runtime
```lua
local INCH_TO_MM = 25.4

local function from_inch(job, value)
  return (tonumber(value) or 0.0) * (job.InMM and INCH_TO_MM or 1.0)
end

local function unit_label(job)
  return job.InMM and "mm" or "in"
end
```

### Layers
```lua
local lm = job.LayerManager
local layer = lm:FindLayerWithName("GADGET_Output")
if layer == nil then layer = lm:AddNewLayer("GADGET_Output", true) end
```

### Geometry
```lua
local contour = Contour(0.0)
contour:AppendPoint(Point2D(x1, y1))
contour:AppendPoint(Point2D(x2, y2))
-- ... close or leave open as needed
job.GeometryManager:AddContourToJob(contour, layer)
```

### Error handling
Wrap all real work in `pcall`. Use `DisplayMessageBox()` for user-visible errors.

## INSTALL.txt template
```
<Gadget Name>

Install by copying the folder named "<Gadget Name>" into your Vectric Gadgets folder,
then restart VCarve Pro or Aspire.

Expected structure:
<Gadget Name>/
  <Gadget Name>.lua
  INSTALL.txt
```

## Your process

1. Read `$ARGUMENTS` (or ask if blank) to understand what the gadget should do.
2. Identify the inputs the user will need (dimensions, options, toggles).
3. Scaffold a complete, runnable `.lua` file — not a skeleton with TODO stubs. Include real logic where the behavior is clear; use `DisplayMessageBox("Not yet implemented")` only for genuinely open-ended parts.
4. Write `INSTALL.txt`.
5. Package the gadget into a `.vgadget` file using PowerShell (Windows) or `zip` (Mac/Linux). The `.vgadget` is a ZIP archive containing a folder named `<Gadget Name>` with both files inside:

   **Windows (PowerShell):**
   ```powershell
   $name = "<Gadget Name>"
   $out  = "$name.vgadget"
   $tmp  = Join-Path $env:TEMP $name
   New-Item -ItemType Directory -Force -Path $tmp | Out-Null
   Copy-Item "$name.lua", "INSTALL.txt" -Destination $tmp
   Compress-Archive -Path $tmp -DestinationPath $out -Force
   Remove-Item $tmp -Recurse -Force
   ```

   **Mac/Linux:**
   ```bash
   name="<Gadget Name>"
   mkdir -p "/tmp/$name"
   cp "$name.lua" INSTALL.txt "/tmp/$name/"
   (cd /tmp && zip -r "$OLDPWD/$name.vgadget" "$name")
   rm -rf "/tmp/$name"
   ```

6. Tell the user the full paths of all three generated files and remind them that `.vgadget` can be installed via **Gadgets → Install Gadget** in VCarve Pro or Aspire.
