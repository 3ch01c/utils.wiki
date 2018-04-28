I like to do this with audiobooks. First, install `ffmpeg`.
```
sudo apt update && sudo apt install ffmpeg -y
```
Create a list of files. Replace `mypath` with the directory containing your files.
```
find mypath ! -path . -printf "file '%p'\n" | sort > list.txt
```
If your output directory is root-writable only, use `tee` to write the file instead.
```
find mypath ! -path . -printf "file '%p'\n" | sort | sudo tee list.txt
```
Combine the files. Replace `output.mp3` with the name of your output file.
```
sudo ffmpeg -f concat -safe 0 -i $(find . ! -path . -printf "file '%p'\n" | sort) -c copy output.mp3
```