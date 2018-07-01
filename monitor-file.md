[[return to Setting-up-your-shop|Setting-up-your-shop]]
***
The `.monitor` file is only required if you have multiple monitors attached to your storage network.  Simply type the name of your monitor that is displayed when you connect it to the network into this file.

For example, if you attached a monitor and it said, 

`monitor "monitor_6969" attached to the network`,
 
The content of the file would just be
```
monitor_6969
```

Notice there are no quotes, or anything, just the name of the monitor.