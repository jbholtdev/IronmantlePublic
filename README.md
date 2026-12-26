# Ironmantle

Ironmantle is a front end for GemStone IV on Windows. It is designed to me efficient, interact well with Lich and (hopefully, but untested) run on MacOS and Linux along-side Windows

![Ironmantle in a fight, with the Battlefield panel above the story](images/ironmantle.png)

**I'm looking for people to test it with me.** It is in active development, so expect some rough edges. [Tell me what breaks or what is missing](https://github.com/jbholtdev/IronmantlePublic/issues).

## Get started

1. Download the `.msi` file from the [latest release](https://github.com/jbholtdev/IronmantlePublic/releases/latest) and run it.
2. Windows may warn about an unknown publisher, because the installer is not signed yet. Click **More info**, then **Run anyway**.
3. Sign in with your GemStone IV account and pick a character. Tick **Log in through Lich** if you use Lich scripts.
4. Optional: click **Get artwork** on the login screen for the Battlefield pictures. It is about 1.6 GB, once.

Coming from Wrayth? **Menu > Import > Wrayth** brings over your highlights, hotkeys and scripts.

Saved passwords are encrypted and stay on your own computer. New versions show up on the login screen.

## What it does

- **Panels you can arrange.** Drag them, stack them as tabs, float them, or dock them left or right. Each character keeps their own layout.
- **Battlefield.** A picture of the fight you are in: your group, the creatures, who is stunned, webbed or down, and the damage as it lands.
- **Wounds, buffs and cooldowns** at a glance. Click a wound to cure it.
- **Group panel.** Health, mana, wounds, roundtime and room of all the characters you have open on this computer.
- **Quick play.** Start one character, or a whole group, with one click.
- **Highlights with sounds, hotkeys and aliases**, for everyone or for one character.
- **A map** you can double-click to walk there. This uses Lich's `go2`.
- **Export and import** of all your settings, or just the parts you pick.

## Ironmantle and Lich

Your Lich scripts work as they do now: type `;name`. You can also run, edit, update and delete them from **Menu > Scripts**, and the windows they open appear as Ironmantle panels.

With `libironmantle.lic`, a script can go further and use Ironmantle itself.

**Make its own panel.** This is the one from my group healing script for empaths:

![The Group Heal panel](images/script-panel.png)

The panel on its own, without the healing, takes this much:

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

**See how your other characters are doing:**

```ruby
Script.loadlib('ironmantle')

Ironmantle.injured.each do |who|
  echo "#{who.name}: #{who.percent_health}% health, #{who.wounds}"
end
```

**Talk to a script on another character:**

```ruby
Script.loadlib('ironmantle')

Ironmantle.tell('Brielle', 'heal me')
```

To use it, download `libironmantle.lic` from the [latest release](https://github.com/jbholtdev/IronmantlePublic/releases/latest) and put it in Lich's `scripts` folder. The [Lich script guide](lich-scripts.md) has everything else, including how the other script listens.

## Testing it with me

Play the way you normally do. What helps most:

- **Something is wrong or missing:** [open an issue](https://github.com/jbholtdev/IronmantlePublic/issues) with what you did, what you expected and what happened. A screenshot helps a lot.
- **Your version** is on the login screen. Please include it.
- **Lich scripts with windows of their own** are the newest part, so tell me about any that look or act strangely.

Check a screenshot for your account name and private messages before you post it. Issues are public.
