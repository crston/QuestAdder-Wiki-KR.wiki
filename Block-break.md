Be called when player breaks some block.
# argument
|argument|aliases|type|description|
|---|---|---|---|
|type|t|material|the type of the broken block|
|location|loc,l|string|the location of the broken block formatted as 'x,y,z'|
|world|w|string|the world of the broken block|
# usage
``` yaml
- blockbreak{loc="0,0,0",w="world",t=stone}
```