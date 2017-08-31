## Installation requirements:
It is recommended to use Ubuntu 14.04.4 LTS (Trusty Tahr).

This code has been run on Ruby 2.1.

A connection to a MongoDB is required, this code has been run using MongoDB version 3.2.1.

Root folder provides a script "installation_mongodb.sh" to install and set up a local MongoDB, or you can use mongoexpress to manage the remote mongo databases.

### Dependencies:
Ruby gems used (for more details see Gemfile):
* [Sinatra](http://www.sinatrarb.com/) - Ruby framework
* [puma](http://puma.io/) - Web server
* [json](https://github.com/flori/json) - JSON specification
* [sinatra-contrib](https://github.com/sinatra/sinatra-contrib) - Sinatra extensions
* [rake](http://rake.rubyforge.org/) - Ruby build program with capabilities similar to make
* [JSON-schema](https://github.com/ruby-json-schema/json-schema) - JSON schema validator
* [jwt](https://github.com/jwt/ruby-jwt) - Json Web Token lib
* [curb](https://github.com/taf2/curb) - HTTP and REST client
* [Yard](https://github.com/lsegal/yard) - Documentation generator tool
* [mongoid-grid_fs](https://github.com/mongoid/mongoid-grid_fs) - Implementation of the MongoDB GridFS specification

## Installation

After cloning the source code from the repository, you can run son-catalogue-repos with the next command:

```sh
bundle install
```
Which will install all the gems needed to run, or if you have docker and docker-compose installed, you can run:

```sh
docker-compose up
```

If docker and docker-compose are not an option, once the gems are installed you can run the son-catalogue-repos using:

```sh
rake start
```

## Configurations
There is a set of configurations that can optionally be edited to meet certain requirements. It is important to note that modifying default settings may change the component behavior.

### Environment

SONATA Catalogue and Repositories is set to work in `production` mode by default. However, it can be set to development mode if developers need to test and play with the code. This setting can be modified in `son-catalogue-repos/main.rb`, where:
```
# Set environment
ENV['RACK_ENV'] ||= 'production'
```

### Component settings

The main configuration settings can be found `son-catalogue-repos/config/config.yml`. This file contains the component required informantion such the service name, environment, server port and address. It is set by default as:
```
---
servicename: son-catalogue-repository
environment: production
address: 0.0.0.0
port: 4011
```

### Authentication and authorization

SONATA Catalogue and Repositories can be authenticated inside the Service Platform as two different micro-services. The component can be configured to register itself  

### MongoDB settings

The MongoDB database configuration settings can be found in `son-catalogue-repos/config/monogid.yml`. This YAML file contains three different environment configurations: development, production and test. More can be added. This sets the database name and address. If you want to change the database location, `hosts` must be set properly, i.e.:
```
production:
  sessions:
    default:
      database: son-catalogue-repository
      hosts:
      - localhost:27017
```

