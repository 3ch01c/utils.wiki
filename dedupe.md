# How to dedupe files
First, get a list of all files and their MD5 hashes:
```
DEDUPE_LIST="/tmp/dedupe_list.txt"
find /Pictures -type f -size +1M -exec md5sum {} \; > "$DEDUPE_LIST"
```
Next, sort the list by MD5 and symlink all the copies:
```
cat "$DEDUPE_LIST" | sort | awk '{newmd5=$1; newfilename=$2; for (i=3; i<=NF; i++) newfilename=newfilename" "$i; if (newmd5==oldmd5) system("ln -sf \""oldfilename"\" \""newfilename"\""); oldmd5=newmd5; oldfilename=newfilename}'
```
You may also want to just list the duplicates in a `|`-separated list:
```
cat "$DEDUPE_LIST" | sort | awk '{newmd5=$1; newfilename=$2; for (i=3; i<=NF; i++) newfilename=newfilename" "$i; if (newmd5==oldmd5) copies=copies"|"newfilename; if (newmd5!=oldmd5) { if (index(copies, "|") != 0) print copies; copies=newfilename;} oldmd5=newmd5; oldfilename=newfilename}'
```