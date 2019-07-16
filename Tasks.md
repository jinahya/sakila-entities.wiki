## Make accessors/mutators to copy value.

### Address
#### getLocation()[B
```java
public byte[] getLocation() {
    return ofNullable(location).map(v -> copyOf(v, v.length)).orElse(null);
}
```
#### setLocation([B)V
```java
public void setAddress(final byte[] address) {
    this.address = ofNullable(location).map(v -> copyOf(v, v.length)).orElse(null);
}
```
### BaseEntity
* getLastUpdate()Ljava.util.Date;
* setLastUpdate(Ljava.util.Date;)V

### FilmActor/FilmCategory
* getLastUpdate()Ljava.util.Date;
* setLastUpdate(Ljava.util.Date;)V