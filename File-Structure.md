# File Structure
This wiki page describes the file structure of this plugin, as well as the functions of each file.

## `root`
* `html`: contains the visible UI pages definition. More down below.
* `images`: stores required images used in this plugin.
* `public`: holds required library used in this plugin.
* `scripts`: encloses scripts for plugin actions. More down below.
* `styles`: accommodates style sheets for html pages.
* `typings`: consists of type definitions for React JS.
* `gruntfile.js`: build script for grunt. **Not used anymore**.
* `gulpfile.js`: build script for gulp.
* `jsconfig.json`: specifies the root files and the plugin options.
* `manifest.json`: describes plugin properties, required for Chrome plugin.
* `package.json`: serves as documentation for what packages this plugin depends on.
* `typings.json`: similar to `package.json` but refering to TypeScript definitions.

### `html`
* `editor.html`: HTML definition of video caption editor.
* `menu.html`: HTML definition of plugin menu.

### `scripts`
* `background`: contains scripts of background actions.
    * `background.js`: background script that handles the extension button click event and also receive the message from menu window.
    * `voice_command.js`: backgroun script which is responsible for the handling of voice command.
* `components`: contains scripts of creating UI components.
    * `editor.react.jsx`: creates UI components for caption editor.
    * `menu.react.jsx`: creates UI components for plugin menu.
* `content_scripts`: contains scripts that controls plugin's action.
    * `event_handler.js`: handles various events; for example: UI show/hide, send/receive messages, etc.
    * `inject_editor.js`: create editor iframe and inject it into web page.
    * `inject_menu.js`: create plugin menu iframe and inject it into web page.
    * `voice_command.js`: detect the voice command event, send message to background script to active voice capture.
* `video_api`: contains scripts for getting video information.
    * `base.js`: base script to get HTML5 video metadata like current time etc. and basic video control.
    * `coursera.js`: Coursera specific API.
    * `youtube.js`: Youtube specific API.
* `caption.js`: controls caption editing, comments, bookmark actions, etc.
* `editor.app.js`: render the caption editor window component.
* `editor_control.js`: logic code for caption editor, used in `editor.jsx` to control the behavior of editor.
* `menu.app.js`: render the menu window component.
* `user.js`: set current user for the plugin.