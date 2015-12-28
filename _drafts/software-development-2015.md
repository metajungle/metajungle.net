---
layout: post
title: Software Development (2015) 
date: 2015-12-28 22:00:00
categories: post
---

The past 12 months or so have been intersting for me from a technology perspective. I've been trying to balance learning and introducing new technologies into my software stacks for production systems, while staying conservative enough to not introduce too many complexities and minimizing day-to-day operational issues. 

Some of the tools are not necessarily bleeding edge, but that is also the point. As documented in [Scaling Pinterest][ref-scaling-pinterest], via [Marco.org][ref-marco-high-scalability], choices should often fall on well known, liked, battle-tested, and performant tools. There is a good case to be made to be 3-5 years behind the first iterations of some tools or frameworks, especially if they are to be used in production systems with requirements on stability and uptime. 

## Ansible 

[Ansible][ref-ansible] is a powerful software orchestration and management platform. Ansible can be used to issue commands on machines (local or remote, physical or VMs) over SSH. This can be used to actually execute commands on the target machines to have actions take place, or to simply put the machines in a state for future work, that is, configuration. I should emphasize the *plural* in the word "machines". The more machines you have to manage, the more you get out of Ansible. 

There are a relatively few number of core concepts that need to be understood in order to be proficient using Ansible.[^1] Once this is accomplished, a great deal of power is suddenly at your fingertips. 

I use Ansible to setup all new clouds VMs that I create with a consistent configuration. Via the powerful "roles" concept, I can easily configure machines for particular purposes, for example, [MySQL][ref-mysql] servers, [Redis][ref-redis] instances, [Tomcat][ref-tomcat] containers, and *lots* of other things. I've used Ansible for complex deployments of service-oriented applications for production. Right now, I use Ansible on a daily basis. 

*Ad-hoc Commands*. One of the simplest task is to issue single "ad-hoc" commands against a host or a set of hosts. However, this can be extremely useful, and often powerful. I often use it to restart a service (Tomcat) or check some state (running processes). This command stoppes all Tomcat servers in the "dev" inventory: 

    $ ansible -i dev tomcat-servers -s -m "service" -a "name=tomcat7 state=stopped"

I once had a rogue Java process running on one of 20+ VMs that I had launched. At least, that's what I suspected. That's a lot of VMs to investigate. So, instead I simply issued the following Ansible command: 

    $ ansible -i dev all -m "shell" -a "ps aux | grep java"

The output quickly told me where the process was running so I could stop it. 

A [best practice][ref-ansible-best-practices] suggestion is to define your entire infrastructure in a master `site.yml` playbook. This is not only useful for deploying everything in a new environment, but this playbook can also be used in every single play to perform very specific actions using the powerful concepts of *tags* and *host limits*.[^2] A command like this could configure and deploy all Tomcat applications: 

    $ ansible-playbook -i prod site.yml --limit tomcat-servers

Combining host limits with tags can narrow down the tasks executed even further, for example to only re-deploy the Tomcat applications (without necessarily configuring everything). That could look something like that: 

    $ ansible-playbook -i prod site.yml --limit tomcat-servers -t "tomcat-war"

These examples show how you can *cross-cut* your infrastructure playbooks to perform very specific tasks, against a limited set of hosts. 

Software will always need to be deployed on some hosts that need to be configured, and other infrastructure (for example, databases) needs to be put in place. So, I expect to be using Ansible for a long time. 

## Docker 

[Docker][ref-docker] is a virtualization technique leveraging capabilities of the Linux kernel to run processes in independent containers. Containers can be seen as a lightweight virtual machines, providing similar kind of isolation and resource (memory, CPU, I/O, network) controls. 

Process isolation and sandboxing is certainly a core feature of containers, but from a practical day-to-day perspective, far more important (to me) are two tangible benefits of containerizing your applications:

1. Dependency management 
2. Application interface 

By *dependency management* I mean in the same was you would use [Python virtual environments][ref-python-virtualenvs] to manage dependencies for a particular application. Often a developer will have all application dependencies correctly configured in their environment, but will forget to document or update the setup scripts to install the dependencies when installed in a fresh environment. This has the obvious downsides of breaking deployments and delay integration. If applications are shared and delivered as containers, these issues can often be avoided. 

Providing a consistent *application interface* to start and stop applications can greatly simplify deployments, and application lifecycle mangement (e.g. restarts) Recently I've been responsible for complex deployments where there are applications and services written and deployed as [Grails][ref-grails] applications, Python web services, Java command-line interfaces, Python scripts, shell scripts. No single application interface is particularly difficult by itself, but taken all together it gets somewhat unwieldy. How do you start and stop 8 diffrent Java CLI programs running on different VMs? How do you shutdown only a subset of the processes on a subset of VMs? How to you easily restart two Python web services and a Java process that are coordinating their activities? 

