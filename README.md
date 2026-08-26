Add to git godot project:  
```
git submodule add https://github.com/EloiStree/2026_08_26_gdp_midi_params_to_command.git addons/2026_08_26_gdp_midi_params_to_command
```

Add to godot project:  
```
git clone https://github.com/EloiStree/2026_08_26_gdp_midi_params_to_command.git addons/2026_08_26_gdp_midi_params_to_command
```

# 2026_08_26_gdp_midi_params_to_command

A dedicated package containing tools to parse MIDI input parameters into actions.

The basic concept is demonstrated here:
[https://github.com/EloiStree/2026_01_03_gdp_input_to_primitive](https://github.com/EloiStree/2026_01_03_gdp_input_to_primitive)

However, converting MIDI inputs directly into text-based actions can quickly become complex and difficult to manage.

This package therefore separates MIDI input handling from the input-to-primitive layer, providing a dedicated system for converting MIDI parameters into commands or actions.
