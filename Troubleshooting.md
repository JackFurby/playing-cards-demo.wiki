## Webcam busy when taking a photo

If using a physical webcam you may encounter an error message similar to the following:

```
IndexError: No (working) camera at <video0>.

Could not load meta information
=== stderr ===

ffmpeg version 4.2.2-static https://johnvansickle.com/ffmpeg/ Copyright (c) 2000-2019 the FFmpeg developers
built with gcc 8 (Debian 8.3.0-6)
configuration: --enable-gpl --enable-version3 --enable-static --disable-debug --disable-ffplay --disable-indev=sndio --disable-outdev=sndio --cc=gcc --enable-fontconfig --enable-frei0r --enable-gnutls --enable-gmp --enable-libgme --enable-gray --enable-libaom --enable-libfribidi --enable-libass --enable-libvmaf --enable-libfreetype --enable-libmp3lame --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libopenjpeg --enable-librubberband --enable-libsoxr --enable-libspeex --enable-libsrt --enable-libvorbis --enable-libopus --enable-libtheora --enable-libvidstab --enable-libvo-amrwbenc --enable-libvpx --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxml2 --enable-libdav1d --enable-libxvid --enable-libzvbi --enable-libzimg
libavutil 56. 31.100 / 56. 31.100
libavcodec 58. 54.100 / 58. 54.100
libavformat 58. 29.100 / 58. 29.100
libavdevice 58. 8.100 / 58. 8.100
libavfilter 7. 57.100 / 7. 57.100
libswscale 5. 5.100 / 5. 5.100
libswresample 3. 5.100 / 3. 5.100
libpostproc 55. 5.100 / 55. 5.100
/dev/video0: Device or resource busy
```

This is because a webcam can only accept one program / device to use it at a time. The demo live preview is counted as one device and the photo request as another. To fix this issue please create a virtual camera and stream the physical camera to the virtual camera


1. Install FFMPEG
2. Install https://github.com/umlaeute/v4l2loopback and create a virtual webcam
3. Run the command `ffmpeg -i "/dev/video4" -map 0:v -f v4l2 "/dev/video6"` where `video4` is the physical webcam and `video6` is the virtual webcam
4. Set the device used in the demo to the virtual webcam
