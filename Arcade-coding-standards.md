## Functions

### Declaration
All functions must be declared above the line calling them.  Preference is to declare these under the user variable section

### Returning Values
If a function is to return more than one value, return it as a dictionary instead of a list.  This create a data class like structure and increases the read-ability of the code

```
function test(){
  return ['bannana','yellow']
}
//to
function test(){
  return dictionary('type','bannana','color','yellow')
}
```
## Variables

### User Modified
It is best practice to list all variables that a user will change at the top of the script.  There are cases that this is hard as some arcade functions require string literals

### Names
Should be lower case with an _ separating word

### Accessing an attribute of a feature
You can access an attribute using feat["attribute"] or feat.attribute.  Preference is to use the feat.attribute style when the string is a literal, and feat[variable] when a variable is used

## Arcade Functions

### Count 
Count is an expensive function when called on a FeatureSet.  If you are going to loop over a featureset, do not call Count on that FeatureSet first to check if there are records, just loop over the FeatureSet and handle the scenario when there are no records

```
var test_fs = FeatureSetByName($datastore, "test", "ObjectID")
var rec_count = Count(fs);
if (rec_count == 0)
{
  return
}
var all_oids = []
for (var feat in test_fs)
{
  Push(all_oids, feat.objectid)
}

```

to

```
var test_fs = FeatureSetByName($datastore, "test", "ObjectID")
var all_oids = []
for (var feat in test_fs)
{
  Push(all_oids, feat.objectid)
}
// Count in this case is on an array and does not trigger a database query
if (count(all_oids) == 0){
  return
}
```