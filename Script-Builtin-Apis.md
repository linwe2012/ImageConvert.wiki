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
| Image     | `Image`  | the image object                       | -    |
| `RETURN`  | -        | no returns                             | -    |

**Sample Usage**
```javascript
im = imread("moon.png")
imwrite("moon_copy.png")
```

### fspecial

```javascript
function fspecial(Filter, ...) {}
```
reads in image according to `ImageName`, returns the image object

| param     | type     | description                            | note                |
| --------- | -------- | -------------------------------------- | ------------------- |
| Filter    | `string` | string that name sepcifies the filter  | See Filters Names   |
| `RETURN`  | `pod`    | plain old pointer                      | -                   |

| Filter Name   | Params  Required                                             | Description         |
| ------------- | ------------------------------------------------------------ | ------------------- |
| `"laplacian"` | -                                                            | laplacian operator, |
| `"gaussian"`  | [`array`] - specifies the size of the filter 
                  <br/> [`double`] - specifies sigma                           | -                   |
| `"average"`   | [`array`] - specifies the size of the filter                 | -                   |

**Sample Usage**
```javascript
im = imread("moon.png")
imwrite("moon_copy.png")
```