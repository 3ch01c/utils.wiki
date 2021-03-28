I like to do this with audiobooks. First, install `ffmpeg`. (If you're using Ubuntu, try [this install method](https://linuxize.com/post/how-to-install-ffmpeg-on-ubuntu-18-04/) to get the best codecs. If you're using Windows, try [this method](https://github.com/jb-alvarado/media-autobuild_suite).)
```
sudo apt update && sudo apt install ffmpeg -y
```
Create a file containing a list of audio files you want to combine.
```
find . ! -path . -name "*.mp3" -printf "file '%p'\n" | sort > list.txt
```
Combine the files.
```
output="$(basename "$(pwd)").mp3"
ffmpeg -f concat -safe 0 -i list.txt -c copy "$output"
```
If you prefer M4B format such as for iOS audiobooks, you can combine and convert instead. (The `libfdk_aac` is considered one of the best, but if that's not available in your ffmpeg version, `aac` is another option.)
```
output="$(basename "$(pwd)").m4b"
ffmpeg -f concat -safe 0 -i list.txt -c:a libfdk_aac -b:a 64k -f mp4 "$output"
```

If you're recoding a video to an audio, add the `-vn` flag to only encode audio.

```sh
ffmpeg -f concat -safe 0 -i list.txt -vn -c:a libfdk_aac -b:a 64k -f mp4 "$output"
```

Clean up.

```sh
rm -rf list.txt
```

# Additional Notes

If you want to remove comments, add `-map_metadata -1 -metadata comment=` to the command.

```sh
ffmpeg -f concat -safe 0 -i list.txt -map_metadata -1 -metadata comment= -c:a libfdk_aac -b:a 64k -f mp4 "$output"
```

# Troubleshooting

##  Frame rate very high for a muxer not efficiently supporting it. Please consider specifying a lower framerate, a different muxer or -vsync 2

This happened to me because I had an album cover embedded in the source MP3. If you look at the info messages when you run the command (just before the error message), you might see a stream mapping like this:

```sh
Stream mapping:
  Stream #0:1 -> #0:0 (mjpeg (native) -> h264 (libx264))
  Stream #0:0 -> #0:1 (mp3 (mp3float) -> aac (libfdk_aac))
```

Try adding `-map 0:a` after your input file(s) to remux only the audio stream as suggested [here](https://stackoverflow.com/questions/20193065/how-to-remove-id3-audio-tag-image-or-metadata-from-mp3-with-ffmpeg).

```sh
ffmpeg -f concat -safe 0 -i list.txt -map 0:a -c:a libfdk_aac -b:a 64k -f mp4 "$output"
```