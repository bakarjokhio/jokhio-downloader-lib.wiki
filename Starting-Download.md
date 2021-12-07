Welcome to the jokhio-downloader-lib wiki!
In this wiki you'll find how to use and details about the library.

## 2. Downloading 

 before downloading you should also check if doenloadService is not null using this code ` downloadService != null `

![Screenshot_20211129-194852~2](https://user-images.githubusercontent.com/61370010/143891359-3a19467b-f4f2-44a2-aff6-8d6a0cfd3ec5.png)

### Legacy download 

for downloading files while using old storage access you can use 

`startDownload(String link, String filename, String path); ` 
for example I'm using :-

```
downloadService.startDownload(link_edit.getText().toString(), filename, path);
```
![Screenshot_20211129-194852](https://user-images.githubusercontent.com/61370010/143910514-b2bf608e-3223-4f8c-813b-95eab630ace1.png)

in above example I'm using values stored in **string** for **path** and **filename** and as for **link** I'm getting it from **edit text** .



### Download with new Storage Framework

If you are using content Uri instead of old fashion file path use `startDownload1(String link, String filename, Uri fileUri) ` more details and blocks about it coming soon.
