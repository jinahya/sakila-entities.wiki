## Make accessors/mutators to copy value.

### Address
#### getLocation()[B
```java
public byte[] getLocation() {
    if (location == null) {
        return null;
    }
    return copyOf(location, location.length);
}
```
#### setLocation([B)V
```java
public void setAddress(final byte[] address) {
    this.address = ofNullable(location).map(v -> copyOf(v, v.length)).orElse(null);
}
```
### BaseEntity
#### getLastUpdate()Ljava.util.Date;
```java
public Date getLastUpdate() {
    if (lastUpdate == null) {
        return;
    }
    return new Date(lastUpdate.getTim());
}
```
#### setLastUpdate(Ljava.util.Date;)V
```java
void setLastUpdate(final Date lastUpdate) {
    this.lastUpdate = ofNullable(lastUpdate).map(v -> new Date(v.getTime())).orElse(null);
}
```
### FilmActor/FilmCategory
#### getLastUpdate()Ljava.util.Date;
#### setLastUpdate(Ljava.util.Date;)V