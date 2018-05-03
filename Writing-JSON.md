# Writing JSON

## Introduction

Writing JSON could not be more simple. Just chain the elements you need and there you have it.

## Creating objects

Call ```beginObject()``` to start. When the object has been written, call ```endObject()```.
For fields, you must first call ```name(<id>)```, and then ```value(<data>)```, or ```beginObject()``` or maybe ```beginArray()```, in case of complex ones.

## Creating arrays

Call ```beginArray()``` to start. When the array has been written, call ```endArray()```.
For each value, you must call ```value(<data>)```, or ```beginObject()``` or maybe ```beginArray()``` for complex ones.

## Examples

- Writing a simple object (a point), with two fields: *x* and *y*.
```Java
final StringWriter writer = new StringWriter();
final JsonWriter jsonWriter = new JsonWriter( writer );

jsonWriter.beginObject()
    .name( "x" ).value( 5 )
    .name( "y" ).value( 6 )
.endObject();
jsonWriter.close();
writer.close();
System.out.println( writer.toString() );                        // {"x":5,"y":6}
```

- Writing a composed object with two fields, *begin* and *end*, which are both points.
```Java
final StringWriter writer = new StringWriter();
final JsonWriter jsonWriter = new JsonWriter( writer );

jsonWriter.beginObject()
    .name( "begin" ).beginObject()
        .name("x").value( 5 )
        .name("y").value( 6 )
    .endObject()
    .name( "end" ).beginObject()
        .name("x").value( 11 )
        .name("y").value( 12 )
    .endObject()
.endObject();
jsonWriter.close();
writer.close();
System.out.println( writer.toString() );                        // {"begin":{"x":5,"y":6},"end":{"x":11,"y":12}}
```

