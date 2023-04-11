# Cockpit



# yum Modules

modules allow you to install different versions of software besides what is installed by default when running the `yum install <service>` command

You are limited to what packages are currently compatible with this new concept. Postgres, for example, may only have versions 9.6, 10, and 12 available.

Note: You cannot have two different versions of the same software installed on the same server


List what packages are available to use with module

`yum module list`


Look at different software version profiles

`yum module info postgresql`

or 

`yum module info --profile postgresql`


## Install certain module

`yum module install postgresql:9.6`

You can specify server or client like this

`yum module install postgresql:9.6/server`


The best way to install on a production system is to first enable the stream and then install like this

`yum module enable postgresql:9.6`
`yum install postgresql`