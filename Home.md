# Modulator
____

## Contept
____
Modulator was created to make it more easy to create highly modulable REST APIs, with integrated ORM (database agnostic) in CoffeeScript.

### Config

First of all, the config process is absolutly optional.  
If you don't give Modulator a config, it will assume you want to use SqlMem DB system, with no persistance at all. Usefull for heavy tests periods.

If you prefere to use a persistant system, here is the procedure :

    Modulator = require 'Modulator'
    
    Modulator.Config
      dbType: 'Mongo'       # You can select 'SqlMem' to use inRAM Document (no persistant data, used    to test) or 'Mongo' or 'Mysql'
      dbAuth:
        host: 'localhost'
        database: 'test'
        port: 27017       # Can be ignored, default values taken
        user: 'test'      # For Mongo and SqlMem, these fields are optionals
        pass: 'test'      #

The module provide 2 main Objects :

    Modulator.Resource
    Modulator.Route

### Resources

A `Resource` is a class permitting to retrive and save a model from a DB.

Here is an exemple of creating a `Resource`

    PlayerResource = Modulator.Resource 'PlayerResource'
    PlayerResource.Init()
    # /!\ Never forget to call Init() /!\ #

#### Class methods

Each `Resource` provides some 'Class methods' to manage the specific model in db :

    PlayerResource.Fetch(id, done)
    PlayerResource.FetchBy(field, value, done)
    PlayerResource.List(id, done)
    PlayerResource.ListBy(field, value, done)
    PlayerResource.Deserialize(blob, done)

The `Fetch` method take an id and return a `PlayerResource` intance to `done` callback :

    PlayerResource.Fetch 1, (err, player) ->
      return console.error err if err?

      [...] # Do something with player

You can also call `FetchBy` method to give a specific field to retrive.  
It can be unique, or the first occurence in DB will return.

You can list every models from this `Resource` thanks to `List` :

    PlayerResource.List (err, players) ->
      return console.error err if err?

      [...] # players is an array of player instance

Like `Fetch`, you can `ListBy` a specific field.

The `Deserialize` method allow to get an instance of a given `Resource`.  
Never use `new` operator directly on a `Resource`, else you might bypass the relationning system.  
`Deserialize` method used to make pre-processing work (like fetching related models) before instantiation.

A player instance has some methods :

    player.Save(done)
        Used to save the model in DB. The callback take 2 arguments : (err, instance) ->

    player.Delete(done)
        Used to delete the model from the DB. The callback take 1 argument : (err) ->

    player.Serialize()
        Used to get every object properties, and return it in a new object.
        Generaly used to get what to be saved in DB.

    player.ToJSON()
        By default, it calls Serialize().
        Generaly used to get what to send to client.



