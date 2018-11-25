The Script intepreter is still under development.
- [Why choose '.js'](#Why-choose-`.js`)

It allows following syntax:

```javascript
imread(filePath) //returns a image
imread(filePath, image)

imflip2d(image, array)
imtranslate2d(image, array)
imscale2d(image, array)
imrotate2d(image, array)
imshear2d(image, array)
imshow(image)
figure(WindowName)
delete var //delete a var
Arr = [1, 2, 3] //define an array
```

## Why choose `.js`

We need syntax highlighting, so we have to make it like existing language.

First we narrow it down to weak type language. Second, the we hope vs code won't check for undeclared functions, otherwise we will get lots of angry wavy lines. Third, It must be a commonly used, so most Editor can recognize. Fourth, we want it look pretty in the editor. So that leads us to `javascript`.

Syntax Highlighting Under `javascript`

![js](https://github.com/linwe2012/ImageConvert/blob/master/images/interpreter_js.jpg)

Syntax Highlighting Under `C++`
![cpp](https://github.com/linwe2012/ImageConvert/blob/master/images/interpreter_cpp.jpg)