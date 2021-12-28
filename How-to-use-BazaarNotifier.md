# BazaarNotifier
Welcome to the BazaarNotifier wiki!

- Showcase of the mod: https://www.youtube.com/watch?v=2M9ad6wkVjY
- Latest release: https://github.com/symt/BazaarNotifier/releases/latest

## Settings

This is a table of the `/bn settings` command.

| Setting  | Values | Description |
| ------------- | ------------- | ------------- |
| `collection` | n/a  | Requires an api key. Toggles the collection check for crafting recipes for the crafting module. |
| `crafting_display` | `instant_sell`, `sell_offer`, `ppm`  | Toggles the three columns of crafting module. If all three types are toggled off, the module still displays. To hide the crafting module, you must do `/bn toggle crafting` |
| `crafting_sort` | n/a  | Rotates through the three different crafting sorts. So, if you want to sort by profit per million, you would run this command until you were given the message that sorting is now done the desired way |
| `crafting_length` | length (`5`, `8`, `10`, etc.)  | Changes the length of the crafting list to a given number. Default: `10` |
| `suggester_length` | length (`5`, `8`, `10`, etc.)  | Changes the length of the suggested flips list to a given number. Default: `10` |

#### Some examples:

- `/bn settings collection` - Toggles whether the crafting module should use the hypixel api to get your collections
- `/bn settings crafting_length 15` - Changes the length of the crafting module to 15
- `/bn settings crafting_display instant_sell` - Toggles on/off the instant_sell column of the crafting module

## Common Issues

- What version of minecraft is this for? Can it be used on Badlion Client?
  - 1.8.9 forge: https://files.minecraftforge.net/net/minecraftforge/forge/index_1.8.9.html
  - No forge mods can be used on Badlion Client.
- Why isn't anything showing up in the bazaar? 
  - This is caused by the Old Animations mod. If you get rid of the mod or replace it with Sk1er's version, the mod will work.

<hr>
<h3>If you need help with commands, press tab to get autocomplete options</h3>
<hr>