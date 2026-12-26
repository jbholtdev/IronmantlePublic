# Ironmantle scripting guide

With `libironmantle.lic`, your Lich scripts can:

- check the health, wounds and location of all your characters
- add their own panels to Ironmantle
- open, close and move existing panels
- send messages to scripts on your other characters

All of this happens on your computer. Nothing is sent to the game, and it only sees characters running on the same machine.

## Setup

1. Download `libironmantle.lic` from the [latest release](https://github.com/jbholtdev/IronmantlePublic/releases/latest).
2. Drop it in your Lich `scripts` folder.
3. Add this to the top of your script:

```ruby
Script.loadlib('ironmantle')
```

To test it, type this in the game:

```
;e Script.loadlib('ironmantle'); echo Ironmantle.connected?
```

You should see `true`. Your script is still safe to run without Ironmantle: lists come back empty and everything else does nothing.

| Feature | Ironmantle version |
| --- | --- |
| Character info | 1.0.8 or later |
| Your own panels, messages | 1.1.0 or later |
| Pop-up panels, controlling other panels | 1.1.2 or later, with `libironmantle.lic` 0.3 |

## Character info

```ruby
Script.loadlib('ironmantle')

Ironmantle.all.each { |who| echo "#{who.name} #{who.percent_health}% in room #{who.room}" }

Ironmantle.injured.each { |who| echo "#{who.name}: #{who.wounds}" }

friend = Ironmantle['Alice']
echo 'Alice is stunned!' if friend&.stunned?
```

| Call | Returns |
| --- | --- |
| `Ironmantle.all` | All your running characters, including this one |
| `Ironmantle['Alice']` | One character, or `nil` |
| `Ironmantle.injured` | Anyone with wounds, scars or missing health, worst first |
| `Ironmantle.watch { \|who\| }` | Runs the block whenever a character changes. It loops forever, so put it at the end of your script |

For each character you can get:

- `name`, `room` (the game's room ID, not Lich's), `roundtime` (in seconds)
- `wounds` and `scars`, with the rank of each: `{'left arm' => 2}`
- `percent_health`, `missing_health`, `max_health`, plus `percent_mana`, `missing_mana`, `max_mana`
- `injured?` `dead?` `stunned?` `webbed?` `bleeding?` `poisoned?` `diseased?` `prone?` `kneeling?` `sitting?` `hidden?` `invisible?` `grouped?` `overexerted?`

Health and mana are `nil` until the game has sent them, usually right after login.

## Add your own panel

This one lists your characters with their health and wounds:

```ruby
Script.loadlib('ironmantle')

panel = Ironmantle.panel('group', title: 'Group Heal')
panel.label(:doing, 'Watching the group', color: :gray)
panel.bar(:mana, Char.mana, max: Char.max_mana, text: 'Mana')
panel.table(:people, %w[Name Health Injuries])
panel.row do
  panel.toggle(:full, 'Heal scars too', false)
  panel.button(:stop, 'Stop') { panel.close }
end

panel[:people] = Ironmantle.all.map do |who|
  [who.name, "#{who.percent_health}%", who.wounds.map { |part, rank| "#{part} #{rank}" }.join(', ')]
end

panel.wait
```

Each control starts with an ID, like `:doing` or `:full`. Use it to read or update the control later:

- `panel[:full]` tells you if the box is checked
- `panel[:doing] = 'Healing Alice'` updates the text
- `panel.set(:doing, color: :green)` changes other options, like the color

The panel goes away when your script ends. `panel.wait` keeps the script running until the panel is closed.

| Control | Passed to the block |
| --- | --- |
| `label(id, text)` | |
| `bar(id, number, max: 100, text:, note:)` | |
| `button(id, text) { }` | Nothing; runs on click |
| `toggle(id, text, on) { \|on\| }` | `true` or `false` |
| `choice(id, choices, picked, text:) { \|choice\| }` | The selected choice |
| `field(id, value, text:) { \|typed\| }` | The text, when you press Enter or click away |
| `list(id, lines) { \|line\| }` | The line you clicked |
| `table(id, columns, rows) { \|row\| }` | The row you clicked, as an array of text |

- Every control can have a tooltip that shows on mouseover (`hint: 'Heals scars too'`), and can be grayed out with `enabled: false`.
- Labels, bars, buttons and table cells can use `color:` with `:red` `:orange` `:amber` `:green` `:blue` `:purple` `:gold` `:gray` `:white` or `'#rrggbb'`. For a table cell, use `{ text: '54%', color: :red }`.
- `panel.remove(:doing)` removes a control.
- Blocks run in the background, one at a time, so your script keeps going.

To open the panel as a pop-up instead of docking it, add `popup: true`:

```ruby
panel = Ironmantle.panel('group', title: 'Group Heal', popup: true)
```

## Control other panels

This works on any panel, whether it's built in or from another script. Look it up by ID or title:

```ruby
Script.loadlib('ironmantle')

Ironmantle.panels.each { |panel| echo "#{panel.id}: #{panel.title}" }

thoughts = Ironmantle.panels('thoughts')
thoughts.popup
thoughts.dock
thoughts.close unless thoughts.showing?
```

- **Actions:** `open`, `close`, `dock`, `popup`. Each returns `true` if it worked.
- **Info:** `id`, `title`, `exist?`, `open?`, `floating?`, and `showing?` (false if it's behind another tab).

## Send messages between characters

On Alice, listen for messages:

```ruby
Script.loadlib('ironmantle')

Ironmantle.on_message { |from, text| echo "#{from} says #{text}" }
sleep 1 while true
```

On another character, send one:

```ruby
Script.loadlib('ironmantle')

echo 'Nobody is listening' unless Ironmantle.tell('Alice', 'heal me')
```

`tell` returns `true` if a script on Alice was listening. Messages only go to scripts, so nothing shows up in Alice's game window unless your script prints it.

## Scripts with their own windows

On Windows, Ironmantle 1.1.2 automatically turns windows opened by Lich scripts into panels, with no changes to the script. Prefer separate windows? Click **Panels** at the top and choose **On their own** under **Lich script windows**.
