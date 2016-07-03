_This page discuss features from version 1.1 and forward._ 
* [[Basic usage|Rules#basic-usage]]
* [[Generating from a range with RangeRule|Rules#generating-from-a-range-with-rangerule]]
* [[Repeat a rule with the QuantityRule|Rules#repeat-a-rule-with-the-quantityrule]]
* [[Simpler rules with SlashRules|Rules#simpler-rules-with-slashrule]]
* [[Exclude characters with the exclusion token|Rules#exclude-characters-with-the-exclusion-token]]
  * [[Basic usage|Rules#basic-usage-1]]
  * [[Usage within ranges|Rules#usage-within-range]]
  * [[Combination with SlashRule |Rules#combination-with-slashrule]]

# How to build a rule 
A rule is a simpler regular expression. Some regex features are included, some not. Think of it this way: I want to generate something, not parse something.  
  
## Basic usage 
`./simplepass -r "abcbc{4}"`  
The above line will generate `abcbcccc`. 
  
## Generating from a range with RangeRule 
Just like regular expressions, you can narrow to a range.  
`./simplepass -r "[a-z]"`  
The above line will select a random character from a to z inclusively.  
  
You can expand that range with further instruction:  
`./simplepass -r "[a-zA-Z]"`  
The above will now include upper cases. 
  
Note that the following line:  
`./simplepass -r "[azHG]"`  
will select either `a`, `z`, `H` or `G`.  
  
This will work with numbers as well.  
`./simplepass -r "[0-9]"`  
Note that you can combine with letters, as well.

## Repeat a rule with the QuantityRule
By default, `simplepass` will repeat only once the rule specified. You can, however, specify a number of repetition. 
  
The following line:  
`./simplepass -r "[a-z]{10}"`  
Will generate a password composed of `10` characters within the specified `a-z` range.  

You can also specify a range of quantity:  
`./simplepass -r "[a-z]{10,20}"`  
The above line will generate a string composed between `10` up to `20` characters inclusively within the `a-z` range.

## Simpler rules with SlashRule
Just like regular expressions, you can use what `simplepass` knows as `SlashRule`. Here's a list of available slash rules and how they translate as ranges:  
* `\.` translates into `[ -~]` which is basically all characters available in your ASCII set. 
* `\d` translates into `[0-9]` which is all digit.
* `\D` translates into `[^0-9]` or `^[0-9]` which means "anything but digits". 
* `\w` translates into `[a-zA-Z]` or "anything that is not a digit or a special character". 
* `\W` translates into `[^a-zA-Z]` or `^[a-zA-Z]` which means "either digits or special chars". 
* `\s` translates into `[ ]` or ` ` which is a space.
* `\S` translates into `[^ ]` or `^[ ]` which means anything but a space. 

## Exclude characters with the exclusion token
You can exclude a character or range with the `^` token. 

### Basic usage 
`./simplepass -r "a^bc"`  
Will produce an output similar to: a`any character but b`c. 

### Usage within ranges 
`./simplepass -r "[^a-zA-Z]"`  
The above line will exclude the whole a-zA-Z rule. This equivalent of: 
`./simplepass -r "^[a-zA-Z]"`  
  
### Combination with SlashRule 
You can theorically combine with SlashRule like this: 
`./simplepass -r "^\w"`  
Which is equivalent to:  
`./simplepass -r "\W"`  
  
The later form is encouraged, because it is a bit faster to parse for `simplepass`. 
