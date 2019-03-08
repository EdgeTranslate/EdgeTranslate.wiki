### Project Structure
```
+-- config
| +-- webpack.base.config.js
| +-- webpack.dev.config.js
| +-- webpack.prod.config.js
+-- src
| +-- contents
| | +-- pdf.js
| | +-- select.js
| +-- display
| | +-- display.js
| | +-- engine.js
| | +-- template.js
| +-- options
| +-- popup
| +-- background.js
| +-- translate.js
+-- static
| +-- _locales
| +-- icon
| +-- pdf
```
#### config
Store the three configuration files of the webpack,
+ webpack.base.config.js basic public configuration
+ webpack.dev.config.js development environment configuration
+ webpack.prod.config.js production environment configuration

#### contents
Contains two content scripts for the plugin
+ pdf.js is used to automatically jump to the built-in pdf reader when the .pdf file is read by the browser (introduced [pdf.js] (https://github.com/mozilla/pdf.js))
+ select.js is used to implement word translation

#### display
Responsible for generating a sidebar in the current window to display translation results
In this module, I used my own simple template rendering engine, which is responsible for rendering the structured data and static pages of the translation results to generate html content for display.
+ engine.js
 Simple rendering engine (render function)
+ tempalte.js
 Store template content
+ display.js
 The resulting translation result object uses the render() function to render the page in the sidebar
 Responsible for generating the sidebar, popping the sidebar, retracting the sidebar

#### options
Responsible for setting interface

#### popup
Is responsible for the popup interface
Includes 'Translation Input Box', options for source and target languages

#### background.js
Responsible for initializing the default settings of all settings when the plugin is installed, and forwarding messages between the various parts of the plugin during the run.

#### translate.js
Responsible for the main translation function
+ Send a translation request
+ Process the returned data and convert it to a regular data structure
+ Pass the translation result object to the display module, and display the translation result by the display module.

#### _locales
Responsible for the internationalization of plugins, enabling plugins to support multiple languages
Currently supports Chinese Simplified, Chinese Traditional, English

#### icon
Store icon file

#### pdf
Store the file [pdf.js] (https://github.com/mozilla/pdf.js) that was introduced as a static file during packaging