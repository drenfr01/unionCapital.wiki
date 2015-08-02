0. change QA settings back to modulus
1. delete all images older than 1 week ago in QA
Images.find({"metadata.submissionTime": {$lte: new Date("2015-07-25")}}).count()
2. ensure QA still functional
3. make that same deletion on Prod
4. ensure Prod still functional
5. backup QA database
6. restore QA database to compose
7. modify QA settings
8. upload v2.2 to QA
9. test out Amazon S3, compose database 
10. compare performance


Outstanding Issues:
- all major issues in GitHub

Wish list for v2.2:
- Closest event on geolocation (most of them were in our pilot, were oriented towards selfie location). People are still entering and creating their own. 

New Feature: 
v2.3 - have selfie events prompt based on location. 

v3.0 - trying to do engagement type things. Geographic catchment areas. Allow admins to specify which type of verification they want (enter a code, geolocation, photos, etc.)


Can I delete all images at some point this week? 
- delete all images older than 3 days old

My proposal on images moving forward -> keep them in amazon s3, but only show last weeks' in image viewer by default (can go further backward). Delete older than 1 month.


