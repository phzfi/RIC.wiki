Certain image-profiles can only be added to certain format of images in ImageMagick. It seems that if a metadata-profile is lost during convert, we cannot add it in code. If we try to add custom profiles with SetImageProfile(), it is lost during write if the destination format in ImageMagick does not support it.

ImageMagick metadata profiles that are preserved:
<table>
<th>Operation</th><th>8bim</th><th>exif</th><th>iptc</th><th>xmp</th>
<tr><td>JPG resize</td><td>x</td><td>x</td><td>x</td><td>x</td></tr>
<tr><td>JPG -> PNG</td><td>x</td><td>x</td><td>x</td><td>x</td></tr>
<tr><td>JPG ->TIFF</td><td>x</td><td> </td><td>x</td><td>x</td></tr>
<tr><td>JPG -> GIF</td><td>x</td><td> </td><td>x</td><td> </td></tr>
<tr><td>JPG ->WEBP</td><td> </td><td> </td><td> </td><td> </td></tr>
<tr><td>JPG -> BMP</td><td> </td><td> </td><td> </td><td> </td></tr>
</table>