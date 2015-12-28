---
layout: page
title: Notes
permalink: /notes/
---

## Git Solutions

Create a branch: 

    $ git checkout -b [branch]

Push local branch to remote and track it: 

    $ git push -u origin [branch] 

Delete local branch:

    $ git branch -D [branch]

Delete remote branch: 

    $ git push origin --delete [branch]

Create and push an annotated tag: 

    $ git tag -a v1.0.0 -m 'version 1.0.0'
    $ git push origin v1.0.0 

Remove a file from the index without deleting it from the working tree: 

    $ git rm --cached [file]

## Python

Create virtual environment with Python3: 

    $ mkvirtualenv -p python3 my-virtualenv

## Docker 

Setup Docker configuration variables: 

    $ eval "$(docker-machine env default)"

## Nginx 

Stop and start Nginx on Mac OS X (installed via `brew`): 

    $ sudo nginx -s stop 
    $ sudo nginx 

## Unix commands

Create a directory hierarchy:

    $ mkdir -p project/{documents/{admin,reports},design,slides}

Find files recursively and execute a command on each file:

    $ find . -name "*.pyc" -exec git rm -f {} \;

## Useful Postgres meta-commands

In the [Postgres][ref-postgresql] prompt, started using the `psql` command, there are several meta-commands available that can be convenient to know and use. Below are a few of them. 
<!--more-->

<table class="pure-table">
    <thead>
        <tr>
            <th>Command</th>
            <th>Comment</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td><code>\connect database</code> or <code>\c database</code></td>
            <td>Connect to the given database</td>
        </tr>
        <tr>
            <td><code>\list</code> or <code>\l</code></td>
            <td>Lists all databases</td>
        </tr>
        <tr>
            <td><code>\d</code></td>
            <td>Lists relations (tables) in the active database</td>
        </tr>
        <tr>
            <td><code>\d+ table</code></td>
            <td>Describes the structure of the table</td>
        </tr>
        <tr>
            <td><code>\du</code></td>
            <td>Lists all available roles</td>
        </tr>
        <tr>
            <td><code>\q</code></td>
            <td>Quit</td>
        </tr>
    </tbody>
</table>

[ref-postgresql]: http://www.postgresql.org/ "PostgreSQL"
