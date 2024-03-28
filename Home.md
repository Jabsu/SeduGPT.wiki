# Instructions for module creation

1. Import _re_ (regex library) and _Helpers_ (methods shared with other modules)
```python
import re
from helpers import Helpers
```

2. Name your main class as _Module_
```python
class Module:
```

3. In Module class, create _\_\_init\_\__ method with an additional _parent_ arg
```python
    def __init__(self, parent):
```

4. REQUIRED attributes in _\_\_init\_\__ method
<details>

```python
        # Define settings, defaults, widgets to use in Settings UI (optional), etc.
        
        self.defaults = {
            # OptionMenu example
            "category_name": {                       # unique category name 
                "label": "Cool Options",             # widget label
                "interact_widget": "OptionMenu",     # widget type: OptionMenu
                "options": {                         # widget options
                    "option name": "internal_value",
                    "option name 2": "internal_value_2"
                },
                "default_value": "internal_value_2", # default value 
                "selected_value": "",                # will be set in UI
            },
            
            # Entry and extra widget (3rd column) example
            'my_file': {                             # unique category name
                'label': 'Important File',           # widget label
                'interact_widget': 'Entry',          # widget type: Entry
                'default_value': './files',          # default value
                'selected_value': '',                # will be set in UI
                'extra_widget': {                    # extra widget for 3rd column 
                    'interact_widget': 'Button',     # widget type: Button
                    'text': '...',                   # Button text
                    'function': 'filedialog',        # method (options: filedialog or set_default)
                    'modify_value_of': 'my_file',    # selected val will be changed in this category
                },
            },
            
            # If the module supports more than one language, this is necessary
            "language": {                            # non-unique category name                            
                "label": "Language",                 # widget label
                "interact_widget": "OptionMenu",     # widget type
                "interact_widget_disabled": True,    # is the widget (temporarily) non-interactive?
                "options": {                         # widget options   
                    'English': 'en',
                    'Finnish': 'fi',
                },
                "sync_with_main": False,             # take the value from MAIN cfg
                "default_value": "fi",               # default value
                "selected_value": "",                # will be set in UI or synced with MAIN cfg
            },
        }
        
        # Regex pattern and the method to call, when triggered by user message
        # See regex syntax guide: https://www.w3schools.com/python/python_regex.asp
        self.triggers = {
            "trigger1|trigger2": "method_to_call",
            "(cl|appl|p)ause": "another_method_to_call"
        }

        # Regex flags (re.I = ignore case, re.NOFLAG = no flags)
        self.re_flags = re.I

        # Initialize Helpers (methods shared with other modules and parent class)
        self.Help = Helpers(self)

        # Define module file name with Helpers method 
        self.module_name = self.Help.get_module_name()

        # Import module settings from parent class, if defined
        # This is needed, because the parent class is responsible for importing module settings from 
        # settings.json file and keeping track of possible changes made in Settings UI
        if cfg := parent.settings.get(self.module_name):
            self.settings = cfg
        else:
            self.settings = self.defaults
```
</details>
<br/>

5. Optional attributes in _\_\_init\_\__ method

<details>

```python
        # Translations
        # Dictionaries should be named as origin-target (e.g. 'en-fi'); the order does not matter (could
        # be 'fi-en' as well), as long as the origin language is the same as the default language defined
        # in self.defaults
        self.translations = {
            "en-fi": {
                "word or phrase": "sana tai lause",
            }
        }

        # Instruct GPT4All how to present your output (requires self.return_value)
        # Key must be named after your trigger-specific method
        # Optional variable: %u = user name
        self.gpt_instructions = {
            "my_method": """Let's pretend you are a depressed and paranoid android named Marvin.
            Please create a sad poem about the following text:"""
        }

```
</details>
<br/>

6. Mandatory methods

<details>

```python
    # This method is only necessary if the module is supposed to output something into chat widget,
    # in which case you should call this at the end of your trigger-specific method 
    # (args: value = output, title = optional title)
    def set_return_data(self, value, title=False):
        '''Prepare the output for chat widget (Textbox).'''
        
        # The output (before optional formatting)
        self.return_value = value

        # If the output is a list, will it be converted to a string?
        self.return_sanitize = True

        # If True in above: separator character for list values ('\n' = enter) 
        self.return_separator = '\n'

        # Optional title (False = no title)
        self.message_title = title
        
        
    # This is required for now, but will be redundant at some point
    def check_triggers(self, msg, user_defined_settings=None):
        '''If triggered by user message, return the specified function.'''
        
        self.msg = msg
        self.settings, func = self.Help.check_triggers(user_defined_settings)
        return func
```
</details>
<br/>

