# Installing ICgen

## 1. Dependencies

Make sure you have the following packages installed:

* Numpy
* Scipy
* Pynbody
* matplotlib
* [custom_python_packages](https://github.com/ibackus/custom_python_packages)  
Contains additional utilities used by ICgen.  To install, clone the repository at https://github.com/ibackus/custom_python_packages.git and add to your PYTHONPATH environmental variable
* [changa_uw](https://github.com/N-BodyShop/changa_uw)  
Currently, the UW version of ChaNGa is required.

## 2. Download ICgen

You can clone the repo using https://github.com/ibackus/ICgen.git  
Make sure to add the created ICgen directory to your PYTHONPATH environmental variable

## 3. Setup ICgen

ChaNGa is required by ICgen.  To allow ICgen to properly execute ChaNGa, you'll have to edit or create a preset for running ChaNGa.  This can be done in python and is pretty simple.  This only needs to be done once, the settings will be saved.

ChaNGa presets are store as a 4 element list (or tuple).  These basically supply the command-line arguments which are used for executing ChaNGa and they are all strings
[runner, runner_arguments, ChaNGa, ChaNGa_arguments]
* **runner** e.g., 'charmrun' or 'mpirun', etc...
* **runner_arguments** Additional arguments used by the runner.  For no extra arguments, set to an empty string ''
* **ChaNGa** Command for running ChaNGa, e.g. 'ChaNGa' or '~/bin/ChaNGa_uw'
* **ChaNGa_arguments** Additional arguments supplied to ChaNGa.  For no extra arguments, set to an empty string ''

Here's an example of setting up the 'local' preset.

```python
import ICgen

# Echo the default global settings if you want
ICgen.global_settings()

# Edit the 'local' changa preset
ICgen.global_settings['changa_presets']['local'] = ['charmrun', '++local', 'ChaNGa', '-D 3']

# Change which preset is used by default
ICgen.global_settings['changa_presets']['default'] = 'local'

# Save settings
ICgen.global_settings.save()
```

If needed, the default settings can be restored:
```python
ICgen.global_settings.restore_defaults()
ICgen.global_settings.save()
```

# Running ICgen/making initial conditions
The following is an example script for generating a set of initial conditions