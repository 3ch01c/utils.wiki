# How to dedupe files
First, get a list of all files and their MD5 hashes:
```
find /Pictures -type f -size +1M -exec md5sum {} \; > dedupe_list.txt
```
Next, sort the list by MD5 and symlink all the copies:
```
cat dedupe_list.txt | sort | awk '{newmd5=$1; newfilename=$2; for (i=3; i<=NF; i++) newfilename=newfilename" "$i; if (newmd5==oldmd5) system("ln -sf \""oldfilename"\" \""newfilename"\""); oldmd5=newmd5; oldfilename=newfilename}'
```