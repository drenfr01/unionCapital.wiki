**Consider this page in beta until we have done a few of these migrations (7/12/15).** 

We are using: https://github.com/percolatestudio/meteor-migrations

Migrations fall outside of the versioning the actual app, there may be releases that want migrations broken into more than one piece or releases without a migration.  Migrations should be named something like: `lowercase_emails_001.js' and live in the meteor/migrations folder.

I haven't quite decided how to handle:
* Code reversions that require a reverse migration (i.e. if we rollback the code, the new files with more migrations will be gone, therefor we are unable to run the "down" function).  My best bet so far is a new commit that reverts everything except for the migration file, and runs `Migrations.migrateTo(<number>);`
* Migrations that aren't really reversable (i.e. lowercasing emails might need a way to mark emails as added in a migration).

### Helpful:
If you see: Not migrating, control is locked

    $ meteor mongo
    > db.migrations.update({_id:"control"}, {$set:{"locked":false}});
    > exit
