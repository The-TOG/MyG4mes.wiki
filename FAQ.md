## Script
MyG4mes runs using CoffeeScript. It will convert all your code with the wires into this language. **The games do not work without converting the Script-O connections into a particular language.** For example, creating a platformer would take these steps using the CS language:
```coffeescript
set_cam(LERP(from=Camera)(to=(GetPos(obj=(Person object ID))
press_key?(key=Right)
  move_by(obj=(Person object ID))(direction=(Direction(direction=0.1,0,0))