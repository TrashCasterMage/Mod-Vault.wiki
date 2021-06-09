# skill_gates.json

This file determines prerequisites, mutual exclusion, and how many points a player has to have spent in order to unlock the mod. Empty, this file looks like this:
```json
{
  "SKILL_GATES": {
    "entries": {
      
    }
  }
}
```

Let's say you had a research, "Create", that you wanted to require "Backpacks" and "Organisation" as prerequisites. To do this, you could add the following entry to the entries list:
```json
"Double Locked": {
  "dependsOn": [
    "Backpacks",
    "Organisation"
  ],
  "lockedBy": []
}
```

Next, maybe you want to have two researches "Applied Energistics" and "Refined Storage" that are mutually exclusive (if you unlock one, then you can't unlock the other). To do this, you would make use of the "lockedBy" field.
```json
"Applied Energistics": {
  "dependsOn": [],
  "lockedBy": [
    "Refined Storage"
  ]
},
"Refined Storage": {
  "dependsOn": [],
  "lockedBy": [
    "Applied Energistics"
  ]
}
```

Finally, maybe you want to stage some mods like ages, where you have researches that require a player to have spent at least 30 research points before they can unlock that research. To do this, you could do the following:
```json
"Refined Storage": {
  "dependsOn": [],
  "lockedBy": [],
  "pointsGate": 30
}
```