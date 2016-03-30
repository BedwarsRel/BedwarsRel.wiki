# Bedwars Permissions

## bw.base
Allows players to play and join bedwars games.  
**Default:** true
***

## bw.setup
Allows to setup and maintain every game (should be administrators/ops).  
**Default:** OP
***

## bw.vip.*
Allows players to use all vip features (see children)  
**Default:** OP

### Children

**bw.vip.forcestart**  
Allows to force start a game with the `diamond` in the inventory  
  
**bw.vip.joinfull**  
Allows vip to join full games/lobbies and kick a random non-vip player.
***

## bw.cmd
Allows players to execute global commands which are not related to bedwars (eg. /lobby or /gamemode)  
**Default:** OP
***

## bw.otherstats
Allows players to show other players' statistics by adding a player name as parameter to  
`/bw stats {player}`  
**Default:** OP
***

## bw.kick
Allows players to kick other players from the game using /bw kick {player}  
**Default:** OP