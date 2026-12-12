
> [!abstract] TL;DR
> 
> - **Hash indexes** answer equality (`=`); **B-trees** answer 1-D ranges (`BETWEEN`). Neither handles 2-D proximity ("within 2 km").
>     
> - **Dispatch & Proximity:** Use **H3** (uniform hexagonal neighbours, clean $k$-ring math).
>     
> - **Global KV-Store Queries:** Use **S2** (Hilbert curve on a sphere, 64-bit integer keys).
>     
> - **Polygons & Routes:** Use **PostGIS + GiST R-tree** (native geometry and exact containment).
>     
> - **Quick Prototypes / Redis:** Use **Geohash** (base-32 prefix scans or 52-bit sorted-set scores).
>     

## 1. Core Problem & Query Types
### Why 1-D Indexes Fail
1. **Dimensionality Mismatch:** B-trees sort along a single axis. Two points close in 2-D space—e.g., `(37.77, -122.41)` and `(37.78, -122.40)`—can be scattered across separate ranges in a 1-D index. **Space-filling curves** solve this by interleaving coordinate bits into a sortable 1-D key.
2. **Spherical Geometry:** A degree of longitude is ~111.3 km at the equator and shrinks to 0 km at the poles. Planar Euclidean distance ($\sqrt{\Delta x^2 + \Delta y^2}$) breaks down beyond a few hundred metres.
### The Four Core Geospatial Queries
- **Nearest-**$K$ **(k-NN):** _"Find the 10 closest drivers."_ Requires distance-ordered traversal.
- **Range (Radius):** _"Find all restaurants within 2 km."_ Translates to cell lookups + post-filtering by exact distance.
- **Bounding Box:** _"Find all POIs in this viewport."_ Maps a rectangle directly to index range scans.
- **Containment / Intersection:** _"Is this point inside a delivery polygon?"_ Requires geometry-aware structures (R-tree).
## 2. Distance Math Comparison

| **Method**    | **Earth Model** | **Accuracy / Error**                   | **Best Use Case**                                  |
| ------------- | --------------- | -------------------------------------- | -------------------------------------------------- |
| **Euclidean** | Flat plane      | Up to ~30% error at high latitudes     | Never use on geographic lat/lng coordinates.       |
| **Haversine** | Perfect sphere  | Within ~0.5% (~500 m on a 100 km trip) | Fast "within $N$ km" candidate filters.            |
| **Vincenty**  | WGS84 ellipsoid | Sub-millimetre accuracy                | Billing, regulatory compliance, safety thresholds. |

> [!tip] PostGIS Tip Use the `geography` type (defaults to spheroidal Vincenty math) rather than `geometry` (planar math in declared SRID) to prevent silent cross-SRID distance bugs.

## 3. The Five Geospatial Indexes

### A. Geohash (Z-Order / Morton Curve)

- **Mechanism:** Interleaves latitude and longitude bits along a Z-order curve and base-32 encodes the result. Each character adds 5 bits of precision and roughly halves error.
    - **Length 5:** $\pm 2.4\text{ km}$ | **Length 6:** $\pm 0.6\text{ km}$ (city block) | **Length 7:** $\pm 76\text{ m}$ | **Length 9:** $\pm 2.4\text{ m}$  
- **Strengths:** Works in any string/sorted-set DB (`LIKE '9q8yy%'`). Truncating characters zooms out. **Redis GEO** stores a 52-bit geohash (~60 cm precision) as a sorted-set score.
- **Weaknesses:**
    - **Edge Straddle:** Points 1 m apart across a cell border share no prefix.
    - **Antimeridian (**$180^\circ$**):** `(0, 179.999)` (`111111...`) and `(0, -179.999)` (`000000...`) share zero prefix bits despite being metres apart.
    - _Mitigation:_ Always query the **centre cell + 8 neighbours** (9 cells total).
### B. Quadtree (and KD-Tree)

