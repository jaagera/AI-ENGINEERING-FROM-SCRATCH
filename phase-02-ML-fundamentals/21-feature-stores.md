> A feature has one definition and two readers. Training reads its history as of each label time, and serving reads its latest value. When the two readers disagree, the model sees inputs that it never trained on.

***Four terms describe every feature row:***

1. Entity. The key that a feature describes, such as user_id or card_id.
2. Event timestamp. The time at which the value became true. A purchase count "as of day 14" has the event timestamp day 14.
3. Created timestamp. The time at which the system wrote the row. A backfill that runs today writes rows with old event timestamps and a new created timestamp.
4. TTL (time to live). The maximum age of a value. A value older than the TTL counts as missing, so the reader uses the default.
A group of features with the same entity, source, and TTL is often called a feature view.

# Point-in-time correct joins
A training row pairs a label with the feature values that existed at the label time. The point-in-time join does this for each label:

- Find the feature rows of the same entity.
- Keep the rows whose event timestamp is at or before the label timestamp.
- Take the latest of those rows.
- Drop it if the label timestamp minus its event timestamp is more than the TTL.

> A feature registry
The registry is the catalog of feature definitions. Each entry holds a name, an entity, a source, a transformation, a window, a default value, a TTL, an owner, a version, and a description.

> Two rules keep it safe:
1. Both paths read the definition from the registry. No service keeps a private copy of the transformation.
2. A change to a definition creates a new version. The old version stays, so old models keep the feature that they trained on.

# Four causes of skew
Cause	              |      Demo example
Two code paths	      |     Serving window includes day now−30, training doesn't
Stale features	      |     Training used weekly snapshots, serving computes fresh
Different defaults	  |     365 vs. −1 for "no purchase yet"
Time travel	          |     Naive join reads the newest snapshot

>> Offline vs. live (0.95 vs. 0.76)

A gap this large is the lesson's opening pattern (the demo shows 0.948 offline and 0.763 on new data). Check in this order:

- The join (time travel). Is training reading values from after the label time? Re-run with a point-in-time join and see whether offline accuracy drops. A drop is the signature of a leak, and the audit is cheap.
- Then the three skew comparisons, in sequence: online store vs. training join (is the system consistent?), fresh vs. training join (staleness?), and second code path vs. fresh compute (duplicated code and defaults?).

****FEATURE-STORES***
