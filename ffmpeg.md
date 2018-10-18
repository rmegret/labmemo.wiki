

### Extract frames

Output a single frame from the video into an image file:
```
ffmpeg -i video1.avi -ss 00:00:00 -vframes 1 video1/out%05d.png
```

### Extract frames every K number of frames 

Usefully when for creating datasets for example. 

```
ffmpeg -i video1.avi -ss 00:00:00 -vf "select=not(mod(n\,K))" -vsync vfr -q:v 2 frames/out%05d.png
```
### AVI to MP4

Basic conversion from AVI to MP4
- `-movflags faststart` : put moov atom at beginning of file for faster loading in browser (allow indexing without loading all the file)
- `-y`: overwrite any existing file
- `-an`: remove audio
- `-vcodec copy`: do not transcode (assumes the codec used in the input AVI file is already mp4)

```
in=video.avi
out=video.mp4
ffmpeg -y -i "$in" -movflags faststart -an -vcodec copy "$out"
```

Scaled video (factor 4)

```
in=C02_170624100000.mp4
scaled="$in.scale4.mp4"
ffmpeg -i "$in" -vsync 0 -an -vf scale="in_w/4:in_h/4" -vcodec libx264 -pix_fmt yuv420p -movflags faststart "$scaled"
```

### Extract part of video

Passthough MP4, but only for the first 5 minutes:
```
in=video.mp4
out="$in.cropped.mp4"
ffmpeg -y -t 00:05:00 -i "$in" -movflags faststart -an -vcodec copy "$out"
```
More details here: https://trac.ffmpeg.org/wiki/Seeking

Cut first second of video to start on a keyframe (if the input file is of bad quality, e.g. capture of a video stream, there may be some additional issues that is not addressed by this trick)
```
ffmpeg -noaccurate_seek -ss 00:00:00 -i "$in" -movflags faststart -an -vcodec copy "$out"
```
