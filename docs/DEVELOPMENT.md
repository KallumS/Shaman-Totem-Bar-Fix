# Development notes

Technical background for anyone (or any future Claude session) changing this add-on. Everything here was checked against Blizzard's own interface code for WoW Forever **1.60.1 (build 71037)**.

## Sources

- **Blizzard UI source:** the `forever` branch of [Gethe/wow-ui-source](https://github.com/Gethe/wow-ui-source). Useful files:
  - `Interface/AddOns/Blizzard_ActionBar/Shared/MultiCastActionBarFrame.lua` / `.xml`: Blizzard's totem bar.
  - `Interface/AddOns/Blizzard_FrameXML/SecureTemplates.lua`: `SECURE_ACTIONS.multispell`, `CalculateAction`, click handling.
  - `Interface/AddOns/Blizzard_FrameXMLBase/Constants.lua`: totem constants.
  - `Interface/AddOns/Blizzard_GamepadActionBars/`: the GamePad UI action bars and paging.
  - `Interface/AddOns/Blizzard_SharedXML/Mainline/InputUtil.lua`: GamePad UI detection.
- **`.toc` interface number:** `## Interface: 16001`, as used for Forever by WowUp, Grid2 and MaxDps (`## Interface-Forever: 16001`).

To fetch the source quickly:

```bash
git clone --depth 1 --branch forever --filter=blob:none --sparse https://github.com/Gethe/wow-ui-source
```

```bash
cd wow-ui-source && git sparse-checkout set --no-cone '/Interface/AddOns/*'
```

## Totem bar facts (1.60.1)

| Item | Value |
|---|---|
| Totem slots | `FIRE_TOTEM_SLOT=1`, `EARTH_TOTEM_SLOT=2`, `WATER_TOTEM_SLOT=3`, `AIR_TOTEM_SLOT=4` |
| Display order | `SHAMAN_TOTEM_PRIORITIES` = Earth, Fire, Water, Air |
| Call spells (pages 1–3) | `TOTEM_MULTI_CAST_SUMMON_SPELLS` = 66842 Elements, 66843 Ancestors, 66844 Spirits |
| Totemic Recall | `TOTEM_MULTI_CAST_RECALL_SPELLS[1]` = 36936 |
| Totems for a slot | `GetMultiCastTotemSpells(slot)` returns spell IDs as varargs |
| Action ID | `(page-1)*4 + slot + (C_ActionBar.GetMultiCastBarIndex()-1) * NUM_ACTIONBAR_BUTTONS` (same as Blizzard's `CalculateAction` for `MULTICASTACTIONBUTTON`) |
| Set a slot | Secure button with `type="multispell"`, `action=<action ID>`, `spell=<spellID>`; `spell=0` clears the slot |
| Known check | `C_SpellBook.IsSpellInSpellBook(id, Enum.SpellBookSpellBank.Player, false)` |
| Icons / cooldowns | `C_ActionBar.GetActionTexture`, `C_ActionBar.GetActionCooldown`, `C_Spell.GetSpellTexture`, `C_Spell.GetSpellCooldown` |
| Events | `UPDATE_MULTI_CAST_ACTIONBAR`, `ACTIONBAR_SLOT_CHANGED`, `SPELLS_CHANGED` |
| Texture | `Interface\Buttons\UI-TotemBar` (tex coords copied from Blizzard into the add-on) |

The client is retail-based (`C_Spell`, `C_SpellBook`, `C_ActionBar`), so cooldown reads are wrapped in `pcall` in case values are restricted in combat.

## GamePad UI facts

- **Detecting it:** `C_InputInterfaceStyle.GetCurrentStyle() == Enum.InputDeviceInterfaceType.Gamepad`. The event `INPUT_DEVICE_INTERFACE_TRANSITION` fires when it changes.
- **No totem bar:** `Blizzard_GamepadActionBars` has no totem/multi-cast code at all, which is why the bar is missing.
- **Paging:** 3 standard pages plus a special 4th (possess) page that is skipped when unavailable. `GamepadMainActionBarFrame` creates a global button, `CycleActionBarPageButton`, registered for `AnyDown`, whose left-click moves to the next page. There is no "previous" or "go to page N" button.
- **Bindings:** the GamePad UI binds its own buttons with `SetOverrideBindingClick(UIParent, true, …)`. It doesn't use `PADPADDLE1`–`PADPADDLE4` anywhere, though WoW defines those key names.
- **Menu navigation:** the controller's menu navigation works on UI panels, so it doesn't reach a HUD bar like this one; picking totems needs the mouse.

## How the add-on is built

`ShamanTotemBarFix/ShamanTotemBarFix.lua`:

- Loads only for Shamans. Saved variables are per character in `ShamanTotemBarFixDB` (`page`, `mode`, `scale`, `locked`, `point`, `prevKey`, `nextKey`).
- `ShamanTotemBarFixFrame` (shown/hidden by the add-on) contains `ShamanTotemBarFixInner`, which a state driver hides in `[vehicleui][overridebar]`.
- The Call, slot and Recall buttons are `SecureActionButtonTemplate` buttons. Left-click casts (`type1`); right-click or the arrow opens the list (`PostClick`).
- The list (flyout) uses secure `multispell` buttons for totems. For the set list it uses `PostClick` to change `db.page`. It can only open out of combat and closes on `PLAYER_REGEN_DISABLED`.
- Layout and attribute changes wait for `PLAYER_REGEN_ENABLED` if requested in combat.
- **Paddles:** `/stbf paddles` captures the next key or gamepad button (`OnKeyDown` / `OnGamePadButtonDown`). Next page binds the key to `CycleActionBarPageButton`. Previous page binds to `ShamanTotemBarFixPagePrev`, a secure macro button that runs `/click CycleActionBarPageButton LeftButton 1` twice. Bindings are priority override bindings owned by `ShamanTotemBarFixBindings`.

## Checking changes

There's no game client here, so the only automated check is a Lua syntax parse:

```bash
npm i luaparse
```

```bash
node -e 'require("luaparse").parse(require("fs").readFileSync("ShamanTotemBarFix/ShamanTotemBarFix.lua","utf8"));console.log("OK")'
```

Behaviour has to be tested in the game; the checklist is at the end of [CHAT_HISTORY.md](CHAT_HISTORY.md).
