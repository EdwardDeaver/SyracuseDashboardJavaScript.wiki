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
![Mode 1 ](https://github.com/EdwardDeaver/SyracuseDashboardJavaScript/raw/master/documentation/Mode1.PNG)
  * Value: 2
    * Description: Target the span class "dataSectDenominator" and "dataSectNumerator"
    * URL example: Objective 1 Key Result 1 https://edwarddeaver.github.io/SyracuseDashboardJavaScript/objective1.html
    * Image example: ![Mode 2](https://github.com/EdwardDeaver/SyracuseDashboardJavaScript/raw/master/documentation/Mode2.PNG)
  * Value: 3
    * Description: USED FOR FINANCIAL DATA OBJ1OKR2 Target the span class "project_dollars" "authorized_dollars" "spent_dollars" "unspent_dollars"
    * URL example: Objective 1 Key Result 2 https://edwarddeaver.github.io/SyracuseDashboardJavaScript/objective1.html
    * Image example: ![Mode 3](https://github.com/EdwardDeaver/SyracuseDashboardJavaScript/raw/master/documentation/Mode3.PNG)