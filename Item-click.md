Be called when player plays right click with some item. 

# argument
|argument|aliases|type|description|
|---|---|---|---|
|item|i|string|the yaml key of item|
|amount|a|int|the required item amount of event|
|consume|c|boolean|whether item will be consumed when event called successfully|
# usage
``` yaml
- itemclick{i=cool_item,c=true,a=1}
```