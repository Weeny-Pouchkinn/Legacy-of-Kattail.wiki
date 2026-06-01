### **1/ Install Github Desktop**

You will need it to be able to manage your pushes and commits. The download can be found [here](https://desktop.github.com/download/).


### **2/ Create an empty mod**

Go to the Paradox Launcher and create an empty mod like so.
![](https://gigastructural-engineering-lore.wdfiles.com/local--files/start/modmaking.PNG)

Then navigate to `Documents\Paradox Interactive\Hearts of Iron IV\mod\Legacy-of-Kattail` (the newly created folder) and delete the "descriptor" file in it. So now you have an empty folder.


### **3/ Clone the Repository**

Open Github Desktop, go to "File" (top left) then "Clone Repository" and select `Weeny-Pouchkinn/Legacy-of-Kattail`.
In the "Local Path", input `[path to your documents folder]\Documents\Paradox Interactive\Hearts of Iron IV\mod\Legacy-of-Kattail`, then click "Clone".
This will clone the repository into your mod folder.


### **4/ Setting up the Descriptor**

Go to `Documents\Paradox Interactive\Hearts of Iron IV\mod\Legacy-of-Kattail` and open the `descriptor.mod` file.
Copy EVERY line that starts with `replace_path`.
Go to `Documents\Paradox Interactive\Hearts of Iron IV\\mod`, find the `Legacy-of-Kattail.mod` file.
Paste all the `replace_path` lines into it. It can be anywhere just make sure they're all in new lines.


### **5/ Picking the right branch**

Go back to Github Desktop. In the top middle you can click on the "Current branch" block to pick the branch you'll be working on.

IF YOU ARE A PLAYTESTER:
Just clone the "Legacy-of-Kattail-Main" branch.

IF YOU ARE A DEV:
Select the "Legacy-of-Kattail-Main" branch, then click "New branch" and create your branch based on the "Legacy-of-Kattail-Main" branch. Pick main if you want the most "stable" (commits will only be pushed to main if they are stable and have no map errors) and Elowiny if you want the most "recent" (recommended for now since I'm still setting up most of the groundwork!). Then switch to it.


### **6/ Pushing to your branch**

Whenever you edit files, simply go to Github Desktop, fill in the "Summary" block at the bottom left, click "Commit to [your branch name]", and then click "Push origin" at the top right. This will commit the changes. Do this regularly to avoid losing work!


### **7/ Merging** 

To get the latest changes from Elowiny or main onto your branch, click the "Current branch" tab and then at the bottom, "Choose a branch to merge into [your branch name]" will let you merge any other branch into yours. You can also just ask Elowiny to handle this stuff if you don't feel like it.


### **8/ Important notes!**

Inform Elowiny (DMs or ping) when you're adding new states as to ensure there are no conflicts with state IDs! The same goes for map-related modifications.

Make sure you are NOT subscribed to the Steam version if you're doing this, as otherwise the mod won't load!

Make sure to activate debug mod by adding `-debug` to HOI4's Steam launch options.