Outdated info

<del>
This page at least tries to document the features currently in **"TASK-#1"** -branch

##Image types
###Image
Contains modifiable Image, loaded by LoadImage(filename) or LoadImageWeb(url) function. The original Image-objects should be stored/cached so new resized versions can easily be created from it. Resized() or Clone() followed by ToBlob() can be used to get blob ready to be cached and served to user.
* **Methods**:
 * **Resized**(w, h) - returns resized version of the image. The image is cloned first so the original Image-object won't be modified.
 * **Clone**() - Returns a clone of the Image-object
 * **ToBlob**() - Returns an ImageBlob and destroys the Image-object used.
 * **Destroy**() - Destroys the Image object.

Either ToBlob or Destroy should be called for other Image-objects than the original ones in order to free the memory used by them.

ToBlob -function destroys the Image-object because it shouldn't be needed after it is converted to a blob.

If for some reason there is a case where Resize or Clone is called multiple times on an image, should the extra copies made by these functions be destroyed by Destroy() -function.

### ImageBlob
Basically a byte array that can be served to a client as is. These should be cached and indexed by image-id and size
## Functions
### LoadImage(filename)
Returns an Image-object from file. The returned Image-object should be stored/cached so resized versions and blobs can be generated from it easily
### LoadImage(url)
Returns an Image-object from Web. The returned Image-object should be stored/cached so resized versions and blobs can be generated from it easily
</del>