

```java
public class ReaderGroup {
    String name;

    /*
       Internally kept for tracking the segments from the subscribed streams
       Enhancement: For new scaling segments, there should be either a backend or a public method call to update(When predecessor segments are removed, add the successor).
    */
    List<SegmentRange> all;
    
    @Getter
    List<SegmentRange> unassigned;

    /*
       Get all the unassigned segments from the subscribed streams,
       update the segment ranges in the implementation
    */
    void subscribe(List<Stream> streams);
    void subscribe(List<Stream, StreamCut, StreamCut> streamWithCuts);

    void addReader(SegmentEventReader reader);
}
```

```java
public class SegmentEventReader {

    /*
       Internally kept to record the byte offset of each assigned segment for the read progress

       Enhancement: To fix the Spark connector rate-limiting problem, we may also need to support the offset that is not an event boundary 
    */
    Map<SegmentRange, long> offsetMap;

    /*
       Assign one or more segments to the reader
       Add these SegmentRanges into the map as well.

       Maybe throw exception when slices has already assigned in readers in the same group.
    */
    void assign(List<SegmentRange> slices);

    /*
       Read events for all assigned segments, read a reasonable amount of data out in order async and meanwhile update offsetMap
       EventRead needs to contain the segment and offset information for the caller to make up its own offsetMap.

       @return events with Segment and offset in order
    */
    Iterator<EventRead> readNextEvents();

    void close();
}

```