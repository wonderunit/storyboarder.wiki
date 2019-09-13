### MAIN DRONE:

* the purpose of this sound is to let you know where the action is. you can walk around the set and you will always know where you should be looking.

* location: currently its at 0,2,0 but we should actually probably place it 2 meters in front of the active camera.

* loop.

* should have full timbre, not very melodic. i think of the sound like an orchestra tuning/warming up. but now that i think about it, they are usually warming up on a c.


### EVENTS:

```
    teleport:
      forward/back: fast swoosh
      rotate left/right: fast wipe pan right to left, and reverse
      distance teleport: swoosh
    
    select 3d object:
      click sound, not too sharp. this sound is often and shouldnt be annoying.
    
    hover on bone:
      low (bass) short tone. this happens a lot so cant be annoying, just let you know when you are over a bone.

    click on bone:
      click sound not too shap. could be the same at select 3d object sound.

    gui click:
      click sound

    scene modification:

      add/duplicate object: tonal bright sequence. two hits ascending?

      delete object: tonal bassier sequence. two hits descending?

      undo: short two hit descending

      redo: short two hit ascending
```

### HOLD DRONES:

```
    selecting a 3d object:
      location on selected object
      
      current sound is like noise to mask an audio bug in the quest. should be something like the main drone, but maybe more chromatic?

      envelope: slow attack long sustain and fade out over 10 seconds

      no loop

    selecting a bone:
      location on selected object

      narrow timbre. 

      volume: 50%

      envelope: faster attack, fade out over 3 seconds
      
      no loop
```

### Notes on xr sound design:

* sounds can add richness but it is important to avoid being too much

* simple

* too much character means too repetitive

* idea: sequence step progression

* play/fun:
    
```
Controllers
    events that happen based on controller movement
    trigger event on movement threshold above a certain rate
    movement speed trigger events sets volume
```