- **Mechanism:** Recursively subdivides 2-D space into four quadrants (`NW`, `NE`, `SW`, `SE`) whenever a leaf exceeds its capacity threshold (typically 4–16 items).
- **Strengths:** Adapts naturally to skew (deep tree in Manhattan, single leaf in Antarctica). Great for single-node in-memory workloads (game engines, collision detection, CAD).
- **Weaknesses:** Tree shape depends on insertion order, causing replica drift and preventing deterministic shard routing across distributed nodes.
### C. R-tree (PostGIS GiST)

- **Mechanism:** Height-balanced tree grouping spatial objects into nested **Minimum Bounding Rectangles (MBRs)**; leaves hold exact geometries (points, lines, polygons). PostGIS implements this via **GiST** and uses the `<->` operator for distance-ordered k-NN scans.
- **Strengths:** The **only** index here that natively indexes polygons, routes, and lines (`ST_Contains`, `ST_Intersects`, `ST_DWithin`).
- **Weaknesses:** **Single-writer lock contention.** GiST node splits hold page-level write locks, creating a write throughput ceiling well below read capacity.
### D. S2 (Google's Spherical Hilbert Curve)

- **Mechanism:** Projects the unit sphere onto 6 cube faces, maps a **Hilbert curve** across each face, and encodes cells as 64-bit `S2CellId` integers across 30 levels (down to ~$\text{1 cm}^2$).
- **Strengths:**
    - **Superior Locality:** Unlike Z-order curves, adjacent cells on a Hilbert curve are always adjacent in 2-D space.
    - **Zero Special Infra:** Numerically close 64-bit IDs are spatially close—standard B-trees (Spanner, Bigtable, Cassandra, Postgres) act as global spatial indexes.
    - `S2RegionCoverer` approximates arbitrary shapes into compact sets of cell-ID ranges (default 8 ranges).
- **Weaknesses:** Steeper API learning curve; $k$-ring neighbour traversal is less ergonomic than H3.
### E. H3 (Uber's Hexagonal Hierarchical Grid)

- **Mechanism:** Tiles an icosahedron-projected sphere with hexagons across 16 resolutions (`res-0`: $4.3\text{M km}^2$ $\rightarrow$ `res-15`: $0.9\text{ m}^2$).
- **Strengths:**
    - **Equidistant Neighbours:** A hexagon has 1 centre-to-centre distance to all 6 neighbours (squares have 2: edge vs. $\sqrt{2}$ diagonal), preventing gradient distortion in surge pricing.
    - **Clean** $k$**-Ring Algebra:** `gridDisk(cell, k)` returns $1 + 3k(k+1)$ cells in $O(1)$ per cell (e.g., $k=1 \rightarrow 7$ cells; $k=2 \rightarrow 19$ cells).
- **Weaknesses:** Contains **12 pentagons** per resolution (placed in oceans at icosahedron vertices); `gridDistance` can fail across pentagon boundaries. Also exhibits coverage approximation error on polygon analytics.

## 4. Trade-Off Matrix & Selection Guide

| **Index**            | **Pros**                                                   | **Cons**                                            | **Best Workload**                               |
| -------------------- | ---------------------------------------------------------- | --------------------------------------------------- | ----------------------------------------------- |
| **Geohash**          | Any DB stores strings; prefix = zoom                       | Edge-straddle, antimeridian break, polar distortion | Redis GEO, quick MVPs, single-region prototypes |
| **Quadtree**         | Adapts to skew; fast bounding-box                          | Hard to distribute; non-deterministic splits        | Single-node in-memory (games, CAD)              |
| **R-tree (PostGIS)** | Native polygons/routes, exact SQL spatial ops              | Page-level write lock contention on GiST splits     | Static POIs, geofencing, route analytics        |
| **S2**               | 64-bit integer key for any ordered KV store; handles poles | Complex API; messier $k$-ring math                  | Planet-scale location/venue search on KV stores |
| **H3**               | Equidistant 6-neighbours, clean $k$-ring, 64-bit key       | 12 pentagons; area approximation error              | Real-time dispatch, surge pricing, proximity    |

