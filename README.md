![Dexter, founder at KedByte, overlooks the harbor as lights move from the map to the city.](./assets/copper-city.gif)

At [KedByte](https://kedbyte.com), we build **custom software** around the way your team works. I’m Dexter, the founder.

## How we build custom software

A dispatch team needs to know which orders are late and still waiting to ship.

![Example of building a dispatch tool, from the request and wireframe through JavaScript, tests and the finished overdue filter.](./assets/copper-build.gif)

In this example, the team can select **Overdue** and see the one order that needs attention. An order that already shipped stays off the list, even if its deadline has passed.

<details>
<summary>Check the filter at 10:00</summary>

| Order | Due | Shipped | Show in Overdue? |
| --- | --- | --- | --- |
| #1042 | 09:30 | No | Yes |
| #1043 | 10:30 | No | No |
| #1044 | 09:45 | Yes | No |

The filter checks both conditions. The order must be unsent and the deadline must be earlier than the current time.

</details>

[Discuss a custom project with KedByte](https://kedbyte.com)

---

I also build small experiments in logistics, distributed systems and computer vision. Here are four questions I’ve explored.

## When is a longer route cheaper?

![Route Craft compares a 12-step path costing 27 with a 14-step path costing 14.](./assets/copper-routes.gif)

In **Route Craft**, the copper path crosses three expensive squares. It takes 12 steps and costs **27**. The green detour takes two more steps and costs **14**.

<details>
<summary>See the calculation</summary>

The starting square is free. Each ordinary square costs 1 to enter and each marked square costs 6. Movement is horizontal or vertical.

- **Breadth-first search** minimizes steps. Its path costs 9 × 1 + 3 × 6 = 27.
- **Dijkstra’s algorithm** minimizes cost. Its path costs 14 × 1 = 14.

I also use this grid to compare A* and bidirectional Dijkstra.

</details>

## What if I move the products instead?

![A picker follows a route through three aisles, collects each item and returns to the depot.](./assets/copper-warehouse.gif)

A picker has three stops and a trip back to the depot. I can change the route, or I can move the products closer to where the picker needs them.

In a simulation of **1,000 orders**, changing the product locations lowered total weighted route cost by **15.7%**. The interesting part was the 80 orders that got more expensive.

[Try Warehouse Flow Simulator](https://dexter02-crypt.github.io/warehouse-flow-simulator/) · [Explore Warehouse Slotting Lab](https://dexter02-crypt.github.io/warehouse-slotting-lab/)

<details>
<summary>Repeat the warehouse experiment</summary>

The animation illustrates a three-stop pick. The benchmark uses five lines per order, seed 42 and A* routing. I replayed the same orders on the same grid before and after moving the products.

| Measure | Result |
| --- | ---: |
| Original weighted cost | 44,194 |
| New weighted cost | 37,266 |
| Lower-cost orders | 786 |
| Unchanged orders | 134 |
| Higher-cost orders | 80 |

These are simulated grid costs. Estimating time saved would require measurements on the warehouse floor.

</details>

## What moves when a server joins?

![Server D joins a hash ring. Two of twelve keys move from B to D.](./assets/copper-hashing.gif)

In **Consistent Hashing Lab**, each key belongs to the next server clockwise on the ring. When D joins between A and B, two keys move from B to D. The other ten stay where they are.

[Add a server in the lab](https://dexter02-crypt.github.io/consistent-hashing-lab/) and compare how many keys move under consistent hashing and modulo placement.

<details>
<summary>Two more systems experiments</summary>

- [Bloom Filter Lab](https://dexter02-crypt.github.io/bloom-filter-lab/) · Change the filter size and compare the measured false-positive rate with the prediction.
- [Deadlock Detector](https://dexter02-crypt.github.io/deadlock-detector/) · Give each process one resource and have it request the other. Remove a request to break the cycle. This model uses one instance per resource.

</details>

## Can a pinch become a pen?

![A hand closes its thumb and index finger, draws a copper line and releases.](./assets/copper-gesture.gif)

In **Gesture Controls Lab**, I use Python, OpenCV and MediaPipe to track the hand. Pinch to start a stroke, move to draw, then release to lift the pen.

<details>
<summary>How I calibrate the gesture</summary>

I record the distance between the thumb and index finger with the hand open and again during a natural pinch. Those two samples help the app distinguish a deliberate pinch from ordinary movement. The illustration shows the hand landmarks and drawing state.

</details>

## Tools I use

- **JavaScript** for interactive maps, search algorithms and hash rings.
- **Node.js** for running tests and reproducing simulation reports.
- **Python** for checking data and building camera tools with OpenCV and MediaPipe.

---

**Dexter** · Founder at [KedByte](https://kedbyte.com) · `@dexter02-crypt`
