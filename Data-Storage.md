
Below are the three data structures of the data storage `preset`, `experiment` and `result` described with schemas and corresponding example.
#### Presets
---
##### Location: `/presets`
##### Filename:
- Slugged version of the name of the experiment
- Postfix: `.json` as file extension
##### Schema:
- `"name"`: Readable name of the preset
- `"parameters"`: Object with the floating point values of all the parameters:
	- `"transparency"`: Float number between `0` and `1`, default `0.0`
	- `"glow"`: Float number between `0` and `1`, default `0.0`
	- `"smoothness"`: Float number between `0` and `1`, default `0.5`
	- `"emission"`: Float number between `0` and `1`, default `0.0`
	- `"light_intensity"`: Float number between `0` and `2`, default `1.0`
	- `"light_temperature"`: Float number between `1500` and `20000`, default `6500.0`
##### Example:

Filename: `<SLUG OF PRESET NAME>.json`
Content:
```
{
  "name": "Preset 1",
  "parameters": {
    "transparency": 0.5,
    "glow": 0.2,
    "smoothness": 0.6,
    "emission": 0.3,
    "light_intensity": 1.2,
    "light_temperature": 6000.0
  }
}
```

#### Experiments
---
##### Location: `/experiments`
##### Filename:
- Slugged version of the name of the experiment
- Postfix: `.json`

##### Schema (forced choice):
- `"experiment_type"`: `"choice"` or `"rating"` based on what type of experiment it is. When the experiment is forced choice, the value will be `"choice"`. This property is used when parsing the JSON object.
- `"name"`: Readable name of the experiment
- `"presets"`: Object with all the presets that have been used for the experiment names `"<SLUG OF PRESET NAME>"` represented as objects where each object has the following properties:
	- `"name"`: Name of the preset
	- `"parameters"`: Object with the floating point values of all the parameters:
		- `"transparency"`: Float number between `0` and `1`, default `0.0`
		- `"glow"`: Float number between `0` and `1`, default `0.0`
		- `"smoothness"`: Float number between `0` and `1`, default `0.5`
		- `"emission"`: Float number between `0` and `1`, default `0.0`
		- `"light_intensity"`: Float number between `0` and `2`, default `1.0`
		- `"light_temperature"`: Float number between `1500` and `20000`, default `6500.0`
- `"choices"`: List of objects for all the choices that the user of the AR application will be prompted with:
	- `"a"`: Name of the first preset used for the current choice
	- `"b"`:  Name of the second preset used for the current choice
##### Example (forced choice):
Filename: `<SLUG OF EXPERIMENT NAME>.json`
Content:
```
{
  "experiment_type": "choice",
  "name": "Example 1",
  "presets": {
    "preset-1": {
      "name": "Preset 1",
      "parameters": {
        "transparency": 0.5,
        "glow": 0.2,
        "smoothness": 0.6,
        "emission": 0.3,
        "light_intensity": 1.2,
        "light_temperature": 6000.0
      }
    },
    "preset-2": {
      "name": "Preset 2",
      "parameters": {
        "transparency": 0.3,
        "glow": 0.4,
        "smoothness": 0.7,
        "emission": 0.2,
        "light_intensity": 1.5,
        "light_temperature": 7000.0
      }
    },
    "preset-3": {
      "name": "Preset 3",
      "parameters": {
        "transparency": 0.1,
        "glow": 0.5,
        "smoothness": 0.8,
        "emission": 0.4,
        "light_intensity": 1.8,
        "light_temperature": 8000.0
      }
    },
    "preset-4": {
      "name": "Preset 4",
      "parameters": {
        "transparency": 0.9,
        "glow": 0.3,
        "smoothness": 0.4,
        "emission": 0.6,
        "light_intensity": 0.8,
        "light_temperature": 5000.0
      }
    }
  },
  "choices": [
    {
      "a": "preset-1",
      "b": "preset-2"
    },
    {
      "a": "preset-4",
      "b": "preset-1"
    },
    {
      "a": "preset-2",
      "b": "preset-4"
    }
  ]
}
```

##### Schema (1-5 star rating):
- `"experiment_type"`: `"choice"` or `"rating"` based on what type of experiment it is. When the experiment is forced choice, the value will be `"rating"`. This property is used when parsing the JSON object.
- `"name"`: Readable name of the experiment
- `"presets"`: Object with all the presets that have been used for the experiment names `"<SLUG OF PRESET NAME>"` represented as objects where each object has the following properties:
	- `"name"`: Name of the preset
	- `"parameters"`: Object with the floating point values of all the parameters:
		- `"transparency"`: Float number between `0` and `1`, default `0.0`
		- `"glow"`: Float number between `0` and `1`, default `0.0`
		- `"smoothness"`: Float number between `0` and `1`, default `0.5`
		- `"emission"`: Float number between `0` and `1`, default `0.0`
		- `"light_intensity"`: Float number between `0` and `2`, default `1.0`
		- `"light_temperature"`: Float number between `1500` and `20000`, default `6500.0`
