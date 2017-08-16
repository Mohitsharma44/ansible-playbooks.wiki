### include
If you saw the [test/vagrant3](https://github.com/Mohitsharma44/ansible-playbooks/tree/master/test/vagrant3), you'll agree that it definitely looks horribly ugly. Just like when developers write multiple files and then include them in a single main file to keep the main executable file as decluttered and as clean as possible, we can also break down our tasks into multiple files and then `include` them in the main `playbook.yml` (or whatever you call your main playbook) file.

Check the example [test/vagrant4](https://github.com/Mohitsharma44/ansible-playbooks/tree/master/test/vagrant4) where we take the same code from vagrant3 and instead of putting all our tasks in a single `playbook.yml` file, we logically break down our `playbook.yml` into:
- `setup-host.yml` -- containing tasks related to creating user and installing any system-related package
- `install-node.yml` -- containing tasks related to installing `nvm` and `node` and symlinking them to system's bin
- `install-ghost.yml` -- containing tasks related to installing ghost dependencies and then ghost
- `install-nginx.yml` -- containing tasks related to installing nginx, setting up configuration and restarting using handler
- `nginx_handlers.yml` -- containing task to restart nginx
- `vars.yml` -- for variables
- `ghostblog.conf.j2` -- template for nginx to reverse proxy the requests on port 80 to 2368.

and put these in a directory called `tasks`, `handlers`, `vars` and `templates` respectively

Now, in our main playbook, `playbook.yml` file, we simply include all these files in whatever logical sequence we want. All we have to do is provide the path to the yml files inside the `tasks` and `handlers`

### tags:
Now that we have broken down the tasks in the monolithic playbook into a bunch of multiple tasks, what if you want to run only a particular task or a particular set of tasks? Like just install node? Probably on some other machine? 

To be able to do this, you can `tag` your tasks... and then from the command line, when you run `ansible-playbook playbook.yml -i ./hosts` you can pass the flag `--tags <tag1> <tag2> ...` and the ansible will only run those tasks (or set of tasks in our case)

So finally your playbook's structure should look something like this:
```
- hosts: all
  vars:
    variables/vars.yml

  handlers:
    handlers/nginx_restart.yml

  pre_tasks:
    ...
    ...

  tasks:
    - include: tasks/setup_host.yml
    - include: tasks/install-node.yml
    ...
    ...

  post_tasks:
    ...
    ...

```
Doesn't this look much better than a single, ugly, huge file? Of course, this way you have to manage multiple files but at the same time, you gain the power of modularity and *task-reuse*!

For complete example check the differences between [test/vagrant3](https://github.com/Mohitsharma44/ansible-playbooks/tree/master/test/vagrant3) and [test/vagrant4](https://github.com/Mohitsharma44/ansible-playbooks/tree/master/test/vagrant4)