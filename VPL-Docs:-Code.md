### **Welcome to the VPL Documentation!**

***

ArgTypes:
* `("{}")` String
* `(>>{})` Function

**Functions:**

-Utility Modules

* `efrm ["util", ("{}")]: import [util.web]` Imports HTML Code writing

-Console:

* `console.display.text` Displays Text
* `console.clear `Clears Console

-OS:

* `os.start.file` Opens a file
* `os.close.directory` Closes a folder
* `os.close.file` Closes a File's entire Process by Name
* `os.start.warp` Closes VEX to open another file

-Variables:

* `variable.set` Sets a Variable
* `variable.list.set` Sets a list

-Other:

* `goto` Go to a location line

**Controllers:**
* `/cond.` Runs functions if applied rules are followed, otherwise skips the function
* `|chck|` Implies if reading condition or function

**Statements:**
* `(Check:True)` Checks if the statement in its instance is true
* `(Check:False)` Checks if the statement in its instance is false
* `<==>` Checks for equality between two values
* `<!=>` Checks for at least one difference between two values
* `<within>` Checks if the first value is within the second

**Default Arguments**
* `value.default` Returns the value used last