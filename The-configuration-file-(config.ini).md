OpenMATB comes with a simple text-based configuration file, located at the root of the repository (`config.ini`), that allows you to change the following parameters:

- `language`: locale to use (must be defined in the `locales` folder), see the <a href="https://github.com/juliencegarra/OpenMATB/wiki/Internationalization">internationalization page</a>.
- `screen_index`: if multiple screens are used, index of the screen where to display OpenMATB (default=0)
- `font_name`: if you don't like the default font, feel free to specify a different one below. The font must be available on the system. Leave it empty to get your system default font.
- `fullscreen`: should openMATB be displayed in fullscreen (default=True). The boolean parameters accept True/False, yes/no, on/off or 1/0; an invalid value is reported as a warning and taken as False
- `scenario_path`: path of the scenario to run, in `includes/scenarios` (e.g., Parasuraman_et_al_1993/high_reliability_block.txt). Empty (or missing): the scenario is chosen in a selector at start
- `random_seed`: the seed of the pseudorandom draws (callsigns, frequencies, failure sides, arrow moves...). `session` (default): the draws follow the session number, so each participant gets their own draws; an integer (e.g. `random_seed=42`): the same draws for every participant, in the lab and online. The seed is logged in the session file, and the replay draws the same values
- `display_session_number`: should the unique session ID be displayed at start? (default=True)
- `hide_on_pause`: should the OpenMATB environment be hidden when a pause is requested? (default=False)
- `highlight_aoi`: if True, OpenMATB will display a red frame around each widget, as well as its name. Can be useful for debug purpose.
- `top_bounds` / `bottom_bounds`: proportions of the window width where the top (respectively bottom) row is split into the three task areas (defaults `[0.35, 0.85]` / `[0.30, 0.85]`). Modify them only if you need to change the plugins from their default location.

The following keys only concern the web version (see [WEB.md](https://github.com/juliencegarra/OpenMATB/blob/master/WEB.md)): `web_browser_check`, `web_session_output`, `web_datapipe_experiment`, `web_webdav_url`, `web_serial_trigger`, `web_serial_baudrate` and `web_lsl_bridge`.