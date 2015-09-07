To avoid an incompatibility with doo and figwheel, you'll want to use a string instead of a symbol for the main namespace. Like so:

```
 :main "your-project.runner"
```