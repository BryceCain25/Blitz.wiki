# How to configure respawn points

Find: config\CfgBlitz.h

array respawnPositions[]= { }; in class gamemode dictates respawn points. As of right now they have to be marker names

`class CfgBlitz{
    class gamemode {
        respawnPositions[]={"blah_1","blah_2","blah_3","blah_4"};
    };
};`

something to note: blitz will always consider other player's positions when selecting a respawn point. That way it's not too close to any given player.