Be called when player gains exp for some reason.
# argument
|argument|aliases|type|description|
|---|---|---|---|
|min||double|the minimum amount of exp|
|max||double|the maximum amount of exp|
|source|s|exp source|the exp source of event|
# usage
``` yaml
- mmoexpgain{s=quest}
```