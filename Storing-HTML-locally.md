If a picture is deleted, the server icon is changed, or if a user changes its avatar, the images won't show up anymore. <br/><br/>
![](https://i.imgur.com/9uAHT3o.png)

You can avoid this by saving the HTML using your browser.<br/>

**1.** Open the exported `.html` file

**2.** Right click anywhere and click "Save as…" or hit CTRL+S (⌘S)

**3.** Save the file as "Webpage, Complete"

Please notice that two files will be generated, a `.html` and a folder, they must be kept together.

![](https://i.imgur.com/sgjtOTD.gif)<br/>

### **WARNING**
If you doing this, some browsers will write information where this page was saved, and this can contain some private information, like your system username and pathname. This does not apply to Mozilla Firefox.

Example:
```
<!DOCTYPE html>
<!-- saved from url=(0311)file:///C:/Users/username/Desktop/Page.html -->
```

If you don't want this, remove using notepad second line of the generated file.  Also, you can use regex for Notepad++ to remove from all files: `.*saved from url.*\n`