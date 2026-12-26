# Using Ironmantle from Lich scripts

`libironmantle.lic` lets a Lich script:

- read the health, wounds and room of every character you have open
- put its own panel in the Ironmantle window
- open, close and move the panels that are already there
- send messages to scripts of your other characters

None of this sends anything to the game, and it only works between characters on the same computer.

## Set up

1. Download `libironmantle.lic` from the [latest release](https://github.com/jbholtdev/IronmantlePublic/releases/latest).
2. Put it in Lich's `scripts` folder.
3. Start your script with this line:

```ruby
Script.loadlib('ironmantle')
```

Check that it works by typing this in the game:

```
;e Script.loadlib('ironmantle'); echo Ironmantle.connected?
```

It says `true` when an Ironmantle window is open. If there is none, nothing breaks: lists are empty and the other calls do nothing.

| To use | You need Ironmantle |
| --- | --- |
| Reading characters | 1.0.8 |
| Your own panels, messages | 1.1.0 |
| Pop-up panels, controlling other panels | 1.1.2, with `libironmantle.lic` 0.3 |

## Read your characters

```ruby
Script.loadlib('ironmantle')

Ironmantle.all.each { |who| echo "#{who.name} #{who.percent_health}% in room #{who.room}" }

Ironmantle.injured.each { |who| echo "#{who.name}: #{who.wounds}" }

friend = Ironmantle['Alice']
echo 'Alice is stunned!' if friend&.stunned?
```

| Call | Gives you |
| --- | --- |
| `Ironmantle.all` | Everyone who is playing, this character too |
| `Ironmantle['Alice']` | One character, or `nil` |
| `Ironmantle.injured` | Everyone with a wound, a scar or missing health, worst first |
| `Ironmantle.watch { \|who\| }` | Calls the block each time somebody changes. It never returns, so put it last |

Each character has:

- `name`, `room` (the game's own room number, not Lich's), `roundtime` in seconds
- `wounds` and `scars`, such as `{'left arm' => 2}`
- `percent_health`, `missing_health`, `max_health`, and the same three for `mana`
- `injured?` `dead?` `stunned?` `webbed?` `bleeding?` `poisoned?` `diseased?` `prone?` `kneeling?` `sitting?` `hidden?` `invisible?` `grouped?` `overexerted?`

Health and mana numbers are `nil` until Ironmantle has seen them.

## Make a panel

This is the panel of a group healing script, without the healing:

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

The first argument of each control is its name. Use that name to read or change it later:

- `panel[:full]` is whether the player ticked the box
- `panel[:doing] = 'Healing Alice'` changes the text
- `panel.set(:doing, color: :green)` changes anything else about it

The panel closes when the script ends, so keep the script running. `panel.wait` does that until the panel is closed.

| Control | Its block gets |
| --- | --- |
| `label(id, text)` | |
| `bar(id, number, max: 100, text:, note:)` | |
| `button(id, text) { }` | nothing |
| `toggle(id, text, on) { \|on\| }` | `true` or `false` |
| `choice(id, choices, picked, text:) { \|choice\| }` | the text that was picked |
| `field(id, value, text:) { \|typed\| }` | what was typed, after Enter or on leaving the field |
| `list(id, lines) { \|line\| }` | the clicked line |
| `table(id, columns, rows) { \|row\| }` | the texts of the clicked row |

- All of them take `hint:` (shown when you point at it) and `enabled: false`.
- Labels, bars, buttons and table cells can have a color: `:red` `:orange` `:amber` `:green` `:blue` `:purple` `:gold` `:gray` `:white` or `'#rrggbb'`. A colored cell is written `{ text: '54%', color: :red }`.
- `panel.remove(:doing)` takes a control out.
- Blocks run one at a time, beside your script.

To open it over the game instead of in the dock, add `popup: true`. The game keeps running behind it:

```ruby
panel = Ironmantle.panel('group', title: 'Group Heal', popup: true)
```

## Control other panels

Works on Ironmantle's own panels and on those of other scripts. Use the panel's id or its title:

```ruby
Script.loadlib('ironmantle')

Ironmantle.panels.each { |panel| echo "#{panel.id}: #{panel.title}" }

thoughts = Ironmantle.panels('thoughts')
thoughts.popup
thoughts.dock
thoughts.close unless thoughts.showing?
```

- To do something: `open`, `close`, `dock`, `popup`. Each says `true` if it worked.
- To ask: `exist?`, `open?`, `showing?` (not behind another tab), `floating?`, `id`, `title`.

## Send messages between characters

In a script on Alice:

```ruby
Script.loadlib('ironmantle')

Ironmantle.on_message { |from, text| echo "#{from} says #{text}" }
sleep 1 while true
```

In a script on another character:

```ruby
Script.loadlib('ironmantle')

echo 'Nobody is listening' unless Ironmantle.tell('Alice', 'heal me')
```

`tell` is `true` when a script on Alice was listening. Messages only reach scripts.

## Windows of other Lich scripts

On Windows, Ironmantle 1.1.2 puts the settings windows that Lich scripts open into panels by itself. The scripts need no changes. If you would rather have them as separate windows, open the **Panels** list at the top and choose **On their own**.