With containers and Docker, the starting of applications is described in the relevant [Dockerfile][ref-docker-dockerfile]. Once the Docker images are created (and published on [Docker Hub][ref-docker-hub]), the lifecycle management of the applications is identical regardless of the underlying application or service implementation details (including choice of languages or frameworks). Containers can be started, restarted and stopped. That is a huge benefit. And how do you manage the containeres across your deployment infrastructure? With [Ansible](#ansible) of course. 

## Redis 

[Redis][ref-redis] is a multi-purpose in-memory *data structure store*. Data can be persisted to disk and Redis can be used as a database, but I've never used it like that. I've used it as a key-value cache, and as a message broker. One of the benefits of Redis is that it is general-purpose, allowing the same technology to be used in different scenarios. So, if I need a cache for any service, I will just use Redis. 

As I mentioned, I've also used Redis as part of a message system, more specifically for task processing using queues. A queue is simply an ordered list with first-in-first-out (FIFO) characteristics. Push tasks onto one side of the queue, and take tasks out from the other side. [JSON][ref-json] makes it easy to store complex task descriptions in the queue. 

There are also other uses for Redis that would be interesting to explore in the future, including sorted sets for statistics applications. For example, consider the following commands to track the occurrence of terms (in some data source): 

    127.0.0.1:6379> ZINCRBY myzset 1 "my-word"
    "1"
    127.0.0.1:6379> ZRANGE myzset 0 -1 WITHSCORES
    1) "my-word"
    2) "1"
    127.0.0.1:6379> ZINCRBY myzset 2 "my-word"
    "3"
    127.0.0.1:6379> ZRANGE myzset 0 -1 WITHSCORES
    1) "my-word"
    2) "3"

These statistics can be stored ephemerally in Redis, and then queried and later stored in a [OLAP][ref-olap] system. I'm sure there are other interesting things where Redis would be a good fit. 

## Cloud 

I've created VMs before in various settings, but this year I really started to make heavy use of cloud infrastructures, mainly centered around [OpenStack][ref-openstack]. I don't know the in and outs of OpenStack, but I've become familiar with the [OpenStack Horizon Dashboard interface][ref-openstack-horizon], which is serviceable. I'm a *user* of cloud infrastructure, but it's still useful to know some basics of how OpenStack works, and in particular how to use the compute capabilities provided by [Nova][ref-openstack-nova]. For instance, there is a [command-line interface to Nova][ref-openstack-cli] for managing compute instances (VMs) that I've found useful when setting up infrastructures. 

