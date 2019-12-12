OpenMATB offers the possibility to interpose instructions screen when necessary, during the experiment.
All you have to do, is:

1. to create the relevant instructions files, in the `Instructions` folder, following the `template_instruction.txt` file. For instance, suppose you create `example.txt` instruction file;
2. to add the relevant commands in your scenario file, that are:
   * `0:00:00;instruction;filename;example.txt`
   * `0:00:00;instruction;start`

For now, the plugin offers two more options

| Variable name | Description | Values |
|---------------|-------------|--------|
| `pointsize`   | Allows you to vary the font size, in points | Any positive integer |
| `durationsec` | The time duration which the instruction will be displayed, in seconds. By default, `durationsec` is zero, which means the user has to click a `Continue` button to go to the next screen | Any positive integer value (Default = 0)|

