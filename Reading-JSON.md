# Reading JSON

## Introduction

The beginning and end of objects and arrays is parsed using `beginObject()`, `endObject()` and `beginArray()` and `endArray()`.
The main idea once inside and object is to loop while ```hasNext()``` returns **true**, reading the next name and then the value. When a complex object is being read, instead of reading a plain value you should read another beginning of object or beginning of array.

## Reading objects
Call beginObject() to start. Then loop while `hasNext()` returns **true**, reading the next name by means of `nextName()`. Its value can be read by using `nextString()`, `nextBoolean()`, `nextInt()` or `nextFloat()`. The method `nextString()` can return **null** instead of a valid string. The method `nextNull()` reads a **null** in case you know there is a **null** ahead.

## Reading arrays
Call beginArray() to start. When the array has been written, call endArray(). For each value, you must call value(<data>), or beginObject() or maybe beginArray() for complex ones. Then loop while `hasNext()` returns **true**, reading the next value by using `nextString()`, `nextBoolean()`, `nextInt()` or `nextFloat()`.

# Examples
- Reading a point object.
```Java
int x = -1;
int y = -1;
final String jsonObject = "{\"x\":11,\"y\":17}";
final StringReader reader = new StringReader( jsonObject );
final JsonReader jsonReader = new JsonReader( reader );

jsonReader.beginObject();
while ( jsonReader.hasNext() ) {
    final String nextName = jsonReader.nextName();

    if ( nextName.equals( "x" ) ) {
        x = jsonReader.nextInt();
    }
    else
    if ( nextName.equals( "y" ) ) {
        y = jsonReader.nextInt();
    }
}
jsonReader.endObject();
System.out.println( x );        // 11
System.out.println( y );        // 17
```

- Reading an array
```Java
final ArrayList<Integer> read_numbers = new ArrayList<>();
final StringReader reader = new StringReader( "[1, 2, 3]" );
final JsonReader jsonReader = new JsonReader( reader );

jsonReader.beginArray();
while ( jsonReader.hasNext() ) {
    read_numbers.add( jsonReader.nextInt() );
}
jsonReader.endArray();
```
