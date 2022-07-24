# VOG or Voice of God 

The admin tool for the OneLife server. It's a mode you can enable within your client to have special abilities when playing the game.

## Grant permission
You must first be granted permission via the server settings:
- [allowVOGMode.ini](https://github.com/twohoursonelife/OneLife/blob/master/server/settings/allowVOGMode.ini) Must be `1`
- [vogAllowAccounts.ini](https://github.com/twohoursonelife/OneLife/blob/master/server/settings/vogAllowAccounts.ini) Must have your username on a new line. Using the wildcard character on a new line allows any client to enable VOG mode `*`.

## Enable VOG
Once you have permission, you can edit your client setting [vogModeOn.ini](https://github.com/twohoursonelife/OneLife/blob/master/gameSource/settings/vogModeOn.ini) to `1` to allow the use of VOG mode in your next life.
When on the server, enable VOG mode with `Shift + V`. You will know it worked by moving with the arrow keys and your character no longer moves with you.

## VOG Actions
- Jump to next player Shift + M
- Jump to previous player Shift + N
- Open item spawn menu Shift + I
- Teleport your character to the currently highlighted location Shift + T