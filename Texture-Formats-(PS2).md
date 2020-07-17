```
struct apxFormat {
	int32 fileSize;
	int32 totalPixels;
	int32 totalColors; //Divide by 4
	int16 bitDepth; //8bpp or 4bpp
	int16 imageWidth;
	int16 imageHeight;
	int16 paletteIndex; //? always 1
	int32 unknown1; //Always 0x00200001
	byte unknown2[8]; //Always zero
	byte[] pixelData; //8bpp: 1 byte per pixel, 4bpp: 1 byte per 2 pixels
	byte[] paletteData; //RGBA, 8bpp: 1024 bytes, 4bpp: 64 bytes
}

struct texFormat {
	int32 imageCount;
	int32 offsetImage1;
	int32 sizeImage1;
	int32 offsetImage2;
	int32 sizeImage2;
	...
}
```