Commands

`
use flights
`


`
db.flightData.insertOne(  {
"departureAirport": "MUC",
"arrivalAirport": "SFO",
"aircraft": "Airbus A380",
"distance": 12000,
"intercontinental": true
})
`

`
db.flightData.find().pretty()
`

`
db.flightData.insertOne({departureAirport: "TXL", arrivalAirport: "LHR"})
`

`
db.flightData.insertOne({departureAirport: "TXL", arrivalAirport: "LHR", _id : "txl-lhr-1" })
`

CRUD Opeartions & MongoDB

```
CREATE <br/>
insertOne(data, options)<br/>
insertMany(data, options)<br/>

READ <br/>
find(filter, options)<br/>
findOne(filter, options)<br/>

UPDATE<br/>
updateOne(filter, data, options)<br/>
updateMany(filter, data, options)<br/>
replaceOne(filter, data, options)<br/>

DELETE<br/>
deleteOne(data, options)<br/>
deleteMany(data, options)<br/>
```


`db.flightData.deleteOne({departureAirport:"TXL"})`

`db.flightData.updateOne({distance: 12000},{$set:{marker: "delete"}})`

`db.flightData.updateMany({}, {$set:{marker: "toDelete"}})`

`db.flightData.deleteMany({marker:"toDelete"})`

`
db.flightData.insertMany([
  {
    "departureAirport": "MUC",
    "arrivalAirport": "SFO",
    "aircraft": "Airbus A380",
    "distance": 12000,
    "intercontinental": true
  },
  {
    "departureAirport": "LHR",
    "arrivalAirport": "TXL",
    "aircraft": "Airbus A320",
    "distance": 950,
    "intercontinental": false
  }
])
`

`db.flightData.find({name:"Max"}).pretty()`

`db.flightData.find({"intercontinental": true})`

`db.flightData.find({"distance": 12000}).pretty()`

`db.flightData.find({"distance": {$gt:10000}}).pretty()`

`db.flightData.find({"distance": {$gt:900}}).pretty()`

`db.flightData.findOne({"distance": {$gt:900}})`

`db.flightData.find().pretty()`

`db.flightData.updateOne({_id:ObjectId("5f83dc8b710dbbddf123addd")},{$set:{delayed:true}})`

`db.flightData.updateOne({_id:ObjectId("5f83dc8b710dbbddf123addd")},{delayed:true})`

`db.flightData.replaceOne({_id:ObjectId("5f83dc8b710dbbddf123addd")},{
    "departureAirport": "MUC",
    "arrivalAirport": "SFO",
    "aircraft": "Airbus A380",
    "distance": 12000,
    "intercontinental": true
  })`

`db.passengers.insertMany([
  {
    "name": "Max Schwarzmueller",
    "age": 29
  },
  {
    "name": "Manu Lorenz",
    "age": 30
  },
  {
    "name": "Chris Hayton",
    "age": 35
  },
  {
    "name": "Sandeep Kumar",
    "age": 28
  },
  {
    "name": "Maria Jones",
    "age": 30
  },
  {
    "name": "Alexandra Maier",
    "age": 27
  },
  {
    "name": "Dr. Phil Evans",
    "age": 47
  },
  {
    "name": "Sandra Brugge",
    "age": 33
  },
  {
    "name": "Elisabeth Mayr",
    "age": 29
  },
  {
    "name": "Frank Cube",
    "age": 41
  },
  {
    "name": "Karandeep Alun",
    "age": 48
  },
  {
    "name": "Michaela Drayer",
    "age": 39
  },
  {
    "name": "Bernd Hoftstadt",
    "age": 22
  },
  {
    "name": "Scott Tolib",
    "age": 44
  },
  {
    "name": "Freddy Melver",
    "age": 41
  },
  {
    "name": "Alexis Bohed",
    "age": 35
  },
  {
    "name": "Melanie Palace",
    "age": 27
  },
  {
    "name": "Armin Glutch",
    "age": 35
  },
  {
    "name": "Klaus Arber",
    "age": 53
  },
  {
    "name": "Albert Twostone",
    "age": 68
  },
  {
    "name": "Gordon Black",
    "age": 38
  }
]
)`

`db.passengers.find().pretty()`

`db.passengers.find().toArray()`

`db.passengers.find().forEach((passengerData) => {printjson(passengerData)})`

`db.passengers.find({},{name:1, _id :0}).pretty()`

`db.flightData.updateMany({},{$set:{status: {description: "on-time", lastUpdated: "1 hour ago"}}})`

`db.flightData.updateMany({},{$set:{status: {description: "on-time", lastUpdated: "1 hour ago",details:{responsible: "Kaushal Kumar"} }}})`

`db.passengers.updateOne({name: "Albert Twostone"}, {$set: {hobbies:["sports","cooking"]}})`

`db.passengers.findOne({name: "Albert Twostone"}).hobbies`

`db.passengers.find({hobbies:"sports"}).pretty()`

`db.flightData.find({"status.description":"on-time"}).pretty()`

`db.flightData.find({"status.details.responsible":"Kaushal Kumar"}).pretty()`

`db.patients.insertMany([{fistName: "Kaushal", lastName: "Kumar", age : 28, history: [{disease: "cold", treatment: 1}]},{fistName: "Kumar", lastName: "Kaushal", age : 29, history: [{disease: "fever", treatment: 0}]},{fistName: "Professor", lastName: "Pandit", age : 30, history: [{disease: "typhoid", treatment: 2}]}])`

`db.patients.updateOne({fistName:"Professor"}, {$set:{lastName: "Kumar", age:27, history:[{disease: "very sad", treatment: 64}]}})`

`db.patients.find({age:{$gt:27}}).pretty()`

`db.patients.deleteMany({"history.disease":"cold"})`