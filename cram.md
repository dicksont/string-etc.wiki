### lib/cram.js
## String.prototype.cram(space, opts)
Cram tries to fit a string within a given width, by replacing excess characters with an ellipsis:

For example, suppose we are building a web page that indexes different Objective-C methods. Objective-C has some pretty long function names that might mess up our layout. Using cram, we can shorten these. Let's try a pretty bad case:

```javascript
"splitViewController:willHideViewController:withBarButtonItem:forPopoverController:".cram();
//"splitViewContro…"
```

By default, cram returns a string with max length 16. However, we can adjust this by passing in a number:

```javascript
"splitViewController:willHideViewController:withBarButtonItem:forPopoverController:".cram(8); //"splitVi…"
```

### opts.replacement
By default, cram uses an ellipsis for the replacement character, but you can choose another string. Specify the replacement string in the replacement field of the opts object, and cram will adjust accordingly. For example, if we want to use a string consisting of two periods as the replacement instead, we just have to:

```javascript
"splitViewController:willHideViewController:withBarButtonItem:forPopoverController:".cram(8, { replacement: '..'}); //"splitV.."
```