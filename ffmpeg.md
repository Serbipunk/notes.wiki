## ffmpeg show video info

`ffmpeg -i file.mp4 -hide_banner -f null /dev/null`

https://stackoverflow.com/questions/11400248/using-ffmpeg-to-get-video-info-why-do-i-need-to-specify-an-output-file

## change resolution

`ffmpeg -i input.mp4 -vf scale=480:320 output_320.mp4`

https://stackoverflow.com/questions/24087249/ffmpeg-change-resolution-of-the-video-with-aspect-ratio



