## Deploying to Modulus

    $ cd <project>/meteor
    $ pull-code
    $ modulus deploy
    Please choose which project to use:
      1) Union Capital QA
      2) UnionCapital
    [?] project 1
    $ cat private/<env>-settings.json # Then paste this into the modulus admin

Check site availability, potentially `$ modulus logs`

## Bootstrapping users

* Sign up as a normal user
* `mongo proximus.modulusmongo.net:27017/dAxiro2j -u <user> -p <pass>`
* `db.users.find({"profile.firstName": 'Tyler'}).pretty()` Then grab the user id you want
* `db.users.update({_id: "<USERID>"}, {$set: {roles: ['admin']}})`
* navigate to /admin, for the first person it allows you to "Claim Admin", not sure how we will do any more

## Backing Up Prod Database to QA  
* Backup the database from Prod to your local machine: mongodump -h proximus.modulusmongo.net -u user -p pass --authenticationDatabase dbId --db dbId
* Name the backup something other than generic "dump" to prevent mistakes
* Drop the QA database using the dropDatabase command (I believe you just run that command by itself when you're on the appropriate database). This is because mongorestore doesn't do deletes or updates.
* Restore the database from your local to QA:
mongorestore -h proximus.modulusmongo.net -u user -p pass
  --authenticationDatabase dbId --db dbId path/to/dump
