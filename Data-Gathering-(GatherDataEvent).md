# Data Gathering

QLib attempts to abstract away many of the processes including the data gathering.  
Using [Registry Handlers](https://github.com/Quarris/QLib/wiki/Content-Registration#registry-handlers) you can set things which allow your content to generate the data without you having to look at the GatherDataEvent. This still requires some work on your part if you want to generate more custom data, such as loot tables or models, where you have the **LootTable.Builder** and **BlockModelProvider**s however its much easier now than registering all the providers yourself.  

Currently QLib gathers the data for:
- Models (**Block**s and **Item**s)
- LootTables (**Block**s)

The LootTables data gathering can be expanded upon by adding your own providers using `QLibApi::addLootTableProvider(Function<DataGenerator, LootTableProvider>)`