---
layout: post
title: "Deploying Jekyll with Git"
date: 2015-01-24 16:15:00
categories: post
---

[Jeyll][ref-jekyll] is a simple but powerful tool for creating Web sites. It's a little different from Web application frameworks like [Django][ref-django], or any of the other frameworks available out there.[^1]. A traditional Web application framework supports dynamic content generation, meaning that the entire Web page is created on the fly when a request comes in. When a request comes in from a Web browser the Web application first needs to determine what request is being made. Then it calls the code in the application that is responsible for handling this request. The code typically first fetches some data from a data server, and then users a page template to generate the Web page content. Finally the result is returned and sent over the wire to the requesting browser. 

    > git init .
    > git init --bare site.git 

Shared respository vs. developer respository. 

    ~/git/site> git remote -v | grep push
    deploy	metajungle@metajungle.webfactional.com:~/git/metajungle.net.git (push)
    origin	/Users/b0kaj/Dropbox/git/metajungle.net.git (push)

[^1]: There are [many Web application frameworks available][ref-webframeworks], in a range of different computer languages and with different architectural styles. 

[ref-jekyll]: http://jekyllrb.com/ "Jekyll"
[ref-django]: https://www.djangoproject.com/ "Django"
[ref-webframeworks]: http://en.wikipedia.org/wiki/Comparison_of_web_application_frameworks "Comparison of web application frameworks"

