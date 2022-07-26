# Documentation
The documentation of the most important parts of the Blockbuster Mod code.

***

## Language files

You should edit the translations in the respective language folder under the `help` directory, for example, `help/ru_RU/gui.yml` is for Russian GUI language strings.
<br><br>

### Nesting of language keys

If you want to quote another language string without copy-pasting, you can do so by calling the path to the language key in curly brackets like this `{file_name.key1.key2}`. The language key will be resolved in the respective language directory.

**Here is an example:**

In `help/en_US/gui.yml` we have:

`render_always_tooltip: Render the model block even when the Blockbuster config {config.model_block.model_block_disable_rendering} option is enabled.`

The string `{config.model_block.model_block_disable_rendering}` refers to the file `help/en_US/config.yml` and to the language key `model_block.model_block_disable_rendering`. The value of that language string in that file is `Disable model block rendering`.

When building the language files, the substring `{config.model_block.model_block_disable_rendering}` will be replaced with its value `"Disable model block rendering"`. Note that the value will be put in double quotes.
