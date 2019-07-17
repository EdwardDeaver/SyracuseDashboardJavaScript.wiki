# SyracuseDashboardJavaScript wiki!

The core of the app is run by the 
> generateKeyResult

function. This is the breakdown. 

The structure:

`generateKeyResult(key, TargetName, mode, keyMode, combinationData, keyResultBanner, combinedPercentData)`

The variables breakdown:

* key
  * Type: String
  * Description: This is used to tell the dunction what obj and key result to use
  * Example: 'obj1kr1'

* TargetName
  * Type: String
  * Description: HTML Name attribute of the container div for the key result. 

* Mode
  * Type: int
  * Description: Mode is a switch that changes the way information is displayed in the description(left) side of a result point. 
  * Value: 1
    * Description: Target the span class "dataSectDenominator"
    * URL example: Objective 3 Key Result 1 https://edwarddeaver.github.io/SyracuseDashboardJavaScript/objective3.html
    * Image example: 
![Mode 1 ](https://doc-0g-ak-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/igkgunoi12uoni9ime8ru7p1f3l8ce15/1563328800000/18239672556214880591/*/1dG0hGb1jvNqjcjMl7gh1mWGnJKyIMUas?e=download)
  * Value: 2
    * Description: Target the span class "dataSectDenominator" and "dataSectNumerator"
    * URL example: Objective 1 Key Result 1 https://edwarddeaver.github.io/SyracuseDashboardJavaScript/objective1.html
    * Image example: ![Mode 2](https://doc-08-48-docs.googleusercontent.com/docs/securesc/g1q4sl8so2kbfq89vbvvf7ohjev3hu7o/tiqq811k61maomd065q82ni11l3u9m52/1563328800000/18239672556214880591/18239672556214880591/1TqZfFNoz6hJm0E6rbrLTw7Ulii5_1shn?e=download)
