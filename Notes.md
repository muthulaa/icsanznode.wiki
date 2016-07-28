Welcome to the icsanznode wiki!
Guru : http://cwbuecheler.com/web/tutorials/2013/node-express-mongo/

REST Guru : http://cwbuecheler.com/web/tutorials/2014/restful-web-app-node-express-mongodb/


1) https://nodejs.org/en/ - download nodejs 
2) Install in c:]program files
3) Install CMDER
4) Open CMDER and go to c:\node 
5) set path  PATH=%PATH%;C:\Program Files\Nodejs



6) Download Mongo DB and install in C:\MongoDB
7) Create folder c:\node\nodetest1\data\
8) Goto Mondodb/bin folder and type 
mongod --dbpath c:\node\nodetest1\data\
`xz
9) Type - use nodetest1
10) Type > db.userlist.insert({"userType": "ICS Admin","firstName": "ADMIN","lastName": "ADMIN","dob": "1991-01-01","gender": "Male","address": "btm","state": "Karnataka","district": "Bangalore Urban", "mobilePhone": "9867572808","email": "ADMIN@gmail.com","usrdet": "ICS ADMIN","createdDate": "1/11/2015", "updatedDate": "1/11/2015","password": "ICS@123",  "available": "Yes","sid": "12345"})


11) Change directory to nodetest2 and type NPM start
12) in chrome open http://localhost:3000/
13) Login with ADMIN@gmail.com and password