## Inventories

Inventories are basically files that tell Ansible how it can reach the servers that you want to manage. We have been using inventory file from the beginning. The `-i` flag that we pass after the `ansible` or `ansible-playbook` command, that's the inventory file.

By default, if you don't pass the inventory file, Ansible takes the default hosts file from `/etc/ansible/hosts` and for simple purposes editing this file globally is OK but as soon as your infrastructure starts getting big with different servers requiring different configurations, it will become hard to manage the single hosts file. So as a good practice, we create a hosts file for every playbook and pass it along when we run it using `-i` flag.

A small host file could look something like this:
```
[load-bal]
haproxy1.dev  http_port=80

[database]
db1.serv.dev
db2.serv.dev

[nginx]
nginx1.dev  ansible_user=mohitsharma44  http_port=8070

[frontend-ghost]
ghost1.dev
ghost2.dev

[loadbal: vars]
ansible_ssh_user=fancy_sysadmin
foo=bar

[frontend-ghost: vars]
ansible_ssh_user=ghost
bar=baz

[infra]
load-bal
database
nginx
frontend-ghost
```

In the above example apart from the server hostnames (which should be resolvable or you can instead use ip addresses if you want), you can see that we are also passing the variable names... sometimes within a group, other times, next to the hostname (or ip) themselves.

> It's a good practice to avoid putting many variables inside static inventory files because (and from variable precedence notes) we know that these variables are less visible and gets mixed up in the architecture definition which makes the whole plug-n-play ideology unmaintainable. You can take a look at [host_vars](http://docs.ansible.com/ansible/latest/intro_inventory.html#host-variables) and [group_vars](http://docs.ansible.com/ansible/latest/intro_inventory.html#group-variables) for more info. We will cover it in more detail later as we progress.

You must've heard it bazillion times that you must have a dev/ testing environment same as your production and test things there first. In ansible, maintaining inventories is as simple as creating a directory called `inventories/prod` and `inventories/dev` copying your hosts file to `prod` and modifying the server hostnames/ ip address and putting a similar one in `dev`. Now when you want to run plays in `dev` environment, simply pass `-i dev` and similarly `-i prod` for running things in production.

### Ephemerality

It doesn't make sense to buy physical servers these days (well, for most applications, it doesn't) and neither do we have an unlimited supply of financial resources. We can solve the first problem by going to a cloud-based service provider like DigitalOcean or Amazon AWS or Google GCE but for resolving the second problem, we need to play it smart. Scale on Demand!

In today's era of cloud computing, it has become essential to add hundreds of servers on demand for a short period of time (let's say when you have lot of traffic coming to your webapp) but it doesn't make sense to keep them running in idle state when there is low traffic, so you want to be able to spin up and tear down these servers on demand... a.k.a you have to manage your ephemeral infrastructure or simply speaking, your inventory! So, how do we do that? 

For the following tests, I will be using Digital Ocean (and maybe AWS later). 
> For complete example, check the lab [/test/digitalocean1](https://github.com/Mohitsharma44/ansible-playbooks/tree/master/test/digitalocean1)

We use the python API provided by the cloud-based hosting providers (w/ Ansible) to interact with the VPS (or droplets, as they call it at Digital Ocean)

There are a few steps that you need to do before you can use DigitalOcean for spinning up your vps. 
- First, sign up for an account. You can use this [referral link](https://m.do.co/c/c29630d0b47e) for getting $10 credit + $15 credit by adding `LOWENDBOX` to your `account->billing->promo code`. That's $25 for free!
- Create an API token and copy the api key that is generated
- Put the api key in your environment file (or run export DO_API_KEY=<your_secret_api_key>)
- Install the requirements mentioned here: [/test/digitalocean1/README](https://github.com/Mohitsharma44/ansible-playbooks/tree/master/test/digitalocean1/README.md)

Check out the [playbook.yml](https://github.com/Mohitsharma44/ansible-playbooks/blob/master/test/digitalocean1/playbook.yml) file. Let's talk about the boilerplate stuff that needs to be done.
> we will use DO to refer to Digital Ocean

First things first, make sure that your ssh key exists on DO. That's the task for `host`:**`localhost`** (remember we are not running anything on a remote host right now, we need to add our ssh public key so that we can ssh into the droplets).

Next, add a droplet. The configuration for these two tasks will vary based on the cloud-hosting service provider you chose and it's better to refer to their API documentation (and Ansible documentation for well known service providers) to see the commands that they allow for provisioning.

Next, add the newly created host to our inventory! (just the ip address). Finally, you can run your plays for that / those hosts that you *dynamically* added to your inventory.

> An important thing to remember is that droplets don't really have python2 installed. Which means ansible won't be able to run any commands (that's its only dependency!) So in the `pre_tasks` we check if python executable exists in system's bin directory, if not, then we install minimal python. 

Once we are done with these steps, the following tasks, roles etc. can be run on these droplets just like the way we have been running it in the vagrant environment.

For complete introductory lab, refer [test/digitalocean1](https://github.com/Mohitsharma44/ansible-playbooks/tree/master/test/digitalocean1)