- `"order"`: List of names of the presets, in the order they will be prompted in the experiment

##### Example (1-5 star rating):
Filename: `<NAME OF EXPERIMENT>.json`
Content:
```
{
  "experiment_type": "rating",
  "name": "Example 2",
  "presets": {
    "preset_a": {
      "name": "Preset A",
      "parameters": {
        "transparency": 0.1,
        "glow": 0.2,
        "smoothness": 0.3,
        "emission": 0.1,
        "light_intensity": 0.5,
        "light_temperature": 3000.0
      }
    },
    "preset_b": {
      "name": "Preset B",
      "parameters": {
        "transparency": 0.4,
        "glow": 0.5,
        "smoothness": 0.6,
        "emission": 0.3,
        "light_intensity": 1.0,
        "light_temperature": 5500.0
      }
    },
    "preset_c": {
      "name": "Preset C",
      "parameters": {
        "transparency": 0.7,
        "glow": 0.8,
        "smoothness": 0.9,
        "emission": 0.5,
        "light_intensity": 1.5,
        "light_temperature": 8000.0
      }
    },
    "preset_d": {
      "name": "Preset D",
      "parameters": {
        "transparency": 0.9,
        "glow": 0.1,
        "smoothness": 0.5,
        "emission": 0.7,
        "light_intensity": 2.0,
        "light_temperature": 10000.0
      }
    }
  },
  "order": ["preset_a", "preset_b", "preset_c", "preset_d"]
}
```

#### Results
---
##### Location: `/results/<SLUG OF EXPERIMENT NAME>`
##### Filename:
- The time of the experiment in international standard ISO 8601
- Postfix: `.json`

##### Schema (forced choice):
- `"experiment_type"`: `"choice"` or `"rating"` based on what type of experiment it is. When the experiment is forced choice, the value will be `"choice"`. This property is used when parsing the JSON object.
- `"name"`: Readable name of the experiment
- `"time"`: Time of then the the current execution of the experiment began in ISO 8601 format
- `"observer_id"`: An integer number representing a unique identifier of the experimenter
- `"note"`: A custom given note, if there are for example any remarks by the current execution of the experiment
- `"presets"`: Object with all the presets that have been used for the experiment names `"<SLUG OF PRESET NAME>"` represented as objects where each object has the following properties:
	- `"name"`: Name of the preset
	- `"parameters"`: Object with the floating point values of all the parameters:
		- `"transparency"`: Float number between `0` and `1`, default `0.0`
		- `"glow"`: Float number between `0` and `1`, default `0.0`
		- `"smoothness"`: Float number between `0` and `1`, default `0.5`
		- `"emission"`: Float number between `0` and `1`, default `0.0`
		- `"light_intensity"`: Float number between `0` and `2`, default `1.0`
		- `"light_temperature"`: Float number between `1500` and `20000`, default `6500.0`
- `"choices"`: List of objects for all the choices that the user of the AR application will be prompted with:
	- `"a"`: Name of the first preset used for the current choice
	- `"b"`:  Name of the second preset used for the current choice
	- `"selected"`: Name of the preset that was chosen between `a` and `b`
	- `"time"`: Time of when the answer was submitted to the controller application in ISO 8601 format
	- `"duration_on_a"`: The amount of seconds that the user of the AR application used to review preset `a`
	- `"duration_on_b"`: The amount of seconds that the user of the AR application used to review preset `b`
	- `"duration"`: The total amount of seconds that the user of the AR application used to review the two given presets `a` and `b`
##### Example (forced choice):
Filename: `<ISO 8601 DATE>.json`
Content:
```
{
  "experiment_type": "choice",
  "choices": [
    {
      "a": "preset-1",
      "b": "preset-2",
      "selected": "preset-1",
      "time": "2025-04-01T19:48:41.145269337-04:00",
      "duration_on_a": 0.0,
      "duration_on_b": 0.0,
      "duration": 0.0
    },
    {
      "a": "preset-4",
      "b": "preset-1",
      "selected": "preset-4",
      "time": "2025-04-01T19:48:41.765281002-04:00",
      "duration_on_a": 0.0,
      "duration_on_b": 0.0,
      "duration": 0.0
    },
    {
      "a": "preset-2",
      "b": "preset-4",
      "selected": "preset-2",
      "time": "2025-04-01T19:48:42.174868144-04:00",
      "duration_on_a": 0.0,
      "duration_on_b": 0.0,
      "duration": 0.0
    }
  ],
  "name": "Example 1",
  "time": "2025-04-01T19:48:39.924452445-04:00",
  "observer_id": 0,
  "note": "note!",
  "presets": {
    "preset-1": {
      "name": "Preset 1",
      "parameters": {
	      "transparency": 0.5,
	      "glow": 0.2,
	      "smoothness": 0.6,
	      "emission": 0.3,
	      "light_intensity": 1.2,
	      "light_temperature": 6000.0
      }
    },
    "preset-2": {
      "name": "Preset 2",
      "parameters": {
	      "transparency": 0.3,
	      "glow": 0.4,
	      "smoothness": 0.7,
	      "emission": 0.2,
	      "light_intensity": 1.5,
	      "light_temperature": 7000.0
      }
    },
    "preset-3": {
      "name": "Preset 3",
      "parameters": {
	      "transparency": 0.1,
	      "glow": 0.5,
	      "smoothness": 0.8,
	      "emission": 0.4,
	      "light_intensity": 1.8,
	      "light_temperature": 8000.0
	   }
    },
    "preset-4": {
      "name": "Preset 4",
      "parameters": {
	      "transparency": 0.9,
	      "glow": 0.3,
	      "smoothness": 0.4,
	      "emission": 0.6,
	      "light_intensity": 0.8,
	      "light_temperature": 5000.0
	   }
    }
  }
}
```

