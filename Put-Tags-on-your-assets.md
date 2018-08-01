### The DREAM Assets Project is all about tagging assets. 
You can tag objects like garbage cans or assets in a warehouse. 

1. Use the **Configurator** to put labels on each of your Tags with their `Tag ID`.
2. Affix the Tags to assets you're curious to understand better.
3. Create a .CSV file to log all of the traits of your Tags, such as where they are, what asset they're affixed to, and the person(s) the asset belongs to.
4. Upload that .CSV file to Google Cloud Storage so that you can use it in your Big Query analysis.

Here's a sample CSV:
```
Tag ID,Trait
E294B4AF9313,Warehouse
E294B4AF9313,Forklift
E294B4AF9313,Loading area
E294B4AF9313,Bob
D0D7CA18963F,Warehouse
D0D7CA18963F,Garbage can
D0D7CA18963F,Lunch room
D0D7CA18963F,Everyone
```