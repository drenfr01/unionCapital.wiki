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