As a cloud *user*, the important part is how to manage and organize a large set of resources, and for that [Ansible](#ansible) has been the key for me. Next I want to explore the specifics of [Amazon's EC2][ref-amazon-ec2], but again, the details are not so important because I will be using Ansible there too. 

## Python 

I've played with [Python][ref-python] for many years, and I really like it. To me, it's an elegant language and it's easy to get things done using it. There is no shortage of 3rd party modules (libraries) and frameworks, and documentation is usually pretty good. The sooner you move to Python 3 the better probably (because [there will be no Python 2.8][ref-python-2.8]). 

Of course make sure you use [virtual environments][ref-python-virtualenvs], to keep your dependencies organized. In fact, that's how I install the [Ansible CLI](#ansible), and the [OpenStack CLI](#cloud) set of tools like the Nova client. 

What I've used Python for a lot lately is writing simple system management and monitoring scripts. For example to ensure that all deployed web services are running and responding to simple HTTP requests. Another example is to ensure that task queues in [Redis](#redis) are not growing faster than they can be processed for an extended period of time. Yet another example is a script to organize service-specific documentation files before building the full application documentation webpage. Python makes it easy to write well organized and maintainable code.[^3] Furthermore, the script dependencies are documented in [requirements files][ref-python-requirements] so that they can easily be installed in a new virtual environment, or in a [Docker image](#docker), which is of course how the Python scripts are deployed. 

This brings things around: *I've really enjoyed writing [containerized](#docker) Python 3 scripts for monitoring processing queue stored in [Redis](#redis) (and other tasks) that have been deployed on an [OpenStack cloud](#cloud) using [Ansible](#ansible)*. 

## (Extra) 

[Git][ref-git] is of course great for source code management and versioning. I wanted to mention [Jekyll][ref-jekyll] again and what a great choice it is for information-centric websites. Since writing [Deploying Jekyll with Git](http://metajungle.net/2015/01/git-deployment/), I've used Jekyll for organizing the documentation for a large-scale application, which has worked out really well. Webpages in Jekyll are written in [Markdown][ref-markdown], which is how I also write this blog. Writing in Markdown keeps your content in a simple format without locking it to a proprietary format, while making it easy to publish to the Web. [Mac OS X][ref-osx] is an excellent platform for developers. It's a modern operating system with great application support, while also providing access to all the greatest Linux-based tools from the command-line, often installable via [Homebrew][ref-homebrew]. I write a lot of code in [TextMate 2][ref-textmate], use [LaunchBar 6][ref-launchbar] for clipboard management, and [TextExpander 5][ref-textexpander] for improved writing efficiency. 

[^1]: Some of these tasks include [inventories and hosts][ref-ansible-inventories], [playbooks and tasks][ref-ansible-playbooks], [variables][ref-ansible-variables], [roles][ref-ansible-roles] and [modules][ref-ansible-modules]. 

[^2]: Of course the `site.yml` playbook is only a set of includes of more specific playbooks, which can also be run separately. 

[^3]: Although of course it requires some diligence on the part of the programmer. 

[ref-scaling-pinterest]: http://highscalability.com/blog/2013/4/15/scaling-pinterest-from-0-to-10s-of-billions-of-page-views-a.html "Scaling Pinterest"
[ref-marco-high-scalability]: https://marco.org/2013/04/20/scaling-pinterest "High Scalability: Scaling Pinterest – Marco.org"
[ref-ansible]: http://www.ansible.com/ "Ansible"
[ref-ansible-inventories]: http://docs.ansible.com/ansible/intro_inventory.html "Ansible Inventory"
[ref-ansible-playbooks]: http://docs.ansible.com/ansible/playbooks.html "Ansible Playbooks"
[ref-ansible-variables]: http://docs.ansible.com/ansible/playbooks_variables.html "Ansible Variables"
[ref-ansible-roles]: http://docs.ansible.com/ansible/playbooks_roles.html "Ansible Roles"
[ref-ansible-modules]: http://docs.ansible.com/ansible/modules.html "Ansible Modules"
[ref-ansible-best-practices]: http://docs.ansible.com/ansible/playbooks_best_practices.html "Ansible Best Practices"
[ref-docker]: https://www.docker.com/ "Docker"
[ref-docker-hub]: https://hub.docker.com/ "Docker Hub" 
[ref-docker-dockerfile]: https://docs.docker.com/engine/reference/builder/ "Dockerfile reference"
[ref-openstack]: http://www.openstack.org/ "OpenStack"
[ref-openstack-horizon]: http://docs.openstack.org/developer/horizon/ "OpenStack Horizon" 
[ref-openstack-cli]: http://docs.openstack.org/cli-reference/content/ "OpenStack Command-Line Interface Reference"
[ref-openstack-nova]: http://docs.openstack.org/developer/nova/ "OpenStack Nova"
[ref-amazon-ec2]: https://aws.amazon.com/ec2/ "Amazon EC2" 
[ref-python]: https://www.python.org/ "Python" 
[ref-python-2.8]: https://www.python.org/dev/peps/pep-0404/ "PEP 0404 -- Python 2.8 Un-release Schedule"
[ref-python-requirements]: https://pip.readthedocs.org/en/1.1/requirements.html "Requirements files"
[ref-jekyll]: https://jekyllrb.com/ "Jekyll"
[ref-mysql]: https://www.mysql.com "MySQL"
[ref-redis]: http://redis.io "Redis"
[ref-tomcat]: https://tomcat.apache.org "Apache Tomcat"
[ref-python-virtualenvs]: http://docs.python-guide.org/en/latest/dev/virtualenvs/ "Virtual Environments"
[ref-grails]: https://grails.org "Grails"
[ref-json]: http://www.json.org "JSON"
[ref-olap]: https://en.wikipedia.org/wiki/Online_analytical_processing "Online Analytical Processing"
[ref-git]: https://git-scm.com "Git"
[ref-sass]: http://sass-lang.com "Sass: Syntactically Awesome Style Sheets" 
[ref-markdown]: https://daringfireball.net/projects/markdown/ "Markdown"
[ref-osx]: http://www.apple.com/osx/ "OS X"
[ref-homebrew]: http://brew.sh "Homebrew"
[ref-textmate]: https://macromates.com "TextMate 2"
[ref-launchbar]: https://www.obdev.at/products/launchbar/index.html "LaunchBar 6"
[ref-textexpander]: https://smilesoftware.com/textexpander "TextExpander"
