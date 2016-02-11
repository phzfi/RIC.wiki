Metadata might or might not be preserved when modifying images with ImageMagick.

* Image.Resize (MagickWand.ResizeImage) and Metadata
 * JPEG preserves all(?) metadata
 * It could be assumed, but should probably be tested as well that resize does not affect metadata with other formats.

* Image.Convert (MagickWand.SetFormat) and EXIF
 * JPEG->JPEG does not affect EXIF
 * JPEG->WEBP looses EXIF
 * JPEG->WEBP->JPEG without blobbing in between ?
 * Other formats ?
 * Possible ways to preserve the metadata ?

* Other metadata than EXIF
 * ?

UPDATE: 
* Image.Convert()
 * JPEG->TIFF: Preserves EXIF-metadata in resulting MagickWand, but blobbing and WriteImage loses that data.
