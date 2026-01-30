This project comes with a sub-goal to develop a set of general-purpose plug-and-play scripts as a by-product. These are organised into the following hierarchy:

```mermaid
graph TD;
    CommonFrameworks---CommonAttributes;
    GameplayKeywords-->CommonFrameworks;
    GameplayAbilities-->GameplayKeywords;
    GameplayBehaviours-->CommonFrameworks;
    GameplaySensors-->GameplayKeywords;
    SOULS-->GameplayAbilities;
    SOULS-->GameplayBehaviours;
    SOULS-->GameplaySensors;
```

# Gameplay Behaviours

The Gameplay Behaviours assembly contains scripts which manage character controllers