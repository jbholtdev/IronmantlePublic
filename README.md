# Ironmantle

A new Windows front end for GemStone IV, built to work with Lich and to make playing several characters at once easier.

![Ironmantle during a hunt, with the Battlefield panel above the story window](images/ironmantle.png)

**I'm looking for testers!** It's still in active development, so expect some rough edges. If something breaks, or you miss a feature from your current front end, [let me know](#help-me-test).

## Getting started

1. Download the `.msi` from the [latest release](https://github.com/jbholtdev/IronmantlePublic/releases/latest) and run it.
2. The installer isn't code signed yet, so Windows will probably warn you about an unknown publisher. Click **More info**, then **Run anyway**.
3. Log in with your GemStone IV account and pick a character. Check **Log in through Lich** if you want your Lich scripts. If you see a **Find Lich...** button, click it and pick `lich.rbw` in your Lich folder. You only have to do that once.
4. Want the Battlefield art? Click **Get artwork** on the login screen. It's a one-time download of about 1.6 GB, and everything else works without it.

**Coming from Wrayth?** Export your settings there, then use **Menu > Import > Wrayth** to bring over your highlights, macros and scripts.

If you save your password, it's encrypted and stays on your computer. When there's a new version, you'll see it on the login screen.

## Features

- **Customizable layout.** Drag panels around, tab them together, pop them out, or dock them on either side. Every character has their own layout.
- **Battlefield.** See the fight as it happens: your group, the creatures, damage, and who is stunned, webbed, prone or dead.
- **Injuries, buffs, debuffs and cooldowns.** All on screen, all the time. Click a wound to `CURE` it.
- **Group panel.** Health, mana, wounds, roundtime and location for every character you're running.
- **Quick play.** Log in one character or a whole group with one click.
- **Highlights, macros and aliases.** Set them for all characters or just one. Highlights can play sounds.
- **Map.** Double-click a room to go there (uses Lich's `go2`).
- **Logs.** Save your story to a folder you pick.
- **Automatic backups.** Keep dated copies of your Ironmantle settings and your Lich folder.
- **Import and export.** Back up your settings or move them to another computer, all of them or just the parts you want.

## Using it with Lich

Your Lich scripts run the way they always have: type `;scriptname`. You can also run, edit, update and delete them under **Menu > Game menu > Scripts**. If a script opens its own window, Ironmantle turns it into a panel for you.

If you write scripts, `libironmantle.lic` lets them work with Ironmantle directly. A few examples:

### Add your own panel

This is the panel from my group healing script:

![The Group Heal panel](images/script-panel.png)

Here's a simple version that shows everyone's health and wounds:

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

### Check on your other characters

```ruby
Script.loadlib('ironmantle')

Ironmantle.injured.each do |who|
  echo "#{who.name}: #{who.percent_health}% health, #{who.wounds}"
end
```

### Send a message to a script on another character

```ruby
Script.loadlib('ironmantle')

Ironmantle.tell('Brielle', 'heal me')
```

To use these, download `libironmantle.lic` from the [latest release](https://github.com/jbholtdev/IronmantlePublic/releases/latest) and drop it in your Lich `scripts` folder. The [scripting guide](lich-scripts.md) covers the rest.

## Help me test

Just play the way you normally do. If you find a bug or have an idea, [open an issue](https://github.com/jbholtdev/IronmantlePublic/issues) and include:

- what you were doing and what happened
- your Ironmantle version (it's on the login screen)
- a screenshot, if you can

Issues are public, so check your screenshots for account names or private conversations first.

The newest feature is turning Lich script windows into panels, so I'd especially like to hear about any script that doesn't look or work right.
