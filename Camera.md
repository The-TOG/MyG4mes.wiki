The camera is assigned using the Camera Script-O (static ones can also use the Game Screen one). It is used to display content on the game screen.

The game runs the following:
```coffeescript
set_cam(LERP(from=camera)(to=x,y,z))
```

The camera moves by LERP. But when using the Non-LERP Camera Script-O, it will run:
```coffeescript
set_cam(position(position=x,y,z))