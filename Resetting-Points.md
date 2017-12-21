1. Login to compose, 

2. click on backups on the left hand side. Then click Backup now. If something goes terribly wrong, restart and if needed call the support team (Duncan)

3. navigate to UCBprod / <qa or prod>. Click on teh collections tab on the left menu, scroll down to transactions, click on settings, and delete it. 

4. Open up RoboMongo, and connect to the database (qa or prod)

5. Right click on the shell on 2nd line (which should say ucbqa or ucbprod), and run the command: db.users.update({}, {$set: {"profile.points": 0}}, {multi: true})

6. Login to Galaxy, reset (stop / start) the server
