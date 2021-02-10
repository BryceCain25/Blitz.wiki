# How to configure loadouts:
Loadouts in blitz are extremely easy to configure.

find "CfgBlitz.h" under config\CfgBlitz.h

any classes under the loadouts class is considered in the random loadouts.

each loadout must require either a backpack or vest to store magazines

the required items for a loadout class is very similar to BI's.
Example:

`

        class smg_1 {

            uniform = "U_BG_Guerrilla_6_1";

            backpack = "";

            vest = "V_TacVest_khk";

            weapons[] = {"SMG_03_TR_black","Binocular","Throw","Put"};

            magazines[] = {"50Rnd_570x28_SMG_03","50Rnd_570x28_SMG_03","APERSTripMine_Wire_Mag","APERSTripMine_Wire_Mag"};

            helmet = "H_HelmetB_light_desert";

            goggles = "G_Squares_Tinted";

            items[] = {};

            linkedItems[] = {"ItemMap","ItemCompass","ItemWatch","ItemGPS"};

        };

`