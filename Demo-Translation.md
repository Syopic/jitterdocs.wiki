To translate the game, you need to perform a few steps:

## Add a language in the settings

Add the language to the list in the configuration file:
`res\cfg\config.json`

![image](https://github.com/user-attachments/assets/66e0ac0e-d5fa-46b1-bb7e-88badbcef8a9)

## UI Translation

In the folder `res\lang\`, make a copy of the file `res\lang\uk.po` (it contains verified string translations). Name this file with the country code (Alpha-2), for example, `cz.po`.  
You can open it in a text editor and replace all the Ukrainian strings with the corresponding translation for your language.  
After that, the new language will appear in the game, along with the interface translation for your language.

## Dialogue Translation

In the folder `res\dialogues`, create a corresponding folder for your language.

![image](https://github.com/user-attachments/assets/c5e0a4dd-ce11-4a61-9959-2d09414df056)

For the demo, only selected folders and files need to be translated.
Copy the selected files from `en `folder to a new folder and translate them. To do this, use a text editor or VS Code.
It is important to keep all other threads inside links and tags.
