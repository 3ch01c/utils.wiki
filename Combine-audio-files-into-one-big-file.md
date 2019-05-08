I like to do this with audiobooks. First, install `ffmpeg`. (If you're using Ubuntu, try [this install method](https://linuxize.com/post/how-to-install-ffmpeg-on-ubuntu-18-04/) to get the best codecs. If you're using Windows, try [this method](https://github.com/jb-alvarado/media-autobuild_suite).)
```
sudo apt update && sudo apt install ffmpeg -y
```
Create a list of files. Replace `mypath` with the directory containing your files.
```
find mypath ! -path . ! -name list.txt -printf "file '%p'\n" | sort > list.txt
```
Combine the files. Replace `$output` with the name of your output file.
```
output="$(basename "$(pwd)").mp3"
ffmpeg -f concat -safe 0 -i list.txt -c copy "$output"
```
If you prefer M4B format such as for iOS audiobooks, you can combine and convert instead.
```
output="$(basename "$(pwd)").m4b"
ffmpeg -f concat -safe 0 -i list.txt -c:a aac -b:a 64k -f mp4 "$output"
```
Clean up.
```
rm -rf list.txt
```