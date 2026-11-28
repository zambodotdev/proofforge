# Rule: open Firebase exposure

**Fetches:** an anonymous read request against the app's Firebase Realtime Database endpoint and Firestore documents, using the database identifiers from the app's own public client configuration.

**Finding:** the database answers anonymous reads with application data. The usual cause is starter rules left in place at launch:

```
"rules": { ".read": true, ".write": true }
```

or a Firestore equivalent granting read to anyone.

**Not a finding:** deliberately public data served under rules that scope writes and protect private collections.

**Why it matters:** the database URL is public by necessity, so public rules mean a public database. Open instances are swept for continuously by third parties; discovery is a matter of time, not luck. If real user data sat under public rules, treat it as disclosed.

**Fix shape:** authenticated, owner-scoped rules; separate public content into its own collection with read-only public rules if the app needs it.
