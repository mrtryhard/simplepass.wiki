Here is the normal flow to use the labels.   
  
### Question
Put the question label. 

### Bug reporting
1. Report without label. 
2. Triage by devs. 
  1. `duplicate` will show with a comment redirecting to original issue. 
  2. `wontfix` will appear with an explanation as comment. 
  3. `bug` will appear if devs are going to fix it. 
3. Fixing
4. Once fixed, label `to-review` should be added. The commits should be linked. Otherwise dev must put in comment the commit #. 
5. Once it's passed some small review, its `to-review` label gets changed to `ready`. 
6. When a new release is prepared and once the code has been merged, the label `ready` gets removed and the issue gets closed. 

### New feature / enhancement 
Feature: something that doesn't yet exists in `simplepass`.   
Enhancement: something that exists, but could add some cool stuff to it (e.g. `-h` existed, adding `-h [command name]` is an enhancement).   

1. Report with label 
2. Development
3. Label `to-review` is added once the enhancement is ready. 
4. Once it passed review, its label becomes `ready`. 
5. Once merged and release is rolled, the issue gets closed, its label `ready` removed. 