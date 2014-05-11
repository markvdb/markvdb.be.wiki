## Goal
Digitise a sheet music collection efficiently for use in a teaching context, using a local server. I am _not_ speaking about archival here. That is an entirely different use case.

## Scan settings
Sheet music is best scanned to 200dpi bitonal ("black and white") jbig compressed pdf. Perfectly useful for printing and playing. This will take about 50Kb per A4 page. 

### Waiting time is bad
Do realise that bigger files will make you wait. Just using your scanner's default compression algorithm, "normal" 300dpi resolution and grayscale instead of bitonal can each easily _quintuple_ the time you will be waiting for your pdf.

Imagine teaching an instrument class at a typical school. The network connection is somewhat slow, with a 1Mb/second network uplink to the local sheet music server. Think decent wifi reception or 10 Mbit wired ethernet. Downloading a well optimised 200 page book of sheet music will take about 10 seconds. And a less optimised pdf, as produced by many copiers by default? About 20 seconds. 300 dpi instead of 200 dpi? More like 40 seconds. Grayscale instead of bitonal? Well over a minute!

### Does your scanner not allow scanning to bitonal directly?
Scan to grayscale or (worst case) color first and convert later. In that case, you may want to scan at higher resolution to compensate for conversion losses while postprocessing into bitonal.

## Optimise existing bitonal files
Jbig2 is probably the most efficient bitonal image encoder available today. But just as probably, your scanner hardware doesn't support jbig2 encoding yet.

### Check your pdf image compression algorithm
The [Poppler](http://poppler.freedesktop.org) pdf rendering library offers the tool pdfimages ([poppler-utils debian package](https://packages.debian.org/wheezy/poppler-utils)). Pdfimages is a tool for extracting images from pdf documents. It can also give you information about the compression algorithm used.
<pre>
bob@desktop:~/sheetmusic$ pdfimages -list bach.pdf 
page   num  type   width height color comp bpc  enc interp  object ID
---------------------------------------------------------------------
   1     0 image    1664  2339  gray    1   1  ccitt  no         4  0
   2     1 image    1664  2339  gray    1   1  ccitt  no         9  0
   3     2 image    1664  2339  gray    1   1  ccitt  no        14  0
</pre>
Hm... Tiff ccitt g3 or g4 fax encoding. Not efficient.

<pre>
bob@desktop:~/sheetmusic$ pdfimages -list beethoven.pdf
page   num  type   width height color comp bpc  enc interp  object ID
---------------------------------------------------------------------
   1     0 image    1664  2339  gray    1   1  jbig2  no         4  0
   2     1 image    1664  2339  gray    1   1  jbig2  no         8  0
   3     2 image    1664  2339  gray    1   1  jbig2  no        12  0
</pre>
Aha! This one is better!

The most important pdf image compression algorithms:
* CCITT G3/G4 – used for monochrome images
* JPEG – a lossy algorithm that is used for images
* JPEG2000 – a more modern alternative to JPEG, which is also used for compressing images
* Flate – used for compressing text as well as images
* JBIG2 – an alternative to CCITT compression for monochrome images
* LZW – used for compressing text as well as images but getting replaced by Flate
* RLE – used for monochrome images
* ZIP – used for grayscale or color images

Jbig2 really is the bitonal compression champion. So how do you recompress an existing pdf with jbig2?

### pdfsizeopt
Install [pdfsizeopt](https://github.com/pts/pdfsizeopt) and [jbig2enc](https://github.com/agl/jbig2enc). 

Once installed, to recompress an existing bitonal pdf:
<pre>
bob@desktop:~/sheetmusic$ pdfsizeopt bach.pdf bach.jbig2.pdf
</pre>

Let's see if it has helped:
<pre>
bob@desktop:~/sheetmusic$ pdfimages -list bach.jbig2.pdf
page   num  type   width height color comp bpc  enc interp  object ID
---------------------------------------------------------------------
   1     0 image    1664  2339  gray    1   1  jbig2  no         4  0
   2     1 image    1664  2339  gray    1   1  jbig2  no         8  0
   3     2 image    1664  2339  gray    1   1  jbig2  no        12  0
</pre>
Yay! It worked!

* pdfinfo file.pdf

<pre>pdfimages -list test.pdf</pre> 

<pre>gs -sDEVICE=pngmono -r600 -sOutputFile=out/pg-%08d.png -dBATCH -dNOPAUSE 201402131811590910_001.pdf
scantailor-cli --color-mode=black_and_white --despeckle=normal pg-00000002.tiff ./</pre>

<pre>gem2deb pdfbeads</pre>
See also:
* http://unix.stackexchange.com/questions/17663/how-to-know-if-a-pdf-file-is-compressed-or-not-and-to-uncompress-it