## What is Advanced Sectors?
Advanced Sectors is a composition that allows for a sector that automatically responds to relationships between factions while also providing mission creators the option to utilize a variety of different markings to display the sector. Furthermore, it gives creators the option to keep the sector entirely hidden so that player must respond to clues from the environment around them.

## How do I set it up?
The steam workshop portion of Advanced Sectors is merely a composition that calls the files provided on this GitHub repository. The key part of making the sectors work is to download the files and move them into the mission folder that is likely in documents/Arma3/<username>/missions/<mission name>.

Now that you have all of the files there are a couple key components that require your setup. If you intend to not use map markers, delete the marker packaged with the composition, and then go to cfgFactions.hpp in the sector folder and follow the steps given there to swap over to the functions in the hidden_sector folder.

All creators will need to update init_sector.sqf in the scripts folder based upon how you build your mission. As you will notice there are two global variables for each placed sector that are necessary for this to work. Each sector should be given an ID number (1,2,3...) that will go in all places where and <XX> occurs. You will notice that this genericized format is utilized in the trigger's properties for evaluation, activation, and deactivation.

Once you have ensured that init_sector.sqf is all filled out and that each of your sectors have been given their ID numbers, you should be all set.