##### Schema (1-5 star rating):
- `"experiment_type"`: `"choice"` or `"rating"` based on what type of experiment it is. When the experiment is forced choice, the value will be `"rating"`. This property is used when parsing the JSON object.
- `"name"`: Readable name of the experiment
- `"time"`: Time of then the the current execution of the experiment began in ISO 8601 format
- `"observer_id"`: An integer number representing a unique identifier of the experimenter
- `"note"`: A custom given note, if there are for example any remarks by the current execution of the experiment
- `"presets"`: Object with all the presets that have been used for the experiment names `"<SLUG OF PRESET NAME>"` represented as objects where each object has the following properties:
	- `"name"`: Name of the preset
	- `"parameters"`: Object with the floating point values of all the parameters:
		- `"transparency"`: Float number between `0` and `1`, default `0.0`
		- `"glow"`: Float number between `0` and `1`, default `0.0`
		- `"smoothness"`: Float number between `0` and `1`, default `0.5`
		- `"emission"`: Float number between `0` and `1`, default `0.0`
		- `"light_intensity"`: Float number between `0` and `2`, default `1.0`
		- `"light_temperature"`: Float number between `1500` and `20000`, default `6500.0`
- `"ratings"`: List of objects where each object has the following properties:
	- `"preset"`: Name of the preset
	- `"rank"`: An integer number from `1` to `5` to represent the rating of the given `preset` which was the submitted answer by the user of the AR application
	- `"time"`: Time of when the answer was submitted to the controller application in ISO 8601 format
	- `"duration"`: The amount of seconds from the previous answer was submitted. It works as a derived attribute of the `time` attribute of the previous object in the current `ratings` list.

##### Example (1-5 star rating):
Filename: `<ISO 8601 DATE>.json`
Content:
```
{
  "experiment_type": "rating",
  "ratings": [
    {
      "preset": "config_a",
      "rank": 1,
      "time": "2025-04-01T19:49:46.355246527-04:00",
      "duration": 1.654507958
    },
    {
      "preset": "config_b",
      "rank": 1,
      "time": "2025-04-01T19:49:46.549538337-04:00",
      "duration": 0.19424319
    },
    {
      "preset": "config_c",
      "rank": 1,
      "time": "2025-04-01T19:49:46.769734314-04:00",
      "duration": 0.220165853
    },
    {
      "preset": "config_d",
      "rank": 1,
      "time": "2025-04-01T19:49:46.949308317-04:00",
      "duration": 0.179545894
    }
  ],
  "name": "Example 2",
  "time": "2025-04-01T19:49:44.700676556-04:00",
  "observer_id": 0,
  "note": "note!",
  "presets": {
    "config_b": {
      "name": "Config B",
      "parameters": {
        "transparency": 0.4,
        "glow": 0.5,
        "smoothness": 0.6,
        "emission": 0.3,
        "light_intensity": 1.0,
        "light_temperature": 5500.0
      }
    },
    "config_c": {
      "name": "Config C",
      "parameters": {
        "transparency": 0.7,
        "glow": 0.8,
        "smoothness": 0.9,
        "emission": 0.5,
        "light_intensity": 1.5,
        "light_temperature": 8000.0
      }
    },
    "config_d": {
      "name": "Config D",
      "parameters": {
        "transparency": 0.9,
        "glow": 0.1,
        "smoothness": 0.5,
        "emission": 0.7,
        "light_intensity": 2.0,
        "light_temperature": 10000.0
      }
    },
    "config_a": {
      "name": "Config A",
      "parameters": {
        "transparency": 0.1,
        "glow": 0.2,
        "smoothness": 0.3,
        "emission": 0.1,
        "light_intensity": 0.5,
        "light_temperature": 3000.0
      }
    }
  }
}
```
