# Magnus Addon Guide
Magnus is a highly moddable game that allows you to script your own addons and tries to provide a safe, secure environment for those addons.

### Disclaimer
This guide was written in a very confusing way and will need help getting on to its feet!

## Getting Started
Modding magnus is incredibly easy, just open any text editor and save a file with the `*.md` extension
### But wait my Addon doesn’t show up?
Right you need to call the register_addon function and the finish function
### Registering a decoration
To register a decoration you would use `register_decoration(id, description, icon, fg color, big color)` in which you would replace

## What can be added?
These are just a couple examples of moddable things
- New fighting styles (both h2h and melee)
- Decoration items
- Clothing
- Weapons

## Quirks
- ma is shorthand for magnus addon and is the file extension

- a magnus addon is only evaluated once and added to the in game pool with its addon id, this means dynamically adding items is not possible (as far as I can tell)

- dependencies can’t yet be handled properly (this will change eventually)

## HELP MY ADDON BROKE
Check that you spelled all function calls properly and read the error message closely
