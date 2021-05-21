If you want to change the key that opens the menu you need to edit line 22 in the client.lua file

You can find a list of keys that are usable [here](https://docs.fivem.net/docs/game-references/controls/)

Default is the ] key and it's key code is 40

`if ( IsControlJustReleased( 0, 40 ) or IsDisabledControlJustReleased( 0, 40 ) ) and GetLastInputMethod( 0 ) and not IsPauseMenuActive() then`

Replace the code for the key you want to use
