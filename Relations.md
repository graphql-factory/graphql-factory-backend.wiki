Backend allows you to define nested relationships by defining a `has` and/or `belongsTo` value on on a field that contains the relationship. 

Because relationships are resolved in the `read` method of the related type, `has` relations are converted to `belongsTo` relationships in the related type

### has

The has relationship means that the field it is defined on contains a `foreignKey` value in the backend store but resolves to the full document. 

There are two types of has relationships, a `hasOne` and `hasMany`. Both are configured by adding a `has` definition to the related field

* `hasMany` relationships are automatically determined by the fields `type`. If the field type is a list, then the relation is a `hasMany`
* `hasOne` relationships are used if the field type is not a list