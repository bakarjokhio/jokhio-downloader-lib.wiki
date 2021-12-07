There are two methods to **get progress**

First one is ` downloadService.getProgress() ` it will return Progress in bytes in  ` long ` 

And Second you can use `downloadService.getStats()` like this 
```    dataMap = new HashMap<>();
       dataMap = downloadService.getStats();    
```
![Screenshot_20211207-221501](https://user-images.githubusercontent.com/61370010/145077827-d91e71e1-c52e-43a4-9bf3-0de8cc08ad18.png)

It will return a ` HashMap<> ` which contains following keys 
1. `filename`
 Filename will be simply  filename
2. `progress` 
 will be  Progress in KB MB GB etc
3. `state` this will be a numeric value wich will notify you about the status of Download it will return following numbers as per status
> 1 == Downloading,
> 2 == Complete,
> 3 == Pause,
> 4 == Failed/Error
4. `result`
Result will let you know if Download was successful or not
5. `err`
err it will be having details about error (if any)


Note above keys are all lowercase

