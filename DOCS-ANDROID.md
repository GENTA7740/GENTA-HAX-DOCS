# GENTA HAX — Windows & Android Lua API Documentation

Official Lua 5.4 scripting reference for **GENTA HAX** (Android & Windows GTInternal).

> **Prerequisites:** Familiarity with Lua 5.4 ([Lua 5.4 Reference Manual](https://www.lua.org/manual/5.4/)). Several APIs accept or return table-based vector/color structures (`ImVec2`, `ImVec4`, `Vector2i`, `Vector2f`, `Vector4i`).

---

## Table of Contents
1. [Resources & Community](#resources--community)
2. [Runtime Environment & Script Paths](#runtime-environment--script-paths)
3. [Hooks (`AddHook` / `RemoveHook`)](#hooks)
4. [HTTP Requests (`makeRequest`) & Discord Webhooks (`sendWebhook`)](#http-requests--webhooks)
5. [ImGui & DrawList API (`ImGui` / `ImGui.BG` / `ImGui.FG`)](#imgui--drawlist-api)
6. [Game & Utility API](#game--utility-api)
   - [Player & Inventory](#player--inventory)
   - [World, Tiles & Objects](#world-tiles--objects)
   - [NPCs, Camera & Touch](#npcs-camera--touch)
   - [Packets & Variants](#packets--variants)
   - [Threading / Coroutines & Timing](#threading--coroutines--timing)
   - [Item Database](#item-database)
   - [Cheats & Memory Patches](#cheats--memory-patches)
   - [Device Spoofing, Hashing, JSON & Misc](#device-spoofing-hashing-json--misc)
7. [Data Structures](#data-structures)
8. [Enums & Constants](#enums--constants)

---

## Resources & Community
- **Lua 5.4:** https://lua.org/docs.html
- **Dear ImGui:** https://github.com/ocornut/imgui
- **OpenSSL:** https://www.openssl.org/
- **Growtopia:** https://www.growtopiagame.com/
- **Discord:** [![Discord](https://img.shields.io/discord/870604052281573406)](https://discord.gg/JTM9b6XR3A)

---

## Runtime Environment & Script Paths

- **Android Script Folder:** `/storage/emulated/0/Android/media/GENTAHAX/Script/` (or `getCachePath() .. "/Script/"`). Supports plain `.lua` scripts and encrypted `.genta` packages.
- **Enabled Standard Lua Libraries:** `base`, `package`, `table`, `string`, `math`, `coroutine`, `io`. (`os`, `debug`, and `utf8` are **not** loaded.)
- **Built-in Globals:** `Json` (`Json.encode`, `Json.decode`), `ImGui` (usable inside `OnRender`), `ImVec2(x, y)`, `ImVec4(x, y, z, w)`.
- **Table Indexing Convention:**
  - **0-indexed (`0 .. n-1`):** `getTile()`, `getWorldObject()`, `getPlayerlist()`, `getInventory()`, `getNpc()`, `TileExtra.adminList`, and `varlist` in `OnVarlist` (`0..6`).
  - **1-indexed (`1 .. n`):** `getThreadsID()`, `getItemByName()`.

```lua
-- Iterating 0-indexed tables cleanly:
local inv = getInventory()
if inv then
    for _, item in pairs(inv) do
        logToConsole(string.format("ID: %d | Amount: %d", item.id, item.amount))
    end
end
```

---

## Hooks

Callbacks are registered with `AddHook` and run under a per-callback instruction budget. Returning `true` consumes/blocks the event (except `OnTouch`, which notifies all subscribed scripts).

### Hook Management
- `AddHook(string hookName, string hookID, function callback)` — Registers or replaces a callback under `hookID`. `hookName` is case-insensitive.
- `RemoveHook(string hookID)` — Removes the callback matching `hookID` across all hooks.
- `RemoveHooks()` — Clears all registered hooks for the current script.
- `bool ChangeHook(string hookName, bool enable)` — Low-level toggle for hook dispatch.

### Available Hooks

| Hook Name | Callback Parameters | Return `true` Behavior |
|-----------|---------------------|------------------------|
| `OnTextPacket` | `(int flag, string packet)` | Blocks text packet processing |
| `OnVarlist` | `(table varlist, int netID)` | Blocks variant list handling (`varlist` keys `0..6`) |
| `OnRawPacket` | `(TankPacketStruct raw)` | Blocks incoming raw tank packet |
| `OnGameUpdatePacket` | `(TankPacketStruct raw)` | Blocks outgoing `SendPacketRaw` / game update packet |
| `OnRender` | `(int deltaTimeMs)` | Runs each render frame; required for `ImGui` calls |
| `OnTouch` | `(int x, int y)` | Notification only (return value ignored) |
| `OnKeyInput` | `(string key)` | Consumes single-character key input |
| `OnENetInit` | `(string ip, int port)` | Blocks ENet initialization |

> **Important:** Never call `sleep()` directly inside a hook callback (doing so raises an error). Use `runThread(...)` to schedule delayed work.

```lua
AddHook("OnVarlist", "dialog_logger", function(var, netID)
    if var[0] == "OnDialogRequest" then
        logToConsole("Dialog from NetID " .. tostring(netID))
        logToConsole(tostring(var[1]))
    end
    return false
end)
```

---

## HTTP Requests & Webhooks

### `makeRequest`
```lua
Response? makeRequest(
    string url,
    [optional] string method,
    [optional] table<string, string> headers,
    [optional] string body,
    [optional] int timeoutMs
)
```
Performs a synchronous HTTP/HTTPS request via `libcurl` (`CURLOPT_SSL_VERIFYPEER` disabled).

**Parameters:**
- `url` (`string`): Target URL (`http://` or `https://`).
- `method` (`string`, optional): Custom HTTP method (`"GET"`, `"POST"`, `"PUT"`, `"PATCH"`, `"DELETE"`, etc.). If omitted, cURL uses `GET` (or `POST` if `body` is provided).
- `headers` (`table<string, string>`, optional): Map of header name → header value (non-string keys/values are ignored).
- `body` (`string`, optional): Raw request payload (`CURLOPT_POSTFIELDS`).
- `timeoutMs` (`int`, optional): Connection timeout in milliseconds (`CURLOPT_CONNECTTIMEOUT_MS`).

**Returns:** `Response` table or `nil` if cURL handle initialization fails:
| Field | Type | Description |
|-------|------|-------------|
| `content` | `string` | Response body on success, or cURL error string when `error == true` |
| `error` | `bool` | `true` if `curl_easy_perform` returned an error (`!= CURLE_OK`) |
| `method` | `string` | Echoes the passed `method` (or `""` if omitted) |

> **Tip:** `makeRequest` blocks the calling thread until the request completes. Run requests inside `runThread(...)` rather than inside `OnRender` or packet hooks.

#### Example: HTTP GET + JSON Parse
```lua
runThread(function()
    local res = makeRequest("https://httpbin.org/get", "GET", {
        ["Accept"] = "application/json",
        ["User-Agent"] = "GentaHax-Lua/1.0"
    }, nil, 5000)

    if not res then
        logToConsole("`4Failed to initialize HTTP client")
        return
    end
    if res.error then
        logToConsole("`4HTTP Error: " .. res.content)
        return
    end

    local data = Json.decode(res.content)
    logToConsole("`2Origin IP: " .. tostring(data.origin))
end, "http_get_example")
```

#### Example: HTTP POST with JSON Body
```lua
runThread(function()
    local payload = Json.encode({
        player = getLocal() and getLocal().name or "unknown",
        world  = getWorld() and getWorld().name or "EXIT",
        time   = getCurrentTimeInternal()
    })

    local res = makeRequest("https://httpbin.org/post", "POST", {
        ["Content-Type"] = "application/json"
    }, payload, 8000)

    if res and not res.error then
        logToConsole("`2POST OK: " .. res.content)
    elseif res then
        logToConsole("`4POST Failed: " .. res.content)
    end
end, "http_post_example")
```

---

### `sendWebhook`
```lua
bool sendWebhook(string url, DiscordWebhook data)
```
Serializes `data` to Discord Webhook JSON and sends it via `ImCurl`. Returns `true` if dispatched without throwing, `false` on exception.

#### Example: Discord Embed Webhook
```lua
runThread(function()
    local ok = sendWebhook("https://discord.com/api/webhooks/ID/TOKEN", {
        username   = "GENTA HAX",
        avatar_url = "https://example.com/avatar.png",
        content    = "Status update",
        useEmbeds  = true,
        embeds = {
            {
                title       = "World Scan",
                description = "Scan completed.",
                color       = 0x2ECC71, -- integer RGB hex
                author      = { name = "Bot", url = "https://example.com", icon_url = "" },
                thumbnail   = { url = "https://example.com/thumb.png" },
                image       = { url = "https://example.com/img.png" },
                footer      = { text = "GentaHax Lua", icon_url = "" },
                fields      = {
                    { name = "World", value = "START", inline = true },
                    { name = "Gems",  value = "1250",  inline = true }
                }
            }
        }
    })
    logToConsole("Webhook sent: " .. tostring(ok))
end, "webhook_example")
```

---

## ImGui & DrawList API

All `ImGui.*` functions and `ImGui.BG` / `ImGui.FG` draw-list calls **must be executed inside an `OnRender` hook**. Calling them outside `OnRender` raises `"ImGui requires an onrender hook"`. Any unclosed container scopes (`Begin`, `BeginChild`, `BeginTable`, etc.) are automatically cleaned up at the end of each `OnRender` callback.

### Vector & Color Helpers
- `ImVec2(x, y)` → `{ x = number, y = number }` (defaults to `0`)
- `ImVec4(x, y, z, w)` → `{ x = number, y = number, z = number, w = number }` (defaults to `0`)
- `int ImGui.ColorConvertFloat4ToU32(ImVec4 col)` — Converts `0.0..1.0` RGBA to packed `ImU32` (`0xAABBGGRR`) for DrawList & `PushStyleColor`.
- `ImVec4 ImGui.ColorConvertU32ToFloat4(int col)`
- `float, float, float ImGui.ColorConvertRGBtoHSV(float r, float g, float b)`
- `float, float, float ImGui.ColorConvertHSVtoRGB(float h, float s, float v)`

> **Lua Pointer Semantics:** Widgets that mutate C++ values return the boolean flag followed by the updated value(s). Always assign the returned value back to your Lua state variable.

### Windows, Children & Layout
| Function | Returns | Notes |
|----------|---------|-------|
| `ImGui.Begin(name, [p_open], [flags])` | `bool visible, [bool open]` | Pass `true`/`false` for `p_open` to show close button |
| `ImGui.End()` | — | Closes `Begin` |
| `ImGui.BeginChild(str_id, [size], [border], [flags])` | `bool` | Always call `EndChild()` |
| `ImGui.EndChild()` | — | |
| `ImGui.BeginChildFrame(id, size, [flags])` | `bool` | Pair with `EndChildFrame()` |
| `ImGui.EndChildFrame()` | — | |
| `ImGui.BeginGroupPanel(str_id, [size])` | — | Custom titled panel; pair with `EndGroupPanel()` |
| `ImGui.EndGroupPanel()` | — | |
| `ImGui.SetNextWindowPos(pos, [cond], [pivot])` | — | `cond` from `ImGui.Cond` |
| `ImGui.SetNextWindowSize(size, [cond])` | — | |
| `ImGui.SetNextWindowSizeConstraints(min, max)` | — | |
| `ImGui.SetNextWindowContentSize(size)` | — | |
| `ImGui.SetNextWindowCollapsed(collapsed, [cond])` | — | |
| `ImGui.SetNextWindowFocus()` | — | |
| `ImGui.SetNextWindowBgAlpha(alpha)` | — | |
| `ImGui.SetWindowPos(pos, [cond])` | — | |
| `ImGui.SetWindowSize(size, [cond])` | — | |
| `ImGui.SetWindowCollapsed(collapsed, [cond])` | — | |
| `ImGui.SetWindowFocus()` | — | |
| `ImGui.SetWindowFontScale(scale)` | — | |
| `ImGui.IsWindowAppearing()` / `IsWindowCollapsed()` | `bool` | |
| `ImGui.IsWindowFocused([flags])` / `IsWindowHovered([flags])` | `bool` | |
| `ImGui.GetWindowPos()` / `GetWindowSize()` | `ImVec2` | |
| `ImGui.GetWindowWidth()` / `GetWindowHeight()` | `float` | |
| `ImGui.GetContentRegionAvail()` / `GetContentRegionMax()` | `ImVec2` | |
| `ImGui.GetContentRegionAvailWidth()` | `float` | |
| `ImGui.GetWindowContentRegionMin()` / `Max()` | `ImVec2` | |

### Cursor, Spacing, Scrolling & Style Stack
- **Layout:** `Separator()`, `SameLine([offset_x], [spacing])`, `NewLine()`, `Spacing()`, `Dummy(ImVec2)`, `Indent([w])`, `Unindent([w])`, `BeginGroup()`, `EndGroup()`, `AlignTextToFramePadding()`.
- **Cursor & Metrics:** `GetCursorPos()`, `GetCursorStartPos()`, `GetCursorScreenPos()` → `ImVec2`; `GetCursorPosX()`, `GetCursorPosY()`, `GetTextLineHeight()`, `GetTextLineHeightWithSpacing()`, `GetFrameHeight()`, `GetFrameHeightWithSpacing()`, `GetFontSize()` → `float`; `SetCursorPos(ImVec2)`, `SetCursorPosX(x)`, `SetCursorPosY(y)`, `SetCursorScreenPos(ImVec2)`.
- **Scrolling:** `GetScrollX()`, `GetScrollY()`, `GetScrollMaxX()`, `GetScrollMaxY()` → `float`; `SetScrollX(x)`, `SetScrollY(y)`, `SetScrollHereX([ratio])`, `SetScrollHereY([ratio])`, `SetScrollFromPosX(x, [ratio])`, `SetScrollFromPosY(y, [ratio])`.
- **Style & Width Stacks:** `PushStyleColor(ImGui.Col.*, ImU32)`, `PopStyleColor([count])`, `PushStyleVar(ImGui.StyleVar.*, float)`, `PopStyleVar([count])`, `GetColorU32(idx, [alpha_mul])`, `GetStyleColorVec4(idx)`, `PushItemWidth(w)`, `PopItemWidth()`, `SetNextItemWidth(w)`, `CalcItemWidth()`, `PushTextWrapPos([wrap_x])`, `PopTextWrapPos()`, `PushTabStop(bool)`, `PopTabStop()`, `PushButtonRepeat(bool)`, `PopButtonRepeat()`, `PushID(str)`, `PopID()`, `GetID(str)`.

### Text & Widgets
| Function | Returns | Description |
|----------|---------|-------------|
| `ImGui.Text(text)` / `TextUnformatted(text)` | — | Plain text |
| `ImGui.TextColored(ImVec4 col, text)` | — | Colored text (`0..1` RGBA) |
| `ImGui.TextDisabled(text)` / `TextWrapped(text)` / `BulletText(text)` | — | Styled / wrapped text |
| `ImGui.LabelText(label, text)` | — | Key/value row |
| `ImGui.Button(label, [size])` | `bool` | Standard button |
| `ImGui.SmallButton(label)` | `bool` | Compact inline button |
| `ImGui.InvisibleButton(str_id, size, [flags])` | `bool` | Hit-test area |
| `ImGui.ArrowButton(str_id, dir)` | `bool` | `dir` from `ImGui.Dir` |
| `ImGui.ButtonWithStripe(label, is_selected, [width])` | `bool` | Custom Genta sidebar button (Android `width` optional; Windows `width` required) |
| `ImGui.Checkbox(label, bool v)` | `bool changed, bool v` | |
| `ImGui.CheckboxFlags(label, int flags, int flag_val)` | `bool changed, int flags` | |
| `ImGui.RadioButton(label, bool active)` | `bool` | |
| `ImGui.ProgressBar(fraction, [size], [overlay])` | — | |
| `ImGui.Bullet()` | — | |
| `ImGui.Selectable(label, [selected], [flags], [size])` | `bool` | |
| `ImGui.SliderInt(label, int v, min, max, [fmt], [flags])` | `bool changed, int v` | |
| `ImGui.SliderFloat(label, float v, min, max, [fmt], [flags])` | `bool changed, float v` | |
| `ImGui.SliderAngle(label, float v_rad, [deg_min], [deg_max], [fmt], [flags])` | `bool changed, float v_rad` | |
| `ImGui.VSliderInt(label, size, int v, min, max, [fmt], [flags])` | `bool changed, int v` | |
| `ImGui.VSliderFloat(label, size, float v, min, max, [fmt], [flags])` | `bool changed, float v` | |
| `ImGui.DragInt(label, int v, [speed], [min], [max], [fmt], [flags])` | `bool changed, int v` | |
| `ImGui.DragFloat(label, float v, [speed], [min], [max], [fmt], [flags])` | `bool changed, float v` | |
| `ImGui.DragScalar` / `SliderScalar` | `bool changed, number v` | `data_type` from `ImGui.DataType` |
| `ImGui.InputText(label, buf, buf_size, [flags])` | `bool changed, string text` | `flags` from `ImGui.InputTextFlags` |
| `ImGui.InputTextWithHint(label, hint, buf, buf_size, [flags])` | `bool changed, string text` | |
| `ImGui.InputTextMultiline(label, buf, buf_size, [size], [flags])` | `bool changed, string text` | |
| `ImGui.InputInt(label, int v, [step], [step_fast], [flags])` | `bool changed, int v` | |
| `ImGui.InputFloat(label, float v, [step], [step_fast], [fmt], [flags])` | `bool changed, float v` | |
| `ImGui.ColorEdit4(label, ImVec4 col, [flags])` | `bool changed, ImVec4 col` | |
| `ImGui.ColorButton(desc_id, ImVec4 col, [flags], [size])` | `bool` | |
| `ImGui.SetColorEditOptions(flags)` | — | |

### Combos, Trees, Tabs, Menus, Popups & Tables
- **Combos & ListBoxes:** `BeginCombo(label, preview, [flags])` / `EndCombo()`, `Combo(label, int current, "A\0B\0C\0", [max_height])` → `bool, int`, `BeginListBox(label, [size])` / `EndListBox()`.
- **Trees:** `TreeNode(label)` → `bool`, `TreeNodeEx(label, [flags])` → `bool`, `TreePush(str)`, `TreePop()`, `GetTreeNodeToLabelSpacing()`, `CollapsingHeader(label, [flags])` → `bool`, `SetNextItemOpen(bool, [cond])`.
- **Tab Bars:** `BeginTabBar(str_id, [flags])` / `EndTabBar()`, `BeginTabItem(label, [p_open], [flags])` → `bool, [bool]` / `EndTabItem()`, `TabItemButton(label, [flags])`, `SetTabItemClosed(label)`.
- **Menus & Tooltips:** `BeginMenuBar()` / `EndMenuBar()`, `BeginMainMenuBar()` / `EndMainMenuBar()`, `BeginMenu(label, [enabled])` / `EndMenu()`, `MenuItem(label, [shortcut], [selected], [enabled])`, `BeginTooltip()` / `EndTooltip()`, `SetTooltip(text)`.
- **Popups:** `OpenPopup(str_id, [flags])`, `OpenPopupOnItemClick([str_id], [flags])`, `BeginPopup(str_id, [flags])`, `BeginPopupModal(name, [p_open], [flags])`, `EndPopup()`, `CloseCurrentPopup()`, `IsPopupOpen(str_id, [flags])`, `BeginPopupContextItem`, `BeginPopupContextWindow`, `BeginPopupContextVoid`.
- **Tables & Legacy Columns:** `BeginTable(str_id, cols, [flags], [outer_size], [inner_width])` / `EndTable()`, `TableNextRow([flags], [min_height])`, `TableNextColumn()`, `TableSetColumnIndex(col)`, `TableSetupColumn(label, [flags], [width], [user_id])`, `TableSetupScrollFreeze(cols, rows)`, `TableHeadersRow()`, `TableHeader(label)`, `TableGetColumnCount()`, `TableGetColumnIndex()`, `TableGetRowIndex()`, `TableGetColumnName([col])`, `TableGetColumnFlags([col])`, `TableSetBgColor(target, col_u32, [col])`; legacy `Columns`, `NextColumn`, `GetColumnIndex`, `GetColumnWidth`, `SetColumnWidth`, `GetColumnOffset`, `SetColumnOffset`, `GetColumnsCount`.

### Item, Mouse, Clipping & Clipboard Queries
- **Item Queries:** `IsItemHovered([flags])`, `IsItemActive()`, `IsItemFocused()`, `IsItemClicked([btn])`, `IsItemVisible()`, `IsItemEdited()`, `IsItemActivated()`, `IsItemDeactivated()`, `IsItemDeactivatedAfterEdit()`, `IsItemToggledOpen()`, `IsAnyItemHovered()`, `IsAnyItemActive()`, `IsAnyItemFocused()`, `GetItemRectMin()`, `GetItemRectMax()`, `GetItemRectSize()`, `SetItemAllowOverlap()`, `SetItemDefaultFocus()`, `SetKeyboardFocusHere([offset])`.
- **Mouse Queries:** `IsMouseDown(btn)`, `IsMouseClicked(btn, [repeat])`, `IsMouseReleased(btn)`, `IsMouseDoubleClicked(btn)`, `IsMouseHoveringRect(min, max, [clip])`, `IsAnyMouseDown()`, `GetMousePos()`, `GetMousePosOnOpeningCurrentPopup()`, `IsMouseDragging(btn, [threshold])`, `GetMouseDragDelta([btn], [threshold])`, `ResetMouseDragDelta([btn])`, `GetMouseCursor()`, `SetMouseCursor(cursor)`.
- **Misc:** `GetVersion()`, `GetTime()`, `GetFrameCount()`, `IsRectVisible(size)`, `PushClipRect(min, max, intersect)`, `PopClipRect()`, `GetClipboardText()`, `SetClipboardText(text)`.

### DrawList API (`ImGui.BG` and `ImGui.FG`)
`ImGui.BG` renders behind all ImGui windows (ideal for ESP / world overlays); `ImGui.FG` renders on top of all ImGui windows. Use colon (`:`) syntax with `ImVec2` points and `ImU32` colors.

| Method | Signature |
|--------|-----------|
| `AddLine` | `dl:AddLine(ImVec2 p1, ImVec2 p2, int col_u32, [float thickness = 1.0])` |
| `AddRect` | `dl:AddRect(ImVec2 p_min, ImVec2 p_max, int col_u32, [float rounding = 0.0], [int flags = 0])` |
| `AddRectFilled` | `dl:AddRectFilled(ImVec2 p_min, ImVec2 p_max, int col_u32, [float rounding = 0.0], [int flags = 0])` |
| `AddRectFilledMultiColor` | `dl:AddRectFilledMultiColor(ImVec2 p_min, ImVec2 p_max, int col_ul, int col_ur, int col_bl, int col_br)` |
| `AddCircle` | `dl:AddCircle(ImVec2 center, float radius, int col_u32, [int segments = 0], [float thickness = 1.0])` |
| `AddCircleFilled` | `dl:AddCircleFilled(ImVec2 center, float radius, int col_u32, [int segments = 0])` |
| `AddNgon` | `dl:AddNgon(ImVec2 center, float radius, int col_u32, int segments, [float thickness = 1.0])` |
| `AddNgonFilled` | `dl:AddNgonFilled(ImVec2 center, float radius, int col_u32, int segments)` |
| `AddText` | `dl:AddText(ImVec2 pos, int col_u32, string text)` |

### Exposed ImGui Enum Tables
- `ImGui.Col`: `Text`, `TextDisabled`, `WindowBg`, `ChildBg`, `PopupBg`, `Border`, `BorderShadow`, `FrameBg`, `FrameBgHovered`, `FrameBgActive`, `TitleBg`, `TitleBgActive`, `TitleBgCollapsed`, `MenuBarBg`, `ScrollbarBg`, `ScrollbarGrab`, `ScrollbarGrabHovered`, `ScrollbarGrabActive`, `CheckMark`, `SliderGrab`, `SliderGrabActive`, `Button`, `ButtonHovered`, `ButtonActive`, `Header`, `HeaderHovered`, `HeaderActive`, `Separator`, `SeparatorHovered`, `SeparatorActive`, `ResizeGrip`, `ResizeGripHovered`, `ResizeGripActive`, `Tab`, `TabHovered`, `TabActive`, `TabUnfocused`, `TabUnfocusedActive`, `PlotLines`, `PlotLinesHovered`, `PlotHistogram`, `PlotHistogramHovered`, `TableHeaderBg`, `TableBorderStrong`, `TableBorderLight`, `TableRowBg`, `TableRowBgAlt`, `TextSelectedBg`, `DragDropTarget`, `NavHighlight`, `NavWindowingHighlight`, `NavWindowingDimBg`, `ModalWindowDimBg`
- `ImGui.WindowFlags`: `None`, `NoTitleBar`, `NoResize`, `NoMove`, `NoScrollbar`, `NoScrollWithMouse`, `NoCollapse`, `AlwaysAutoResize`, `NoBackground`, `NoSavedSettings`, `NoMouseInputs`, `MenuBar`, `HorizontalScrollbar`, `NoFocusOnAppearing`, `NoBringToFrontOnFocus`, `AlwaysVerticalScrollbar`, `AlwaysHorizontalScrollbar`, `AlwaysUseWindowPadding`, `NoNavInputs`, `NoNavFocus`, `UnsavedDocument`, `NoNav`, `NoDecoration`, `NoInputs`, `NavFlattened`, `ChildWindow`, `Tooltip`, `Popup`, `Modal`, `ChildMenu`
- `ImGui.InputTextFlags`: `None`, `CharsDecimal`, `CharsHexadecimal`, `CharsUppercase`, `CharsNoBlank`, `AutoSelectAll`, `EnterReturnsTrue`, `CallbackCompletion`, `CallbackHistory`, `CallbackAlways`, `CallbackCharFilter`, `AllowTabInput`, `CtrlEnterForNewLine`, `NoHorizontalScroll`, `ReadOnly`, `Password`, `NoUndoRedo`, `CharsScientific`, `CallbackResize`, `CallbackEdit`, `AlwaysOverwrite`
- `ImGui.Cond`: `None`, `Always`, `Once`, `FirstUseEver`, `Appearing`
- `ImGui.Dir`: `None`, `Left`, `Right`, `Up`, `Down`
- `ImGui.MouseButton`: `Left`, `Right`, `Middle`
- `ImGui.MouseCursor`: `None`, `Arrow`, `TextInput`, `ResizeAll`, `ResizeNS`, `ResizeEW`, `ResizeNESW`, `ResizeNWSE`, `Hand`, `NotAllowed`
- `ImGui.StyleVar`: `Alpha`, `WindowPadding`, `WindowRounding`, `WindowBorderSize`, `WindowMinSize`, `WindowTitleAlign`, `ChildRounding`, `ChildBorderSize`, `PopupRounding`, `PopupBorderSize`, `FramePadding`, `FrameRounding`, `FrameBorderSize`, `ItemSpacing`, `ItemInnerSpacing`, `IndentSpacing`, `CellPadding`, `ScrollbarSize`, `ScrollbarRounding`, `GrabMinSize`, `GrabRounding`, `TabRounding`, `ButtonTextAlign`, `SelectableTextAlign`, `SeparatorTextBorderSize`, `SeparatorTextAlign`, `SeparatorTextPadding`
- `ImGui.DataType`: `S8`, `U8`, `S16`, `U16`, `S32`, `U32`, `S64`, `U64`, `Float`, `Double`
- `ImGui.TableBgTarget`: `None`, `RowBg0`, `RowBg1`, `CellBg`
- `ImGui.SortDirection`: `None`, `Ascending`, `Descending`
- `ImGui.DrawListFlags`: `None`, `AntiAliasedLines`, `AntiAliasedLinesUseTex`, `AntiAliasedFill`, `AllowVtxOffset`

#### Example: Interactive Window + World ESP Overlay
```lua
local showWindow = true
local espEnabled = true
local delayMs = 250
local targetName = "Dirt"

AddHook("OnRender", "my_overlay_ui", function(delta)
    if showWindow then
        ImGui.SetNextWindowSize(ImVec2(320, 200), ImGui.Cond.Once)
        local visible, open = ImGui.Begin("My Script##main", showWindow)
        showWindow = open
        if visible then
            local changed
            changed, espEnabled = ImGui.Checkbox("Draw Object ESP", espEnabled)
            changed, delayMs    = ImGui.SliderInt("Delay (ms)", delayMs, 50, 2000)
            changed, targetName = ImGui.InputTextWithHint("Filter", "Item...", targetName, 64)
            if ImGui.Button("Log Position") then
                local me = getLocal()
                if me then
                    logToConsole(string.format("Tile: %d, %d", me.pos.x // 32, me.pos.y // 32))
                end
            end
        end
        ImGui.End()
    end

    if espEnabled then
        local objs = getWorldObject()
        local green = ImGui.ColorConvertFloat4ToU32(ImVec4(0.2, 1.0, 0.4, 0.9))
        if objs then
            for _, obj in pairs(objs) do
                local screen = worldToScreen(obj.pos.x, obj.pos.y)
                if screen and screen.x >= 0 and screen.y >= 0 then
                    ImGui.BG:AddCircle(ImVec2(screen.x, screen.y), 10, green, 16, 2.0)
                    ImGui.BG:AddText(ImVec2(screen.x + 12, screen.y - 6), green, tostring(obj.id))
                end
            end
        end
    end
    return false
end)
```

---

## Game & Utility API

### Player & Inventory
- `NetAvatar? getLocal()` — Local player state (`nil` if not in world).
- `NetAvatar? getPlayerByNetID(int netid)` — Lookup player in current world by NetID.
- `table<int, NetAvatar>? getPlayerlist()` — All players in current world *(0-indexed)*.
- `table<int, Inventory>? getInventory()` — Local inventory entries *(0-indexed)*.

### World, Tiles & Objects
- `World? getWorld()` — Current world info (`{ width=0, height=0, name="EXIT", lastOid=0 }` when not in a world).
- `Tile? checkTile(int x, int y)` — Tile at grid `(x, y)` (`nil` if out of bounds).
- `table<int, Tile>? getTile()` — All world tiles *(0-indexed)*.
- `TileExtra? getExtraTile(int x, int y)` — Extra tile metadata at `(x, y)`.
- `bool setTile(int x, int y, table data)` — Modifies client-side tile fields at `(x, y)`:
  - `data`: `{ fg = int, bg = int, collisionType = int, isCollideable = bool, flags = int, setFlags = { locked = bool, ... } }`
- `table<int, WorldObject>? getWorldObject()` — Dropped world objects *(0-indexed)*.
- `void requestTileChange(int x, int y, int item_id)` — Sends tile place/punch request at `(x, y)`.
- `bool requestCollect(int x, int y, int itemID)` — Collects matching dropped objects within 2 tiles (`64px`) of tile `(x, y)`.
- `int requestCollectByRange(int range, [optional] int itemID)` — Collects up to 15 objects per call within `range` tiles of local player; returns count sent.

### NPCs, Camera & Touch
- `table<int, NPCList>? getNpc()` — Active NPCs *(0-indexed)*.
- `Camera? getCamera()` — Camera `scale`, `pos`, and `center`.
- `void setCamera(int x, int y)` — Updates camera position via `WorldToScreen(x, y)`.
- `Vector2f? worldToScreen(float x, float y)` — Converts world pixels to screen coordinates.
- `Vector2i getTouchAtScreenPos()` — Last screen touch *(Windows returns `{x=0, y=0}`)*.
- `Vector2i getTouchAtWorldPos()` — Last world touch *(Windows returns `{x=0, y=0}`)*.
- `void touchAtWorldPos(int x, int y)` — *(Android only)* Simulates a world touch at pixel `(x, y)`; requires punching a block once first.
- `bool findPath(int x, int y)` — Pathfinds to tile `(x, y)`.
- `bool checkPath(int x, int y)` — Checks whether a valid path exists to tile `(x, y)`.

### Packets & Variants
- `void sendPacket(int type, string pkt)` — Sends a text/generic packet (`type = 2` for text, `3` for action, etc.).
- `void sendPacketRaw(bool send_to_client, TankPacketStruct packet)` — Sends raw tank packet to server (`false`) or injects locally (`true`). Outgoing `PACKET_TILE_CHANGE_REQUEST` (`type = 3`) is range-checked within 5 tiles of `(x, y)`.
- `void sendVariant(table var, [optional] int netID, [optional] int delay)` — Sends a client variant list reading `var[0]..var[6]`. Supports strings, integers, floats, `{x, y}`, `{x, y, z}`, and `{x, y, w, h}`.

### Threading / Coroutines & Timing
- `string runThread(function fn, [optional] string label)` — Schedules a cooperative Lua coroutine managed by the render/sleep pump. Returns assigned label.
- `string runCoroutine(function fn, [optional] string label)` — *(Android alias of `runThread`)*
- `table runParallel(table functions)` — *(Android only)* Executes function list serially under the VM lock and returns results.
- `table<int, string> getThreadsID()` — Active coroutine labels *(1-indexed)*.
- `bool killThread(string label)` / `bool killCoroutine(string label)` — Stops matching coroutine.
- `bool killAllThread()` — Stops all running coroutines.
- `void sleep(int ms)` / `void tickSleep(int ms)` — Yields current coroutine/executor for `ms` milliseconds (`tickSleep` is Android alias).
- `int getCurrentTimeInternal()` — Current internal millisecond timestamp.

### Item Database
- `ItemInfo? getItemByID(int itemID)` — Metadata for `itemID` (`nil` if invalid).
- `table<int, ItemInfo>? getItemByName(string query)` — Case-insensitive substring search *(1-indexed, `nil` if empty or no matches)*.

### Cheats & Memory Patches
- `bool getCheat(int cheat_code)` — *(Android only; Windows returns `false`)*
- `void toggleCheat(int cheat_code, bool state)` — *(Android only; Windows returns `false`)*
- `void patchMemoryByName(string cheat_name)` — *(Android only, case-insensitive, e.g. `"Mod Fly"`)*
- `void restoreMemoryByName(string cheat_name)` — *(Android only, case-insensitive)*
- `void memoryPatch(int address, string hex)` — *(Android stub; no-op)*

### Device Spoofing, Hashing, JSON & Misc
- `string getCachePath()` — *(Android returns GENTAHAX directory; Windows returns `"NONE"`)*
- `string getMac()` / `string getGid()` / `string getDiscordID()` — *(Windows returns `"NOT YET READY!"`)*
- `void setMac(string mac)` / `void randomMac()` — *(Android only; no-op on Windows)*
- `void setGid(string gid)` / `void randomGid()` — *(Android only; no-op on Windows)*
- `int getSignal()` — *(Android Geiger signal enum; Windows returns `0`)*
- `void arrowToItem(bool isFloatingObject, int itemID)` — Draws directional arrow to item/object.
- `void doToast(int toastType, int durationMs, string text)` — Displays toast notification (`toastType` from [Toast Type](#toast-type)).
- `void callToast(string text, int type)` — Displays platform toast.
- `Vector2f getScreenSize()` — `{ x, y }` display resolution.
- `int hash32(string value)` / `int hash64(string value)` — Hash helpers.
- `string Json.encode(table value)` / `any Json.decode(string text)` — JSON serialization (64 nesting depth limit, 16 MiB decode limit).
- `void logToConsole(string text)` / `void doLog(string text)` — Console and internal Lua log output.
- `void launchURL(string url)` / `void playMusic(string path, float volume)` / `bool setENetInformation(string ip, int port)` — *(Android only)*

---

## Data Structures

### `TankPacketStruct`
| Type | Field | Type | Field |
|------|-------|------|-------|
| `int` | `type` | `int` | `value` |
| `int` | `padding1` | `float` | `x` |
| `int` | `padding2` | `float` | `y` |
| `int` | `padding3` | `float` | `speedx` |
| `int` | `netid` | `float` | `speedy` |
| `int` | `secid` | `int` | `padding5` |
| `int` | `state` | `int` | `punchx` |
| `float` | `padding4` | `int` | `punchy` |

### `NetAvatar`
| Type | Field | Type | Field |
|------|-------|------|-------|
| `Vector2i` | `pos` | `int` | `hand` |
| `string` | `name` | `int` | `back` |
| `string` | `country` | `int` | `mask` |
| `int` | `userId` | `int` | `necklace` |
| `int` | `netId` | `int` | `ping` |
| `bool` | `facing` | `int` | `punchId` |
| `int` | `hair` | `int` | `gemsCollected` |
| `int` | `shirt` | `int` | `gems` |
| `int` | `pants` | `Vector4i` | `skinColor` (`w=a,x=r,y=g,z=b`) |
| `int` | `feet` | `Vector4i` | `quickSlot` (`w,x,y,z`) |
| `int` | `face` | `int` | `backpackSlot` |
| | | `int` | `selectedItem` |

### `World`, `Tile`, `TileFlag`, `TileExtra`
- **`World`**: `{ string name, int width, int height, int lastOid }`
- **`Camera`**: `{ Vector2f scale, Vector2f pos, Vector2f center }`
- **`Tile`**: `{ Vector2i pos, int fg, int bg, bool isCollideable, int collisionType, int flags, TileFlag getFlags }`
- **`TileFlag`**: `locked`, `area`, `flipped`, `enabled`, `public`, `silenced`, `water`, `glue`, `burn`, `painted` *(plus Android `tileExtra`, `wasSpliced`, `willSpawnSeedToo`, `seed`, `red`, `green`, `blue`)*
- **`TileExtra`**: `{ bool valid, int type, int flags, bool ready, float progress (Android), int growth, int owner, int volume, int lastUpdate, int fruitCount, string label, string padding1, table<int, int> adminList }`

### `ItemInfo`, `WorldObject`, `NPCList`, `Inventory`
- **`ItemInfo`**: `{ string name, string texture, string texture_2, int flags, int collisionType, Vector2i texturePos, int clothType, int blockType, int actionType, int hitSoundType, int rarity, int growth }`
- **`WorldObject`**: `{ int id, int amount, int oid, int flags, Vector2i pos }`
- **`NPCList`**: `{ int id, int type, int lastUpdate, int velocity, Vector2i current, Vector2i target }`
- **`Inventory`**: `{ int id, int amount }`

### Discord Webhook Tables
- **`DiscordWebhook`**: `{ string username, string avatar_url, string content, bool useEmbeds, table<EmbedBuilder> embeds }`
- **`EmbedBuilder`**: `{ EmbedAuthor author, string title, string url, string description, int color, table<EmbedField> fields, EmbedURL thumbnail, EmbedURL image, EmbedFooter footer }`
- **`EmbedAuthor`**: `{ string name, string url, string icon_url }`
- **`EmbedField`**: `{ string name, string value, bool inline }`
- **`EmbedURL`**: `{ string url }`
- **`EmbedFooter`**: `{ string text, string icon_url }`

---

## Enums & Constants

### CheatCode (Android `mCheat_ENUM`)
| Label | Value | Label | Value |
|-------|-------|-------|-------|
| Fast Fruit | 0 | Anti Freeze | 20 |
| Ghost Mode | 1 | Can't Take Item | 21 |
| Night Vision | 2 | Can't Move | 22 |
| Can See Ghost | 3 | Fast Dice | 23 |
| Death Anywhere | 4 | Auto Acc | 24 |
| No Clip | 5 | Extractor Dynamo | 25 |
| Bypass Death | 6 | Anti OnKilled | 26 |
| Show Door Label | 7 | No Render Image | 27 |
| Show Sign Label | 8 | Free Camera | 28 |
| Anti Portal | 9 | Show Ready Harvest | 29 |
| Dev Mode | 10 | No Walk Animation | 30 |
| Fast Wheel | 11 | Moon Walk | 31 |
| Real Fake Bubble | 12 | Hide Icon State | 32 |
| Show Debug | 13 | Follow Camera | 33 |
| Anti State | 14 | Anti Bounce | 34 |
| No Particle | 15 | Super Punch | 35 |
| Path Finder | 16 | God Mode | 36 |
| Skip Update | 17 | Entrance Check | 37 |
| Anti Checkpoint (`AntiActiveTile`) | 18 | Show Active Cheat | 38 |
| Anti Respawn | 19 | | |

### Toast Type
| Constant | Value |
|----------|-------|
| `ImGuiToastType_None` | 0 |
| `ImGuiToastType_Success` | 1 |
| `ImGuiToastType_Warning` | 2 |
| `ImGuiToastType_Error` | 3 |
| `ImGuiToastType_Info` | 4 |

### ENet Packet Flag
| Constant | Value |
|----------|-------|
| `ENET_PACKET_FLAG_RELIABLE` | 1 |
| `ENET_PACKET_FLAG_UNSEQUENCED` | 2 |
| `ENET_PACKET_FLAG_NO_ALLOCATE` | 4 |
| `ENET_PACKET_FLAG_UNRELIABLE_FRAGMENT` | 8 |
| `ENET_PACKET_FLAG_SENT` | 256 |

### Growtopia Raw Packet Type
| Packet Type | Value | Packet Type | Value |
|-------------|-------|-------------|-------|
| `PACKET_STATE` | 0 | `PACKET_APP_CHECK_RESPONSE` | 24 |
| `PACKET_CALL_FUNCTION` | 1 | `PACKET_APP_INTEGRITY_FAIL` | 25 |
| `PACKET_UPDATE_STATUS` | 2 | `PACKET_DISCONNECT` | 26 |
| `PACKET_TILE_CHANGE_REQUEST` | 3 | `PACKET_BATTLE_JOIN` | 27 |
| `PACKET_SEND_MAP_DATA` | 4 | `PACKET_BATTLE_EVEN` | 28 |
| `PACKET_SEND_TILE_UPDATE_DATA` | 5 | `PACKET_USE_DOOR` | 29 |
| `PACKET_SEND_TILE_UPDATE_DATA_MULTIPLE` | 6 | `PACKET_SEND_PARENTAL` | 30 |
| `PACKET_TILE_ACTIVATE_REQUEST` | 7 | `PACKET_GONE_FISHIN` | 31 |
| `PACKET_TILE_APPLY_DAMAGE` | 8 | `PACKET_STEAM` | 32 |
| `PACKET_SEND_INVENTORY_STATE` | 9 | `PACKET_PET_BATTLE` | 33 |
| `PACKET_ITEM_ACTIVATE_REQUEST` | 10 | `PACKET_NPC` | 34 |
| `PACKET_ITEM_ACTIVATE_OBJECT_REQUEST` | 11 | `PACKET_SPECIAL` | 35 |
| `PACKET_SEND_TILE_TREE_STATE` | 12 | `PACKET_SEND_PARTICLE_EFFECT_V2` | 36 |
| `PACKET_MODIFY_ITEM_INVENTORY` | 13 | `GAME_ACTIVE_ARROW_TO_ITEM` | 37 |
| `PACKET_ITEM_CHANGE_OBJECT` | 14 | `GAME_SELECT_TILE_INDEX` | 38 |
| `PACKET_SEND_LOCK` | 15 | `PACKET_SEND_PLAYER_TRIBUTE_DATA` | 39 |
| `PACKET_SEND_ITEM_DATABASE_DATA` | 16 | `PACKET_PVE_UNK1` | 40 |
| `PACKET_SEND_PARTICLE_EFFECT` | 17 | `PACKET_PVE_UNK2` | 41 |
| `PACKET_SET_ICON_STATE` | 18 | `PACKET_PVE_UNK3` | 42 |
| `PACKET_ITEM_EFFECT` | 19 | `PACKET_PVE_UNK4` | 43 |
| `PACKET_SET_CHARACTER_STATE` | 20 | `PACKET_PVE_UNK5` | 44 |
| `PACKET_PING_REPLY` | 21 | `PACKET_SET_EXTRA_MODS` | 45 |
| `PACKET_PING_REQUEST` | 22 | `PACKET_ON_STEP_ON_TILE_MOD` | 46 |
| `PACKET_GOT_PUNCHED` | 23 | | |
