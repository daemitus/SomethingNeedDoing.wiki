Installed SomethingNeedDoing but not sure what your peon can do?

Best way to find your way to use your peon is by following the examples of others.

Open the plugin config folder
Windows: %AppData%/Roaming\XIVLauncher\pluginConfigs

Paste daemitus' hard work into new text file named "SomethingNeedDoing.json"

Go forth and craft more!
```
{
  "$type": "SomethingNeedDoing.SomethingNeedDoingConfiguration, SomethingNeedDoing",
  "Version": 1,
  "RootFolder": {
    "$type": "SomethingNeedDoing.FolderNode, SomethingNeedDoing",
    "Name": "/",
    "Children": [
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "Under 70",
        "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/ac \"Muscle Memory\" <wait.3>\n/echo Craft finished <se.2>\n/waitaddon \"RecipeNote\" <wait.0.5>\n/click synthesize <wait.2>\n/loop"
      },
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "Under 70 (HQ)",
        "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/ac \"Trained Eye\" <wait.3>\n/ac Groundwork <wait.3>\n/echo Craft finished <se.2>\n/waitaddon \"RecipeNote\" <wait.0.5>\n/click synthesize <wait.2>\n/loop"
      },
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "Frantoio Oil",
        "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/ac Reflect <wait.3>\n/ac Manipulation <wait.2>\n/ac \"Waste Not\" <wait.2>\n/ac Innovation <wait.2>\n/ac \"Preparatory Touch\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n/ac Groundwork <wait.3>\n/echo Craft finished <se.2>\n/waitaddon \"RecipeNote\" <wait.0.5>\n/click synthesize <wait.2>\n/loop"
      },
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "Sounvenir",
        "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/ac \"Final Appraisal\" <wait.2>\n/ac \"Muscle Memory\" <wait.3>\n/ac Manipulation <wait.2>\n/ac \"Inner Quiet\" <wait.2>\n/ac Innovation <wait.2>\n/ac \"Waste Not\" <wait.2>\n/ac \"Preparatory Touch\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n/ac Groundwork <wait.3>\n/echo Craft finished <se.2>\n/waitaddon \"RecipeNote\" <wait.0.5>\n/click synthesize <wait.2>\n/loop"
      },
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "Rarefied Espresso Con Panna",
        "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/ac \"Muscle Memory\" <wait.3>\n/ac Manipulation <wait.2>\n/ac \"Inner Quiet\" <wait.2>\n/ac Innovation <wait.2>\n/ac \"Waste Not\" <wait.2>\n/ac \"Preparatory Touch\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n/ac \"Delicate Synthesis\" <wait.3>\n/ac \"Groundwork\" <wait.3>\n/echo Craft finished\n/waitaddon \"RecipeNote\"\n/click synthesize\n/loop"
      },
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "★★★★",
        "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/require \"Well Fed\"\n/require \"Medicated\"\n/ac \"Muscle Memory\" <wait.3>\n/ac \"Inner Quiet\" <wait.2>\n/ac Manipulation <wait.2>\n/ac Veneration <wait.2>\n/ac \"Waste Not\" <wait.2>\n/ac Groundwork <wait.3>\n/ac Groundwork <wait.3>\n/ac \"Careful Synthesis\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac Innovation <wait.2>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Great Strides\" <wait.2>\n/ac Innovation <wait.2>\n/ac Observe <wait.3>\n/ac \"Focused Touch\" <wait.3>\n/ac \"Great Strides\" <wait.2>\n/ac \"Byregot's Blessing\" <wait.3>\n/ac \"Basic Synthesis\" <wait.3>\n/echo Craft finished <se.2>\n/waitaddon \"RecipeNote\" <wait.0.5>\n/click synthesize <wait.2>\n/loop"
      },
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "★★★★ Specialist (Potion)",
        "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/require \"Well Fed\"\n/require \"Medicated\"\n/ac \"Muscle Memory\" <wait.3>\n/ac \"Inner Quiet\" <wait.2>\n/ac Manipulation <wait.2>\n/ac Veneration <wait.2>\n/ac \"Waste Not\" <wait.2>\n/ac Groundwork <wait.3>\n/ac Groundwork <wait.3>\n/ac \"Careful Synthesis\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n/ac Innovation <wait.2>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac Innovation <wait.2>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Great Strides\" <wait.2>\n/ac Innovation <wait.2>\n/ac Observe <wait.3>\n/ac \"Focused Touch\" <wait.3>\n/ac \"Great Strides\" <wait.2>\n/ac \"Byregot's Blessing\" <wait.3>\n/ac \"Basic Synthesis\" <wait.3>\n/echo Craft finished\n/waitaddon \"RecipeNote\"\n/click synthesize\n/loop"
      },
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "★★★★ Specialist (No potion)",
        "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/require \"Well Fed\"\n\n/ac \"Muscle Memory\" <wait.3>\n/ac \"Inner Quiet\" <wait.2>\n/ac Manipulation <wait.2>\n/ac Veneration <wait.2>\n/ac \"Waste Not\" <wait.2>\n/ac Groundwork <wait.3>\n/ac Groundwork <wait.3>\n/ac \"Careful Synthesis\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac Innovation <wait.2>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Great Strides\" <wait.2>\n/ac Innovation <wait.2>\n/ac Observe <wait.3>\n/ac \"Focused Touch\" <wait.3>\n/ac \"Great Strides\" <wait.2>\n/ac \"Byregot's Blessing\" <wait.3>\n/ac \"Basic Synthesis\" <wait.3>\n/echo Craft finished\n/waitaddon \"RecipeNote\"\n/click synthesize\n/loop"
      },
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "★★★★ 35 Dur Spec (No potion)",
        "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/require \"Well Fed\"\n\n/ac \"Muscle Memory\" <wait.3>\n/ac Manipulation <wait.2>\n/ac \"Inner Quiet\" <wait.2>\n/ac Groundwork <wait.3>\n/ac Observe <wait.3>\n/ac \"Focused Synthesis\" <wait.3>\n/ac Innovation <wait.2>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac Manipulation <wait.2>\n/ac \"Basic Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac \"Prudent Touch\" <wait.3>\n/ac Innovation <wait.2>\n/ac Observe <wait.3>\n/ac \"Focused Touch\" <wait.3>\n/ac \"Great Strides\" <wait.2>\n/ac \"Byregot's Blessing\" <wait.3>\n/ac Veneration <wait.2>\n/ac Observe <wait.3>\n/ac \"Focused Synthesis\" <wait.3>\n\n/echo Craft finished <se.2>\n/waitaddon \"RecipeNote\" <wait.0.5>\n/click synthesize <wait.2>\n/loop"
      },
      {
        "$type": "SomethingNeedDoing.FolderNode, SomethingNeedDoing",
        "Name": "Gillionaire",
        "Children": [
          {
            "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
            "Name": "Coffee Biscuit",
            "Contents": "/waitaddon \"Synthesis\" <wait.1>\n/ac \"Muscle Memory\" <wait.3>\n/ac \"Inner Quiet\" <wait.2>\n/ac \"Waste Not II\" <wait.2>\n/ac \"Final Appraisal\" <wait.2>\n/ac Groundwork <wait.3>\n/ac Innovation <wait.2>\n/ac \"Preparatory Touch\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n/ac \"Preparatory Touch\" <wait.3>\n/ac \"Delicate Synthesis\" <wait.3>\n/echo Craft finished <se.3>\n/waitaddon \"RecipeNote\"\n/click synthesize\n/loop"
          },
          {
            "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
            "Name": "Gillionaire - Everything",
            "Contents": "/wait 1.5\n/runmacro \"Gillionaire - Eirikur\"\n/wait 1.5\n/runmacro \"Gillionaire - Moyce\"\n/loop"
          },
          {
            "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
            "Name": "Gillionaire - Eirikur",
            "Contents": "/target Eirikur <wait.0.5>\n/send Numpad0\n\n/waitaddon Talk <wait.0.25>\n/send Numpad0\n\n/waitaddon SelectString <wait.0.25>\n/click select_string2\n\n/waitaddon GuildLeve <wait.0.25>\n/click guild_leve_culinarian\n/waitaddon JournalDetail <wait.0.25>\n/click journal_detail_accept\n/wait 0.5\n\n/send Escape <wait.0.5>\n/click select_string4 <wait.0.25>\n"
          },
          {
            "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
            "Name": "Gillionaire - Moyce",
            "Contents": "/runmacro \"Gillionaire - Start turn-in\"\n/runmacro \"Gillionaire - Turn-in\"\n/runmacro \"Gillionaire - Next\"\n/runmacro \"Gillionaire - Turn-in\"\n/runmacro \"Gillionaire - Next\"\n/runmacro \"Gillionaire - Turn-in\"\n"
          },
          {
            "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
            "Name": "Gillionaire - Start turn-in",
            "Contents": "/target Moyce <wait.0.25>\n/send Numpad0\n\n/waitaddon SelectIconString <wait.0.25>\n/click select_Icon_string3\n\n/waitaddon Talk <wait.0.25>\n/send Numpad0 <wait.0.25>\n"
          },
          {
            "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
            "Name": "Gillionaire - Turn-in",
            "Contents": "/waitaddon Request\n/send Multiply <wait.0.25>\n\n/waitaddon ContextIconMenu <wait.0.25>\n/send Numpad0 <wait.0.25>\n/click request_hand_over\n\n/waitaddon Talk <wait.0.25>\n/send Numpad0 <wait.0.25>\n\n/waitaddon Talk <wait.0.25>\n/send Numpad0 <wait.0.25>\n\n/waitaddon JournalResult <wait.0.25>\n/click journal_result_complete\n/wait 0.25\n"
          },
          {
            "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
            "Name": "Gillionaire - Next",
            "Contents": "/waitaddon Talk <wait.0.25>\n/send Numpad0 <wait.0.25>\n\n/waitaddon SelectString <wait.0.25>\n/send Numpad0 <wait.0.25>\n"
          }
        ]
      },
      {
        "$type": "SomethingNeedDoing.MacroNode, SomethingNeedDoing",
        "Name": "Testing",
        "Contents": "/click talk"
      }
    ]
  }
}
```

