* <pre>strings file.pdf | grep /Filter
* pdf compression algorithms:
<pre>CCITT G3/G4 – used for monochrome images
JPEG – a lossy algorithm that is used for images
JPEG2000 – a more modern alternative to JPEG, which is also used for compressing images
Flate – used for compressing text as well as images
JBIG2 – an alternative to CCITT compression for monochrome images
LZW – used for compressing text as well as images but getting replaced by Flate
RLE – used for monochrome images
ZIP – used for grayscale or color images
</pre>
* pdfinfo file.pdf

<pre>pdfimages -list test.pdf</pre> 

<pre>gs -sDEVICE=tiffg4 -r600 -sOutputFile=out/pg-%08d.png -dBATCH -dNOPAUSE 201402131811590910_001.pdf
scantailor-cli --color-mode=black_and_white --despeckle=normal pg-00000002.tiff ./</pre>

<pre>gem2deb pdfbeads</pre>
See also:
* http://unix.stackexchange.com/questions/17663/how-to-know-if-a-pdf-file-is-compressed-or-not-and-to-uncompress-it