Making Changes to the server using Ansible Modules
> This assumes you have created a `hosts` file

#### Install a package using apt (replace with yum, apk, pacman etc according to your system)
```
ansible multi -s -m apt -a "name=<name_of_package> state=installed>" -i ./hosts
```
The above snippet will make sure the `<name_of_package>` is installed. If not, it will install it (along with dependencies for the `<name_of_package>`). 
The following new flags are used:
  - `-s` is `sudo` flag
  - `-m` is for the `module` name to execute
  - `-a` is for the `module` argument

#### Make sure a service is running and is enabled
```
ansible multi -s -m service -a "name=<name_of_service> state=started enabled=yes" -i ./hosts -f1
```
The above command will make sure the service has been started and is enabled. <br/>
The following new flags are used
  - `-f1` is for the number of forks. in this case, `1` means executing the command sequentially instead of parallel(y)

#### [Ex: ]Sync server clock with NTP servers
```
# Stop the service
ansible multi -s -m service -a "name=ntp state=stopped enabled=false" -i ./hosts
# get time slew
ansible multi -s -a "ntpdate -q 0.ubuntu.pool.ntp.org" -i ./hosts
# start ntp service
ansible multi -s -m service -a "name=ntp state=started enabled=yes" -i ./hosts
```

#### [Ex: ] Making changes to just one server
```
ansible -s -a "service ntp restart" --limit "192.168.60.4"
```
OR
```
ansible multi -s -m service "name=ntp state=restarted enabled=yes" -i ./hosts --limit "192.168.60.4"
```
OR instead of `multi`, you can pass the `group` that you may have in the hosts file. <br/>
The following new flags are used:
- `--limit` to limit the command to a specific host in the specified group. You can also pass wildcard (*).

#### To run operations in background
```
ansible multi -s -B 3600 -m apt -a "update_cache=yes" -i ./hosts
```
The following new flags are used:
  - B <seconds> number of seconds to let the job run

> For long running operations, you can check the status of the operation by taking note of `ansible_job_id` returned immediately by above command and then running:
`ansible multi -m async_status -a "jid=<jid_from_above>"` -i ./hosts

#### Setting up a cronjob
```
ansible multi -s -m cron -a "name='my-fancy-daily-script' hour=5 job='/path/to/fancy/script.sh' user=root" -i ./hosts
```
You can run the cronjobs at `special_time` like `reboot`, `annually`, `monthly`, `weekly`, `daily`, `hourly`

#### Removing cronjob
```
ansible multi -s -m cron -a "name='my-fancy-daily-script' state=absent" -i ./hosts
```

#### Cloning a Git Repo
```
ansible multi -m git -a "repo=git://github.com/Mohitsharma44/<som_repo>.git dest=/opt/<appname> update=yes version=HEAD" -i ./hosts
```