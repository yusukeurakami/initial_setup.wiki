Welcome to the initial_setup wiki!

useful git commands

```bash
# Delete the merged branches in the remote other than master
git branch --remotes --merged | grep -v "origin/master" | sed -E 's/  origin\/(.*)/\1/' | xargs -I{} git push origin :{}

# Delete the merged branches in the local other than the develop/main/master
git branch --merged|egrep -v '\*|develop|main|master'|xargs git branch -d
```

useful docker commands
```bash
# Delete the dangling images
docker rmi $(sudo docker images -f "dangling=true" -q)
```
