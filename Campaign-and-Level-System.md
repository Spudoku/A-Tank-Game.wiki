# Campaign and Level System
## Summary

This collection of classes and Monobehaviours creates a structure through which levels can be loaded, completed and cycled through. It is primarily defined in `Campaign` ScriptableObjects, read through the `CampaignManger` and loaded from `LevelData` instances.

## Implementation Overview

### CampaignManager

File location: `Assets\Scripts\Managers\CampaignManager.cs`

Like the other Managers, `CampaignManager` is a Singleton.

This is the "brain" of the system. It loads `Campaign` instances in the `LoadCampaign` method. Once a Level is loaded, it looks through relevant data from the Scene's `LevelData` instance, and passes it to other Managers as needed.

While the Scene runs, it checks the level's objectives and checks them as completed as applicable. When all objectives are completed in the level (currently determined by a simple integer count that is incremented), a UI appears with options to load the next level or quit to the main menu. 

### Campaign

File location: `Assets\Scripts\Campaigns\Campaign.cs`

Stores an ordered array of Scene names to be loaded.

### LevelData

File Location: `Assets\Scripts\Campaigns\LevelData.cs`

Stores certain data about a given level, especially a time limit and starting items.

## How to use this system

### CampaignManager

Make sure there is exactly one instance in the Main Menu scene. Currently, the main menu can pass a `Campaign` instance to `CampaignManager`

### Campaign

Make sure all scenes in the `levelSceneNames` are in the build index and are correct. Then, any instance of `Campaign` can be passed to `CampaignManager`

### LevelData

For each 'Level' scene, make sure there is exactly one instance of `LevelData`. Then fill out the `startingItems` array and add at least one LevelObjective to `objectives`. Also, set a value for `timeLimit`.

## Implementation thought process

The implementation of the Campaign system is designed to enable a data-driven approach.
