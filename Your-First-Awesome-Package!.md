# This tutorial aims to show you (yes you!) how to create packages!
## Part 1 Zip Structure
The packages are regular zips with some folder structure. The package should be easy to read to regular users.

```
Package.zip //you can name the package any way you want to, it just has to have the .zip extension
╠ meta.yaml
╠ icon.jpeg
╠ script.lua
╚ resources
  ╚ //files that your script uses! 
```

This structure is the best of both worlds. It's easy to write, users don't have to be tech savvy to check what your package contains and it's maintainable (i recommend not over complicating resource names, name+version is best for checking for updates)

## Part 2 The Meta File

The meta file is written in yaml. You have to name the file itself meta.yaml (you can't use the yml extension!). As always i want to make stuff readable, thus not using the cursed language of json.

The file itself contains basic info about the target game, like name, publisher, the package version and the list of mods.
```
name: String
publisher: String
modlist:
  - String
  - String:  //this adds a nested structure in your modlist. Afaik there are no limits to nesting. Go bananas!
      - String
      - String
version: i32 // yes, yes integer version bad but i think this is the best for fast update checks and if every single project used different methods of version listing it would turn to hell on earth
```

## Part 3 The Icon
The Icon is just a file on the root of the zip called `icon.jpeg`. Nothing special

## Part 4 The Scripting
This is the hardest part. The `script.lua` file is the main script file. Obviously the scripting language is lua

The average script file should do a few things. It should first call the `prompt_open()` function. Altho this is not required, it will allow the user to actually see if the script is running and what is it doing. The function takes two variables. The structure is `(title: String, content: String)`.

Next the prompt should be populated with steps. This is what `prompt_steps()` is for. It takes a vector of strings(`({"String One". "String Two"})`) and each step gets it's own number dictated by the order in the vector. Use these steps as a indicator of progress to the user (obviously). Each step gets it's own state. There are 4, not starter (handled by the launcher), running, done and failed (handled by the script). You call each step separately, with `prompt_step()` with it step number (starts with 1!) and status in string. The strings are `"running"`, `"done"` and `"failed"`.

The content of the prompt that you set can be updated with `prompt_text()`. It takes one string and changes the text on top of the checklist. The recommended function of the text is something that needs the user's attention, like "Patch Failed" or "Patch Success", but you don't have to limit yourself to just sending Patch notifications.

After that you just call `prompt_finished(true)` to enable the close button and `prompt_wait()`

## Part 5 Updating
If you want to create updates to auto install after opening the app, you have to add a `update` parameter in the meta with a link to a update.yaml file somewhere on the internet. The file should hold `version` and `package` parameters, with `version` being the version of the package linked in `package`, and `package` holding the link to the updated package file. You can hold the files themselves on a github repo, or a private server (altho that is a security concern) for the user.