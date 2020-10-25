# Introduction
This page describes one method for converting an image file to ASCII art using the [Python Image Library](https://python-pillow.org/). The original material was derived from the blog post [Convert Images to ASCII Art Images Using Python](https://medium.com/towards-artificial-intelligence/convert-images-to-ascii-art-images-using-python-90261de03c53).

## Highlights
* A real example is provided (Swift)
* You can manipulate the original image size and aspect ratio
* You can add or remove ASCII characters to improve look
* You can see the ASCII art rendered image in an image viewer and stdout

## Quick

```bash
pip install Pillow
wget -O swift.png https://upload.wikimedia.org/wikipedia/commons/thumb/9/9d/Swift_logo.svg/267px-Swift_logo.svg.png
tools/ASCII_art_from_image.py > swift.ascii
# remove trailing whitespace
gsed -i 's/ *$//g' swift.ascii
# add a color vector to each line 
gsed -i 's/^/{0}/' swift.ascii 

# TESTING
cp swift.ascii resources/swift.ascii
cargo test -- --ignored
make
target/release/onefetch --ascii-language swift
```