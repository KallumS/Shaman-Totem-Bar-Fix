# Shaman Totem Bar Fix (WoW Forever 1.60.1)

In WoW Forever's beta GamePad UI, the Shaman totem bar (Call of the Elements, Call of the Ancestors and Call of the Spirits) doesn't appear. This addon adds its own copy of that bar, so you can pick the Fire, Earth, Water and Air totem for each Call spell without turning the GamePad UI off.

It doesn't change Blizzard's bar. It writes to the same server-side totem slots that Blizzard's bar uses. A totem you pick here is the one your Call spell drops, whether you cast it from this bar, from your gamepad action bar or from the normal UI.

It can also put GamePad UI page switching on two spare controller buttons, such as back paddles (see [below](#gamepad-ui-page-buttons-back-paddles)).

> **Status:** version 1.1.0, not yet tested in the game. Please report anything that doesn't work, with the output of `/stbf debug` and any Lua error text.

## Install

1. Copy the `ShamanTotemBarFix` folder into your WoW Forever `Interface\AddOns` folder.
2. Restart the game, or type `/reload`.
3. On the character select screen, under AddOns, make sure **Shaman Totem Bar Fix** is enabled.

## Use

The bar is laid out like Blizzard's: `[Call] [Earth] [Fire] [Water] [Air] [Recall]`.

| Action | What it does |
|---|---|
| Arrow above **Call**, or right-click Call | Choose which set you're editing: Elements, Ancestors or Spirits |
| Left-click **Call** | Cast that Call spell |
| Arrow above a totem slot, or right-click it | Open the totem list for that slot (the top, empty entry clears the slot) |
| Left-click a totem slot | Cast that single totem |
| Left-click **Recall** | Totemic Recall |

You can't change totems during combat (Blizzard's bar has the same limit). An open list closes when combat starts.

By default the bar shows only while the GamePad UI is on. With the GamePad UI off, Blizzard's own bar works as normal.

## Commands (`/stbf` or `/totembar`)

| Command | Effect |
|---|---|
| `/stbf auto` | Show the bar only while the GamePad UI is on (default) |
| `/stbf show` / `/stbf hide` | Always show the bar / never show it |
| `/stbf unlock`, `/stbf lock` | Unlock the bar to drag it with the green box, then lock it |
| `/stbf scale 1.2` | Resize the bar (0.5 to 2) |
| `/stbf reset` | Return to the default position and scale |
| `/stbf set 1-3`, `/stbf next` | Switch to Elements, Ancestors or Spirits (works in a macro on a gamepad bar) |
| `/stbf paddles` | Choose two controller buttons for GamePad UI previous/next page |
| `/stbf paddles show` / `/stbf paddles clear` | List or remove those buttons |
| `/stbf debug` | Print the totem slots, for bug reports |

## GamePad UI page buttons (back paddles)

By default the GamePad UI changes action-bar page with L1+R1 plus the D-pad. To put previous/next page on two spare buttons, such as the L4/R4 back paddles:

1. With the GamePad UI on and out of combat, type `/stbf paddles`.
2. Press the button you want for **previous page** (e.g. L4).
3. Press the button you want for **next page** (e.g. R4).

The add-on prints the name WoW gives each button. If nothing happens when you press a paddle, WoW isn't receiving that button from your controller. Press Escape to cancel; you can then map the paddle to a different input in your controller software and run setup again.

These buttons press Blizzard's own hidden page-change button (the one L1+R1+D-pad uses), so they also work in combat. "Previous" moves forward two pages, which comes back round to the previous one with 3 pages. While a possess bar adds a 4th page, it moves forward two instead of back one. The L1+R1+D-pad shortcut keeps working too.

## FAQ

**Do the totems I pick here change what the Call spells drop?** Yes. Each Call spell's four totems are saved on your character on the server. The add-on saves them with the same secure game function Blizzard's bar uses, so the choice applies wherever you cast the Call spell from, and Blizzard's bar shows it too.

**Can this get me banned?** No. It's a standard add-on that only uses Blizzard's add-on system. It doesn't change game files or run outside programs, and every action needs your own click or button press, exactly like Blizzard's bar. The game itself blocks anything add-ons aren't allowed to do.

**Can I pick totems with the controller alone?** Not yet. The GamePad UI's menu navigation doesn't reach this bar, so picking from the totem lists needs the mouse. Casting works from the bar or your gamepad action bars as normal.

## More

- [CHANGELOG.md](CHANGELOG.md): version history.
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md): how the add-on works and the Blizzard code it's based on.
- [docs/CHAT_HISTORY.md](docs/CHAT_HISTORY.md): the conversation the add-on was built in, with the in-game test checklist.