### Decision Flowchart

```mermaid
flowchart TD
    Q1{Primary query type?}
    Q1 -->|Polygons, lines, routes| R[R-tree via PostGIS]
    Q1 -->|Points only| Q2{Neighbour traversal / k-ring?}
    Q2 -->|Yes| H[H3 Hexagonal Grid]
    Q2 -->|No| Q3{Global scale on ordered KV store?}
    Q3 -->|Yes| S[S2 Hilbert Curve]
    Q3 -->|No| Q4{Single-node in-memory?}
    Q4 -->|Yes| QT[Quadtree]
    Q4 -->|No / Prototype| GH[Geohash]
```

## 5. Architecture Case Study: Ride-Hailing Dispatch (Uber Scale)

- **Scale:** ~40M+ trips/day (~380+ avg req/s, 3–5x peaks), sub-100 ms dispatch latency.
- **Index Setup:**
    - **Dispatch:** **H3 `res-7`** (avg area $5.16\text{ km}^2$, edge $1.40\text{ km}$). Drivers emit GPS pings every ~4s into a hot store (Redis / in-memory).
    - **Surge Heatmaps:** **H3 `res-8` to `res-9`** ($0.74\text{ km}^2$ to $0.11\text{ km}^2$) for finer pricing gradients.
- **Request Flow:**
    1. Convert rider `(lat, lng)` $\rightarrow$ `latLngToCell(lat, lng, res=7)`.
    2. Expand `gridDisk(cell, k=2)` $\rightarrow$ **19 candidate cells**.
    3. Query hot store (`ZRANGEBYSCORE` / cell lookup) $\rightarrow$ retrieve ~150 nearby drivers.
    4. Filter by **Haversine** distance, take top 20 candidates, compute road-network ETAs via Routing Engine, and run bipartite matching.
## 6. Production Pitfalls & Mitigations

> [!warning] Failure Modes at Scale
> 
> 1. **Single-Cell Boundary Misses:** Querying only the centre geohash/cell misses 20–40% of true neighbours near edges. **Fix:** Always include surrounding rings (`centre + 8` for geohash, `gridDisk` for H3).
>     
> 2. **Antimeridian Split:** Geohash prefix scans fail across $\pm 180^\circ$ longitude. **Fix:** Use S2 or H3, or issue dual range queries on both sides of the boundary.
>     
> 3. **Stadium / Concert Hotspots:** 40,000 riders exiting one venue simultaneously pins a single H3 `res-7` shard and exhausts local drivers. **Fix:** Drop to `res-9` (~50 sub-cells instead of 1), expand $k$ to 3–4, shard by `driver_id` with a secondary cell index, and rate-limit concurrent offers per driver.
>     
> 4. **Dense Urban Over-Fetching:** One `res-8` cell in Manhattan can hold 10,000 drivers, blowing up ETA compute budgets. **Fix:** Use adaptive resolutions by population density or cap candidates via straight-line distance before routing.
>     
> 5. **SRID Mismatch in PostGIS:** Mixing `SRID 4326` (degrees) and `SRID 3857` (metres) in `ST_Distance` silently produces garbage values. **Fix:** Standardize on the `geography` column type.
>     

## 7. Quick Self-Check (Active Recall)

- **Why does a B-tree fail on 2-D radius queries?**
    - _It orders keys along one dimension; nearby 2-D points can have distant 1-D coordinates, preventing a single range scan._
- **How many cells are in an H3 `gridDisk(k=2)`?**
    - $1 + 3k(k+1) = 1 + 3(2)(3) = 19\text{ cells}$_._
- **Why does S2 use a Hilbert curve instead of a Z-order curve?**
    - _Hilbert curves guarantee that consecutive 1-D cell IDs are always spatially adjacent in 2-D, eliminating Z-order boundary jumps._
- **Why does Redis GEO use a 52-bit geohash?**
    - _Redis sorted-set scores are IEEE 754 double-precision floats, which have a 52-bit significand (~60 cm resolution)._
