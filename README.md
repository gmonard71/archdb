# archdb

archdb is a python CLI to manage (small) cluster infrastructure.

## Features

- store the infrastructure information as a yaml file
- extract information as yaml data or simple text
- compatible with git, you can *push*, *pull*, *diff*, or *commit* your infrastructure change to a repository
- has notions of *clusters*, *partitions*, *nodes*, *switches*, IP addresses, etc.
- allows for tagging
- provides arbitrary node field properties (dict `key: value`)

## Installation

Just add `archdb` to your PATH.

Recommendation: to enjoy the git features, place the `archdb` script in a directory controlled by git.
By default, the infrastructure database file will be placed in that location.
