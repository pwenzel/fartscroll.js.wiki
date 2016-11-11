
# Generating Base64-encoded files for inclusion in the sound library

Sounds included in the library have been encoded as text with Base64. You can use 

`openssl base64 -in example.mp3 -out example.txt`

In batch:

`for i in *.mp3; openssl base64 -in $i -out $i.txt; end`