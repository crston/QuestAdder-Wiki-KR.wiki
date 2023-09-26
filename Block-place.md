Be called when player places some block.
# argument
|argument|aliases|type|description|
|---|---|---|---|
|type|t|material|the type of the placed block|
|location|loc,l|string|the location of the placed block formatted as "x,y,z"|
|world|w|string|the world of the placed block|
# usage
``` yaml
- blockplace{loc="0,0,0",w="world",t=stone}
```