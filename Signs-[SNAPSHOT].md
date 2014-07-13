# THESE FEATURES HAVE NOT BEEN RELEASED YET!
Expect them to get rolled out in v1.2b. They aren't in a public release yet!

# Private (& More)
You can protect doors, chests (trapped chests, too) and furnaces. To do so, just put a sign above or next to the block you want to protect and type in `[Private]` on the first line. Then, enter the names of the people you want to allow to use it on the other lines. You can leave the 2nd line empty, it'll be filled in automatically with your name. If you want to allow even more people to access your block, make another sign next to it and do the same, except make the first line say `[More]`. If you formatted the sign correctly, the first line should light up green.

You don't need to put these signs on your own areas, unless your area is shared and you want to restrict access to containers to yourself.

| Line | Content |
|---|---|
| 1 | `[Private]` or `[More]` |
| 2 | Empty or Player 1 Name |
| 3 | Player 2 Name |
| 4 | Player 3 Name |

# Sell
Have an area you don't really need? Sell it! Just put down a sign saying `[Sell]` on the first line, your area name on the second (if the sign is inside of an area, you can leave this empty) and it's price in your server's currency on the third. The last line can contain anything. If you formatted the sign correctly, the first line should light up green.

| Line | Content |
|---|---|
| 1 | `[Sell]` |
| 2 | Area name (if it's placed inside of an area, you can leave this empty) |
| 3 | Price |
| 4 | Custom message (can be left empty) |

# Rent
If you want to make some money, you can put an area up for rent. All you need to do is put down a sign with `[Rent]` on the first line, your area name on the second (you can leave this empty if the sign is inside of an area), the price in your server's currency on the third and the renew time on the last. The renew time is formatted like this: `[number][time period]`. Valid time periods are `m (minute)`, `h (hour)` and `d (day)`. You can combine these, but you have to put a space between them and they must be in descending order. If you formatted the sign correctly, the first line should light up green.

| Line | Content |
|---|---|
| 1 | `[Rent]` |
| 2 | Area name (if it's placed inside of an area, you can leave this empty) |
| 3 | Price |
| 4 | Renew time (for example `5m`, `2d`, `1d 5h 4m`) |