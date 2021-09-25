# Introduction
This page describes one method for converting an image file to ASCII art based on the [python pillow Library](https://python-pillow.org/). The original material was derived from the blog post: [Convert Images to ASCII Art Images Using Python](https://medium.com/towards-artificial-intelligence/convert-images-to-ascii-art-images-using-python-90261de03c53).

## Highlights
* A real example is provided (JavaScript)
* You can manipulate the original image size and aspect ratio
* You can add or remove ASCII characters to improve look
* You can see the ASCII art rendered image in an image viewer and stdout

## Quick

```bash
pip install Pillow
wget -O javascript.png https://upload.wikimedia.org/wikipedia/commons/thumb/9/99/Unofficial_JavaScript_logo_2.svg/1024px-Unofficial_JavaScript_logo_2.svg.png
./image_to_ascii.py -f javascript.png -r 20 38 > javascript.ascii
# remove trailing whitespace
gsed -i 's/ *$//g' javascript.ascii
# add a color vector to each line 
gsed -i 's/^/{0}/' javascript.ascii 

# TESTING
cp javascript.ascii resources/javascript.ascii
cargo test
make
target/release/onefetch --ascii-language javascript
```