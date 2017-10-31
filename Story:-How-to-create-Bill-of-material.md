# How to create bill of material

Bill of material (BOM) is surely one of the most needed output of structure configuration. So how to collect all the data that are already inputed in the code and make a nice summary out of them?
In FemCad there is very useful collector of data from a particular class.

### 1. Start with model
First you define a model from which you want to collect data a make BOM. Add sufix _.Fcm_

    BomModel := SiloMainClass.Fcm

All the gblocks (active) in it are taken into account for data grabbing.

### 2. Define buckets

For collection we need some root (which is the model above) where we collect data and bucket definition. _Buckets_ are basically packages of items that are collected from the model based on particular common property.

    ItemsCollection := Fcs.Assembly.Collector{				
                        Root := BomModel,
	                BucketDefinitions := [
		            Fcs.Assembly.BucketDefinition{Name = "beams", ByClassTypeName = "SimpleBeamPartClass"},
		            Fcs.Assembly.BucketDefinition{Name = "purlins", ByClassTypeName = "PurlinAssy"},
		            Fcs.Assembly.BucketDefinition{Name = "lin", ByClassTypeName = "LinearTractionPart"},
	        	  ]

Each bucket has got Name and and how to collect data - e.g. by class type name. (**Note simple equal mark inside brackets.**)

We can define buckets...

    ByClassTypeName
    ByHasProperty

It is recommended to think about how you need to collect items and which data you need afterwards. Do you need just length of beams? Then you can probably make a bucket of lines only. Do you need the end coordinates? Then you should collect simpleBeamsParts, for example. Do you need some special property? Then you collect by that property, etc.

### 3. Items are collected

Now the data are collected and we can easily print them, e.g.:

    print ItemsCollection.Buckets[0].Items

We can also start counting them, e.g. for the second bucket...

    ItemsCollection.Buckets[1].Items.Count
