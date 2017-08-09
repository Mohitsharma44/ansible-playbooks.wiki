#### Creating a file
```
ansible multi -m file -a "dest=/tmp/test.txt group=admin mode=664 state=touch" -i ./hosts
```
The above command will create an empty file (`touch`) in /tmp/test.txt with `644` mode for group `admin`

#### Creating a directory 
<same as above, except dest=/whatever/path `state=directory`>

#### Deleting a file / Driectory
```
ansible multi -m file -a "dest=/path/to/file/or/directory state=absent" -i ./hosts
```

#### Getting info about a file (stat)
```
ansible multi -m stat -a "path=/loc/to/file" -i ./hosts
```

#### Copying files / directories (small)
```
# From host to the remote
ansible multi -m copy -a "src=/etc/hosts dest=/tmp/hosts" -i ./hosts
# From remote to host
ansible multi -m fetch -a "src=/etc/hosts dest=/tmp" -i ./hosts
```
In the above command, you can put the directory path in `src` and `dest`. 
> If you put trailing slash (`/`) for a directory, only the files from that directory will be copied to the destination
> If you use fetch, Ansible is smart enough to create (append to dest) directories with remote_ips and put files inside it

#### Synchronize (for moving bigger directories especially)
```
ansible multi -m synchronize -a "src=/path/to/src_dir dest=/path/to/dest mode=pull" -i ./hosts --limit="192.168.60.4"
```
Synchronize is basically an alias for `rsync` (with some flags) <br/>
In the above command, the `mode` can be `pull` or `push` where the localhost will work as destination or source.
> There is also an important flag `delegate_to` that I was not able to get it to run in ad-hoc mode. So we shall see that in the playbook examples.

