# Basic Image Apis

### imread
```javascript
function imread(ImageName) {}
```
reads in image according to `ImageName`, returns the image object

| param     | type     | description                            | note |
| --------- | -------- | -------------------------------------- | ---- |
| ImageName | `string` | the path of the image desired to read  | -    |
| `RETURN`  | `Image`  | the image read                         | -    |

**Sample Usage**
```javascript
im = imread("moon.png")
```

### imwrite
```javascript
function imread(ImageName, Image) {}
```
reads in image according to `ImageName`, returns the image object

| param     | type     | description                            | note |
| --------- | -------- | -------------------------------------- | ---- |
| ImageName | `string` | the path of the image desired to write | -    |
| ImageName | `Image`  | the image object                       | -    |
| `RETURN`  | -        | no returns                             | -    |

**Sample Usage**
```javascript
im = imread("moon.png")
imwrite("moon_copy.png")
```

### imfilter
