_This page discuss features from version 1.1 and forward._ 
* [[Using RuleExecutorBuilder|Interfacing-into-code#basic-usage]]
  * [[Example|Interfacing-into-code#example]]


## Using RuleExecutorBuilder 
Using RuleExecutorBuilder you will be able to easily use simplepass within your app, if you need to. 
The RuleExecutorBuilder exposes an easy to use interface, with several kind of methods, which all support chaining with the exception of getExecutor which returns the RuleExecutor.
* `add*` methods, which allows a set of characters within the rules. 
* `remove*` methods, which disallows a set of characters within the rules. 
* `fromRule`, which **overrides** anything that was set before. 
* `clearRule`, which removes the rule set from fromRule and therefore uses previously set sets.
* `clear`, which resets everything to default value, which means nothing is allowed.
* `setLength`, which sets the length of the password (disregarded by `fromRule`).
* `getExecutor`, which return a RuleExecutor object. You then only need to call `RuleExecutor.executeAll()`.

### Example
```
RuleExecutorBuilder reb;
reb.addAscii().addDigits().addSpecials();   // Allows chaining.
std::string result = reb.getExecutor().executeAll();
```