## entr : 
```
find path_to_my_project -type f| entr -r path_to_nidium/nidium path_to_my_project/my_app.nml
```

## osascript : 

```
#!/usr/bin/env bash

if [ "$#" -eq 0 ]; then
    echo "Usage : fswatch.sh <directory>"
elif [ "$#" -eq 1 ]; then
    DIR=`pwd`/
    echo "Watching for change in $DIR"
    fswatch -r -o -l 0.2 $DIR | xargs -n1 "$DIR`basename $0`" --update
else
    osascript -e 'activate application "Nidium"
    tell application "System Events" to keystroke "r" using command down'
fi
```

# xdotool:

```
#todo
```