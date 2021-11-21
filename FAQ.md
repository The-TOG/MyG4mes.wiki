## Script
MyG4mes runs using JavaScript. It will \*convert\* all your code with the wires into this language. **The games do not work without converting the Script-O connections into a particular language.** For example, *creating* a moving person would take these steps using the JS language:
```javascript
// Too easy to make??

Person(pos=(GetPos(obj=))
set_cam(LERP(from=Camera)(to=(GetPos(obj=(Person object ID))
press_key?(key=Right)
  move_by(obj=(Person object ID))(direction=(Direction(direction=0.1,0,0))
press_key?(key=Left)
  move_by(obj=(Person object ID))(direction=(Direction(direction=-0.1,0,0))