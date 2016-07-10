_This page discuss features from version 1.1 and forward._ 
* [[Using RuleExecutorBuilder|Interfacing-into-code#basic-usage]]
  * [[Example|Interfacing-into-code#example]]
* [[Using RuleExecutor Directly|Interfacing-into-code#using-ruleexecutor-directly]]
  * [[Example|Interfacing-into-code#example-1]]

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

## Using RuleExecutor Directly
The RuleExecutorBuilder builds basic rules with the following form: `[a-zA-Z0-9]{20}`. While this does the job pretty easily, one might want to pass raw rules directly. The only way to create a custom rule with RuleExecutor is with its constructor. 

Its interface only possesses two (2) public functions:
* `isError`, which returns `true` if there was an error within the rule (not telling what). 
* `executeAll`, which returns the result from the raw rule. 

### Example 
``` 
RuleExecutor re("^a[a-z]{10}bX\w{5}[0-9a-z]{4} .{6}\."); // Impossible rule with RuleExecutorBuilder. 
std::string result = re.executeAll();
```