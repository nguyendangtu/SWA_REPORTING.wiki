## Objective
Get data from another server and generate report and show it on graph chart or generate file CSV.



## Main functions
1. Filter the data by topic name, start date time, end date time
2. Generate report by showing on chart
3. Generate report in file CSV

## Software architecture
![Overview](https://user-images.githubusercontent.com/87224782/227248449-8269b5f8-5b84-4c0e-948a-595d40882ffe.png)



## Class diagram
![Picture2](https://user-images.githubusercontent.com/118146780/227042089-2ae7108c-8f4f-4566-b4f1-4540708fc6a5.png)

## Sequence diagram
![SequenceDiagram](https://user-images.githubusercontent.com/87224782/227087262-678054f6-4782-4b42-bc1a-e703139f08cc.png)

## API Document
API document: http://10.200.9.75:8092/swagger-ui/index.html#/
![Picture1 6](https://user-images.githubusercontent.com/118146780/227049808-97541102-b454-4c71-a636-63c5541a2de0.png)

## Technology applied
#### BackEnd
* Spring boot: 2.2.7.RELEASE
* Java: 11
* Spring-cloud version: Hoxton.RELEASE
* Kafka-streams : 2.2.2
* MongoDB
#### FrontEnd
* Angular: 15
* Bootstrap 4
* Webpack
* TypeScript