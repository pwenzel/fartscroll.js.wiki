
# Generating Base64-encoded files for inclusion in the sound library

Sounds included in the library have been encoded as text with Base64. You can use 

`openssl base64 -A -in example.mp3 -out example.txt`

In batch:

`for i in *.mp3; openssl -A base64 -in $i -out $i.txt; end`

The OpenSSL base64 `-A` flag produces text files with no line breaks, which is ideal for this situation.