As the TouchBar buttons are not customizable within VS Code, there is a workaround.

## Procedure 

### 1. Find you VS Code extensions folder
  
Commonly it is located at 
 
`$HOME/.vscode/extensions`

### 2. Locate the Touch Bar CLI Commands folder

`$HOME/.vscode/extensions/jjlundberg.touch-bar-commands-x-x-x`

where x denotes your version of the plugin.

### 3. Open `package.json`

### 4. Locate the entries for `contributes.commands.title`

### 5. Change the names and icons to your liking.

### 6. Reload or restart VS Code

And you are done! 

### Note
This procedure will have to be updated if this plugin is updated