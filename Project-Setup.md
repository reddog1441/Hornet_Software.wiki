1. Install intelij
2. Pull the repository
3. Create a new project at the repository location
4. Add libraries

4a open the settings panel Ctrl+Alt+Shift+S.

4B go to libraries.

4C add everything in the lib folder except the native folder.

4D In the native folder navigate down the tree to windows then either 32 or 64 depending on your computer, add the file in that folder(NOTE: if you don't do this it will still build but it will throw an exception).


IGNORE ALL THIS

XBee
Must include following libs
txtx-2.2
slf4J-api-1.7.12
slf4J-nop-1.7.12
xbjlib-1.1.0
either win 32 or win 64 ddl
from here
https://github.com/digidotcom/XBeeJavaLibrary/releases
See here
https://docs.digi.com/display/XBJLIB/Configure+the+project
