# Campus parking finder

**Node.js · Express · MySQL**

A driver heading to class wants to know which nearby lot has space. A driver planning tomorrow’s trip wants to know how busy those lots usually are at that hour. Both questions use the same occupancy records, but they need different queries.

I worked on the team’s web application, connecting parking information in MySQL to views for current availability, nearby lots and hourly history.

## One history, two views

```mermaid
flowchart TD
  A["Timestamped occupancy records"] --> B["Latest reading per lot"]
  A --> C["Readings grouped by lot and hour"]
  B --> D["Current parking availability"]
  E["Building and lot locations"] --> D
  C --> F["Hourly history"]
```

## Why the latest timestamp belongs to each lot

Consider this illustrative example with two lots updating at different times.

| Lot | Time | Spaces available | Appears in current view |
| --- | --- | ---: | --- |
| A | 9:00 | 12 | No |
| B | 9:02 | 8 | Yes |
| A | 9:05 | 3 | Yes |

A query that uses the latest timestamp across the entire table would lose lot B. Finding the latest timestamp **for each lot** preserves both readings. Keeping the earlier record for A also lets the history view show the change over time.

## Next test

I would test two updates for the same lot with identical timestamps. A unique record ID could break the tie consistently and prevent duplicate rows in the current view.

*Team project · Western University · ECE 3309*

---

[More projects by Sofia Grado](https://github.com/sgrado)
