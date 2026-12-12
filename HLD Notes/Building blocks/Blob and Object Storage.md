
## S3 semantics

- object storage internals
- multipart uploads
- lifecycle policies
- S3 vs. GCS vs. MinIO vs a filesystem

Object storage is a flat, HTTP-addressable key-value store for opaque blobs.
S3 holds over 500 trillion objects and servers 200+ million requests per second

Filesystem organizes data into a tree of directories and inodes.  A block device gives you raw numbered sectors. Object storage does neither.

## Bucket, Key and Object

Objects are **immutable** from the client's perspective. To change one byte of a 1 GB video, you PUT the entire 1 GB back (a single S3 object can be up to 48.8 TiB via multipart upload).

S3 promise eleven nines of durability without storing three full copies of every object ? - The answer is Reed-solomon erasure coding

**Durability** is the probability your object still exists after a year. **Availability** is the probability you can read it right now.

S3 Standard Durability - 11 9s
S3 Standard Availability - 4 9s

## Storage classes

| Class            | $/GB-month | Retrieval        | Min duration | Use case |
| ---------------- | ---------- | ---------------- | ------------ | ------------------------------- |
| Express One Zone | $0.160     | ~1 ms            | None         | ML scratch, ephemeral cache |
| Standard         | $0.023     | Instant          | None         | Default for active data |
| Standard-IA      | $0.0125    | Instant + fee    | 30 days      | Backups accessed monthly |
| Glacier Instant  | $0.004     | Instant + fee    | 90 days      | Compliance archives, rare reads |
| Glacier Flexible | $0.0036    | Minutes to hours | 90 days      | Disaster recovery |
| Deep Archive     | $0.00099   | 12-48 hours      | 180 days     | Legal hold, 7-year retention |

**Lifecycle policies** automate transitions. A typical rule: "After 30 days, move to Standard-IA. After 120 days, move to Glacier Flexible. After 7 years, expire." These rules are free to configure and save 5x to 20x on stale data.

Use **Intelligent-Tiering** when access patterns are unpredictable. It monitors per-object access and moves objects between tiers automatically for a small monitoring fee ($0.0025 per 1,000 objects/month). No retrieval fees, no minimum duration penalties.

## Consistency model

- strong consistency is **per-key**, not multi-object transactional. Two concurrent PUTs to the same key race; last-writer-wins. Use conditional writes (`If-None-Match: *` to fail if the key exists, `If-Match: <etag>` to fail if someone else changed it) to avoid lost updates.

## Access patterns

- Multipart upload
- Presigned URLs

## Performance and cost

| Component          | Price           | Notes |
| ------------------ | --------------- | ----------------------------- |
| Storage (Standard) | $0.023/GB-month | First 50 TB |
| PUT/COPY/POST/LIST | $0.005/1,000    | 12.5x more expensive than GET |
| GET/HEAD           | $0.0004/1,000   | Cheap reads |
| Internet egress    | $0.09/GB        | First 10 TB/month |
| S3 to CloudFront   | $0.00           | Free origin transfer |

## Trade-offs

| Approach                       | Pros                                                                                            | Cons                                                        | Best when                                         | Our Pick |
| ------------------------------ | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------- | ----------------------------- |
| S3 / GCS / Azure Blob          | 11 nines durability (S3; GCS and Azure publish their own equivalents), infinite scale, zero ops | Egress cost, ~100 ms latency, vendor lock-in                | Default for unstructured data                     | **Yes, start here** |
| Cloudflare R2 / Backblaze B2   | Zero or low egress, S3-compatible API                                                           | Fewer regions, fewer storage classes                        | Heavy-egress public content                       | When egress > storage cost |
| MinIO / Ceph on-prem           | No vendor lock-in, S3-compatible API                                                            | You operate it, capacity planning, your own durability math | Regulated / air-gapped, cost at scale past ~10 PB | Only if compliance demands it |
| Block storage (EBS, local SSD) | Sub-ms latency, POSIX mountable                                                                 | Not shared, capacity fixed, expensive per GB                | Hot path of a database or stateful service        | For databases only |

## Common pitfalls

- Storing blobs in a RDBMS BLOB column.
- Using NFS or EFS as an object store.
- Not using multipart for large uploads
- Egress cost surprises
- Orphaned multipart uploads
- Hot prefix throttling
- Bucket-root listing at scale
- Missing Object Lock for compliance

## Key takeaways

- Object storage is a flat key-value store for blobs, exposed over HTTP. No directories, no partial writes, no POSIX. That simplicity is what lets it scale to exabytes.
- Eleven nines of durability comes from Reed-Solomon erasure coding spread across multiple availability zones, not from triple replication.
- S3 has been strongly consistent (read-after-write for all operations) since December 2020. But consistency is per-key, not multi-object transactional.
- Use presigned URLs for client uploads. Never proxy large files through your backend.
- Multipart upload is mandatory for files over 100 MB. Set an abort-incomplete lifecycle rule on every bucket from day one.
- Lifecycle policies are free to configure and save 5x to 20x on cold data. Default to Standard, tier down after measuring access patterns.
- Egress is the hidden cost. Put a CDN in front of public buckets. Evaluate R2 or B2 if egress exceeds storage cost.
